# blood-email-auth

`blood-email-auth` checks whether a domain publishes the DNS records that let receivers trust its email: SPF, DMARC and DKIM. It looks up the TXT records, flags the common mistakes, prints a readable report or JSON, and exits non-zero when it finds a problem, so you can run it by hand or in CI.

It only reads DNS. It never sends email, has no accounts or hosted service, and sends nothing anywhere except DNS queries to the resolver you choose.

> [!WARNING]
> This is written in [Blood](https://github.com/anomalyco/blood), which is **early pre-alpha**. The language and its standard library change between releases with no backward compatibility, and this project is pinned to Blood **0.0.24**. Expect to update it when you move to a newer Blood.

## What it checks

| Record | Looked up at | Problems (exit 1) | Warnings |
|---|---|---|---|
| SPF | `example.com` | no SPF record, more than one SPF record, ends in `+all` (or a bare `all`) | `?all`, no `all` or `redirect=`, `ptr`, more than 10 lookup terms |
| DMARC | `_dmarc.example.com`, then parent domains | no DMARC record, more than one, no valid `p=`, policy `none` | `pct` below 100, no `rua=`, `sp=none` |
| DKIM | `SELECTOR._domainkey.example.com`, per `--selector` | no key for the selector, more than one record, revoked key (empty `p=`), `v=` other than `DKIM1` | RSA key about 1024 bits or smaller, `t=y` testing mode |

A lookup that fails (timeout, SERVFAIL, REFUSED, a malformed answer) is reported as an error rather than a missing record, and the exit status is 2, because the result is incomplete.

When a subdomain such as `mail.example.com` has no DMARC record of its own, the check walks up to its parent domains (stopping above the top-level domain) and reports the policy that applies, using `sp=` when the parent sets it.

## Build

You need Linux x86-64 (Haswell or newer), Linux arm64, or macOS 15+ on Apple Silicon, plus Clang 16 or newer. Install the Blood toolchain:

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"
blood --version   # blood 0.0.24 ...
```

Then, in this repository:

```sh
blood pkg fetch                      # no third-party packages; this verifies the empty lock
blood test                           # 48 tests, no network needed
blood build -o blood-email-auth      # one native binary
```

`package.blood` pins `toolchain: "0.0.24"`, the version this was built and tested with. If your default `blood` is a different version, it switches to the pinned one, asking before it downloads (set `BLOOD_TOOLCHAIN_AUTO=1` to skip the question). `BLOOD_TOOLCHAIN=X.Y.Z` overrides the pin. If you change the pin to a version older than 0.0.24, Blood 0.0.24 refuses it unless `BLOOD_TOOLCHAIN` is set.

## Run

```sh
./blood-email-auth example.com --selector default
```

```text
Email authentication for example.com
Resolver: 8.8.8.8:53

SPF     example.com
  status   found
  record   v=spf1 -all
  ok       no problems found

DMARC   _dmarc.example.com
  status   found, policy reject
  record   v=DMARC1;p=reject;sp=reject;adkim=s;aspf=s
  WARNING  dmarc_no_rua: The DMARC record has no rua= address, so no one receives aggregate reports about mail sent as this domain.

DKIM    default._domainkey.example.com (selector default)
  status   found
  record   v=DKIM1; p=
  PROBLEM  dkim_revoked: The DKIM key for selector 'default' is revoked (p= is empty). Mail signed with it fails DKIM.

Result: FAIL (1 problem, 1 warning)
```

Options:

| Option | Meaning |
|---|---|
| `-s`, `--selector NAME` | DKIM selector to check. Repeat it (`-s s1 -s s2`) or separate with commas (`-s s1,s2`). Find it in the `s=` tag of a `DKIM-Signature` header on mail you sent. Without one, DKIM is not checked. |
| `--json` | Print the report as JSON. |
| `-r`, `--resolver IP[:PORT]` | DNS resolver to ask. Default: the first `nameserver` in `/etc/resolv.conf`. IPv6 works as `[::1]:53`. |
| `--timeout-ms MS` | How long to wait for each answer (default 2000). Each UDP query is tried twice. |
| `--strict` | Exit 1 on warnings too. |

You can pass an email address instead of a domain; `someone@example.com` checks `example.com`.

Exit status: `0` no problems, `1` at least one problem (or, with `--strict`, a warning), `2` a lookup failed or the command line is wrong.

### JSON

`--json` prints the same report. Each finding has a stable `code` (such as `spf_pass_all` or `dmarc_policy_none`) for scripts to match on, and a `severity` of `problem`, `warning`, `info` or `error`.

```json
{
  "domain": "example.com",
  "resolver": "8.8.8.8:53",
  "ok": false,
  "problems": 1,
  "warnings": 1,
  "errors": 0,
  "spf": { "name": "example.com", "status": "found", "records": ["v=spf1 -all"], "findings": [] },
  "dmarc": { "name": "_dmarc.example.com", "status": "found", "records": ["..."], "policy": "reject", "findings": [ { "severity": "warning", "code": "dmarc_no_rua", "message": "..." } ] },
  "dkim": [ { "name": "default._domainkey.example.com", "selector": "default", "status": "found", "records": ["v=DKIM1; p="], "findings": [ { "severity": "problem", "code": "dkim_revoked", "message": "..." } ] } ]
}
```

`status` is `found`, `missing` or `error`. `policy` appears on DMARC when a valid policy was found.

## How it works

Blood's standard library resolves host addresses but has no TXT lookup, so this project includes a small DNS client:

- `src/dns.blood` builds a recursive TXT query with an EDNS(0) OPT record (1232-byte UDP payload) and parses the answer: compression pointers, CNAME chains, multi-string TXT records, NXDOMAIN, SERVFAIL and truncation.
- `src/resolver.blood` sends it over UDP with a random query ID, ignores replies to other IDs, tries twice, and asks again over TCP when the answer is truncated.
- `src/checks.blood` holds the SPF, DMARC and DKIM rules. They depend only on a `Txt` service, which the program provides with the real resolver and tests replace.

## How the tests stub DNS

No test touches the public internet. There are two kinds of stub:

- **Fixture zones.** `src/fixture_tests.blood` defines `Txt.Fixture`, a layer for the `Txt` service that answers from an in-memory `Zone` (records by name, names that should fail, everything else NXDOMAIN). The rule, report and CLI tests run `check_domain` inside `provide { Txt.Fixture(zone) } { ... }`.
- **A local DNS server.** `src/wire_tests.blood` starts a stub DNS server on `127.0.0.1` with an ephemeral port, in a forked task, and points the real UDP/TCP client at it. It covers a full check, TCP fallback after a truncated UDP answer, SERVFAIL, NXDOMAIN, a spoofed reply with the wrong ID, and a resolver that never answers.

The wire-format tests in `src/dns_tests.blood` use packets written out byte by byte.

## Limits of v1

- **SPF is checked one level deep.** It doesn't follow `include:` or `redirect=`, so the lookup count covers the top-level record only and nested problems aren't seen. Macros aren't evaluated.
- **DKIM needs the selector.** DNS can't list a domain's selectors, so it checks only the ones you pass. RSA key size is estimated from the key's length, not decoded.
- **The DMARC parent walk doesn't use the Public Suffix List.** It climbs at most 4 parents and never asks a top-level domain, which matches the organizational domain for common names but can differ for registries like `co.uk`. External report addresses (`rua=` at another domain) aren't verified.
- **The resolver is trusted.** There's no DNSSEC validation. Only the first `nameserver` in `/etc/resolv.conf` is used, with no fallback to the others.
- **Only TXT records.** MTA-STS, TLS-RPT, BIMI, MX and reverse DNS aren't checked, and no mail is sent or analyzed.
- Built and tested on Linux x86-64. macOS should work; Windows is untested.

## Related

To check whether individual email addresses can receive mail, rather than a domain's DNS setup, see [Truelist](https://truelist.io/), a hosted email verification service.

## Other Blood primitives

Other small open-source tools in the same set of Blood primitives:

- [blood-analytics](https://github.com/coreyhaines31/blood-analytics): a small self-hosted collector for pageviews and custom events
- [blood-seo-crawler](https://github.com/coreyhaines31/blood-seo-crawler): crawls a site and reports SEO problems
- [blood-forms](https://github.com/coreyhaines31/blood-forms): a single-binary endpoint that stores HTML form submissions
- [blood-links](https://github.com/coreyhaines31/blood-links): a short-link and UTM redirector with click reports
- [blood-email-verifier](https://github.com/coreyhaines31/blood-email-verifier): checks whether an email address can receive mail
- [blood-sitemap](https://github.com/coreyhaines31/blood-sitemap): checks sitemaps and robots.txt, and generates sitemaps
- [blood-structured-data](https://github.com/coreyhaines31/blood-structured-data): checks a page's JSON-LD structured data
- [blood-og-image](https://github.com/coreyhaines31/blood-og-image): writes 1200x630 Open Graph PNG images
- [blood-link-preview](https://github.com/coreyhaines31/blood-link-preview): reads a page's title, description, and Open Graph and Twitter tags
- [blood-uptime](https://github.com/coreyhaines31/blood-uptime): checks a site's status, response time, and TLS certificate expiry
- [blood-webhooks](https://github.com/coreyhaines31/blood-webhooks): stores incoming webhooks and forwards them with retries
- [blood-invoice](https://github.com/coreyhaines31/blood-invoice): renders an invoice PDF from JSON
- [blood-llms-txt](https://github.com/coreyhaines31/blood-llms-txt): checks that a site's llms.txt exists and has the usual shape

## License

[MIT](LICENSE)
