# Legal Notice and Compliance Disclaimer

## 1. Scope of distributed material

This repository publishes the CLOUT trust list. The root list files are PEM representations of the same certificate set:

- `clout_manifest_anchors.pem`, `clout_tsa_anchors.pem`, and `clout_bundle_anchors.pem`: PEM-encoded CA certificates. These files may contain root and intermediate CA certificates.
- `clout_allowed_list.pem`: PEM-encoded end-entity certificates.

In the PEM files, descriptive comment lines appear before each certificate.

The repository contains **public certificates and identity metadata only**. It does not host, store, or distribute private keys, secret credentials, or operational tokens.

## 2. No trust, certification, or legal advice

CLOUT is an additional trust list for C2PA-related X.509 certificates. Inclusion
of a certificate does not:

- Establish that the certificate or its issuer is trustworthy in every context.
- Constitute C2PA conformance, security certification, or an audit.
- Create a legal relationship, partnership, or agency relationship.
- Constitute legal advice or a legal opinion about any certificate, issuer, or jurisdiction.

Validators and users are responsible for their own trust decisions, security assessments, and legal compliance.

## 3. Metadata

The comment lines in the PEM files are informational. They do not modify the certificates, establish trust, or create any affiliation or endorsement. Metadata may include certificate common names, organizations, Extended Key Usage values, validity dates, and list-generation information. It should not be treated as a substitute for inspecting the certificate itself.

## 4. Intellectual property and copyright

- **Identity data:** Organization names, common names, and other public identity elements contained in a certificate belong to their respective subject holders.
- **Certificate data and signatures:** Certificates, certificate chains, and the signatures embedded in them remain subject to the rights of their issuers and other rights holders. CLOUT does not claim ownership of third-party certificates or certificate authority materials.
- **Names and trademarks:** Organization names and trademarks are used only to identify the relevant certificate subjects or issuers. Their use does not imply endorsement, sponsorship, or affiliation.

## 5. Allowed distribution and use

- **Permitted use:** These files are distributed openly so that developers and security systems can build local trust boundaries or "pinned" trust environments for validating C2PA digital signatures.
- **Certificates must remain intact:** You may copy and distribute the certificates, but you must not alter their internal byte structure or cryptographic content. Modifying a certificate invalidates it and may make the resulting trust list unsafe.
- **Attribution and notices:** When redistributing the list or adapted versions, preserve applicable attribution, license notices, and disclaimers. Do not suggest that CLOUT endorses your modification.

## 6. No endorsement

Inclusion of a certificate in CLOUT does not imply an official partnership, endorsement, or software sponsorship between the repository maintainers and the certificate holders, issuing certificate authorities, C2PA, or any platform. CLOUT is not affiliated with or operated by the C2PA Conformance Program.

## 7. No warranty and limitation of liability

This trust list is provided "as is" and "as available," without warranties of any kind, express or implied, including warranties of accuracy, completeness, merchantability, fitness for a particular purpose, or non-infringement.

To the fullest extent permitted by applicable law, the maintainers are not liable for any direct, indirect, incidental, special, consequential, or other damages arising from the use of, reliance on, or inability to use this list or any certificate contained in it. This includes, without limitation, failed signature validation, acceptance of an untrusted certificate, or business interruption.

## 8. License

The repository license text is in [`LICENSE`](./LICENSE) and applies to the list data and other repository content as described there. The license does not grant rights to third-party certificates, certificate authority materials, identity data, or trademarks that are not owned by the repository maintainers.

## 9. Changes to this notice

This notice may be updated to reflect changes in the list, applicable law, or project practices. The current version in the repository is the applicable version.
