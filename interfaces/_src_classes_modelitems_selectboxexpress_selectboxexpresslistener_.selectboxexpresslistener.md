[ergoform](../README.md) > ["src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener"](../modules/_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.md) > [SelectBoxExpressListener](../interfaces/_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md)

# Interface: SelectBoxExpressListener

This interface defines a complete listener for a parse tree produced by `SelectBoxExpressParser`.

## Hierarchy

 `ParseTreeListener`

**↳ SelectBoxExpressListener**

## Index

### Properties

* [enterEveryRule](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#entereveryrule)
* [enterItem](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#enteritem)
* [enterLabel](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#enterlabel)
* [enterPair](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#enterpair)
* [enterSelectBoxExpress](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#enterselectboxexpress)
* [enterSelectItems](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#enterselectitems)
* [enterValue](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#entervalue)
* [exitEveryRule](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exiteveryrule)
* [exitItem](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exititem)
* [exitLabel](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exitlabel)
* [exitPair](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exitpair)
* [exitSelectBoxExpress](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exitselectboxexpress)
* [exitSelectItems](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exitselectitems)
* [exitValue](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#exitvalue)
* [visitErrorNode](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#visiterrornode)
* [visitTerminal](_src_classes_modelitems_selectboxexpress_selectboxexpresslistener_.selectboxexpresslistener.md#visitterminal)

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

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:58](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L58)*

Enter a parse tree produced by `SelectBoxExpressParser.item`.
*__param__*: the parse tree

___
<a id="enterlabel"></a>

### `<Optional>` enterLabel

**● enterLabel**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:36](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L36)*

Enter a parse tree produced by `SelectBoxExpressParser.label`.
*__param__*: the parse tree

___
<a id="enterpair"></a>

### `<Optional>` enterPair

**● enterPair**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:69](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L69)*

Enter a parse tree produced by `SelectBoxExpressParser.pair`.
*__param__*: the parse tree

___
<a id="enterselectboxexpress"></a>

### `<Optional>` enterSelectBoxExpress

**● enterSelectBoxExpress**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L25)*

Enter a parse tree produced by `SelectBoxExpressParser.selectBoxExpress`.
*__param__*: the parse tree

___
<a id="enterselectitems"></a>

### `<Optional>` enterSelectItems

**● enterSelectItems**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:47](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L47)*

Enter a parse tree produced by `SelectBoxExpressParser.selectItems`.
*__param__*: the parse tree

___
<a id="entervalue"></a>

### `<Optional>` enterValue

**● enterValue**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:80](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L80)*

Enter a parse tree produced by `SelectBoxExpressParser.value`.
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

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:63](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L63)*

Exit a parse tree produced by `SelectBoxExpressParser.item`.
*__param__*: the parse tree

___
<a id="exitlabel"></a>

### `<Optional>` exitLabel

**● exitLabel**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:41](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L41)*

Exit a parse tree produced by `SelectBoxExpressParser.label`.
*__param__*: the parse tree

___
<a id="exitpair"></a>

### `<Optional>` exitPair

**● exitPair**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:74](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L74)*

Exit a parse tree produced by `SelectBoxExpressParser.pair`.
*__param__*: the parse tree

___
<a id="exitselectboxexpress"></a>

### `<Optional>` exitSelectBoxExpress

**● exitSelectBoxExpress**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L30)*

Exit a parse tree produced by `SelectBoxExpressParser.selectBoxExpress`.
*__param__*: the parse tree

___
<a id="exitselectitems"></a>

### `<Optional>` exitSelectItems

**● exitSelectItems**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:52](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L52)*

Exit a parse tree produced by `SelectBoxExpressParser.selectItems`.
*__param__*: the parse tree

___
<a id="exitvalue"></a>

### `<Optional>` exitValue

**● exitValue**: * `undefined` &#124; `function`
*

*Defined in [src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts:85](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectBoxExpress/SelectBoxExpressListener.ts#L85)*

Exit a parse tree produced by `SelectBoxExpressParser.value`.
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

