# MsCrypto Keys Store

**API Group:** `xmlsec_mscrypto_keysstore`

MsCrypto-specific key store implementation.

Keys store implementation for Microsoft Crypto API. MSCrypto keys store that uses Simple Keys Store under the hood. Uses the MS Certificate store as a backing store for the finding keys, but the MS Certificate store not written to by the keys store. So, if store->findkey is done and the key is not found in the simple keys store, the MS Certificate store is looked up. Thus, the MS Certificate store can be used to pre-load keys and becomes an alternate source of keys for xmlsec.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved. Copyright (C) 2003 Cordys R&D BV, All rights reserved.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2003 Cordys R&D BV, All rights reserved. Copyright (C) 2002-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved.

## Macros

### `xmlSecMSCryptoKeysStoreId`

*Defined as:* `xmlSecMSCryptoKeysStoreGetKlass()`

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/keysstore.h#L34)

A MSCrypto keys store klass id.

---

## Functions

### `xmlSecMSCryptoKeysStoreGetKlass`

```c
xmlSecKeyStoreId xmlSecMSCryptoKeysStoreGetKlass(void);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/keysstore.h#L35)

The MSCrypto list based keys store klass.

**Returns:** MSCrypto list based keys store klass.

---

### `xmlSecMSCryptoKeysStoreAdoptKey`

```c
int xmlSecMSCryptoKeysStoreAdoptKey(xmlSecKeyStorePtr store, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/keysstore.h#L36)

Adds `key` to the `store`.

**Parameters:**

- `store` — the pointer to MSCrypto keys store.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCryptoKeysStoreLoad`

```c
int xmlSecMSCryptoKeysStoreLoad(xmlSecKeyStorePtr store, const char *uri, xmlSecKeysMngrPtr keysMngr);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/keysstore.h#L38)

Reads keys from an XML file.

**Parameters:**

- `store` — the pointer to MSCrypto keys store.
- `uri` — the filename.
- `keysMngr` — the pointer to associated keys manager.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCryptoKeysStoreSave`

```c
int xmlSecMSCryptoKeysStoreSave(xmlSecKeyStorePtr store, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscrypto/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscrypto/keysstore.h#L41)

Writes keys from `store` to an XML file.

**Parameters:**

- `store` — the pointer to MSCrypto keys store.
- `filename` — the filename.
- `type` — the saved keys type (public, private, ...).


**Returns:** 0 on success or a negative value if an error occurs.

---
