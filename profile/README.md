<p align="center">
  <img src="https://oid4pay.com/apple-touch-icon.png" width="72" height="72" alt="OID4Pay">
</p>

<h3 align="center">The trust layer for agent payments.</h3>

OID4Pay lets an AI agent pay only what a human signed for. The agent carries a
signed mandate, never the card. The merchant checks the mandate before it
charges, and every step leaves a signed record for disputes.

## Open source

- **OID4AC protocol.** The wire protocol: pushed authorization requests,
  DPoP-bound access tokens and SD-JWT VC payment mandates, signed with
  ML-DSA-65. Documented at [oid4pay.com](https://oid4pay.com).
- **Verifier SDKs** for Node, Python, Go and the browser (MIT). A merchant
  checks a mandate and a signed offer in a few lines.
- **MCP server** (Apache-2.0) that lets an AI agent drive an OID4AC payment.

The first public release, 0.1.0, is in preparation. Until it lands, the
packages are not yet on npm, PyPI or the Go module proxy.

## Links

- Website and documentation: [oid4pay.com](https://oid4pay.com)
- Security: report privately through the repository's Security tab
  ("Report a vulnerability"). See [SECURITY.md](https://github.com/OID4Pay/.github/blob/main/SECURITY.md).
- Partnerships: partners@oid4pay.com

OID4Pay B.V., the Netherlands.
