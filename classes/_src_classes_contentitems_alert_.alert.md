[ergoform](../README.md) > ["src/classes/ContentItems/Alert"](../modules/_src_classes_contentitems_alert_.md) > [Alert](../classes/_src_classes_contentitems_alert_.alert.md)

# Class: Alert

Display an alert in the form, highlighting important information that the user should take note.

## Hierarchy

**Alert**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md)

## Index

### Constructors

* [constructor](_src_classes_contentitems_alert_.alert.md#constructor)

### Properties

* [header](_src_classes_contentitems_alert_.alert.md#header)
* [sem](_src_classes_contentitems_alert_.alert.md#sem)
* [text](_src_classes_contentitems_alert_.alert.md#text)

### Methods

* [ConvertItem](_src_classes_contentitems_alert_.alert.md#convertitem)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Alert**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [Alert](_src_classes_contentitems_alert_.alert.md)

*Defined in [src/classes/ContentItems/Alert.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Alert.ts#L35)*

Constructor for Alert item. It accepts a string (which sets the main text) or an Item which will be converted into an Alert item.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|   |

**Returns:** [Alert](_src_classes_contentitems_alert_.alert.md)

___

## Properties

<a id="header"></a>

###  header

**● header**: *`string`* = ""

*Defined in [src/classes/ContentItems/Alert.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Alert.ts#L30)*

Optional property which displays a heading before `text`. Defaults to "".
*__type__*: {string}

___
<a id="sem"></a>

###  sem

**● sem**: *[Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md)* =  Semantic.none

*Implementation of [IsSemantic](../interfaces/_src_classes_contentitems_semantic_.issemantic.md).[sem](../interfaces/_src_classes_contentitems_semantic_.issemantic.md#sem)*

*Defined in [src/classes/ContentItems/Alert.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Alert.ts#L35)*

The semantic information attached to this Item. Value is an enum of type [Semantic](../enums/_src_classes_contentitems_semantic_.semantic.md). The default value is `Semantic.none`.
*__type__*: {Semantic.none}

___
<a id="text"></a>

###  text

**● text**: *`string`* = ""

*Defined in [src/classes/ContentItems/Alert.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Alert.ts#L25)*

The main text of the alert. In an ItemExpress, this is the value set. Defaults to "".
*__type__*: {string}

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/ContentItems/Alert.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ContentItems/Alert.ts#L50)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___

