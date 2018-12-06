[ergoform](../README.md) > ["src/classes/ModelItems/SelectItems/SelectItem"](../modules/_src_classes_modelitems_selectitems_selectitem_.md)

# External module: "src/classes/ModelItems/SelectItems/SelectItem"

## Index

### Classes

* [SelectItem](../classes/_src_classes_modelitems_selectitems_selectitem_.selectitem.md)

### Functions

* [parseSelectItems](_src_classes_modelitems_selectitems_selectitem_.md#parseselectitems)

---

## Functions

<a id="parseselectitems"></a>

###  parseSelectItems

▸ **parseSelectItems**(items: *`string`*): [SelectItem](../classes/_src_classes_modelitems_selectitems_selectitem_.selectitem.md)[]

*Defined in [src/classes/ModelItems/SelectItems/SelectItem.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItem.ts#L34)*

Parse an array of SelectItem from a string `items`. The grammar/definition of a string of a SelectItem is: "`key` `:` `value`". The grammar/definition of a string of an array of SelectItem is "`[` `SelectItem` `,` (as many SelectItems as you want) `]`

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| items | `string` |  \- |

**Returns:** [SelectItem](../classes/_src_classes_modelitems_selectitems_selectitem_.selectitem.md)[]

___

