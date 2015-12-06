## Problem

```
###
### Build mtrace
###

make -j 6
  GEN   x86_64-softmmu/config-devices.mak
  GEN   config-all-devices.mak
  GEN   qemu-options.texi
  GEN   qemu-monitor.texi
  GEN   qemu-img-cmds.texi
  GEN   qemu-tech.html
  GEN   qemu-nbd.8
  GEN   QMP/qmp-commands.txt
  GEN   config-host.h
  GEN   trace.h
  GEN   qemu-options.def
  GEN   trace.c
  GEN   qemu-img-cmds.h
  GEN   qemu-doc.html
  GEN   qemu-img.1
  GEN   qemu.1
  AS    optionrom/multiboot.o
  AS    optionrom/linuxboot.o
  Building optionrom/multiboot.img
qemu.pod around line 95: Non-ASCII character seen before =encoding in 'Sch�tz.'. Assuming UTF-8
  Building optionrom/linuxboot.img
  Building optionrom/multiboot.raw
  Building optionrom/linuxboot.raw
  Signing optionrom/multiboot.bin
  Signing optionrom/linuxboot.bin
POD document had syntax errors at /usr/bin/pod2man line 71.
make: *** [qemu.1] Error 255
make: *** Deleting file `qemu.1'
make: *** Waiting for unfinished jobs....
rm multiboot.o linuxboot.raw linuxboot.img multiboot.raw multiboot.img linuxboot.o
Traceback (most recent call last):
  File "./setup", line 281, in <module>
    main()
  File "./setup", line 78, in main
    fn(args)
  File "./setup", line 208, in component_mtrace
    sh(makecmd)
  File "./setup", line 107, in sh
    subprocess.check_call(cmd, *args, **kwargs)
  File "/usr/lib/python2.7/subprocess.py", line 540, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command '['make', '-j', '6']' returned non-zero exit status 2
```

## Solution: 
see link here: https://lists.freebsd.org/pipermail/freebsd-ports/2013-November/087542.html

delete the characters in /ext/mtrace/qemu-doc.texi

