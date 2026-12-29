# Checking whether a domain is registered

Two passes: DNS first, then the registry's own record. Keep the list under about 20 domains.

## Pass 1: DNS

A nameserver record proves a domain is taken. No answer proves nothing, because a registered domain can have no nameservers.

```bash
dig +short NS foothold.dev
```

If `dig` is missing, use `nslookup -type=NS foothold.dev`.

## Pass 2: RDAP

Run this only for domains with no nameservers. rdap.org forwards the question to the registry for that suffix. Pause a second between requests, because it allows about 10 every 10 seconds.

```bash
curl -sL -o /dev/null -w "%{num_redirects} %{http_code}\n" https://rdap.org/domain/foothold.dev
```

The command prints two numbers: how many times the request was forwarded, and the final status. Read both. A `404` that was never forwarded came from rdap.org, not from a registry, and it says nothing about the domain.

## Read the result

| Result | Verdict | Do |
|---|---|---|
| Has nameservers, or RDAP ends in `200` | `TAKEN` | Drop it, or check whether it is parked and for sale |
| No nameservers, forwarded (`1` or more), `404` | `LIKELY FREE` | Real candidate. Confirm at a registrar checkout |
| No nameservers, not forwarded (`0`), `404` | `UNVERIFIABLE` | The suffix has no registry record to ask. Search it at a registrar by hand |
| `429`, `000`, or any other status | `UNVERIFIABLE` | `429` means wait a minute and retry. Otherwise search it by hand |

Never present an `UNVERIFIABLE` domain as available. Suffixes such as `.io`, `.co`, `.me`, and `.sh` have had no RDAP server, so expect it there.

`LIKELY FREE` is not a purchase: DNS and RDAP can lag a fresh registration, and premium names look free but are not for sale.

## Without a shell

Open `https://rdap.org/domain/<domain>` with a web fetch tool. If you cannot see whether the request was forwarded, open the same address for `google.<suffix>` first. If that also returns `404`, the suffix is `UNVERIFIABLE`. With no web access either, mark every domain `UNVERIFIABLE` and give the founder the list to search at a registrar. Never guess from memory.
