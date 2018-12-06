[ergoform](../README.md) > ["src/classes/ContentItems/Semantic"](../modules/_src_classes_contentitems_semantic_.md)

# External module: "src/classes/ContentItems/Semantic"

## Index

### Enumerations

* [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md)

### Interfaces

* [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md)

### Functions

* [fillSemantic](_src_classes_contentitems_semantic_.md#fillsemantic)
* [parseSemantic](_src_classes_contentitems_semantic_.md#parsesemantic)

---

## Functions

<a id="fillsemantic"></a>

###  fillSemantic

▸ **fillSemantic**(key: *`string`*, value: *`string`*, target: *[IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md)*): `void`

*Defined in [src/classes/ContentItems/Semantic.ts:61](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Semantic.ts#L61)*

Utility function to fill a semantic field. Used together with [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| key | `string` |  Used together with [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem). Key must be 'sem', otherwise the function will do nothing. |
| value | `string` |  Used together with [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem). The string to be parsed into [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md) and filled in \`target\`. |
| target | [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md) |  Item to fill semantic field with. |

**Returns:** `void`

___
<a id="parsesemantic"></a>

###  parseSemantic

▸ **parseSemantic**(value: *`string`*): [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md)

*Defined in [src/classes/ContentItems/Semantic.ts:73](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Semantic.ts#L73)*

Utility function to parse a string value to the [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md) type. If there is no match, returns [Semantic.none](../enums/_src_classes_contentitems_semantic_.semantic.md#none). **Note**: the value is not required to correspond directly with the [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md) string value and some alternatives are accepted. As the Enum is subject to changes, it is highly recommended for users to refrain from using index values (such as 0, 1 etc) and use more user friendly strings instead.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| value | `string` |  String value to parse. |

**Returns:** [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md)
Matched [[Semantic]] from string.

___

