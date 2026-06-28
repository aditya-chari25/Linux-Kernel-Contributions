# staging: rtl8723bs: remove unused function declarations

## Patch Summary

**Subsystem:** `drivers/staging/rtl8723bs`

**Patch Title:**
`staging: rtl8723bs: remove unused function declarations`

## Background

While exploring the `rtl8723bs` staging driver, I reviewed the receive path header file `rtl8192c_recv.h` and noticed two function declarations:

* `rtl8192c_translate_rx_signal_stuff()`
* `rtl8192c_query_rx_desc_status()`

These functions had declarations but no corresponding implementation in the Linux kernel source tree.

## Investigation

To determine whether the declarations were obsolete, I:

* Searched the entire Linux kernel source tree using `git grep`.
* Verified that neither function had an implementation.
* Confirmed that neither symbol was referenced by any caller.
* Reviewed the driver's history and TODO documentation, which mentions removing code inherited from Realtek's shared vendor driver supporting multiple chip families.

This indicated that the declarations were remnants of the original vendor code and were no longer required.

## Solution

The patch removes the two unused function declarations from:

```text
drivers/staging/rtl8723bs/include/rtl8192c_recv.h
```

Since the declarations were unused and unimplemented, their removal does not change the driver's functionality while improving code cleanliness and maintainability.

## Validation

Before submitting the patch, I:

* Verified that the symbols were unused across the kernel tree.
* Successfully built the affected module before and after the change.
* Confirmed that the build completed without warnings or errors.

## Review Process

### Version 1

Submitted the initial patch to the Linux kernel mailing list.

### Review Feedback

Dan Carpenter requested that the patch be rebased onto the latest `linux-next` tree.

### Version 2

* Rebased the patch onto `linux-next`.
* Resubmitted the updated patch with no functional changes.


## Files Modified

```text
drivers/staging/rtl8723bs/include/rtl8192c_recv.h
```

## Outcome

The patch removes obsolete declarations inherited from the vendor driver, helping simplify the staging driver and aligning with the cleanup goals documented in the driver's TODO file.

## Patch History

| Version | Description                                                                             |
| ------- | --------------------------------------------------------------------------------------- |
| v1      | Initial patch submission for review.                                                    |
| v2      | Rebased onto `linux-next` following review feedback from Dan Carpenter and resubmitted. |

## Review Feedback

The initial submission received review feedback requesting that the patch be rebased onto the latest `linux-next` tree. After rebasing, the patch was resubmitted as **v2** without functional changes.

## References

* **Patch v1:** https://lore.kernel.org/all/ajpLF34Tvh2u1TFe@stanley.mountain/
* **Patch v2:** https://lore.kernel.org/all/20260622130453.63786-1-adi25charis@gmail.com/

## Key Takeaways

This contribution strengthened my understanding of:

* Investigating unused code in Linux kernel drivers.
* Verifying changes using `git grep` and full kernel builds.
* Preparing patches with `git format-patch`.
* Submitting patches via the Linux kernel mailing list.
* Addressing maintainer feedback and preparing revised patch versions.
* Following the upstream Linux kernel contribution workflow.
