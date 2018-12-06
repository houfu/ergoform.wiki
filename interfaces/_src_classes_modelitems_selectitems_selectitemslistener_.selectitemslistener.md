[ergoform](../README.md) > ["src/classes/ModelItems/SelectItems/SelectItemsListener"](../modules/_src_classes_modelitems_selectitems_selectitemslistener_.md) > [SelectItemsListener](../interfaces/_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md)

# Interface: SelectItemsListener

This interface defines a complete listener for a parse tree produced by `SelectItemsParser`.

## Hierarchy

 `ParseTreeListener`

**↳ SelectItemsListener**

## Index

### Properties

* [enterEveryRule](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#entereveryrule)
* [enterItem](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#enteritem)
* [enterKey](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#enterkey)
* [enterPair](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#enterpair)
* [enterSelectItems](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#enterselectitems)
* [enterValue](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#entervalue)
* [exitEveryRule](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#exiteveryrule)
* [exitItem](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#exititem)
* [exitKey](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#exitkey)
* [exitPair](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#exitpair)
* [exitSelectItems](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#exitselectitems)
* [exitValue](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#exitvalue)
* [visitErrorNode](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#visiterrornode)
* [visitTerminal](_src_classes_modelitems_selectitems_selectitemslistener_.selectitemslistener.md#visitterminal)

---

## Properties

<a id="entereveryrule"></a>

### `<Optional>` enterEveryRule

**● enterEveryRule**: * `undefined` &#124; `function`
*

*Inherited from ParseTreeListener.enterEveryRule*

*Defined in node_modules/antlr4ts/tree/ParseTreeListener.d.ts:22*

___
<a id="enteritem"></a>

### `<Optional>` enterItem

**● enterItem**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L29)*

Enter a parse tree produced by `SelectItemsParser.item`.
*__param__*: the parse tree

___
<a id="enterkey"></a>

### `<Optional>` enterKey

**● enterKey**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:62](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L62)*

Enter a parse tree produced by `SelectItemsParser.key`.
*__param__*: the parse tree

___
<a id="enterpair"></a>

### `<Optional>` enterPair

**● enterPair**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:40](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L40)*

Enter a parse tree produced by `SelectItemsParser.pair`.
*__param__*: the parse tree

___
<a id="enterselectitems"></a>

### `<Optional>` enterSelectItems

**● enterSelectItems**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:18](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L18)*

Enter a parse tree produced by `SelectItemsParser.selectItems`.
*__param__*: the parse tree

___
<a id="entervalue"></a>

### `<Optional>` enterValue

**● enterValue**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:51](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L51)*

Enter a parse tree produced by `SelectItemsParser.value`.
*__param__*: the parse tree

___
<a id="exiteveryrule"></a>

### `<Optional>` exitEveryRule

**● exitEveryRule**: * `undefined` &#124; `function`
*

*Inherited from ParseTreeListener.exitEveryRule*

*Defined in node_modules/antlr4ts/tree/ParseTreeListener.d.ts:23*

___
<a id="exititem"></a>

### `<Optional>` exitItem

**● exitItem**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L34)*

Exit a parse tree produced by `SelectItemsParser.item`.
*__param__*: the parse tree

___
<a id="exitkey"></a>

### `<Optional>` exitKey

**● exitKey**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:67](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L67)*

Exit a parse tree produced by `SelectItemsParser.key`.
*__param__*: the parse tree

___
<a id="exitpair"></a>

### `<Optional>` exitPair

**● exitPair**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:45](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L45)*

Exit a parse tree produced by `SelectItemsParser.pair`.
*__param__*: the parse tree

___
<a id="exitselectitems"></a>

### `<Optional>` exitSelectItems

**● exitSelectItems**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:23](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L23)*

Exit a parse tree produced by `SelectItemsParser.selectItems`.
*__param__*: the parse tree

___
<a id="exitvalue"></a>

### `<Optional>` exitValue

**● exitValue**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsListener.ts:56](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsListener.ts#L56)*

Exit a parse tree produced by `SelectItemsParser.value`.
*__param__*: the parse tree

___
<a id="visiterrornode"></a>

### `<Optional>` visitErrorNode

**● visitErrorNode**: * `undefined` &#124; `function`
*

*Inherited from ParseTreeListener.visitErrorNode*

*Defined in node_modules/antlr4ts/tree/ParseTreeListener.d.ts:21*

___
<a id="visitterminal"></a>

### `<Optional>` visitTerminal

**● visitTerminal**: * `undefined` &#124; `function`
*

*Inherited from ParseTreeListener.visitTerminal*

*Defined in node_modules/antlr4ts/tree/ParseTreeListener.d.ts:20*

___

