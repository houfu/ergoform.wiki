[ergoform](../README.md) > ["src/classes/ContentItems/TextBox"](../modules/_src_classes_contentitems_textbox_.md) > [TextBox](../classes/_src_classes_contentitems_textbox_.textbox.md)

# Class: TextBox

Adds a text box to the form. It is an item that contains unformatted text, but can be styled using semantics.

## Hierarchy

**TextBox**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md)

## Index

### Constructors

* [constructor](_src_classes_contentitems_textbox_.textbox.md#constructor)

### Properties

* [cssClass](_src_classes_contentitems_textbox_.textbox.md#cssclass)
* [sem](_src_classes_contentitems_textbox_.textbox.md#sem)
* [text](_src_classes_contentitems_textbox_.textbox.md#text)

### Methods

* [ConvertItem](_src_classes_contentitems_textbox_.textbox.md#convertitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new TextBox**(item?: * `string` &#124; [Item](../modules/_src_classes_item_.md#item)*): [TextBox](_src_classes_contentitems_textbox_.textbox.md)

*Defined in [src/classes/ContentItems/TextBox.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextBox.ts#L35)*

Constructor for TextBox item. It accepts a string (which sets the main text) or an Item which will be converted into an TextBox item.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  `string` &#124; [Item](../modules/_src_classes_item_.md#item)|   |

**Returns:** [TextBox](_src_classes_contentitems_textbox_.textbox.md)

___

## Properties

<a id="cssclass"></a>

###  cssClass

**● cssClass**: *`string`* = ""

*Defined in [src/classes/ContentItems/TextBox.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextBox.ts#L30)*

Adds CSS classes to the Item.
*__type__*: {string}

___
<a id="sem"></a>

###  sem

**● sem**: *[Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md)* =  Semantic.none

*Implementation of [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md).[sem](../interfaces/_src_classes_contentitems_semantic_.issemantic.md#sem)*

*Defined in [src/classes/ContentItems/TextBox.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextBox.ts#L35)*

The semantic information attached to this Item. Value is an enum of type Semantic. The default value is Semantic.none.
*__type__*: {Semantic.none}

___
<a id="text"></a>

###  text

**● text**: *`string`* = ""

*Defined in [src/classes/ContentItems/TextBox.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextBox.ts#L25)*

The text to be contained in the Item. In an [ItemExpress](../interfaces/_src_classes_item_.itemexpress.md) this is the value set by the notation.
*__type__*: {string}

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/ContentItems/TextBox.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextBox.ts#L50)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___

