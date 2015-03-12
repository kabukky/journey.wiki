## Errors
### Starting Journey gives me this error: "/lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by journey)"
Your Linux distribution ships with an older version of libc6. Try updating libc6.

This may be tricky or not possible on Debian Wheezy stable. That's why there is also a Journey [release package](https://github.com/kabukky/journey/releases) for Debian Wheezy 64 bit. You can also try that package on other 64 bit distributions.

If all of this doesn't help, you can always try to compile Journey from source to link against your own version of libc6 (see [Building Journey from source](https://github.com/kabukky/journey/wiki/Building-Journey-from-source)).

### Starting Journey generates this error, but Journey seems to work fine: "UUID.State.init: address error: <nil>"
This error stems from the [uuid package](https://github.com/twinj/uuid) Journey is using. In most cases, it can be safely ignored. Please open a new issue if Journey behaves strangely after showing you this error.