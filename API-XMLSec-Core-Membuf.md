# Memory Buffer Transform

**API Group:** `xmlsec_core_membuf`

In-memory buffer transform for capturing transform output.

Memory buffer transform functions.

XML Security Library ([http://www.aleksey.com/xmlsec](http://www.aleksey.com/xmlsec)).

This is free software; see the Copyright file in the source distribution for precise wording.

Copyright (C) 2002-2026 Aleksey Sanin [aleksey@aleksey.com](mailto:aleksey@aleksey.com). All Rights Reserved.

## Macros

### `xmlSecTransformMemBufId`

*Defined as:* `xmlSecTransformMemBufGetKlass()`

*Source:* [include/xmlsec/membuf.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/membuf.h#L37)

The Memory Buffer transform klass.

---

## Functions

### `xmlSecTransformMemBufGetKlass`

```c
xmlSecTransformId xmlSecTransformMemBufGetKlass(void);
```

*Source:* [include/xmlsec/membuf.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/membuf.h#L39)

The memory buffer transform (used to store the data that go through it).

**Returns:** memory buffer transform klass.

---

### `xmlSecTransformMemBufGetBuffer`

```c
xmlSecBufferPtr xmlSecTransformMemBufGetBuffer(xmlSecTransformPtr transform);
```

*Source:* [include/xmlsec/membuf.h](https://github.com/lsh123/xmlsec/blob/master/include/xmlsec/membuf.h#L40)

Gets the pointer to memory buffer transform buffer.

**Parameters:**

- `transform` — the pointer to memory buffer transform.


**Returns:** pointer to the transform's xmlSecBuffer.

---
