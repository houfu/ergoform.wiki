[ergoform](../README.md) > ["src/classes/ModelItems/CheckBox"](../modules/_src_classes_modelitems_checkbox_.md) > [CheckBox](../classes/_src_classes_modelitems_checkbox_.checkbox.md)

# Class: CheckBox

A check box input. The user can click on it to enter a boolean, yes-no property.

## Hierarchy

**CheckBox**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [IsModel](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md)

## Index

### Constructors

* [constructor](_src_classes_modelitems_checkbox_.checkbox.md#constructor)

### Properties

* [_label](_src_classes_modelitems_checkbox_.checkbox.md#_label)
* [control](_src_classes_modelitems_checkbox_.checkbox.md#control)
* [header](_src_classes_modelitems_checkbox_.checkbox.md#header)
* [help](_src_classes_modelitems_checkbox_.checkbox.md#help)

### Accessors

* [label](_src_classes_modelitems_checkbox_.checkbox.md#label)

### Methods

* [ConvertItem](_src_classes_modelitems_checkbox_.checkbox.md#convertitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new CheckBox**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [CheckBox](_src_classes_modelitems_checkbox_.checkbox.md)

*Defined in [src/classes/ModelItems/CheckBox.ts:56](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L56)*

Constructor for the CheckBox item. It accepts a string (which sets the label and an automatic control value) or an item which will be converted into a CheckBox Item.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [CheckBox](_src_classes_modelitems_checkbox_.checkbox.md)

___

## Properties

<a id="_label"></a>

### `<Private>` _label

**● _label**: *`string`* = ""

*Defined in [src/classes/ModelItems/CheckBox.ts:46](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L46)*

Field for the label property.
*__type__*: {string}

___
<a id="control"></a>

###  control

**● control**: *`string`* = ""

*Implementation of [IsModel](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md).[control](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md#control)*

*Defined in [src/classes/ModelItems/CheckBox.ts:40](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L40)*

A string specifying a name for the input control. This name is submitted along with the control's value when the form data is submitted
*__type__*: {string}

___
<a id="header"></a>

###  header

**● header**: *`string`* = ""

*Defined in [src/classes/ModelItems/CheckBox.ts:56](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L56)*

An optional header which can be used to separate the form or introduce this item.
*__type__*: {string}

___
<a id="help"></a>

###  help

**● help**: *`string`* = ""

*Defined in [src/classes/ModelItems/CheckBox.ts:51](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L51)*

An optional help string to guide the user on how to fill this item in the form.
*__type__*: {string}

___

## Accessors

<a id="label"></a>

###  label

getlabel(): `string`setlabel(value: *`string`*): `void`

*Defined in [src/classes/ModelItems/CheckBox.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L25)*

Accesses the label of the item. If no control value is set, the control value is set as the label.

**Returns:** `string`

*Defined in [src/classes/ModelItems/CheckBox.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L29)*

Accesses the label of the item. If no control value is set, the control value is set as the label.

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

*Defined in [src/classes/ModelItems/CheckBox.ts:71](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/CheckBox.ts#L71)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___

