# R1 testing and rollback

## Before testing

Record the exact environment:

```bash
uname -a
cat /proc/cmdline
sudo dmidecode -s system-manufacturer
sudo dmidecode -s baseboard-product-name
sudo dmidecode -s bios-version
```

Do not publish serial numbers, UUIDs, MAC addresses, private IP addresses, or full unredacted diagnostic bundles.

## Measure GPE42 rate

The counter is cumulative. Compare deltas over the same interval, not lifetime totals.

```bash
f=/sys/firmware/acpi/interrupts/gpe42
a=$(awk '{print $1}' "$f")
sleep 10
b=$(awk '{print $1}' "$f")
echo "GPE42 delta in 10 seconds: $((b-a))"
```

Repeat several times under comparable conditions. Record whether the system is idle or under load.

## Measure related signals

```bash
ps -C systemd-udevd -o pid,%cpu,%mem,rss,etime
systemctl status thermald --no-pager
sensors
```

If the CPU and perf version expose the SMI event:

```bash
sudo perf stat -C 0 -e msr/smi/ -- sleep 10
```

Count thermal kernel uevents separately from the GPE counter:

```bash
sudo timeout 10s stdbuf -oL udevadm monitor --kernel --subsystem-match=thermal
```

These are different measurements. Do not label a thermal uevent count as a GPE42 interrupt count.

For a meaningful comparison:
- use the same kernel build with the quirk disabled and enabled;
- keep the same workload and sampling interval;
- record uptime and how CPU usage was sampled;
- repeat measurements rather than relying on one sample;
- check temperatures, fan behavior, thermal notifications, suspend/resume, and normal device operation.

## Expected R1 log

With the patched kernel, matching DMI, and activation parameter:

```bash
sudo dmesg | grep -F 'Lenovo3717-GPE42-R1'
```

Expected messages include:

- `experimental early clear enabled`
- `early clear returned AE_OK`

If the DMI check fails, the quirk should log a mismatch warning and remain disabled.

## Rollback

1. Remove `lenovo3717_gpe42_early_ack=1` from the boot command line.
2. Reboot.
3. Preferably select the known-good unmodified kernel from the boot menu.
4. Confirm the running kernel with `uname -r`.

Keep the unmodified kernel installed until extended testing is complete. Do not disable ACPI or thermal protection as a rollback method.
