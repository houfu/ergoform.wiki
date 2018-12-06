[ergoform](../README.md) > ["src/classes/utils"](../modules/_src_classes_utils_.md)

# External module: "src/classes/utils"

## Index

### Functions

* [checkItemType](_src_classes_utils_.md#checkitemtype)
* [fillOptions](_src_classes_utils_.md#filloptions)
* [isItemExpress](_src_classes_utils_.md#isitemexpress)
* [parseBoolean](_src_classes_utils_.md#parseboolean)
* [removeQuotes](_src_classes_utils_.md#removequotes)

---

## Functions

<a id="checkitemtype"></a>

###  checkItemType

▸ **checkItemType**(item: *[Item](_src_classes_item_.md#item)*, type: *`string`*): `void`

*Defined in [src/classes/utils.ts:18](https://github.com/houfu/ergoform/blob/8edae96/src/classes/utils.ts#L18)*

Support function to determine if Item matches type.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](_src_classes_item_.md#item) |  The item to be tested. |
| type | `string` |  The identifier which the item should possess. |

**Returns:** `void`

___
<a id="filloptions"></a>

###  fillOptions

▸ **fillOptions**(target: *[IsItem](../interfaces/_src_classes_isitem_.isitem.md)*, source: *[ItemFull](../interfaces/_src_classes_item_.itemfull.md)*, map?: * `undefined` &#124; `function`*): `void`

*Defined in [src/classes/utils.ts:32](https://github.com/houfu/ergoform/blob/8edae96/src/classes/utils.ts#L32)*

Support function for filling options. It checks the Item for properties and passes them to the target. For every property, the optional map function is called. This is useful for overriding the standard behaviour, especially numbers, booleans and other validators.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| target | [IsItem](../interfaces/_src_classes_isitem_.isitem.md) |  The result item which should have all the options in the source. |
| source | [ItemFull](../interfaces/_src_classes_item_.itemfull.md) |  The source item with the options. |
| `Optional` map |  `undefined` &#124; `function`|  Function for overriding default behaviour of transferring string values, if necessary. |

**Returns:** `void`

___
<a id="isitemexpress"></a>

###  isItemExpress

▸ **isItemExpress**(item: *[Item](_src_classes_item_.md#item)*): `boolean`

*Defined in [src/classes/utils.ts:9](https://github.com/houfu/ergoform/blob/8edae96/src/classes/utils.ts#L9)*

Type guard to determine if [Item](_src_classes_item_.md#item) is an [ItemExpress](../interfaces/_src_classes_item_.itemexpress.md) or [ItemFull](../interfaces/_src_classes_item_.itemfull.md)

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](_src_classes_item_.md#item) |  \- |

**Returns:** `boolean`

___
<a id="parseboolean"></a>

###  parseBoolean

▸ **parseBoolean**(value: *`string`*): `boolean`

*Defined in [src/classes/utils.ts:53](https://github.com/houfu/ergoform/blob/8edae96/src/classes/utils.ts#L53)*

Support function to translate strings representing booleans to booleans. Note that the function accepts alternatives.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| value | `string` |  \- |

**Returns:** `boolean`

___
<a id="removequotes"></a>

###  removeQuotes

▸ **removeQuotes**(source: *`string`*): `string`

*Defined in [src/classes/utils.ts:75](https://github.com/houfu/ergoform/blob/8edae96/src/classes/utils.ts#L75)*

Support function to remove quotes from the raw string entries.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | `string` |  \- |

**Returns:** `string`

___

