# staging: fbtft: fix parenthesis alignment in fb_tinylcd.c

## Patch Summary

**Subsystem:** `drivers/staging/fbtft`

**Patch Title:**
`staging: fbtft: fix parenthesis alignment in fb_tinylcd.c`

## Background

While running `checkpatch.pl` on the `fb_tinylcd.c` driver, I encountered a `CHECK:PARENTHESIS_ALIGNMENT` warning related to the formatting of a wrapped `write_reg()` function call.

The warning suggested that the continuation line did not follow the preferred parenthesis alignment.

## Investigation

I reviewed the affected code and determined that the warning could be resolved by adjusting the indentation of the wrapped argument list.

The submitted patch modified only the formatting of the function call without changing the driver's functionality.

## Solution

Updated the indentation of the wrapped `write_reg()` call in:

```text
drivers/staging/fbtft/fb_tinylcd.c
```

The change was purely cosmetic and did not affect the generated machine code or runtime behavior.

## Review Feedback

After submission, Dan Carpenter reviewed the patch and responded that the existing formatting was **intentional** and should remain unchanged.

Although `checkpatch.pl` reported a warning, the existing code style had been chosen deliberately by the maintainers.

As a result, the patch was not pursued further.

## What I Learned

This contribution reinforced an important aspect of Linux kernel development:

* `checkpatch.pl` provides guidance but does **not** define the coding standard.
* Every warning should be evaluated in the context of the surrounding code and subsystem conventions.
* Maintainer intent and code readability take precedence over mechanically fixing style warnings.
* Reviewer feedback is an essential part of the upstream development process and helps contributors better understand project expectations.

## Skills Demonstrated

* Running and interpreting `checkpatch.pl`
* Preparing and submitting Linux kernel patches
* Participating in the Linux kernel mailing list review process
* Understanding the difference between automated tooling and maintainer judgment
* Learning from review feedback

## Files Modified

```text
drivers/staging/fbtft/fb_tinylcd.c
```

## Patch Status

**Status:** Not merged

The patch was reviewed by Dan Carpenter, who explained that the existing formatting was intentional despite the `checkpatch.pl` warning. Based on this feedback, the patch was not pursued further.

## References

* **Patch submission:** https://lore.kernel.org/all/20260621062945.42519-1-adi25charis@gmail.com/
* **Review by Dan Carpenter:** https://lore.kernel.org/all/ajj69VJU6A2AjHDY@stanley.mountain/

## Reflection

Although this patch was not accepted, it reinforced an important lesson in Linux kernel development: automated tools such as `checkpatch.pl` are advisory rather than authoritative. Every reported issue should be evaluated in the context of the subsystem's coding style, historical decisions, and maintainer expectations. This experience improved my understanding of the Linux kernel review process and the importance of maintainer feedback.
