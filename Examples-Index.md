# XML Security Library Examples

The following examples demonstrate how to use the XML Security Library to sign, verify, encrypt, and decrypt XML documents.

## Table of Contents

1. [Signing a template file](Examples-Sign1.md) — Signs an XML document using a pre-created signature template file and a PEM private key.
2. [Signing a dynamically created template](Examples-Sign2.md) — Signs an XML document using a dynamically created signature template.
3. [Signing enveloped signature with X509 certificate](Examples-Sign3.md) — Creates an enveloped XML Digital Signature using an X509 certificate.
4. [Signing a node by ID with X509 certificate](Examples-Sign4.md) — Signs a specific XML node referenced by ID attribute using an X509 certificate.
5. [Verifying a signature with a single key](Examples-Verify1.md) — Verifies an XML Digital Signature using a single public key loaded from a PEM file.
6. [Verifying a signature with keys manager](Examples-Verify2.md) — Verifies an XML Digital Signature using a keys manager loaded with multiple keys.
7. [Verifying an enveloped signature with X509 certificates](Examples-Verify3.md) — Verifies an enveloped XML Digital Signature using X509 certificate chain verification.
8. [Verifying a signature of a node with X509 certificates](Examples-Verify4.md) — Verifies a node signature with X509 certificates.
9. [Verifying a signature with additional restrictions](Examples-Verify-Saml.md) — Verifies an XML Digital Signature with additional restrictions (SAML-style).
10. [Encrypting data with a template file](Examples-Encrypt1.md) — Encrypts binary data using a pre-created encryption template file.
11. [Encrypting data with a dynamically created template](Examples-Encrypt2.md) — Encrypts an XML document using a dynamically created encryption template.
12. [Encrypting data with a session key](Examples-Encrypt3.md) — Encrypts an XML document using a session key wrapped with an RSA key from the keys manager.
13. [Decrypting data with a single key](Examples-Decrypt1.md) — Decrypts encrypted XML data using a single DES key loaded from a binary file.
14. [Decrypting data with keys manager](Examples-Decrypt2.md) — Decrypts encrypted XML data using a keys manager loaded with DES keys.
15. [Writing a custom keys manager](Examples-Decrypt3.md) — Demonstrates implementing a custom file-based keys store for decryption.

