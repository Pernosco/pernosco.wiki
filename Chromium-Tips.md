# Building Chromium to support JS debugging

Add the following options to your `args.gn`:

```
echo v8_expose_symbols=true >> out/Default/args.gn
echo v8_postmortem_support=true >> out/Default/args.gn
```

Apply the following patch to Chrome:

```
patch -lp1 <<HERE
diff --git a/build/linux/chrome.map b/build/linux/chrome.map
index 914f37b45dfb..718796f8c456 100644
--- a/build/linux/chrome.map
+++ b/build/linux/chrome.map
@@ -82,6 +82,8 @@ global:
   localtime64_r;
   localtime_r;
 
+  v8dbg_*;
+
 local:
   *;
 };
HERE
```

Apply the following patch to V8:
```
(cd v8; patch -lp1 <<HERE)
diff --git a/tools/gen-postmortem-metadata.py b/tools/gen-postmortem-metadata.py
index 84b9ad4990..00a17dc8ef 100644
--- a/tools/gen-postmortem-metadata.py
+++ b/tools/gen-postmortem-metadata.py
@@ -101,6 +101,16 @@ consts_misc = [
     { 'name': 'OddballOther',           'value': 'Oddball::kOther' },
     { 'name': 'OddballException',       'value': 'Oddball::kException' },
 
+    { 'name': 'ContextRegister',        'value': 'kContextRegister.code()' },
+    { 'name': 'ReturnRegister0',        'value': 'kReturnRegister0.code()' },
+    { 'name': 'JSFunctionRegister',     'value': 'kJSFunctionRegister.code()' },
+    { 'name': 'InterpreterBytecodeOffsetRegister',
+      'value': 'kInterpreterBytecodeOffsetRegister.code()' },
+    { 'name': 'InterpreterBytecodeArrayRegister',
+      'value': 'kInterpreterBytecodeArrayRegister.code()' },
+    { 'name': 'RuntimeCallFunctionRegister',
+      'value': 'kRuntimeCallFunctionRegister.code()' },
+
     { 'name': 'prop_kind_Data',
         'value': 'kData' },
     { 'name': 'prop_kind_Accessor',
@@ -307,6 +317,7 @@ header = '''
  */
 
 #include "src/init/v8.h"
+#include "src/codegen/register-arch.h"
 #include "src/execution/frames.h"
 #include "src/execution/frames-inl.h" /* for architecture-specific frame constants */
 #include "src/objects/contexts.h"
@@ -322,7 +333,7 @@ extern "C" {
 
 /* stack frame constants */
 #define FRAME_CONST(value, klass)       \
-    int v8dbg_frametype_##klass = StackFrame::value;
+    V8_EXPORT int v8dbg_frametype_##klass = StackFrame::value;
 
 STACK_FRAME_TYPE_LIST(FRAME_CONST)
 
@@ -675,7 +686,7 @@ def emit_set(out, consts):
         for const in consts:
                 name = ws.sub('', const['name'])
                 value = ws.sub('', str(const['value']))  # Can be a number.
-                lines.add('int v8dbg_%s = %s;\n' % (name, value))
+                lines.add('V8_EXPORT int v8dbg_%s = %s;\n' % (name, value))
 
         for line in lines:
                 out.write(line);
HERE
```
# Running Chromium to support JS debugging

Pass the command-line parameters `--js-flags="--prof --prof-sampling-interval 1000000 --jitless --expose-gc --no-compilation-cache" --v8-cache-options=none`.