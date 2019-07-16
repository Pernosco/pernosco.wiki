# Try Linux64 debug #

Pernosco only processes failures in linux64-debug tests on try. If your try push doesn't run any linux64-debug tests, Pernosco will ignore it.

# Hiding pushes from Pernosco #

To force Pernosco to completely ignore a push, add `nopernosco` to your topmost commit.

# No-opt builds #

Debugging works better with optimizations disabled. If you select a `build-linux64-noopt/debug` build in your try push ([example](https://hg.mozilla.org/try/rev/266dfd65efa3332072bcd1160c4fd3f328e24ec3)) Pernosco will try using a noopt build to reproduce the failure.

# Submitting local recordings to Pernosco #

Use [`pernosco-submit`](https://github.com/Pernosco/pernosco-submit). If you don't have the necessary credentials, email robert@ocallahan.org. You *must* use a @mozilla.com email address in `PERNOSCO_USER`.

# Accessing traces #

The easiest way to ensure you can access Pernosco traces is to add a verified @mozilla.com email address to your Github account. If this is impossible for some reason (e.g. you're a Mozilla volunteer), send email to robert@ocallahan.org to get added.