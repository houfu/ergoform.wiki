[ergoform](../README.md) > ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor"](../modules/_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.md) > [SelectBoxExpressVisitor](../interfaces/_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md)

# Interface: SelectBoxExpressVisitor

This interface defines a complete generic visitor for a parse tree produced by `SelectBoxExpressParser`.

## Type parameters
#### Result 

The return type of the visit operation. Use `void` for operations with no return type.

## Hierarchy

 `ParseTreeVisitor`<`Result`>

**↳ SelectBoxExpressVisitor**

## Index

### Properties

* [visitItem](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visititem)
* [visitLabel](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitlabel)
* [visitPair](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitpair)
* [visitSelectBoxExpress](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitselectboxexpress)
* [visitSelectItems](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitselectitems)
* [visitValue](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitvalue)

### Methods

* [visit](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visit)
* [visitChildren](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitchildren)
* [visitErrorNode](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visiterrornode)
* [visitTerminal](_src_classes_modelitems_selectboxexpress_selectboxexpressvisitor_.selectboxexpressvisitor.md#visitterminal)

---

## Properties

<a id="visititem"></a>

### `<Optional>` visitItem

**● visitItem**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts#L50)*

Visit a parse tree produced by `SelectBoxExpressParser.item`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitlabel"></a>

### `<Optional>` visitLabel

**● visitLabel**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts:36](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts#L36)*

Visit a parse tree produced by `SelectBoxExpressParser.label`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitpair"></a>

### `<Optional>` visitPair

**● visitPair**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts:57](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts#L57)*

Visit a parse tree produced by `SelectBoxExpressParser.pair`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitselectboxexpress"></a>

### `<Optional>` visitSelectBoxExpress

**● visitSelectBoxExpress**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts#L29)*

Visit a parse tree produced by `SelectBoxExpressParser.selectBoxExpress`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitselectitems"></a>

### `<Optional>` visitSelectItems

**● visitSelectItems**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts:43](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts#L43)*

Visit a parse tree produced by `SelectBoxExpressParser.selectItems`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitvalue"></a>

### `<Optional>` visitValue

**● visitValue**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts:64](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressVisitor.ts#L64)*

Visit a parse tree produced by `SelectBoxExpressParser.value`.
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

