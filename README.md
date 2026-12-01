# Blocklist Hub

Public, machine-readable threat-intelligence feeds built from honeypot telemetry and public community blocklists.

No API. Download the raw files directly.

## Feeds

### IP reputation

| File | Description |
|---|---|
| `blocklist.txt` | One IPv4 address per line. |
| `attackers.json` | Enriched records: GeoIP, ASN, honeypots, ports, event types, signatures, first/last seen. |
| `misp.csv` | MISP attribute CSV for the IP feed. |
| `schema.json` | JSON Schema for `attackers.json`. |

IP addresses are observed interacting with internet-exposed honeypot sensors, then enriched with GeoIP and ASN data. Operator and sensor addresses are excluded.

### Domain blocklists

Two independent feeds for different use cases:

| Directory | Intended use |
|---|---|
| `bad/` | Malware, phishing, command-and-control and other high-risk domains. |
| `annoying/` | Advertising, tracking, telemetry and other low-risk nuisance domains. |

Each directory contains:

| File | Description |
|---|---|
| `blocklist.txt` | One validated domain per line. |
| `domains/<shard>.json` | Sorted domain records split by first character (`a`–`z`, `0`–`9`, `_`). |
| `sources.json` | Source URLs, failed sources and run metadata. |
| `summary.json` | Counts and generation time. |
| `misp/<shard>.csv` | MISP attribute CSV shards, same keys as the JSON shards. |

Shard record format:

```json
{
  "domain": "example.invalid",
  "category": "bad",
  "sources": ["https://source.example/list.txt"],
  "first_seen": "2026-01-01T00:00:00+00:00",
  "last_seen": "2026-01-02T00:00:00+00:00"
}
```

Domain sources are public community blocklist collections, split into high-risk (`bad`) and nuisance (`annoying`) categories. Lists are fetched, parsed, deduplicated, and DNS-validated with [Magpie](https://github.com/PigeonSec/magpie). Resolver candidates come from public DNS lists and are speed-tested with [PyResolvers](https://github.com/PigeonSec/pyresolvers); only the 50 fastest working resolvers are used. Per-domain source attribution and first/last-seen timestamps are retained.

## Enrichment

- IP feed: country, region, city, coordinates, ASN number and organisation, honeypot names, destination ports, event identifiers, signatures, first/last seen.
- Domain feeds: category, contributing source URLs, first/last seen.

## Update cadence

- IP feed: daily.
- Domain feeds: daily after DNS validation; the pipeline is automated and does not receive manual edits.
- Historical versions remain available in Git history.

## MISP

Both CSVs use the standard MISP attribute import columns:

```
uuid,event_id,date,info,threat_level_id,analysis,distribution,sharing_group_id,type,category,to_ids,value,comment,first_seen,last_seen
```

- IP attributes: `ip-dst`, category `Network activity`, `to_ids=1`.
- Domain attributes: `domain`, category `Network activity`, `to_ids=1`.

## Notes

- Honeypot and public blocklist data can include scanners, research infrastructure and false positives. Review before enforcement.
- Files are provided without warranty.
