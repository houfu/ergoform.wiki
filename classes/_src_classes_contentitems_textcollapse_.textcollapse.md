[ergoform](../README.md) > ["src/classes/ContentItems/TextCollapse"](../modules/_src_classes_contentitems_textcollapse_.md) > [TextCollapse](../classes/_src_classes_contentitems_textcollapse_.textcollapse.md)

# Class: TextCollapse

Display a textbox which shows a header in default, and the user may click on it to display the rest of the text. Semantic information can be used to convey meaning or context to the Item.

## Hierarchy

**TextCollapse**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md)

## Index

### Constructors

* [constructor](_src_classes_contentitems_textcollapse_.textcollapse.md#constructor)

### Properties

* [_text](_src_classes_contentitems_textcollapse_.textcollapse.md#_text)
* [header](_src_classes_contentitems_textcollapse_.textcollapse.md#header)
* [sem](_src_classes_contentitems_textcollapse_.textcollapse.md#sem)

### Accessors

* [text](_src_classes_contentitems_textcollapse_.textcollapse.md#text)

### Methods

* [ConvertItem](_src_classes_contentitems_textcollapse_.textcollapse.md#convertitem)
* [setAutomaticHeader](_src_classes_contentitems_textcollapse_.textcollapse.md#setautomaticheader)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new TextCollapse**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [TextCollapse](_src_classes_contentitems_textcollapse_.textcollapse.md)

*Defined in [src/classes/ContentItems/TextCollapse.ts:53](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L53)*

Constructor for TextCollapse item. It accepts a string (which sets the main text and an automatic header) or an Item which will be converted into an TextCollapse item.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [TextCollapse](_src_classes_contentitems_textcollapse_.textcollapse.md)

___

## Properties

<a id="_text"></a>

### `<Private>` _text

**● _text**: *`string`* = ""

*Defined in [src/classes/ContentItems/TextCollapse.ts:48](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L48)*

The main text for the TextCollapse item.
*__type__*: {string}

___
<a id="header"></a>

###  header

**● header**: *`string`* = ""

*Defined in [src/classes/ContentItems/TextCollapse.ts:53](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L53)*

The header text which is show to users when the item is collapsed. Setting a text without setting a header would create an automatic header comprising the first 15 characters of `text`.
*__type__*: {string}

___
<a id="sem"></a>

###  sem

**● sem**: *[Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md)* =  Semantic.none

*Implementation of [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md).[sem](../interfaces/_src_classes_contentitems_semantic_.issemantic.md#sem)*

*Defined in [src/classes/ContentItems/TextCollapse.ts:42](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L42)*

The semantic information attached to this TextCollapse. Value is an enum of type [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md). The default value is [Semantic.none](../enums/_src_classes_contentitems_semantic_.semantic.md#none).
*__type__*: {Semantic.none}

___

## Accessors

<a id="text"></a>

###  text

gettext(): `string`settext(value: *`string`*): `void`

*Defined in [src/classes/ContentItems/TextCollapse.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L34)*

Getter for main text. Returns the private `_text` field.

**Returns:** `string`

*Defined in [src/classes/ContentItems/TextCollapse.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L25)*

Setter for main text. If no header is set, setting the text value automatically creates a header.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| value | `string` |   |

**Returns:** `void`

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/ContentItems/TextCollapse.ts:68](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L68)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___
<a id="setautomaticheader"></a>

### `<Private>` setAutomaticHeader

▸ **setAutomaticHeader**(previous: *`string`*, current: *`string`*): `void`

*Defined in [src/classes/ContentItems/TextCollapse.ts:87](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextCollapse.ts#L87)*

Utility function to set an automatic header when no header is set. See [header](_src_classes_contentitems_textcollapse_.textcollapse.md#header).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| previous | `string` |  \- |
| current | `string` |   |

**Returns:** `void`

___

