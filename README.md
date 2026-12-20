# CIDR Toolkit

A local IPv4 CIDR calculator with network, host range, broadcast, subnet mask, wildcard mask, and binary breakdowns.

**[Open CIDR Toolkit](https://renner-prox.github.io/cidr-toolkit/)**

## Features
- Validate IPv4 dotted-decimal addresses and `/0`–`/32` prefixes
- Calculate network, broadcast, subnet mask, wildcard mask, first/last usable address
- Correct host-count handling for `/31` point-to-point and `/32` host routes
- Show address class and common private/loopback/link-local scope hints
- Binary breakdown of address, mask, and network
- Copy key results; responsive and dependency-free

## Run locally
Open `index.html` or serve this directory with `python3 -m http.server 8000`.

## Scope
IPv4 calculations only. This tool does not scan, contact, or query any network. Scope labels are informational and do not replace routing or registry checks.

## License
MIT.
