# Problem

```
###
### Build mtrace-tools
###

make -j 48
  CXX      mscan.o
  CXX      addr2line.o
  CC       hash.o
  CXX      bininfo.o
  CXX      addrs.o
  CXX      sbw0.o
  CXX      serlen.o
  CXX      demangle.o
  CC       m2text.o
  CC       mtrace-magic.o
  CXX      m2json.o
bininfo.cc:8:22: fatal error: dwarf++.hh: No such file or directory
 #include <dwarf++.hh>
                      ^
compilation terminated.
  LD       mtrace-magic
In file included from mscan.cc:24:0:
asharing.hh:12:22: fatal error: dwarf++.hh: No such file or directory
 #include <dwarf++.hh>
                      ^
compilation terminated.
/usr/bin/ld: cannot find -ldwarf++
/usr/bin/ld: cannot find -lelf++
collect2: error: ld returned 1 exit status
make: *** [mtrace-magic] Error 1
make: *** Waiting for unfinished jobs....
make: *** [bininfo.o] Error 1
make: *** [mscan.o] Error 1
Traceback (most recent call last):
  File "./setup", line 281, in <module>
    main()
  File "./setup", line 78, in main
    fn(args)
  File "./setup", line 215, in component_mtrace
    sh(makecmd)
  File "./setup", line 107, in sh
    subprocess.check_call(cmd, *args, **kwargs)
  File "/usr/lib/python2.7/subprocess.py", line 540, in check_call
    raise CalledProcessError(retcode, cmd)
subprocess.CalledProcessError: Command '['make', '-j', '48']' returned non-zero exit status 2

```

# Solution: 

The problem is in libelfin project. Rolling back to the commit before October 3rd would temporarily fix the problem.