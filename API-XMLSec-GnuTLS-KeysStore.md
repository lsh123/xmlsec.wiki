# GnuTLS Keys Store

**API Group:** `xmlsec_gnutls_keysstore`

GnuTLS-specific key store implementation.

Keys store implementation for GNUTLS. GnuTLS keys store that uses Simple Keys Store under the hood.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2002-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved.

## Macros

### `xmlSecGnuTLSKeysStoreId`

*Defined as:* `xmlSecGnuTLSKeysStoreGetKlass()`

*Source:* [include/xmlsec/gnutls/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/gnutls/keysstore.h#L33)

A GnuTLS keys store klass id.

---

## Functions

### `xmlSecGnuTLSKeysStoreGetKlass`

```c
xmlSecKeyStoreId xmlSecGnuTLSKeysStoreGetKlass(void);
```

*Source:* [include/xmlsec/gnutls/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/gnutls/keysstore.h#L34)

The GnuTLS list based keys store klass.

**Returns:** GnuTLS list based keys store klass.

---

### `xmlSecGnuTLSKeysStoreAdoptKey`

```c
int xmlSecGnuTLSKeysStoreAdoptKey(xmlSecKeyStorePtr store, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/gnutls/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/gnutls/keysstore.h#L36)

Adds `key` to the `store`.

**Parameters:**

- `store` — the pointer to GnuTLS keys store.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecGnuTLSKeysStoreLoad`

```c
int xmlSecGnuTLSKeysStoreLoad(xmlSecKeyStorePtr store, const char *uri, xmlSecKeysMngrPtr keysMngr);
```

*Source:* [include/xmlsec/gnutls/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/gnutls/keysstore.h#L38)

Reads keys from an XML file.

**Parameters:**

- `store` — the pointer to GnuTLS keys store.
- `uri` — the filename.
- `keysMngr` — the pointer to associated keys manager.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecGnuTLSKeysStoreSave`

```c
int xmlSecGnuTLSKeysStoreSave(xmlSecKeyStorePtr store, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/gnutls/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/gnutls/keysstore.h#L41)

Writes keys from `store` to an XML file.

**Parameters:**

- `store` — the pointer to GnuTLS keys store.
- `filename` — the filename.
- `type` — the saved keys type (public, private, ...).


**Returns:** 0 on success or a negative value if an error occurs.

---
