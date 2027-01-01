# Changelog

## v2.5

- fix TCP request collection: the completeness check was inverted, so a
  DNS request arriving in several TCP segments was forwarded truncated
  (zero/garbage padded) after the first segment; now wait for the full
  length-prefixed request
- fix HTTP proxy answer check: the `HTTP` header test used `||` instead of
  `&&` (any single matching byte passed), the recv error/closed messages
  were swapped, an overlong header no longer ends in a zero-size recv,
  and the status must be exactly `200`
- strict decimal parsing for ports and the ECS bit count (digits only,
  range checked): `127.0.0.1:65537` previously wrapped to port 1 in the
  getaddrinfo fallback, `/e:1.2.3.0/24abc` was accepted; junk after
  `[IPv6]` is rejected too; freeaddrinfo leaks in ParseEcs/ParseIpAndPort
- bounds: reject a truncated EDNS option header in AddEcsOption instead
  of reading past the options; do not log a root query name past the end
  of the request and replace non-printable label bytes in the log line;
  check all malloc results (request entry, cached answer, auth package)
  and use offsetof instead of NULL member arithmetic for the entry size
- build: Makefile now uses `-Wall -Wextra` (still warning-free), CI adds
  a help smoke test; actions/checkout v7.0.1 is still the latest v7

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
