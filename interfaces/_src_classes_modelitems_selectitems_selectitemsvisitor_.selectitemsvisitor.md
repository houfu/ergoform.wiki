[ergoform](../README.md) > ["src/classes/ModelItems/SelectItems/SelectItemsVisitor"](../modules/_src_classes_modelitems_selectitems_selectitemsvisitor_.md) > [SelectItemsVisitor](../interfaces/_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md)

# Interface: SelectItemsVisitor

This interface defines a complete generic visitor for a parse tree produced by `SelectItemsParser`.

## Type parameters
#### Result 

The return type of the visit operation. Use `void` for operations with no return type.

## Hierarchy

 `ParseTreeVisitor`<`Result`>

**↳ SelectItemsVisitor**

## Index

### Properties

* [visitItem](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visititem)
* [visitKey](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visitkey)
* [visitPair](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visitpair)
* [visitSelectItems](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visitselectitems)
* [visitValue](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visitvalue)

### Methods

* [visit](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visit)
* [visitChildren](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visitchildren)
* [visitErrorNode](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visiterrornode)
* [visitTerminal](_src_classes_modelitems_selectitems_selectitemsvisitor_.selectitemsvisitor.md#visitterminal)

---

## Properties

<a id="visititem"></a>

### `<Optional>` visitItem

**● visitItem**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts#L29)*

Visit a parse tree produced by `SelectItemsParser.item`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitkey"></a>

### `<Optional>` visitKey

**● visitKey**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts#L50)*

Visit a parse tree produced by `SelectItemsParser.key`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitpair"></a>

### `<Optional>` visitPair

**● visitPair**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts:36](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts#L36)*

Visit a parse tree produced by `SelectItemsParser.pair`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitselectitems"></a>

### `<Optional>` visitSelectItems

**● visitSelectItems**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts:22](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts#L22)*

Visit a parse tree produced by `SelectItemsParser.selectItems`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitvalue"></a>

### `<Optional>` visitValue

**● visitValue**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts:43](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsVisitor.ts#L43)*

Visit a parse tree produced by `SelectItemsParser.value`.
*__param__*: the parse tree

*__returns__*: the visitor result

___

## Methods

<a id="visit"></a>

###  visit

▸ **visit**(tree: *`ParseTree`*): `Result`

*Inherited from ParseTreeVisitor.visit*

*Defined in node_modules/antlr4ts/tree/ParseTreeVisitor.d.ts:25*

Visit a parse tree, and return a user-defined result of the operation.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| tree | `ParseTree` |  The {@link ParseTree} to visit. |

**Returns:** `Result`
The result of visiting the parse tree.

___
<a id="visitchildren"></a>

###  visitChildren

▸ **visitChildren**(node: *`RuleNode`*): `Result`

*Inherited from ParseTreeVisitor.visitChildren*

*Defined in node_modules/antlr4ts/tree/ParseTreeVisitor.d.ts:33*

Visit the children of a node, and return a user-defined result of the operation.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| node | `RuleNode` |  The {@link RuleNode} whose children should be visited. |

**Returns:** `Result`
The result of visiting the children of the node.

___
<a id="visiterrornode"></a>

###  visitErrorNode

▸ **visitErrorNode**(node: *`ErrorNode`*): `Result`

*Inherited from ParseTreeVisitor.visitErrorNode*

*Defined in node_modules/antlr4ts/tree/ParseTreeVisitor.d.ts:47*

Visit an error node, and return a user-defined result of the operation.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| node | `ErrorNode` |  The {@link ErrorNode} to visit. |

**Returns:** `Result`
The result of visiting the node.

___
<a id="visitterminal"></a>

###  visitTerminal

▸ **visitTerminal**(node: *`TerminalNode`*): `Result`

*Inherited from ParseTreeVisitor.visitTerminal*

*Defined in node_modules/antlr4ts/tree/ParseTreeVisitor.d.ts:40*

Visit a terminal node, and return a user-defined result of the operation.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| node | `TerminalNode` |  The {@link TerminalNode} to visit. |

**Returns:** `Result`
The result of visiting the node.

___

