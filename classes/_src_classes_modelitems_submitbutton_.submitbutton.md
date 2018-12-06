[ergoform](../README.md) > ["src/classes/ModelItems/SubmitButton"](../modules/_src_classes_modelitems_submitbutton_.md) > [SubmitButton](../classes/_src_classes_modelitems_submitbutton_.submitbutton.md)

# Class: SubmitButton

A button which the user clicks to submit his input to the form.

## Hierarchy

**SubmitButton**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)

## Index

### Constructors

* [constructor](_src_classes_modelitems_submitbutton_.submitbutton.md#constructor)

### Properties

* [cssClass](_src_classes_modelitems_submitbutton_.submitbutton.md#cssclass)
* [label](_src_classes_modelitems_submitbutton_.submitbutton.md#label)

### Methods

* [ConvertItem](_src_classes_modelitems_submitbutton_.submitbutton.md#convertitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new SubmitButton**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [SubmitButton](_src_classes_modelitems_submitbutton_.submitbutton.md)

*Defined in [src/classes/ModelItems/SubmitButton.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SubmitButton.ts#L30)*

Constructor for the SubmitButton item. It accepts an item which will be converted to a SubmitButton or the label of the button.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [SubmitButton](_src_classes_modelitems_submitbutton_.submitbutton.md)

___

## Properties

<a id="cssclass"></a>

###  cssClass

**● cssClass**: *`string`* = ""

*Defined in [src/classes/ModelItems/SubmitButton.ts:24](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SubmitButton.ts#L24)*

Add a custom cssClass to the button
*__type__*: {string}

___
<a id="label"></a>

###  label

**● label**: *`string`* = "Submit"

*Defined in [src/classes/ModelItems/SubmitButton.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SubmitButton.ts#L30)*

The text that will be displayed on the button itself.
*__type__*: {string}

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/ModelItems/SubmitButton.ts:45](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SubmitButton.ts#L45)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem). Note that nothing will be done to an ItemExpress of type SubmitButton -- the button is just created.
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___

