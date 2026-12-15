# R1 vs. R2: what can and cannot be concluded

## R2 report

A separate report describes an experimental patch named **GPE42-FIX R2**:

- Kernel: `7.0.14-gpe42-r2`
- Ubuntu source tag reported: `Ubuntu-7.0.0-48.48`
- Activation parameter: `gpe42_early_ack=1`
- Reported approach: change the GPE acknowledgement sequence so the affected event is acknowledged earlier, under hardware-specific conditions.

Original report:
https://forums.warframe.com/topic/1534530-linux-proton-solved-%E2%80%93-periodic-audio-stuttering-caused-by-acpi-gpe42-smi-interrupt-storm-%E2%80%93-full-investigation-and-kernel-level-fix/

The report gives these measurements:

| Metric | R2 disabled | R2 enabled |
|---|---:|---:|
| GPE42 interrupts | 121.47/s | 1.33/s |
| UDEV CPU | 81.1% | 0.3–0.5% |
| UDEV RSS | 279.5 MiB | 15.24 MiB |
| Warframe audio stutter | Present | Not observed |

The report calculates an approximately 98.90% reduction in GPE42 activity. It also says GPE42 remained enabled and unmasked, `thermald` remained active, and thermal notifications continued.

Important limitations stated in that report:
- UDEV CPU figures are averages since process startup.
- Memory figures were captured at different uptimes.
- The preliminary thermal test was light-load and short-duration.
- The report does not publish the complete R2 patch source for a line-by-line review.

## R1 implementation

The R1 patch published in this directory is directly inspectable. Its distinguishing safeguards are:

- Explicit opt-in parameter: `lenovo3717_gpe42_early_ack=1`.
- DMI gate: vendor `LENOVO`, board name `3717`.
- Only FADT GPE 0x42 is eligible.
- Only level-triggered, method-dispatched GPE handling is eligible.
- The existing normal late-clear and conditional re-enable logic is retained.
- A failed early clear falls through to normal dispatch.

## Which is better?

The evidence does **not** support a definitive overall winner yet.

- **R2 currently has the stronger published performance evidence**: its report includes before/after GPE42, UDEV CPU, UDEV memory, audio, and preliminary thermal observations.
- **R1 currently has the more transparent implementation available for review in this repository**, including an explicit Lenovo 3717 DMI check and a distinct opt-in parameter.
- We cannot compare the internal code quality or safety of R1 and R2 line by line because the complete R2 patch is not available in the cited report.
- There is no controlled, same-kernel, same-workload R1-versus-R2 A/B test in this repository.

Therefore, R2 may be the better-demonstrated fix by its published metrics, while R1 is the better-defined patch to audit and publish here. That is not proof that R1 is safer or that R2 is unsafe.

**Do not combine the R2 activation parameter with the R1 patch.** The parameters and implementations are different. Do not install an R2 kernel or patch unless its actual source, target revision, hardware checks, and rollback path have been reviewed.
