# Home Threat Intel

Public honeypot-derived threat intelligence from Karl's T-Pot deployment.

## Files

| File | Description |
|---|---|
| `blocklist.txt` | One attacker IP per line, no commentary. |
| `attackers.json` | Enriched JSON: GeoIP, ASN, honeypots, ports, event types, first/last seen. |
| `misp.csv` | MISP attribute CSV suitable for import. |
| `schema.json` | JSON Schema for `attackers.json`. |

## Sources

- IPs observed by the T-Pot honeypot in the **last 24 hours**.
- T-Pot Elasticsearch events (Cowrie, Glutton, Dionaea, Suricata, and others).
- GeoIP/ASN from [P3TERX/GeoLite.mmdb](https://github.com/P3TERX/GeoLite.mmdb) (MaxMind GeoLite2 City + ASN).
- The operator's public IP and the honeypot server IP are excluded.

## Schedule

Updated daily by n8n. Files are overwritten; git history keeps previous versions.

## JSON shape

See `schema.json`. Each attacker record contains:

- `ip`, `first_seen`, `last_seen`, `events`
- `honeypots` (which T-Pot services saw it)
- `ports`, `event_ids`, `user_agents`, `signatures`
- `geo`: country code/name, region, city, latitude, longitude
- `asn`: number and organisation
- `sample`: one representative event

## MISP import

1. In MISP, create or open an event.
2. Choose **Import Attributes** / **CSV import**.
3. Upload `misp.csv`. Columns map to `type, category, to_ids, value, comment, first_seen, last_seen`.
4. Review the preview; attributes are `ip-dst`, category `Network activity`, `to_ids=1`.

The CSV intentionally leaves event-level fields empty so it can be imported into any event.

## Disclaimer

This is opportunistic honeypot data, not a curated blocklist. Scanners, researcher infrastructure, and false positives are expected. Do not block these IPs without your own review. No warranty; use at your own risk.
