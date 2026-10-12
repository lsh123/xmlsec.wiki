# XML Security Library – API Reference (1.3.13)

This index lists all API groups. Each group links to a page describing its macros, types, enumerations, and functions.

## XML Security Core Library

API reference for the xmlsec core library.

- [Application Helper Functions](API-XMLSec-Core-App) — High-level helper functions for application integration.
- [Base64 Encode/Decode](API-XMLSec-Core-Base64) — Base64 encoding/decoding functions.
- [Big Numbers](API-XMLSec-Core-Bn) — Big-number (arbitrary-precision integer) utility functions.
- [Crypto Back-End Selection](API-XMLSec-Core-Crypto) — Selects and includes the configured cryptographic back-end.
- [Dynamic Buffer](API-XMLSec-Core-Buffer) — Dynamic binary buffer implementation.
- [Dynamic Loading](API-XMLSec-Core-Dl) — Dynamic loading of XML Security crypto back-ends.
- [Error Reporting](API-XMLSec-Core-Errors) — Error codes and error-reporting functions.
- [Generic List](API-XMLSec-Core-List) — Generic dynamic array (vector) of pointers.
- [I/O](API-XMLSec-Core-Io) — Input/output helper functions.
- [Key Data](API-XMLSec-Core-Keysdata) — Key data containers and key-data processing.
- [KeyInfo Processing](API-XMLSec-Core-Keyinfo) — <dsig:KeyInfo> node processing.
- [Keys](API-XMLSec-Core-Keys) — Key objects and key management.
- [Keys Manager](API-XMLSec-Core-KeysMngr) — Keys manager — locating and verifying keys.
- [Memory Buffer Transform](API-XMLSec-Core-Membuf) — In-memory buffer transform for capturing transform output.
- [Transforms Engine](API-XMLSec-Core-Transforms) — Transforms engine — chaining, execution, and built-in transforms.
- [X509 Data](API-XMLSec-Core-X509) — X509 data structures.
- [XML Digital Signatures](API-XMLSec-Core-XMLDSig) — XML Digital Signature (XMLDSig) implementation.
- [XML Encryption](API-XMLSec-Core-XMLEnc) — XML Encryption (XMLEnc) implementation.
- [XML Node Sets](API-XMLSec-Core-Nodeset) — XML node-set implementation used during transformations.
- [XML Parser](API-XMLSec-Core-Parser) — XML parsing helper functions.
- [XML Security Init/Shutdown](API-XMLSec-Core-Helpers) — Library initialization, shutdown, configuration, and other helper functions and macros.
- [XML Templates](API-XMLSec-Core-Templates) — Functions for creating XMLDSig and XMLEnc XML template elements/nodes.
- [XML Tree Utilities](API-XMLSec-Core-Xmltree) — XML-tree navigation and manipulation helper functions.

[Full XML Security Core Library reference →](API-XMLSec-Core)

## XML Security Library for GnuTLS

API reference for the xmlsec-gnutls back-end.

- [GnuTLS Application Helpers](API-XMLSec-GnuTLS-App) — High-level application helpers for the GnuTLS back-end.
- [GnuTLS Crypto Engine](API-XMLSec-GnuTLS-Crypto) — Cryptographic operations provided by the GnuTLS back-end.
- [GnuTLS Keys Store](API-XMLSec-GnuTLS-KeysStore) — GnuTLS-specific key store implementation.
- [GnuTLS X.509 Support](API-XMLSec-GnuTLS-X509) — X.509 certificate handling for the GnuTLS back-end.

[Full XML Security Library for GnuTLS reference →](API-XMLSec-GnuTLS)

## XML Security Library for Microsoft CNG

API reference for the xmlsec-mscng back-end (Microsoft Cryptography API: Next Generation).

- [MSCng Application Helpers](API-XMLSec-MSCng-App) — High-level application helpers for the MSCng back-end.
- [MsCng Certificate Keys](API-XMLSec-MSCng-CertKeys) — Certificate-based key handling for the MsCng back-end.
- [MSCng Crypto Engine](API-XMLSec-MSCng-Crypto) — Cryptographic operations provided by the MsCng back-end.
- [MSCng Keys Store](API-XMLSec-MSCng-KeysStore) — MSCng-specific key store implementation.
- [MsCng X.509 Support](API-XMLSec-MSCng-X509) — X.509 certificate handling for the MsCng back-end.

[Full XML Security Library for Microsoft CNG reference →](API-XMLSec-MSCng)

## XML Security Library for NSS

API reference for the xmlsec-nss back-end.

- [NSS Application Helpers](API-XMLSec-NSS-App) — High-level application helpers for the NSS back-end.
- [NSS Crypto Engine](API-XMLSec-NSS-Crypto) — Cryptographic operations provided by the NSS back-end.
- [NSS Keys Store](API-XMLSec-NSS-KeysStore) — NSS-specific key store implementation.
- [NSS PKI Keys](API-XMLSec-NSS-Pkikeys) — PKI key-data handling for the NSS back-end.
- [NSS X.509 Support](API-XMLSec-NSS-X509) — X.509 certificate handling for the NSS back-end.

[Full XML Security Library for NSS reference →](API-XMLSec-NSS)

## XML Security Library for OpenSSL

API reference for the xmlsec-openssl back-end.

- [OpenSSL Application Helpers](API-XMLSec-OpenSSL-App) — High-level application helpers for the OpenSSL back-end.
- [OpenSSL Crypto Engine](API-XMLSec-OpenSSL-Crypto) — Cryptographic operations provided by the OpenSSL back-end.
- [OpenSSL EVP Helpers](API-XMLSec-OpenSSL-Evp) — Key and key data helpers using the OpenSSL EVP interface.
- [OpenSSL Keys Store](API-XMLSec-OpenSSL-KeysStore) — OpenSSL-specific key store implementation.
- [OpenSSL X.509 Support](API-XMLSec-OpenSSL-X509) — X.509 certificate handling for the OpenSSL back-end.

[Full XML Security Library for OpenSSL reference →](API-XMLSec-OpenSSL)

## (DEPRECATED) XML Security Library for GCrypt

API reference for the xmlsec-gcrypt back-end.

- [(DEPRECATED) GCrypt Application Helpers](API-XMLSec-GCrypt-App) — High-level application helpers for the GCrypt back-end.
- [GCrypt Crypto Engine](API-XMLSec-GCrypt-Crypto) — Cryptographic operations provided by the GCrypt back-end.

[Full (DEPRECATED) XML Security Library for GCrypt reference →](API-XMLSec-GCrypt)

## (DEPRECATED) XML Security Library for Microsoft CryptoAPI

API reference for the xmlsec-mscrypto back-end (Microsoft CryptoAPI).

- [(DEPRECATED) MSCrypto Application Helpers](API-XMLSec-MSCrypto-App) — High-level application helpers for the MSCrypto back-end.
- [MSCrypto Certificate Keys](API-XMLSec-MSCrypto-CertKeys) — Certificate-based key handling for the MSCrypto back-end.
- [MSCrypto Crypto Engine](API-XMLSec-MSCrypto-Crypto) — Cryptographic operations provided by the MSCrypto back-end.
- [MSCrypto Keys Store](API-XMLSec-MSCrypto-KeysStore) — MSCrypto-specific key store implementation.
- [MSCrypto X.509 Support](API-XMLSec-MSCrypto-X509) — X.509 certificate handling for the MSCrypto back-end.

[Full (DEPRECATED) XML Security Library for Microsoft CryptoAPI reference →](API-XMLSec-MSCrypto)

