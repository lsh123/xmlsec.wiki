# MsCrypto Certificate Keys

**API Group:** `xmlsec_mscrypto_certkeys`

Certificate-based key handling for the MsCrypto back-end.

Certificate keys support functions for Microsoft Crypto API.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved. Copyright (C) 2003 Cordys R&D BV, All rights reserved.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003 Cordys R&D BV, All rights reserved. Copyright (C) 2002-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved.

## Functions

### `xmlSecMSCryptoKeyDataGetCert`

```c
void * xmlSecMSCryptoKeyDataGetCert(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L31)

Native MSCrypto certificate retrieval from xmlsec keydata. The.

**Parameters:**

- `data` — the key data to retrieve certificate from.
returned PCCERT_CONTEXT must not be released by the caller.

**Returns:** PCCERT_CONTEXT on success or NULL otherwise.

---

### `xmlSecMSCryptoKeyDataGetKey`

```c
void * xmlSecMSCryptoKeyDataGetKey(xmlSecKeyDataPtr data, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L32)

Native MSCrypto key retrieval from xmlsec keydata. The.

**Parameters:**

- `data` — the key data to retrieve certificate from.
- `type` — type of key requested (public/private)
returned HKEY must not be destroyed by the caller.

**Returns:** HKEY on success or NULL otherwise.

---

### `xmlSecMSCryptoKeyDataGetDecryptKey`

```c
void * xmlSecMSCryptoKeyDataGetDecryptKey(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L34)

Native MSCrypto decrypt key retrieval from xmlsec keydata. The.

**Parameters:**

- `data` — the key data pointer
returned HKEY must not be destroyed by the caller.

**Returns:** HKEY on success or NULL otherwise.

---

### `xmlSecMSCryptoCertDup`

```c
void * xmlSecMSCryptoCertDup(void *pCert);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L35)

Duplicates the `pCert`.

**Parameters:**

- `pCert` — the pointer to cert.


**Returns:** pointer to newly created PCCERT_CONTEXT object or NULL if an error occurs.

---

### `xmlSecMSCryptoCertAdopt`

```c
xmlSecKeyDataPtr xmlSecMSCryptoCertAdopt(void *pCert, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L36)

Creates key data value from the cert.

**Parameters:**

- `pCert` — the pointer to cert.
- `type` — the expected key type.


**Returns:** pointer to newly created xmlsec key or NULL if an error occurs.

---

### `xmlSecMSCryptoKeyDataGetMSCryptoProvider`

```c
void * xmlSecMSCryptoKeyDataGetMSCryptoProvider(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L39)

Gets crypto provider handle.

**Parameters:**

- `data` — the key data


**Returns:** the crypto provider handler or 0 if there is an error.

---

### `xmlSecMSCryptoKeyDataGetMSCryptoKeySpec`

```c
unsigned long xmlSecMSCryptoKeyDataGetMSCryptoKeySpec(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L40)

Gets key spec info.

**Parameters:**

- `data` — the key data


**Returns:** the key spec info from key data

---

### `xmlSecMSCryptoKeyDataGetMSCryptoProviderInfo`

```c
PCRYPT_KEY_PROV_INFO xmlSecMSCryptoKeyDataGetMSCryptoProviderInfo(xmlSecKeyDataPtr data);
```

*Source:* [include/xmlsec/mscrypto/certkeys.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/certkeys.h#L41)

Gets key provider info.

**Parameters:**

- `data` — the key data


**Returns:** the key provider info.

---
