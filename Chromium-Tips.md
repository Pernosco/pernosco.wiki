# Building Chromium to support JS debugging

Add the following options to your `args.gn`:

```
echo v8_expose_symbols=true >> out/Default/args.gn
echo v8_postmortem_support=true >> out/Default/args.gn
```

# Running Chromium to support JS debugging

Pass the command-line parameters `--no-sandbox --js-flags="--log --jitless --no-compilation-cache" --v8-cache-options=none`.

`--no-sandbox` is only necessary because with `--js-flags=--log` and revision 76bf5bccf42f7159ef2333b5282e61b0dee4f99e, garbage collection crashes with
```
../../sandbox/linux/seccomp-bpf-helpers/sigsys_handlers.cc:**CRASHING**:seccomp-bpf failure in syscall 0098
Received signal 11 SEGV_MAPERR 000009800062
#0 0x557b9427ee39 base::debug::CollectStackTrace()
#1 0x557b941ebad3 base::debug::StackTrace::StackTrace()
#2 0x557b9427e9e0 base::debug::(anonymous namespace)::StackDumpSignalHandler()
#3 0x7fd26f174980 (/lib/x86_64-linux-gnu/libpthread-2.27.so+0x1297f)
#4 0x557b95c2648f sandbox::CrashSIGSYS_Handler()
#5 0x557b95c2a43c sandbox::Trap::SigSys()
#6 0x7fd26f174980 (/lib/x86_64-linux-gnu/libpthread-2.27.so+0x1297f)
#7 0x7fd269bffd57 getrusage
#8 0x557b95b70cd6 v8::base::OS::GetUserTime()
#9 0x557b933355cc v8::internal::Logger::ResourceEvent()
#10 0x557b932168a5 v8::internal::Heap::MarkCompact()
```

## JS debugging limitations

The callees view does not show native callees of JS functions (or JS callees of native functions).