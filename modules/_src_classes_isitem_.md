[ergoform](../README.md) > ["src/classes/IsItem"](../modules/_src_classes_isitem_.md)

# External module: "src/classes/IsItem"

## Index

### Interfaces

* [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
* [ItemConstructor](../interfaces/_src_classes_isitem_.itemconstructor.md)

### Functions

* [checkItemInConstructor](_src_classes_isitem_.md#checkiteminconstructor)

---

## Functions

<a id="checkiteminconstructor"></a>

###  checkItemInConstructor

▸ **checkItemInConstructor**<`T`>(source: *`T`*, item?: * [Item](_src_classes_item_.md#item) &#124; `string`*, stringFn?: * `undefined` &#124; `function`*): `void`

*Defined in [src/classes/IsItem.ts:33](https://github.com/houfu/ergoform/blob/8edae96/src/classes/IsItem.ts#L33)*

Utility function for converting items passed into constructers using the type information of the specific Item class.

**Type parameters:**

#### T :  [IsItem](../interfaces/_src_classes_isitem_.isitem.md)
**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| source | `T` |  Source item |
| `Optional` item |  [Item](_src_classes_item_.md#item) &#124; `string`|  The item to be converted |
| `Optional` stringFn |  `undefined` &#124; `function`|  Function if the value passed is a string and not an item. |

**Returns:** `void`

___

