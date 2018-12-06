[ergoform](../README.md) > ["src/parser/ItemFactory"](../modules/_src_parser_itemfactory_.md)

# External module: "src/parser/ItemFactory"

## Index

### Type aliases

* [resolver](_src_parser_itemfactory_.md#resolver)

### Functions

* [createItemExpress](_src_parser_itemfactory_.md#createitemexpress)
* [createItemFromType](_src_parser_itemfactory_.md#createitemfromtype)
* [createItemFull](_src_parser_itemfactory_.md#createitemfull)
* [defaultResolver](_src_parser_itemfactory_.md#defaultresolver)
* [resolveItem](_src_parser_itemfactory_.md#resolveitem)

---

## Type aliases

<a id="resolver"></a>

###  resolver

**Ƭ resolver**: *`function`*

*Defined in [src/parser/ItemFactory.ts:18](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ItemFactory.ts#L18)*

Type definition for a resolver function.

#### Type declaration
▸(type: *`string`*, item: *[Item](_src_classes_item_.md#item)*):  [IsItem](../interfaces/_src_classes_isitem_.isitem.md) &#124; `undefined`

**Parameters:**

| Name | Type |
| ------ | ------ |
| type | `string` |
| item | [Item](_src_classes_item_.md#item) |

**Returns:**  [IsItem](../interfaces/_src_classes_isitem_.isitem.md) &#124; `undefined`

___

## Functions

<a id="createitemexpress"></a>

###  createItemExpress

▸ **createItemExpress**(source: *[ItemExpressContext](../classes/_src_parser_ergoformparser_.itemexpresscontext.md)*): [ItemExpress](../interfaces/_src_classes_item_.itemexpress.md)

*Defined in [src/parser/ItemFactory.ts:75](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ItemFactory.ts#L75)*

Support function to create an ItemExpress from the parser.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | [ItemExpressContext](../classes/_src_parser_ergoformparser_.itemexpresscontext.md) |  \- |

**Returns:** [ItemExpress](../interfaces/_src_classes_item_.itemexpress.md)

___
<a id="createitemfromtype"></a>

###  createItemFromType

▸ **createItemFromType**(itemConstructor: *[ItemConstructor](../interfaces/_src_classes_isitem_.itemconstructor.md)*, item?: *[Item](_src_classes_item_.md#item)*): [IsItem](../interfaces/_src_classes_isitem_.isitem.md)

*Defined in [src/parser/ItemFactory.ts:66](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ItemFactory.ts#L66)*

Support function for creating items. The item must follow the [ItemConstructor](../interfaces/_src_classes_isitem_.itemconstructor.md) interface.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| itemConstructor | [ItemConstructor](../interfaces/_src_classes_isitem_.itemconstructor.md) |  \- |
| `Optional` item | [Item](_src_classes_item_.md#item) |  \- |

**Returns:** [IsItem](../interfaces/_src_classes_isitem_.isitem.md)

___
<a id="createitemfull"></a>

###  createItemFull

▸ **createItemFull**(source: *[ItemFullContext](../classes/_src_parser_ergoformparser_.itemfullcontext.md)*): [ItemFull](../interfaces/_src_classes_item_.itemfull.md)

*Defined in [src/parser/ItemFactory.ts:87](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ItemFactory.ts#L87)*

Support function to create an ItemFull from the parser.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | [ItemFullContext](../classes/_src_parser_ergoformparser_.itemfullcontext.md) |  \- |

**Returns:** [ItemFull](../interfaces/_src_classes_item_.itemfull.md)

___
<a id="defaultresolver"></a>

###  defaultResolver

▸ **defaultResolver**(type: *`string`*, item: *[Item](_src_classes_item_.md#item)*):  [IsItem](../interfaces/_src_classes_isitem_.isitem.md) &#124; `undefined`

*Defined in [src/parser/ItemFactory.ts:46](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ItemFactory.ts#L46)*

Function for resolving default items. See [resolveItem](_src_parser_itemfactory_.md#resolveitem)

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| type | `string` |  \- |
| item | [Item](_src_classes_item_.md#item) |  \- |

**Returns:**  [IsItem](../interfaces/_src_classes_isitem_.isitem.md) &#124; `undefined`

___
<a id="resolveitem"></a>

###  resolveItem

▸ **resolveItem**(type: *`string`*, item: *[Item](_src_classes_item_.md#item)*, ...resolvers: *[resolver](_src_parser_itemfactory_.md#resolver)[]*):  [IsItem](../interfaces/_src_classes_isitem_.isitem.md) &#124; `undefined`

*Defined in [src/parser/ItemFactory.ts:28](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ItemFactory.ts#L28)*

Main function for resolving an Item into its result.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| type | `string` |  The identifier of the Item |
| item | [Item](_src_classes_item_.md#item) |  The ItemExpress or ItemFull to be resolved. |
| `Rest` resolvers | [resolver](_src_parser_itemfactory_.md#resolver)[] |  An array of custom resolvers. Note that if the identifier used is the same as the default categories, it is overwritten. |

**Returns:**  [IsItem](../interfaces/_src_classes_isitem_.isitem.md) &#124; `undefined`

The result Item. If there is no resolution, returns **undefined**.

___

