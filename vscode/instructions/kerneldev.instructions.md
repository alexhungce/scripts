---
description: 'Linux kernel C and DRM/AMDGPU driver coding rules'
applyTo: '**/*.{c,h}|**/Makefile|**/Kconfig*'
---

**C & Linux Kernel (DRM/AMDGPU):**

Coding standards:
* Follow Linux kernel C coding style: tabs for indentation, 100-column lines, no trailing whitespace, no `//` comments, K&R braces.
* Do not use typedefs for structs, unions, or enums; use `struct foo` directly.
* Keep exported symbol names fewer than 55 characters (modpost limit).
* Use `NULL` for null pointers and `bool` for boolean values.
* When a function declaration or call exceeds 100 columns:
  * Break arguments so each appears on its own line.
  * Align continuation lines to the column after the opening parenthesis.
  * Use tabs first, then spaces to reach the alignment column.
* Use kernel-native APIs and macros (e.g., `kzalloc`, `drm_err`); avoid user-space libraries and assume kernel-space context.
* Use standard kernel goto chains for error handling and cleanup.
* Consider whether functions may sleep and use appropriate APIs (e.g., `mutex_lock`, `spin_lock_irqsave`).
* Use kernel-doc format when function documentation is needed; validate with `./scripts/kernel-doc -v -none <source_file.c>`.

Code organization:
* Focus on the DRM subsystem and `amdgpu` driver.
* Follow kernel conventions for file organization, naming, and documentation (e.g., `Kconfig` files, `Makefile` rules).
* Set the Copyright year to the current calendar year when creating a file.
* Refactor `amdgpu_dm` static functions to be non-static with the `amdgpu_dm_` prefix if they are used in more than one file in the current codebase.