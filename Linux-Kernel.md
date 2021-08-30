### Why 2.6.37.6?

This was an (at the time) fairly popular kernel, and it shipped with Slackware 13.37 IIRC.  Patrick Volkerding always has an eye for quality, so if you're going to pick a kernel to standardise on, this isn't a bad bet.  I used a slightly later 3.XX kernel for NFS root systems because 2.6.37 wasn't quite mature enough for that but I don't do any NFS root stuff now.

Here are the changes relevant to the Bifferboard.

### Biffnor

Probably the most important change was to add a [NOR flash driver](https://github.com/bifferos/bb/blob/master/tiny/linux-2.6.37.6/drivers/biffnor.c) for writing firmware.  This replaces the firmware image.  Make sure you use the correct device, /dev/biffkernel.

```
crw-rw----    1 root     root       10, 162 Aug  7 04:02 /dev/biffkernel
```

Simply cat your file into the device and it will program the board.  Updates on progress will appear in the dmesg output.  

```
cat bzImage > /dev/biffkernel
```

### Biffupgrade

For updating the bootloader, use the /dev/biffboot device.

```
crw-rw----    1 root     root       10, 162 Aug  7 04:02 /dev/biffboot
```

Simply cat your file into the device and it will program the bootloader.

```
cat biffboot-ffffffffffff-v3_11_community.bin > /dev/biffboot
```

Updates on progress will appear in the dmesg output.  Please don't mix up this device with /dev/biffkernel.  You could consider removing this device if you know you don't need to update your bootloader.  I've got JTAG setup, so all my images have this.

For programming a new biffboot some [checks are made](https://github.com/bifferos/bb/blob/master/tiny/linux-2.6.37.6/drivers/biffupgrade.c#L136) before it starts.  Biffnor won't let you program random garbage over the bootloader, as it will for the kernel.

### PIT_TICK_RATE

For some inexplicable reason, the timer runs at a different frequency on the RDC chips.  This needs [correcting in the kernel sources](https://github.com/bifferos/bb/blob/master/tiny/linux-2.6.37.6/include/linux/timex.h#L275), and there is, alas, no dynamic way to configure this (it would be hard to make it so), so we need to compile a different value in.

### Kexec

Although the the 2.6.37.6 kernel was fully compatible with 486SX CPUs in most respects they didn't bank on users of such CPUs needing the kexec feature, so they included some Pentium instructions in the Kexec implentation.  This kernel switches them out for the proper 486SX instructions.

### x86 Compatibility

Many x86 architectures are compiled into a 486 kernel.  There is no point including them, so they've been hacked out.  This had to be done manually but it saves about 10k.

### FPU support

The software emulation of FPU is so slow on the Bifferboard (it's not the fastest of CPUs to begin with) that there's little point in having it just so software 'works'.  It has been removed.  Normally the kernel refuses to boot if it doesn't find either a real FPU or the emulation code, but that detection code has been removed as well.  If you require an FPU your code will crash on the Bifferboard, but the slow emulation will make your code unusable anyhow. 