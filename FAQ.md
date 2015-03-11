## Errors
### Starting Journey gives me this error: "/lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.14' not found (required by journey)"
Your Linux distribution ships with an older version of libc6. Try updating libc6.

This may be tricky or not possible on Debian Wheezy stable. You can always try to compile Journey from source to link against your own version of libc6 (see [Building Journey from source](https://github.com/kabukky/journey/wiki/Building-Journey-from-source)).