# CLOUT Trust Policy for Certificate Inclusion

## 1. Purpose and scope

This policy defines the criteria and review process used to decide whether an X.509 certificate may be included in, retained on, or removed from the CLOUT trust list. It applies to trust anchors, intermediate certificates, and end entity certificates published in `clout_manifest_anchors.pem`, `clout_tsa_anchors.pem`, `clout_bundle_anchors.pem`, and `clout_allowed_list.pem`.

The purpose of this policy is to make CLOUT's decisions understandable and reviewable. It does not create a right to inclusion, a certification program, or a guarantee that a listed certificate will be accepted by any validator.

## 2. Definitions

- **Listed certificate:** A certificate present in the source list and the generated PEM outputs.
- **Trust anchor:** A root or other certificate used as the starting point for certificate path validation.
- **Intermediate certificate:** A certificate that participates in a chain between a trust anchor and a signing certificate.
- **End entity certificate:** A certificate used to sign content or perform a related service, rather than to issue further certificates.
- **Evidence:** Publicly available information, observed signatures or files, or other documentation showing that a certificate is in active use and relevant to C2PA.

## 3. Inclusion criteria

### 3.1 Required baseline

A certificate is eligible for consideration only when:

1. It is a valid, parseable X.509 certificate.
2. Its subject, issuer, validity period, and public key are internally consistent.
3. It is within its validity period at the time of review, unless it is intentionally retained because it is needed to validate historical signatures created while the certificate was valid.
4. It is relevant to C2PA signing, validation, or the certificate chain needed to validate a C2PA signature.
5. There is no known evidence of compromise, misuse, or loss of control by the subject or issuer.
6. Its inclusion does not present an obvious legal, security, or operational risk to users of the list.

### 3.2 Priority factors

When multiple eligible certificates are considered, priority is given to:

1. **Public disclosure:** Certificates from organizations that publicly disclose their use of C2PA.
2. **Observed use:** Certificates that are in active use and can be observed in signed content, public services, or other verifiable sources.
3. **Operational transparency:** Organizations that provide clear information about their certificate practices, signing services, or C2PA deployment.

No single factor is decisive. The maintainers may weigh the available evidence and the needs of validators when deciding whether to include a certificate.

### 3.3 Intermediate certificates

Intermediate certificates may be included when they are necessary to complete a chain to a trust anchor, even if the corresponding root is not included.

### 3.4 Published list separation

Published certificates are separated according to the Basic Constraints extension and Extended Key Usage:

- `clout_manifest_anchors.pem` contains only certificates with an `id-ce-basicConstraints` extension where `CA:TRUE` and without an `id-kp-timeStamping` Extended Key Usage. A `c2pa-kp-claimSigning` (oid: 1.3.6.1.4.1.62558.2.1) Extended Key Usage is not required. It may contain both root and intermediate CA certificates.
- `clout_tsa_anchors.pem` contains only certificates with an `id-ce-basicConstraints` extension where `CA:TRUE` and an `id-kp-timeStamping` Extended Key Usage. It may contain both root and intermediate CA certificates.
- `clout_bundle_anchors.pem` contains the deduplicated union of certificates from `clout_manifest_anchors.pem` and `clout_tsa_anchors.pem`.
- `clout_allowed_list.pem` contains end-entity certificates and must not contain any certificate with an `id-ce-basicConstraints` extension where `CA:TRUE`. Certificates without an `id-ce-basicConstraints` extension are treated as end-entity certificates.

### 3.5 Discretion

Inclusion is discretionary. Meeting the baseline does not obligate the
maintainers to add a certificate, and the absence of a certificate does not mean
that its issuer is untrusted in every context.
## 4. Removal criteria

A certificate may be removed, or excluded from future generated outputs, when:

- It is revoked or there is credible evidence of key compromise.
- The subject or issuer has lost the legal authority or operational control necessary to use the certificate.
- It is being used for purposes inconsistent with its stated role or with C2PA signing.
- The evidence supporting active use is no longer valid.
- Its continued inclusion creates a material security, legal, or operational risk.
- The certificate cannot be reliably validated or parsed by the generation process.
- The maintainers conclude that the certificate no longer fits the purpose of the list.

Removal may be immediate when necessary to protect users. Where practical, removals are recorded in the repository history and reflected in a new list sequence timestamp.

The sequence is stored in `src/sequence.txt`, published as the `# CLOUT Trust List Sequence: YYYY-MM-DDTHH:MM:SSZ` header in every generated PEM file, and set to the actual UTC datetime when the list is generated.

## 5. Review and maintenance

The list is reviewed periodically and whenever material information becomes available. Review activities include:

- Regenerating the list from the source file.
- Verifying that every certificate still parses.
- Verifying that the manifest and TSA anchor files contain only `CA:TRUE` certificates that satisfy their respective Extended Key Usage rules.
- Verifying that `clout_bundle_anchors.pem` is the deduplicated union of the two anchor files and that `clout_allowed_list.pem` contains no `CA:TRUE` certificates.
- Verifying that all four PEM files carry the same CLOUT Trust List Sequence UTC datetime, and that it reflects the actual generation time of the list.
- Checking for expiry, revocation, or public reports of compromise.
- Reviewing changes to C2PA recommendations and trust-list expectations.
- Reviewing evidence submitted with inclusion requests.
- Removing entries that no longer meet this policy.

The generation process is part of the review. A certificate that cannot be validated by the generator must not be published until the issue is resolved.

## 6. Evidence and documentation

Requests for inclusion or retention should identify the certificate and explain its relevance to C2PA. Useful evidence includes:

- A public disclosure that the organization uses C2PA.
- Links to signed content, services, or documentation showing active use.
- The certificate's role in a validation chain.
- Contact information for the subject or issuer.
- Any known limitations, such as test-only or staging use.

Do not submit private keys, credentials, personal data, or other sensitive material. Maintainers may ask for additional information or may decline a request when evidence cannot be verified.

## 7. Decision making and appeals

The maintainers make inclusion and removal decisions. Decisions are based on the evidence available at the time and may be revisited if circumstances change. Where it is safe and appropriate, the reasoning for a decision may be recorded in the associated GitHub issue or repository history.

A decision may be reconsidered when:

- New evidence of active use or compromise becomes available.
- The certificate's validity or chain status changes.
- The issuer's authority or operating conditions change.
- This policy is updated.

Filing an issue or providing evidence does not guarantee a particular outcome.

## 8. Security reporting

To report a security concern, open a GitHub Issue. Do not include exploit details, private keys, personal data, or other sensitive information in a public issue. The maintainers may remove or restrict public discussion where necessary to limit harm.

## 9. Disclaimers and limitations

- This trust list is provided "as is," without warranties of any kind.
- Inclusion does not constitute an endorsement of the issuer or certificate beyond its relevance to the list's stated purpose.
- CLOUT does not perform a full security audit of any issuer, certificate authority, or signing service.
- Users are responsible for conducting their own security, legal, and compliance assessments.
- The maintainers are not liable for any damages arising from use of, reliance on, or inability to use this list.
- The list may not include every qualified issuer and may contain entries that are no longer active between reviews.

## 10. Policy changes

This policy may be updated as the list, C2PA practices, or applicable risks change. Material changes should be reflected in the repository history. Users are responsible for reviewing the current policy before relying on the list.
