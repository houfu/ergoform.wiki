[ergoform](../README.md) > ["src/classes/MetaItems/Options"](../modules/_src_classes_metaitems_options_.md) > [Options](../classes/_src_classes_metaitems_options_.options.md)

# Class: Options

## Hierarchy

**Options**

## Implements

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)

## Index

### Constructors

* [constructor](_src_classes_metaitems_options_.options.md#constructor)

### Properties

* [options](_src_classes_metaitems_options_.options.md#options)

### Methods

* [ConvertItem](_src_classes_metaitems_options_.options.md#convertitem)
* [getOption](_src_classes_metaitems_options_.options.md#getoption)
* [getOptionBoolean](_src_classes_metaitems_options_.options.md#getoptionboolean)
* [getOptionInt](_src_classes_metaitems_options_.options.md#getoptionint)
* [setOption](_src_classes_metaitems_options_.options.md#setoption)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Options**(item?: * [Item](../modules/_src_classes_item_.md#item) &#124; `string`*): [Options](_src_classes_metaitems_options_.options.md)

*Defined in [src/classes/MetaItems/Options.ts:21](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L21)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` item |  [Item](../modules/_src_classes_item_.md#item) &#124; `string`|

**Returns:** [Options](_src_classes_metaitems_options_.options.md)

___

## Properties

<a id="options"></a>

###  options

**● options**: *`Record`<`string`, `string`>*

*Defined in [src/classes/MetaItems/Options.ts:21](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L21)*

Options contains an object of string keys and string values.
*__type__*: {{}}

___

## Methods

<a id="convertitem"></a>

###  ConvertItem

▸ **ConvertItem**(item: *[Item](../modules/_src_classes_item_.md#item)*): `void`

*Implementation of [IsItem](../interfaces/_src_classes_isitem_.isitem.md).[ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem)*

*Defined in [src/classes/MetaItems/Options.ts:73](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L73)*

See [IsItem.ConvertItem](../interfaces/_src_classes_isitem_.isitem.md#convertitem).

For Options item, there is no ItemExpress as it is not meaningful.
*__constructor__*: 

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| item | [Item](../modules/_src_classes_item_.md#item) |  \- |

**Returns:** `void`

___
<a id="getoption"></a>

###  getOption

▸ **getOption**(key: *`string`*): `string`

*Defined in [src/classes/MetaItems/Options.ts:41](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L41)*

Helper function to get the value of an option in the [options](_src_classes_metaitems_options_.options.md#options). Returns the raw string form of the option.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| key | `string` |  \- |

**Returns:** `string`

___
<a id="getoptionboolean"></a>

###  getOptionBoolean

▸ **getOptionBoolean**(key: *`string`*): `boolean`

*Defined in [src/classes/MetaItems/Options.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L50)*

Helper function to get the value of an option in the [options](_src_classes_metaitems_options_.options.md#options). Returns the result in a boolean format parsed from the string.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| key | `string` |  \- |

**Returns:** `boolean`

___
<a id="getoptionint"></a>

###  getOptionInt

▸ **getOptionInt**(key: *`string`*): `number`

*Defined in [src/classes/MetaItems/Options.ts:62](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L62)*

Helper function to get the value of an option in the [options](_src_classes_metaitems_options_.options.md#options). Returns the result in a number or integer parsed from the string.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| key | `string` |  \- |

**Returns:** `number`

___
<a id="setoption"></a>

###  setOption

▸ **setOption**(key: *`string`*, value: *`string`*): `void`

*Defined in [src/classes/MetaItems/Options.ts:32](https://github.com/houfu/ergoform/blob/8edae96/src/classes/MetaItems/Options.ts#L32)*

Helper function to set an option in the [options](_src_classes_metaitems_options_.options.md#options).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| key | `string` |  \- |
| value | `string` |   |

**Returns:** `void`

___

