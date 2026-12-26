# CLOUT Trust List

CLOUT (CLOUT is a List Of User Trust) is an additional [C2PA](https://www.c2pa.org/) and [C3A](https://cawg.io/) trust list of X.509 certificate trust anchors, intermediate CAs, and end-entity certificates.

CLOUT is a discovery and trust-list convenience, not a replacement for a validator's own security policy. Validators should still check certificate validity, revocation status, chain construction, and the signing context before trusting a signature.

## Published files

| File | Description |
| --- | --- |
| [`clout_manifest_anchors.pem`](clout_manifest_anchors.pem) | PEM-encoded CA certificates with `CA:TRUE` and without an `id-kp-timeStamping` Extended Key Usage. Includes root and intermediate CA certificates. |
| [`clout_tsa_anchors.pem`](clout_tsa_anchors.pem) | PEM-encoded CA certificates with `CA:TRUE` and an `id-kp-timeStamping` Extended Key Usage. Includes root and intermediate CA certificates. |
| [`clout_bundle_anchors.pem`](clout_bundle_anchors.pem) | Deduplicated union of `clout_manifest_anchors.pem` and `clout_tsa_anchors.pem`. |
| [`clout_allowed_list.pem`](clout_allowed_list.pem) | PEM-encoded end-entity certificates that are allowed to sign content or perform a related service. |

Each PEM file starts with a sequence header:

```text
# CLOUT Trust List Sequence: YYYY-MM-DDTHH:MM:SSZ
```

The sequence is the UTC datetime when the list was generated, shared by all four files. In addition, each certificate is preceded by a descriptive comment line:

```text
# CN="...", O="...", EKU=...;, expires:YYYY-MM-DD  .
```

Known EKUs use their names, unrecognized EKUs use their OID, and certificates without EKUs show `none`. Expired certificates may be retained when needed to validate historical signatures created while the certificate was valid.

## Using the list

- Use `*_anchors.pem` when importing CA trust anchors and intermediate certificates into a validator's trust store.
- Use `clout_allowed_list.pem` when configuring end-entity certificates that are allowed to sign content or perform a related service.

### Example with c2patool

```bash
c2patool image.jpg trust \
  --trust_anchors https://raw.githubusercontent.com/bgon/clout-trust-list-public/refs/heads/main/clout_manifest_anchors.pem
```

## Policy and legal documents

- [Trust policy](TRUST_POLICY.md)
- [Legal notice](LEGAL_NOTICE.md)
- [License](LICENSE)

## Principles

- **Transparency:** inclusion and removal criteria are published in the trust policy, and list data is published openly under CC BY 4.0.
- **Evidence-based inclusion:** inclusion is based on public disclosure of C2PA use and observed real-world use.
- **Validator trust:** the list is a tool for validators and does not replace a validator's own trust decisions or security assessment.
- **Complementarity:** CLOUT is intended to work alongside the official C2PA Trust List, not to replace or undermine it.

## Scope and limitations

- CLOUT is not a certificate authority and does not issue certificates.
- Inclusion does not imply C2PA conformance, security certification, legal authority, or endorsement by C2PA or any platform.
- CLOUT does not guarantee that a certificate will be accepted by a particular validator or platform.
- The list may be incomplete or contain entries that are no longer active between reviews.

## License

The list data is published under CC BY 4.0. See [LICENSE](LICENSE) for details.
