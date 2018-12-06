[ergoform](../README.md) > ["src/parser/ErgoFormVisitor"](../modules/_src_parser_ergoformvisitor_.md) > [ErgoFormVisitor](../interfaces/_src_parser_ergoformvisitor_.ergoformvisitor.md)

# Interface: ErgoFormVisitor

This interface defines a complete generic visitor for a parse tree produced by `ErgoFormParser`.

## Type parameters
#### Result 

The return type of the visit operation. Use `void` for operations with no return type.

## Hierarchy

 `ParseTreeVisitor`<`Result`>

**↳ ErgoFormVisitor**

## Index

### Properties

* [visitArray](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitarray)
* [visitErgoForm](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitergoform)
* [visitExpressValue](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitexpressvalue)
* [visitItem](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititem)
* [visitItemExpress](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititemexpress)
* [visitItemFull](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititemfull)
* [visitItemRow](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititemrow)
* [visitItemRows](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititemrows)
* [visitItemType](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititemtype)
* [visitItems](_src_parser_ergoformvisitor_.ergoformvisitor.md#visititems)
* [visitKey](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitkey)
* [visitObj](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitobj)
* [visitPair](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitpair)
* [visitValue](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitvalue)

### Methods

* [visit](_src_parser_ergoformvisitor_.ergoformvisitor.md#visit)
* [visitChildren](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitchildren)
* [visitErrorNode](_src_parser_ergoformvisitor_.ergoformvisitor.md#visiterrornode)
* [visitTerminal](_src_parser_ergoformvisitor_.ergoformvisitor.md#visitterminal)

---

## Properties

<a id="visitarray"></a>

### `<Optional>` visitArray

**● visitArray**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:93](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L93)*

Visit a parse tree produced by `ErgoFormParser.array`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitergoform"></a>

### `<Optional>` visitErgoForm

**● visitErgoForm**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:37](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L37)*

Visit a parse tree produced by `ErgoFormParser.ergoForm`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitexpressvalue"></a>

### `<Optional>` visitExpressValue

**● visitExpressValue**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:128](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L128)*

Visit a parse tree produced by `ErgoFormParser.expressValue`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititem"></a>

### `<Optional>` visitItem

**● visitItem**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:65](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L65)*

Visit a parse tree produced by `ErgoFormParser.item`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititemexpress"></a>

### `<Optional>` visitItemExpress

**● visitItemExpress**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:114](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L114)*

Visit a parse tree produced by `ErgoFormParser.itemExpress`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititemfull"></a>

### `<Optional>` visitItemFull

**● visitItemFull**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:72](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L72)*

Visit a parse tree produced by `ErgoFormParser.itemFull`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititemrow"></a>

### `<Optional>` visitItemRow

**● visitItemRow**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:58](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L58)*

Visit a parse tree produced by `ErgoFormParser.itemRow`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititemrows"></a>

### `<Optional>` visitItemRows

**● visitItemRows**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:51](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L51)*

Visit a parse tree produced by `ErgoFormParser.itemRows`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititemtype"></a>

### `<Optional>` visitItemType

**● visitItemType**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:121](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L121)*

Visit a parse tree produced by `ErgoFormParser.itemType`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visititems"></a>

### `<Optional>` visitItems

**● visitItems**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:44](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L44)*

Visit a parse tree produced by `ErgoFormParser.items`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitkey"></a>

### `<Optional>` visitKey

**● visitKey**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:100](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L100)*

Visit a parse tree produced by `ErgoFormParser.key`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitobj"></a>

### `<Optional>` visitObj

**● visitObj**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:79](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L79)*

Visit a parse tree produced by `ErgoFormParser.obj`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitpair"></a>

### `<Optional>` visitPair

**● visitPair**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:86](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L86)*

Visit a parse tree produced by `ErgoFormParser.pair`.
*__param__*: the parse tree

*__returns__*: the visitor result

___
<a id="visitvalue"></a>

### `<Optional>` visitValue

**● visitValue**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormVisitor.ts:107](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormVisitor.ts#L107)*

Visit a parse tree produced by `ErgoFormParser.value`.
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

