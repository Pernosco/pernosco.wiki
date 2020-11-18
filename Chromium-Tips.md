# Building Chromium to support JS debugging

Add the following options to your `args.gn`:

```
echo v8_expose_symbols=true >> out/Default/args.gn
echo v8_postmortem_support=true >> out/Default/args.gn
```

# Running Chromium to support JS debugging

Pass the command-line parameters `--js-flags="--prof --prof-sampling-interval 1000000 --jitless --expose-gc --no-compilation-cache" --v8-cache-options=none`.