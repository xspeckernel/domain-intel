# Domain Intel

Domain intelligence gathering tool for WHOIS, DNS records, SSL certificates, HTTP analysis, and subdomain enumeration.

## Features

- **DNS Enumeration** - A, AAAA, MX, NS, TXT, SOA, CNAME, CAA, PTR records
- **WHOIS Lookup** - Registration data, expiry dates, registrar info
- **SSL/TLS Analysis** - Certificate details, SAN, fingerprint, validity
- **HTTP Probing** - Headers, technology detection, redirect chains
- **Subdomain Discovery** - Certificate Transparency logs, passive sources
- **Multiple Output Formats** - JSON, CSV, text

## Installation

```bash
pip install domain-intel
```

Or from source:

```bash
git clone https://github.com/username/domain-intel
cd domain-intel
pip install -e .
```

## Usage

```bash
# Basic scan
domain-intel example.com

# Multiple domains with specific modules
domain-intel example.com test.com -m dns whois ssl http subdomains

# Custom output format
domain-intel example.com -f csv -o ./results

# Adjust timeouts
domain-intel example.com -t 60 -r 100
```

## Configuration

Environment variables:
- `VT_API_KEY` - VirusTotal API key for subdomain enumeration
- `CENSYS_API_ID` / `CENSYS_API_SECRET` - Censys credentials

## Output Example (JSON)

```json
{
  "domain": "example.com",
  "timestamp": "2024-01-15T10:30:00Z",
  "dns_records": [
    {"type": "A", "value": "93.184.216.34", "ttl": 3600},
    {"type": "MX", "value": "mail.example.com", "ttl": 3600}
  ],
  "whois": {
    "registrar": "Example Registrar",
    "creation_date": "2000-01-01T00:00:00Z",
    "expiration_date": "2025-01-01T00:00:00Z",
    "name_servers": ["ns1.example.com", "ns2.example.com"]
  },
  "ssl": {
    "subject": {"CN": "example.com"},
    "issuer": {"CN": "DigiCert TLS RSA SHA256 2020 CA1"},
    "not_before": "2024-01-01T00:00:00Z",
    "not_after": "2025-01-01T00:00:00Z",
    "san": ["example.com", "www.example.com"],
    "fingerprint_sha256": "a1b2c3..."
  },
  "http": {
    "url": "https://example.com",
    "status_code": 200,
    "title": "Example Domain",
    "server": "nginx",
    "technologies": ["nginx"]
  },
  "subdomains": [
    {"domain": "www.example.com", "source": "crt.sh"},
    {"domain": "api.example.com", "source": "crt.sh"}
  ]
}
```

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check .
mypy src/
```

## License

MIT