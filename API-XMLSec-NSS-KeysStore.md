# NSS Keys Store

**API Group:** `xmlsec_nss_keysstore`

NSS-specific key store implementation.

Keys store implementation for NSS.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved. Copyright (c) 2003 America Online, Inc. All rights reserved

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved. Copyright (c) 2003 America Online, Inc. All rights reserved.

Nss keys store that uses Simple Keys Store under the hood. Uses the NSS DB as a backing store for the finding keys, but the NSS DB is not written to by the keys store. So, if store->findkey is done and the key is not found in the simple keys store, the NSS DB is looked up. If store is called to adopt a key, that key is not written to the NSS DB. Thus, the NSS DB can be used to pre-load keys and becomes an alternate source of keys for xmlsec

## Macros

### `xmlSecNssKeysStoreId`

*Defined as:* `xmlSecNssKeysStoreGetKlass()`

*Source:* [include/xmlsec/nss/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/nss/keysstore.h#L34)

A Nss keys store klass id.

---

## Functions

### `xmlSecNssKeysStoreGetKlass`

```c
xmlSecKeyStoreId xmlSecNssKeysStoreGetKlass(void);
```

*Source:* [include/xmlsec/nss/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/nss/keysstore.h#L35)

The Nss list based keys store klass.

**Returns:** Nss list based keys store klass.

---

### `xmlSecNssKeysStoreAdoptKey`

```c
int xmlSecNssKeysStoreAdoptKey(xmlSecKeyStorePtr store, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/nss/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/nss/keysstore.h#L36)

Adds `key` to the `store`.

**Parameters:**

- `store` — the pointer to Nss keys store.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssKeysStoreLoad`

```c
int xmlSecNssKeysStoreLoad(xmlSecKeyStorePtr store, const char *uri, xmlSecKeysMngrPtr keysMngr);
```

*Source:* [include/xmlsec/nss/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/nss/keysstore.h#L38)

Reads keys from an XML file.

**Parameters:**

- `store` — the pointer to Nss keys store.
- `uri` — the filename.
- `keysMngr` — the pointer to associated keys manager.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecNssKeysStoreSave`

```c
int xmlSecNssKeysStoreSave(xmlSecKeyStorePtr store, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/nss/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/nss/keysstore.h#L41)

Writes keys from `store` to an XML file.

**Parameters:**

- `store` — the pointer to Nss keys store.
- `filename` — the filename.
- `type` — the saved keys type (public, private, ...).


**Returns:** 0 on success or a negative value if an error occurs.

---
