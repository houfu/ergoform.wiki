[ergoform](../README.md) > ["src/classes/ModelItems/InputBox"](../modules/_src_classes_modelitems_inputbox_.md) > [InputBox](../classes/_src_classes_modelitems_inputbox_.inputbox.md)

# Class: InputBox

An input box in a form. This item is based on the HTML `<input>`.

## Hierarchy

**InputBox**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [IsModel](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md)

## Index

### Constructors

* [constructor](_src_classes_modelitems_inputbox_.inputbox.md#constructor)

### Properties

* [_label](_src_classes_modelitems_inputbox_.inputbox.md#_label)
* [control](_src_classes_modelitems_inputbox_.inputbox.md#control)
* [help](_src_classes_modelitems_inputbox_.inputbox.md#help)
* [inputType](_src_classes_modelitems_inputbox_.inputbox.md#inputtype)
* [required](_src_classes_modelitems_inputbox_.inputbox.md#required)

### Accessors

* [label](_src_classes_modelitems_inputbox_.inputbox.md#label)

### Methods

* [ConvertItem](_src_classes_modelitems_inputbox_.inputbox.md#convertitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new InputBox**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [InputBox](_src_classes_modelitems_inputbox_.inputbox.md)

*Defined in [src/classes/ModelItems/InputBox.ts:63](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L63)*

Constructor for the InputBox item. It accepts a string (which sets the label and an automatic control value) or an item which will be converted into a InputBox Item.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [InputBox](_src_classes_modelitems_inputbox_.inputbox.md)

___

## Properties

<a id="_label"></a>

### `<Private>` _label

**● _label**: *`string`* = ""

*Defined in [src/classes/ModelItems/InputBox.ts:47](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L47)*

Field for the label property.
*__type__*: {string}

___
<a id="control"></a>

###  control

**● control**: *`string`* = ""

*Implementation of [IsModel](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md).[control](../interfaces/_src_classes_modelitems_ismodel_.ismodel.md#control)*

*Defined in [src/classes/ModelItems/InputBox.ts:41](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L41)*

A string specifying a name for the input control. This name is submitted along with the control's value when the form data is submitted.
*__type__*: {string}

___
<a id="help"></a>

###  help

**● help**: *`string`* = ""

*Defined in [src/classes/ModelItems/InputBox.ts:52](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L52)*

An optional help string to guide the user on how to fill this item in the form.
*__type__*: {string}

___
<a id="inputtype"></a>

###  inputType

**● inputType**: *[InputTypes](../enums/_src_classes_modelitems_inputtypes_.inputtypes.md)* =  InputTypes.text

*Defined in [src/classes/ModelItems/InputBox.ts:63](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L63)*

Specifies what kind of input is expected from the user. Defaults to `text`, the most common use case.
*__type__*: {InputTypes.text}

___
<a id="required"></a>

###  required

**● required**: *`boolean`* = false

*Defined in [src/classes/ModelItems/InputBox.ts:57](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L57)*

Specifies whether the user must input a value into this field. Defaults to false or not required.
*__type__*: {boolean}

___

## Accessors

<a id="label"></a>

###  label

getlabel(): `string`setlabel(value: *`string`*): `void`

*Defined in [src/classes/ModelItems/InputBox.ts:26](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L26)*

Returns or sets the label of the InputBox. If there is no control value, the control value is set as the label.

**Returns:** `string`

*Defined in [src/classes/ModelItems/InputBox.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L30)*

Returns or sets the label of the InputBox. If there is no control value, the control value is set as the label.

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

*Defined in [src/classes/ModelItems/InputBox.ts:78](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/InputBox.ts#L78)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___

