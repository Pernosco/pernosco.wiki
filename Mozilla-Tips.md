# Try Linux64 debug #

Pernosco only processes failures in linux64-debug tests on try. If your try push doesn't run any linux64-debug tests, Pernosco will ignore it.

# Hiding pushes from Pernosco #

To force Pernosco to completely ignore a push, add `nopernosco` to your topmost commit.

# Reproducing arbitrary Taskcluster job failures #

Mozilla users can use the "self-serve" interface to request the reproduction of any Taskcluster test job. Use URLs of the form `https://pernos.co/self-service-api/mozilla/<task-group-ID>/<task-ID>/self-service.html`

# No-opt builds #

Debugging works better with optimizations disabled. If you select a `build-linux64-noopt/debug` build in your try push ([example](https://hg.mozilla.org/try/rev/266dfd65efa3332072bcd1160c4fd3f328e24ec3)) Pernosco will try using a noopt build to reproduce the failure.

# Submitting local recordings to Pernosco #

Use [`pernosco-submit`](https://github.com/Pernosco/pernosco-submit). If you don't have the necessary credentials, email robert@ocallahan.org. You *must* use a @mozilla.com email address in `PERNOSCO_USER`.

# Accessing traces #

There is no way to guess or list the `https://pernos.co/debug/.../index.html` session URLs (unless you are Pernosco staff). If Pernosco sends you a session URL, it is only accessible to whomever you share that URL with.

Also, Mozilla sessions by default are only accessible to Github users who have a verified @mozilla.com email  address attached to their Github account. If this is impossible for you for some reason (e.g. you're a Mozilla volunteer), send email to robert@ocallahan.org to get added.

We have made some Mozilla sessions public for demo purposes, but those are Mozilla recordings that we produced in Pernosco infrastructure using public information. We will not make user-uploaded recordings public unless specifically requested.