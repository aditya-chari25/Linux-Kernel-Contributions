# greybus: audio: Split gb_audio_gb_get_topology() into size query and data fetch

## Patch Summary

**Subsystem:** `drivers/staging/greybus`
**Patch Title:**
`greybus: audio: Split gb_audio_gb_get_topology() into size query and data fetch`
**Status:** Merged into `staging-testing` (Greg Kroah-Hartman's staging tree)

## Background

While reviewing the Greybus audio protocol driver, I looked at
`gb_audio_gb_get_topology()` in `audio_gb.c`. The function combined three
separate responsibilities into a single call:

* Querying the topology size from the remote module
* Allocating a buffer sized to hold the topology
* Fetching the topology data into that buffer

This design forced the `kzalloc()` allocation to live inside the
protocol-layer driver (`audio_gb.c`) rather than in the caller, which is
where allocation decisions like this normally belong. This was already
flagged by a `FIXME` comment at the call site in `audio_module.c`, and by
a `TODO: Split into separate calls` comment directly above the function
in `audio_gb.c`.

## Investigation

To address the TODO/FIXME pair, I:

* Traced the only caller of `gb_audio_gb_get_topology()`, `gb_audio_probe()`
  in `audio_module.c`, to understand how the topology buffer was used
  afterward.
* Confirmed the function had exactly one call site, so the interface
  change would not ripple out to other drivers.
* Reviewed how the topology buffer's contents (`size_dais`,
  `size_controls`, `size_widgets`, `size_routes`) are later walked by
  `gbaudio_tplg_parse_data()`, since these are firmware-supplied offsets
  used to index into the fetched blob.

## Solution

Split the single function into two:

* `gb_audio_gb_get_topology_size()` — queries only the topology size from
  the remote module.
* `gb_audio_gb_get_topology()` — fetches topology data into a
  caller-supplied buffer of a given size.

Updated the sole caller, `gb_audio_probe()`, to:

1. Query the topology size.
2. Validate it.
3. Allocate the buffer itself.
4. Fetch the data into it, freeing the buffer via the existing
   `free_topology` error path on failure.

This resolved both the `TODO` comment in `audio_gb.c` and the `FIXME`
comment in `audio_module.c`, both of which were removed as part of the
change. No functional change in behavior for the existing probe path.

## Responsibility Split: Size Query / Allocation / Fetch

The core of the change was drawing a clean boundary between three
responsibilities that the original function bundled together. Here is
where each one ended up:

**1. Size query — moved into `gb_audio_gb_get_topology_size()` (`audio_gb.c`)**

This function does exactly one thing: it issues the
`GB_AUDIO_TYPE_GET_TOPOLOGY_SIZE` operation and hands the caller back a
`size_t` via an out-parameter. It performs no allocation and no
validation of the value beyond what the transport layer already does.
It knows nothing about how the size will be used afterward.

```c
int gb_audio_gb_get_topology_size(struct gb_connection *connection,
                                   size_t *size)
{
        struct gb_audio_get_topology_size_response size_resp;
        int ret;

        ret = gb_operation_sync(connection, GB_AUDIO_TYPE_GET_TOPOLOGY_SIZE,
                                 NULL, 0, &size_resp, sizeof(size_resp));
        if (ret)
                return ret;

        *size = le16_to_cpu(size_resp.size);

        return 0;
}
```

**2. Validation and allocation — moved into `gb_audio_probe()` (`audio_module.c`)**

Originally, the `size < sizeof(*topo)` check and the `kzalloc()` both
lived inside the protocol-layer function. Per Dan Carpenter's v1 review,
both moved to the caller:

```c
ret = gb_audio_gb_get_topology_size(gbmodule->mgmt_connection, &size);
if (ret) {
        dev_err(dev, "%d:Error while fetching topology size\n", ret);
        goto disable_connection;
}

if (size < sizeof(*topology)) {
        dev_err(dev, "Invalid topology size: %zu\n", size);
        ret = -EINVAL;
        goto disable_connection;
}

topology = kzalloc(size, GFP_KERNEL);
if (!topology) {
        ret = -ENOMEM;
        goto disable_connection;
}
```

This is the boundary Dan pushed hardest on: `gb_audio_probe()` is the
only piece of code that knows *why* the topology is being fetched and
what it needs the buffer for, so it should own the decision of whether
a given size is acceptable and how to allocate for it. The protocol
driver (`audio_gb.c`) shouldn't be making memory-management decisions on
behalf of its caller — its job is talking to the remote module, not
managing buffers for callers it doesn't know about.

**3. Fetch — moved into a slimmed-down `gb_audio_gb_get_topology()` (`audio_gb.c`)**

Once size and allocation were the caller's responsibility, the fetch
function shrank down to a thin wrapper around the actual Greybus
operation, taking the caller's buffer and size directly:

```c
int gb_audio_gb_get_topology(struct gb_connection *connection,
                              struct gb_audio_topology *topology, size_t size)
{
        return gb_operation_sync(connection, GB_AUDIO_TYPE_GET_TOPOLOGY, NULL, 0,
                                  topology, size);
}
```

The caller then invokes it and frees the buffer through the existing
`free_topology` error path on failure:

```c
ret = gb_audio_gb_get_topology(gbmodule->mgmt_connection, topology, size);
if (ret) {
        dev_err(dev, "%d:Error while fetching topology\n", ret);
        goto free_topology;
}
```

**Net effect of the split:** the protocol layer (`audio_gb.c`) is left
doing only wire-protocol work — issuing operations and moving bytes —
while all decisions about buffer size validity, allocation, and
lifetime live in `gb_audio_probe()`, the one place that actually
understands what the topology buffer is for. This is also what let the
`TODO` and `FIXME` comments be removed outright rather than just
relocated: the concerns they described no longer straddle a layer
boundary.

## Validation

Before each submission, I:

* Compile-tested with `W=1` and `sparse` (`C=2`) on the changed files.
* Ran `checkpatch.pl` on the patch.
* Built the full `greybus` module (`make M=drivers/staging/greybus`), not
  just the touched files, to confirm no build breakage elsewhere in the
  module.

## Review Process

### Version 1

Submitted the initial patch, storing the topology size as `u16` and
moving the size-validity check into `gb_audio_gb_get_topology()` rather
than the caller.

### Review Feedback (Dan Carpenter)

Dan reviewed v1 and raised several points:

* Meta-commentary (notes for the maintainer) belongs **below** the `---`
  cutoff line, not above the `Signed-off-by`.
* The whole module should be compile-tested, not just the modified files.
* Sizes should be stored as `size_t`, not `u16`.
* The size validity check should happen in `gb_audio_probe()`, **before**
  the `kzalloc()`, not inside the protocol-layer function.
* Noted that the driver has no independent record of the topology size
  once allocated — it currently trusts the firmware-reported size
  outright, which is a latent security concern worth being aware of,
  even if out of scope for this cleanup.
* The `dev_err()` copied from the surrounding code used a non-standard
  format (`"%d:Error..."` instead of putting `%d` last) — flagged as
  something not worth propagating just because it was copied from
  nearby code.

### Version 2

* Folded in Dan's feedback:
  * Stored the topology size as `size_t` instead of `u16`.
  * Moved the size validity check into `gb_audio_probe()`, before the
    `kzalloc()`.
  * Used `-EINVAL` for an invalid topology size (instead of the earlier
    `-ENODATA` inside the protocol function).
  * Dropped an unrelated `dev_err()` formatting cleanup that had crept
    into the diff.
* Compile-tested with `make M=drivers/staging/greybus`.
* Re-ran `checkpatch.pl`; no issues reported.

### Version 3

* Rebased against the latest `staging-next`, as requested during the
  v1 review.
* No functional changes from v2.

### Review Feedback (Dan Carpenter, on v3)

Dan noted that patch revisions should be sent in chronological order, and
asked why a v3 was being sent when he hadn't yet had a chance to review
what prompted it. I clarified that v3 was sent specifically to rebase
against the latest `staging-next`, per his earlier note on v1 — not in
response to unreviewed feedback.

### Version 4

* Corrected the tag order (`Signed-off-by` before `Reviewed-by`), per
  Dan's suggestion.
* Included the full changelog history (v2, v3, v4) below the `---` line.
* No functional changes from v3.

Dan added his `Reviewed-by` tag, and the patch was picked up by Greg
Kroah-Hartman and merged into `staging-testing`.

## Files Modified

```text
drivers/staging/greybus/audio_codec.h
drivers/staging/greybus/audio_gb.c
drivers/staging/greybus/audio_module.c
```

## Outcome

The patch separates topology-size querying from topology-data fetching,
moves the buffer allocation into the caller where it belongs, and
resolves both an existing `TODO` and `FIXME` in the driver — with no
functional change to the existing probe path.

## Patch History

| Version | Description                                                                                              |
| ------- | --------------------------------------------------------------------------------------------------------- |
| v1      | Initial patch submission for review.                                                                      |
| v2      | Folded in Dan Carpenter's review feedback: `size_t` for sizes, moved validity check into caller, `-EINVAL`, dropped unrelated formatting change. |
| v3      | Rebased onto latest `staging-next`.                                                                        |
| v4      | Corrected tag order (`Signed-off-by` before `Reviewed-by`); added full changelog. Reviewed-by applied, merged into `staging-testing`. |

## Review Feedback

The v1 submission received detailed feedback from Dan Carpenter covering
patch formatting conventions (changelog placement, compile-testing
scope), type choices (`size_t` over `u16`), where validation logic
should live (caller vs. protocol function), and a note on the driver's
implicit trust of firmware-reported sizes. All actionable feedback was
addressed in v2. v3 was a rebase-only revision. v4 addressed a tag-order
nit on the review thread itself and was accepted with a `Reviewed-by`
tag from Dan Carpenter.

## References

* **Merged commit (staging-testing):**
  https://git.kernel.org/pub/scm/linux/kernel/git/gregkh/staging.git/commit/?id=da8b3221d332d3df8b59006c81f5313504ebea2f
* **Patch (via patch.msgid.link):**
  https://patch.msgid.link/20260725155108.7060-1-adi25charis@gmail.com

## Key Takeaways

This contribution strengthened my understanding of:

* Recognizing when a function is doing too much and splitting it along
  responsibility boundaries (size query vs. allocation vs. fetch).
* Moving allocation decisions to the caller rather than a lower-level
  protocol driver.
* Storing sizes as `size_t` per kernel convention, and validating
  attacker/firmware-controlled sizes before allocation.
* Kernel patch etiquette: changelog placement below the `---` line,
  chronological version ordering, and correct tag ordering
  (`Signed-off-by` before `Reviewed-by`).
* Responding to maintainer feedback across multiple review rounds and
  clarifying intent when a revision's purpose (e.g., a rebase-only v3)
  isn't obvious from the diff alone.
* Compile-testing the full affected module, not just the changed files,
  before resubmitting.