# Blocklist Hub

Public, machine-readable threat-intelligence feeds maintained from first-party honeypot telemetry and public community blocklists.

No API. Download the raw files directly.

## Repository layout

### IP reputation

| File | Description |
|---|---|
| `blocklist.txt` | One IPv4 address per line. |
| `attackers.json` | Enriched records: GeoIP, ASN, honeypots, ports, event types, signatures, first/last seen. |
| `misp.csv` | MISP attribute CSV for the IP feed. |
| `schema.json` | JSON Schema for `attackers.json`. |

Source: internet-exposed honeypot sensors. Addresses are observed interacting with those sensors, then enriched with GeoIP and ASN data. Operator and sensor addresses are excluded.

### Domain blocklists

Two independent feeds with different use cases:

| Directory | Intended use |
|---|---|
| `bad/` | Malware, phishing, command-and-control and other high-risk domains. |
| `annoying/` | Advertising, tracking, telemetry and other low-risk nuisance domains. |

Each directory contains:

| File | Description |
|---|---|
| `blocklist.txt` | One validated domain per line. |
| `domains/<shard>.json` | Sorted domain records split by first character (`a`–`z`, `0`–`9`, `_`). |
| `sources.json` | Source URLs and run metadata. |
| `summary.json` | Counts and generation time. |
| `misp.csv` | MISP attribute CSV for the domain feed. |

Records are deduplicated and DNS-validated. Each shard record contains:

```json
{
  "domain": "example.invalid",
  "category": "bad",
  "sources": ["https://source.example/list.txt"],
  "first_seen": "2026-01-01T00:00:00+00:00",
  "last_seen": "2026-01-02T00:00:00+00:00"
}
```

Sources: public community blocklist collections, split into high-risk (`bad`) and nuisance (`annoying`) categories. Lists are fetched, parsed, deduplicated, and DNS-validated with [Magpie](https://github.com/PigeonSec/magpie) using resolver data from [PyResolvers](https://github.com/PigeonSec/pyresolvers). Per-domain source attribution and first/last-seen timestamps are retained.

## Enrichment

- IP feed: GeoIP (country, region, city, coordinates), ASN number/organisation, honeypot names, destination ports, event identifiers, signatures, first/last seen.
- Domain feeds: category, contributing source URLs, first/last seen.

## MISP

Both CSVs use the standard MISP attribute import columns:

```
uuid,event_id,date,info,threat_level_id,analysis,distribution,sharing_group_id,type,category,to_ids,value,comment,first_seen,last_seen
```

IP attributes are `ip-dst`; domain attributes are `domain`, category `Network activity`, `to_ids=1`.

## Notes

- Updated automatically; files are overwritten and history is retained in Git.
- Honeypot and public blocklist data can contain scanners, research infrastructure and false positives. Review before enforcement.
- Provided without warranty.
