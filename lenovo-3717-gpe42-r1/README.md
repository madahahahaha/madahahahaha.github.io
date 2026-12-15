# Lenovo 3717 GPE42 R1

> **Experimental kernel patch — for investigation and testing only. Not an official Linux fix.**

This directory publishes the R1 ACPICA patch and its current test notes for a reported GPE 0x42 / thermal-event storm on a Lenovo system whose DMI identifiers are:

- System vendor: `LENOVO`
- Board name: `3717`

The patch is deliberately opt-in and refuses to enable itself when those DMI checks do not match. It is not a general-purpose fix for other Lenovo systems or other motherboards.

## Problem being investigated

The affected system showed unusually frequent ACPI thermal notifications associated with GPE 0x42 / the Intel INT3400 thermal interface. The investigation also observed abnormal `systemd-udevd` CPU and memory use.

These observations are system-specific. This repository does **not** claim that every high UDEV workload is caused by GPE42, or that the firmware root cause has been conclusively identified.

## What R1 changes

The patch modifies `drivers/acpi/acpica/evgpe.c`:

1. Adds the opt-in kernel command-line parameter `lenovo3717_gpe42_early_ack=1`.
2. Enables the quirk only when DMI vendor is `LENOVO` and DMI board name is `3717`.
3. Limits the early acknowledgement to FADT GPE 0x42 when it is level-triggered and method-dispatched.
4. Attempts `acpi_hw_clear_gpe()` before normal AML method dispatch.
5. Leaves the existing normal late-clear and conditional re-enable path in place. If the early clear fails, normal dispatch continues.

The patch does **not** disable ACPI, mask GPE42 permanently, disable `thermald`, or remove the normal GPE dispatch path.

## Patch

- [R1 patch](patches/lenovo3717-gpe42-r1.patch)
- [R1 vs. R2 comparison](docs/r1-vs-r2.md)
- [Test and rollback notes](docs/testing-and-rollback.md)

Apply from the root of a matching Linux kernel source tree:

```bash
git apply --check /path/to/lenovo3717-gpe42-r1.patch
git apply /path/to/lenovo3717-gpe42-r1.patch
```

The patch was prepared against a particular local kernel source tree. It may need adjustment for other kernel/ACPICA revisions. A successful `git apply` is not a substitute for code review or runtime validation.

## Enabling R1

The parameter is recognized only by a kernel built with this patch. Add the following parameter to the boot command line of that patched kernel:

```text
lenovo3717_gpe42_early_ack=1
```

Without the parameter, the quirk remains disabled. On a non-matching DMI system, the quirk remains disabled even if the parameter is supplied.

Check the command line and kernel log:

```bash
cat /proc/cmdline
sudo dmesg | grep -F 'Lenovo3717-GPE42-R1'
```

Expected messages on a matching system with the parameter enabled include:

- `Lenovo3717-GPE42-R1: experimental early clear enabled`
- `Lenovo3717-GPE42-R1: early clear returned AE_OK`

The second message is emitted only if the early hardware clear reports success.

## Validation status

This is an experimental, single-platform investigation. Do not interpret the existence of this patch as proof of long-term stability or complete thermal-event correctness.

No controlled R1 before/after benchmark is published here yet. In particular, the R2 figures in the comparison document belong to a separate report and must not be attributed to R1.

Please submit reproducible results with:
- exact motherboard DMI identifiers (do not post serial numbers);
- kernel source revision and `uname -r`;
- GPE42 counter delta over a measured interval;
- SMI counter delta, if supported;
- thermal uevent count;
- UDEV CPU and RSS measurements with uptime and sampling method;
- `thermald` status and temperature readings;
- any observed regressions, suspend/resume issues, or thermal-control anomalies.

See [testing and rollback](docs/testing-and-rollback.md).

## Safety

- Keep a known-good, unmodified kernel installed and selectable from the boot menu.
- Do not use this patch on unrelated hardware.
- Do not disable ACPI, thermal protection, or thermal notifications to imitate the result.
- Do not assume that a short idle test validates thermal safety under sustained load.
- If temperatures, fan behavior, suspend/resume, or system stability regress, boot the unmodified kernel and remove the activation parameter.

## License

No separate license has been assigned to this experimental patch in this initial publication. Public visibility does not by itself grant permission to redistribute or create derivative works. Please contact the maintainer before reusing the patch.
