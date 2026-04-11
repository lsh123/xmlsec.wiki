# MsCng Keys Store

**API Group:** `xmlsec_mscng_keysstore`

MsCng-specific key store implementation.

Keys store implementation for Microsoft Cryptography API: Next Generation (CNG).

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2018-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved. Copyright (C) 2018 Miklos Vajna. All Rights Reserved.

## Macros

### `xmlSecMSCngKeysStoreId`

*Defined as:* `xmlSecMSCngKeysStoreGetKlass()`

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscng/keysstore.h#L29)

A MSCng keys store klass id.

---

## Functions

### `xmlSecMSCngKeysStoreGetKlass`

```c
xmlSecKeyStoreId xmlSecMSCngKeysStoreGetKlass(void);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscng/keysstore.h#L31)

The MSCng list based keys store klass.

**Returns:** MSCng list based keys store klass.

---

### `xmlSecMSCngKeysStoreAdoptKey`

```c
int xmlSecMSCngKeysStoreAdoptKey(xmlSecKeyStorePtr store, xmlSecKeyPtr key);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscng/keysstore.h#L32)

Adds `key` to the `store`.

**Parameters:**

- `store` — the pointer to MSCng keys store.
- `key` — the pointer to key.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngKeysStoreLoad`

```c
int xmlSecMSCngKeysStoreLoad(xmlSecKeyStorePtr store, const char *uri, xmlSecKeysMngrPtr keysMngr);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscng/keysstore.h#L34)

Reads keys from an XML file.

**Parameters:**

- `store` — the pointer to MSCng keys store.
- `uri` — the filename.
- `keysMngr` — the pointer to associated keys manager.


**Returns:** 0 on success or a negative value if an error occurs.

---

### `xmlSecMSCngKeysStoreSave`

```c
int xmlSecMSCngKeysStoreSave(xmlSecKeyStorePtr store, const char *filename, xmlSecKeyDataType type);
```

*Source:* [include/xmlsec/mscng/keysstore.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/mscng/keysstore.h#L37)

Writes keys from `store` to an XML file.

**Parameters:**

- `store` — the pointer to MSCng keys store.
- `filename` — the filename.
- `type` — the saved keys type (public, private, ...).


**Returns:** 0 on success or a negative value if an error occurs.

---
