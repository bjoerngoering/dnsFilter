# hna-filter

DNS blocklists for a FRITZ!Box 7530 AX. Goal: as few ads and trackers as possible on hna.de **and** bild.de, without bild.de redirecting to `/adblockwall.html`.

- `hna-extra.txt`: custom rules for both sites. Make changes here.
- `filter.txt`: copy of the AdGuard DNS filter, not updated automatically.

The router loads both lists from GitHub `main`. After a push, the user reloads them in the router.

## FRITZ!Box behaviour
- Ignores `@@` exceptions: to allow a host, remove the rule that blocks it.
- Also blocks a host if its CNAME target is blocked.
- Does not seem to apply rules with `*`: write out full hostnames.

## Rules to keep
- Never block `html-load.com` itself (bild.de redirects). Block only its subdomains, which keeps Ad-Shield off hna.de.
- Never block `error-report.com` (can cause a reload loop).

## Testing
Test both sites, homepage and article, after accepting cookies: ads only load then. Check the router with `Resolve-DnsName <host> -Server 192.168.178.1`; `0.0.0.0` means blocked.
