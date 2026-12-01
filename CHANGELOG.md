# Changelog

## v2.4

- finish the bounded string-op convergence: the DNS server name copy in the
  status page (strcpy, bound only by ParseIpAndPort's distant `<256` check)
  is now strncpy with an explicit NUL, and the port sprintf is now snprintf
  (no behavior change); the remaining fixed-literal strcpy calls stay, each
  provably fits its slot (longest literal 15 chars into a 256-byte slot)
- silence all 9 `-Wall -Wextra` warnings (0 new, 9 fixed): the POSIX
  FreeSysError no-op macro is now `((void)0)` (was an empty body under `if`),
  and the three sign-compare sites use explicit `(int)` casts
- build check: actions/checkout v4 -> v7.0.1

## v2.3

- use snprintf/strncat with explicit bounds in the HTTP CONNECT command
  builder and the status-page ECS display (no behavior change)
- add a minimal Makefile and a GitHub Actions build check (gcc/clang)
- fix the versioning policy in README.md to match the actual `v2.x` tags

## v2.2

- initial maintained mirror based on upstream DNS2SOCKS 2.1
- prepare a clean release layout for OpenWrt package consumption
- no intended runtime behavior change
