# Security policy

OID4Pay builds payment infrastructure for AI agents. We take security reports
seriously and value responsible disclosure.

## Reporting a vulnerability

Please do not open a public issue for a security vulnerability. Report it
privately through GitHub: open the affected repository's **Security** tab and
choose **Report a vulnerability**.

Include:

- a description of the issue and its impact,
- steps to reproduce or a proof of concept,
- the affected package or packages and version or versions.

You will receive an acknowledgement within three business days. We aim to share
a remediation timeline within ten business days and keep you informed through
to disclosure. We are happy to credit reporters who wish to be named.

## Cryptographic surface

The libraries verify signed payment mandates and HTTP message signatures. They
enforce an algorithm allowlist (ML-DSA-65 for OID4AC signatures) and reject
unsigned (`alg=none`) tokens. A bypass of signature verification, of the
algorithm allowlist, or of the replay protections is high severity.
