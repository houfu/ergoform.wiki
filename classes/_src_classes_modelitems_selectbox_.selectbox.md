[ergoform](../README.md) > ["src/classes/ModelItems/SelectBox"](../modules/_src_classes_modelitems_selectbox_.md) > [SelectBox](../classes/_src_classes_modelitems_selectbox_.selectbox.md)

# Class: SelectBox

A SelectBox presents a user with several options, and the user selects one or several.

## Hierarchy

**SelectBox**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [IsModel](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md)

## Index

### Constructors

* [constructor](_src_classes_modelitems_selectbox_.selectbox.md#constructor)

### Properties

* [_label](_src_classes_modelitems_selectbox_.selectbox.md#_label)
* [control](_src_classes_modelitems_selectbox_.selectbox.md#control)
* [help](_src_classes_modelitems_selectbox_.selectbox.md#help)
* [items](_src_classes_modelitems_selectbox_.selectbox.md#items)
* [multiple](_src_classes_modelitems_selectbox_.selectbox.md#multiple)
* [required](_src_classes_modelitems_selectbox_.selectbox.md#required)
* [size](_src_classes_modelitems_selectbox_.selectbox.md#size)

### Accessors

* [label](_src_classes_modelitems_selectbox_.selectbox.md#label)

### Methods

* [ConvertItem](_src_classes_modelitems_selectbox_.selectbox.md#convertitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new SelectBox**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [SelectBox](_src_classes_modelitems_selectbox_.selectbox.md)

*Defined in [src/classes/ModelItems/SelectBox.ts:73](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L73)*

Constructor for the SelectBox item. It accepts a string (which sets the label and the items/options) or an item which will be converted into a SelectBox Item. For more information on setting the string, see \[\[SelectBoxExpress\]\].

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [SelectBox](_src_classes_modelitems_selectbox_.selectbox.md)

___

## Properties

<a id="_label"></a>

### `<Private>` _label

**● _label**: *`string`* = ""

*Defined in [src/classes/ModelItems/SelectBox.ts:28](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L28)*

A field to contain the label.
*__type__*: {string}

___
<a id="control"></a>

###  control

**● control**: *`string`* = ""

*Implementation of [IsModel](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md).[control](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md#control)*

*Defined in [src/classes/ModelItems/SelectBox.ts:33](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L33)*

A string specifying a name for the input control. This name is submitted along with the control's value when the form data is submitted
*__type__*: {string}

___
<a id="help"></a>

###  help

**● help**: *`string`* = ""

*Defined in [src/classes/ModelItems/SelectBox.ts:53](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L53)*

A string that is displayed to the user to guide how to input values into this control.
*__type__*: {string}

___
<a id="items"></a>

###  items

**● items**: *[SelectItem](_src_classes_modelitems_selectitems_selectitem_.selectitem.md)[]* =  []

*Defined in [src/classes/ModelItems/SelectBox.ts:58](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L58)*

An array of options in this SelectBox item.
*__type__*: {any\[\]}

___
<a id="multiple"></a>

###  multiple

**● multiple**: *`boolean`* = false

*Defined in [src/classes/ModelItems/SelectBox.ts:43](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L43)*

This Boolean attribute indicates that multiple options can be selected in the list. If it is not specified, then only one option can be selected at a time. When multiple is specified, most browsers will show a scrolling list box instead of a single line dropdown.
*__type__*: {boolean}

___
<a id="required"></a>

###  required

**● required**: *`boolean`* = false

*Defined in [src/classes/ModelItems/SelectBox.ts:38](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L38)*

A Boolean attribute indicating that an option with a non-empty string value must be selected.
*__type__*: {boolean}

___
<a id="size"></a>

###  size

**● size**: *`number`* = 0

*Defined in [src/classes/ModelItems/SelectBox.ts:48](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L48)*

If the control is presented as a scrolling list box (e.g. when multiple is specified), this attribute represents the number of rows in the list that should be visible at one time. Browsers are not required to present a select element as a scrolled list box. The default value is 0.
*__type__*: {number}

___

## Accessors

<a id="label"></a>

###  label

getlabel(): `string`setlabel(value: *`string`*): `void`

*Defined in [src/classes/ModelItems/SelectBox.ts:64](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L64)*

Accesses the label of this item. If no control value was set when the label is set, the control value is set as the label.

**Returns:** `string`

*Defined in [src/classes/ModelItems/SelectBox.ts:68](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L68)*

Accesses the label of this item. If no control value was set when the label is set, the control value is set as the label.

**Parameters:**

| Name | Type |
| ------ | ------ |
| value | `string` |

**Returns:** `void`

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/ModelItems/SelectBox.ts:89](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBox.ts#L89)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___

