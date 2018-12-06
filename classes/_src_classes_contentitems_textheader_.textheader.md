[ergoform](../README.md) > ["src/classes/ContentItems/TextHeader"](../modules/_src_classes_contentitems_textheader_.md) > [TextHeader](../classes/_src_classes_contentitems_textheader_.textheader.md)

# Class: TextHeader

A text header for the form. This can be used to introduce or separate different sections of a form.

## Hierarchy

**TextHeader**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)

## Index

### Constructors

* [constructor](_src_classes_contentitems_textheader_.textheader.md#constructor)

### Properties

* [cssClass](_src_classes_contentitems_textheader_.textheader.md#cssclass)
* [headerLevel](_src_classes_contentitems_textheader_.textheader.md#headerlevel)
* [text](_src_classes_contentitems_textheader_.textheader.md#text)

### Methods

* [ConvertItem](_src_classes_contentitems_textheader_.textheader.md#convertitem)
* [setHeaderLevel](_src_classes_contentitems_textheader_.textheader.md#setheaderlevel)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new TextHeader**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [TextHeader](_src_classes_contentitems_textheader_.textheader.md)

*Defined in [src/classes/ContentItems/TextHeader.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextHeader.ts#L34)*

Constructor for TextHeader item. It accepts a string (which sets the text of the header) or an Item which will be converted into a TextHeader item.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [TextHeader](_src_classes_contentitems_textheader_.textheader.md)

___

## Properties

<a id="cssclass"></a>

###  cssClass

**● cssClass**: *`string`* = ""

*Defined in [src/classes/ContentItems/TextHeader.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextHeader.ts#L29)*

Optional CSS classes which are tagged to this header.
*__type__*: {string}

___
<a id="headerlevel"></a>

###  headerLevel

**● headerLevel**: *`number`* = 3

*Defined in [src/classes/ContentItems/TextHeader.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextHeader.ts#L34)*

The level of the header. The level of a header conveys the size and weight of the header, such as h1, h2, h3 etc. The default level is h3, or 3.
*__type__*: {number}

___
<a id="text"></a>

###  text

**● text**: *`string`* = ""

*Defined in [src/classes/ContentItems/TextHeader.ts:24](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextHeader.ts#L24)*

The text of the header.
*__type__*: {string}

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/ContentItems/TextHeader.ts:49](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextHeader.ts#L49)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___
<a id="setheaderlevel"></a>

### `<Private>` setHeaderLevel

▸ **setHeaderLevel**(key: *`string`*, value: *`string`*): `void`

*Defined in [src/classes/ContentItems/TextHeader.ts:63](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/TextHeader.ts#L63)*

Utility function to check whether the value passed can be used for the [headerLevel](_src_classes_contentitems_textheader_.textheader.md#headerlevel) field. If the number passed is more than 6 or 0, it will throw an error.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| key | `string` |  The key must be 'headerLevel' or the function will not do anything. |
| value | `string` |  The value which is to be parsed. Must be an integer between 1 and 6. |

**Returns:** `void`

___

