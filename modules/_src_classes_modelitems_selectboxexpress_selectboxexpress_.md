[ergoform](../README.md) > ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpress"](../modules/_src_classes_modelitems_selectboxexpress_selectboxexpress_.md)

# External module: "src/classes/ModelItems/SelectBoxExpress/SelectBoxExpress"

## Index

### Functions

* [parseSelectBoxExpress](_src_classes_modelitems_selectboxexpress_selectboxexpress_.md#parseselectboxexpress)

---

## Functions

<a id="parseselectboxexpress"></a>

###  parseSelectBoxExpress

▸ **parseSelectBoxExpress**(target: *[SelectBox](../classes/_src_classes_modelitems_selectbox_.selectbox.md)*, source: *`string`*): `void`

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpress.ts:15](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpress.ts#L15)*

Parse a SelectBox express item value. As a label and options are required for a SelectBox, the express value has to contain both information. A SelectBox express is defined in the following manner: "`label` `;` `array of SelectItem`" For the definition of an array of SelectItem, see [parseSelectItems](_src_classes_modelitems_selectitems_selectitem_.md#parseselectitems).

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| target | [SelectBox](../classes/_src_classes_modelitems_selectbox_.selectbox.md) |  \- |
| source | `string` |   |

**Returns:** `void`

___

