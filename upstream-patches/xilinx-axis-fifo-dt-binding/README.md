# Xilinx AXI-Stream FIFO Device Tree Binding

## Overview

This contribution proposed converting the legacy text-based Device Tree binding for the Xilinx AXI-Stream FIFO staging driver into the modern YAML schema format.

The motivation came from a `checkpatch.pl` warning indicating that the driver's compatible strings were undocumented (`UNDOCUMENTED_DT_STRING`).

The work involved understanding both the driver implementation and the existing Device Tree documentation to create a complete YAML schema.

---

# Objective

The goals were:

* Convert the legacy `axis-fifo.txt` binding into YAML
* Document all supported compatible strings
* Add schema validation for Device Tree properties
* Remove the obsolete text binding
* Ensure compatibility with existing hardware-generated Device Trees

---

# What I Worked On

Across three revisions I:

* Converted the legacy text binding into YAML
* Added schema metadata (`$id`, `$schema`, maintainers, examples)
* Documented all supported compatible strings
* Added required properties
* Added example Device Tree node
* Removed the obsolete text binding
* Corrected FIFO depth documentation from bytes → 32-bit words
* Restored omitted hardware-generated properties
* Added missing protocol properties
* Added validation for unsupported hardware features
* Added a minimum constraint for `xlnx,tx-fifo-depth`
* Added missing `$ref` definitions for string properties

---

Here's a polished `README.md` section that documents both patch series professionally. This is suitable for a GitHub repository showcasing your Linux kernel contributions.

---
## Patch Series 1: staging: axis-fifo: fix comment style

### Objective

Convert multi-line `//` comments in the AXI FIFO staging driver to kernel-preferred block comments to satisfy `checkpatch.pl` style checks.

### Patch History

* **v1:** [https://lore.kernel.org/all/ajpLF34Tvh2u1TFe@stanley.mountain/](https://lore.kernel.org/all/ajpLF34Tvh2u1TFe@stanley.mountain/)
* **v2:** [https://lore.kernel.org/all/20260622130453.63786-1-adi25charis@gmail.com/](https://lore.kernel.org/all/20260622130453.63786-1-adi25charis@gmail.com/)

### Review Outcome

Dan Carpenter pointed out that one of the comments intentionally used `//` formatting to match surrounding code and improve readability. The rest of the cleanup was acceptable, but that specific conversion should not be made.

Reviewer reply:

[https://lore.kernel.org/all/20260622165253.GA23451@stanley.mountain/](https://lore.kernel.org/all/20260622165253.GA23451@stanley.mountain/)

### Lessons Learned

* `checkpatch.pl` warnings are guidelines, not absolute rules.
* Preserve deliberate formatting choices made by maintainers.
* Readability and existing coding conventions can take precedence over automated style suggestions.

---

# Patch Series 2: dt-bindings: add binding for Xilinx AXI-Stream FIFO

### Objective

While running `checkpatch.pl`, I noticed the AXI FIFO staging driver reported an `UNDOCUMENTED_DT_STRING` warning. I prepared a Devicetree YAML binding documenting the compatible strings and existing hardware properties.

### Patch History

* **v1**
  [https://lore.kernel.org/all/20260621085209.52651-1-adi25charis@gmail.com/](https://lore.kernel.org/all/20260621085209.52651-1-adi25charis@gmail.com/)

* **v2**
  [https://lore.kernel.org/all/20260621091953.53281-1-adi25charis@gmail.com/](https://lore.kernel.org/all/20260621091953.53281-1-adi25charis@gmail.com/)

* **v3**
  [https://lore.kernel.org/all/20260621094312.53655-1-adi25charis@gmail.com/](https://lore.kernel.org/all/20260621094312.53655-1-adi25charis@gmail.com/)

### Review Process

The initial versions were refined based on automated review.

Changes included:

* Correcting FIFO depth units from bytes to words.
* Restoring omitted hardware properties required for existing device trees.
* Removing the legacy text binding after YAML conversion.
* Adding missing `$ref` type definitions for string properties.
* Adding `minimum: 4` validation for `xlnx,tx-fifo-depth`.

The automated reviews also reported several pre-existing driver issues (use-after-free, interrupt ordering, integer underflow, etc.), which were intentionally left untouched because they were unrelated to the binding conversion.

### Human Review

Reviewer:
Krzysztof Kozlowski

Initial review:

[https://lore.kernel.org/all/548d66ce-d01e-4c6a-a77e-7d61378a1c74@kernel.org/](https://lore.kernel.org/all/548d66ce-d01e-4c6a-a77e-7d61378a1c74@kernel.org/)

Follow-up discussion:

[https://lore.kernel.org/all/CAKt_FXsiXv7dai+F7cT=GNvETa5_42su9G1ev8+_fph0Bg5EbA@mail.gmail.com/](https://lore.kernel.org/all/CAKt_FXsiXv7dai+F7cT=GNvETa5_42su9G1ev8+_fph0Bg5EbA@mail.gmail.com/)

Final clarification:

[https://lore.kernel.org/all/CAKt_FXvjHshej+BG+CQQbdQ68+RE3pKns8Xq5dKCZKH0uioK3w@mail.gmail.com/](https://lore.kernel.org/all/CAKt_FXvjHshej+BG+CQQbdQ68+RE3pKns8Xq5dKCZKH0uioK3w@mail.gmail.com/)

### Outcome

The series was withdrawn after maintainer feedback clarified that **Devicetree bindings are not accepted for staging drivers**, regardless of technical correctness. I also discovered an existing in-progress binding conversion being tracked by the relevant maintainers, making my work duplicate ongoing efforts.

### Lessons Learned

* Verify subsystem policies before starting a contribution.
* Avoid sending multiple patch revisions before receiving human review.
* Automated review tools help improve patch quality but do not replace maintainer guidance.
* Existing mailing list discussions can reveal ongoing work and prevent duplicated effort.

---

# Overall Takeaways

These submissions provided practical experience with:

* Linux kernel patch submission workflow
* `checkpatch.pl` and coding style conventions
* Devicetree schema authoring
* Linux kernel mailing list etiquette
* Review iteration and maintainer feedback
* Distinguishing between automated tooling suggestions and project policy
* Knowing when to withdraw or abandon a patch after reviewer guidance

Although neither series was merged, both provided valuable experience in upstream kernel development and improved my understanding of the Linux kernel review process.
