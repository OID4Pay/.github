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

## Install (0.1.0)

| Package | Install |
|---|---|
| Python verifier | `pip install oid4pay-oid4ac` ([PyPI](https://pypi.org/project/oid4pay-oid4ac/)) |
| Go verifier | `go get github.com/oid4pay/oid4ac-go@v0.1.0` ([oid4ac-go](https://github.com/OID4Pay/oid4ac-go)) |
| Node verifier, browser bundle, MCP server, UI kit | from the [v0.1.0 GitHub release](https://github.com/OID4Pay/oid4pay/releases/tag/v0.1.0) |

The npm packages are not on the npm registry yet. Each one installs from a
tarball in the GitHub release; the release notes list the command for each.
Source: [OID4Pay/oid4pay](https://github.com/OID4Pay/oid4pay) and
[OID4Pay/oid4ac-go](https://github.com/OID4Pay/oid4ac-go).

## Links

- Website and documentation: [oid4pay.com](https://oid4pay.com)
- Security: report privately through the repository's Security tab
  ("Report a vulnerability"). See [SECURITY.md](https://github.com/OID4Pay/.github/blob/main/SECURITY.md).
- Partnerships: partners@oid4pay.com

OID4Pay B.V., the Netherlands.
