[ergoform](../README.md) > ["src/parser/ErgoForm"](../modules/_src_parser_ergoform_.md)

# External module: "src/parser/ErgoForm"

## Index

### Functions

* [parseErgoForm](_src_parser_ergoform_.md#parseergoform)
* [parseItemRows](_src_parser_ergoform_.md#parseitemrows)
* [parseItems](_src_parser_ergoform_.md#parseitems)

---

## Functions

<a id="parseergoform"></a>

###  parseErgoForm

▸ **parseErgoForm**(source: *`string`*):  [IsItem](../interfaces/_src_classes_isitem_.isitem.md)[] &#124; `undefined`

*Defined in [src/parser/ErgoForm.ts:12](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoForm.ts#L12)*

Main function for parsing an ErgoForm into an array of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | `string` |  \- |

**Returns:**  [IsItem](../interfaces/_src_classes_isitem_.isitem.md)[] &#124; `undefined`

___
<a id="parseitemrows"></a>

###  parseItemRows

▸ **parseItemRows**(source: *[ItemRowContext](../classes/_src_parser_ergoformparser_.itemrowcontext.md)[]*): [IsItem](../interfaces/_src_classes_isitem_.isitem.md)[]

*Defined in [src/parser/ErgoForm.ts:72](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoForm.ts#L72)*

Support function for parsing items if they are in the ItemRows style.

An ItemRows-style has the following grammar or definition: `item` `\newline` `item` `\newline`... For the definition of an item, see [ItemExpress](../interfaces/_src_classes_item_.itemexpress.md) and [ItemFull](../interfaces/_src_classes_item_.itemfull.md).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | [ItemRowContext](../classes/_src_parser_ergoformparser_.itemrowcontext.md)[] |  \- |

**Returns:** [IsItem](../interfaces/_src_classes_isitem_.isitem.md)[]

___
<a id="parseitems"></a>

###  parseItems

▸ **parseItems**(source: *[ItemContext](../classes/_src_parser_ergoformparser_.itemcontext.md)[]*): [IsItem](../interfaces/_src_classes_isitem_.isitem.md)[]

*Defined in [src/parser/ErgoForm.ts:40](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoForm.ts#L40)*

Support function for parsing items if they are in the Items style.

An Items-style ErgoForm has a definition as follows: `[` ``item` ``,item,`...`\]\` For the definition of an item, see [ItemExpress](../interfaces/_src_classes_item_.itemexpress.md) and [ItemFull](../interfaces/_src_classes_item_.itemfull.md).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | [ItemContext](../classes/_src_parser_ergoformparser_.itemcontext.md)[] |  \- |

**Returns:** [IsItem](../interfaces/_src_classes_isitem_.isitem.md)[]

___

