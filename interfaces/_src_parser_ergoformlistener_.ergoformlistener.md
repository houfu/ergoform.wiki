[ergoform](../README.md) > ["src/parser/ErgoFormListener"](../modules/_src_parser_ergoformlistener_.md) > [ErgoFormListener](../interfaces/_src_parser_ergoformlistener_.ergoformlistener.md)

# Interface: ErgoFormListener

This interface defines a complete listener for a parse tree produced by `ErgoFormParser`.

## Hierarchy

 `ParseTreeListener`

**↳ ErgoFormListener**

## Index

### Properties

* [enterArray](_src_parser_ergoformlistener_.ergoformlistener.md#enterarray)
* [enterErgoForm](_src_parser_ergoformlistener_.ergoformlistener.md#enterergoform)
* [enterEveryRule](_src_parser_ergoformlistener_.ergoformlistener.md#entereveryrule)
* [enterExpressValue](_src_parser_ergoformlistener_.ergoformlistener.md#enterexpressvalue)
* [enterItem](_src_parser_ergoformlistener_.ergoformlistener.md#enteritem)
* [enterItemExpress](_src_parser_ergoformlistener_.ergoformlistener.md#enteritemexpress)
* [enterItemFull](_src_parser_ergoformlistener_.ergoformlistener.md#enteritemfull)
* [enterItemRow](_src_parser_ergoformlistener_.ergoformlistener.md#enteritemrow)
* [enterItemRows](_src_parser_ergoformlistener_.ergoformlistener.md#enteritemrows)
* [enterItemType](_src_parser_ergoformlistener_.ergoformlistener.md#enteritemtype)
* [enterItems](_src_parser_ergoformlistener_.ergoformlistener.md#enteritems)
* [enterKey](_src_parser_ergoformlistener_.ergoformlistener.md#enterkey)
* [enterObj](_src_parser_ergoformlistener_.ergoformlistener.md#enterobj)
* [enterPair](_src_parser_ergoformlistener_.ergoformlistener.md#enterpair)
* [enterValue](_src_parser_ergoformlistener_.ergoformlistener.md#entervalue)
* [exitArray](_src_parser_ergoformlistener_.ergoformlistener.md#exitarray)
* [exitErgoForm](_src_parser_ergoformlistener_.ergoformlistener.md#exitergoform)
* [exitEveryRule](_src_parser_ergoformlistener_.ergoformlistener.md#exiteveryrule)
* [exitExpressValue](_src_parser_ergoformlistener_.ergoformlistener.md#exitexpressvalue)
* [exitItem](_src_parser_ergoformlistener_.ergoformlistener.md#exititem)
* [exitItemExpress](_src_parser_ergoformlistener_.ergoformlistener.md#exititemexpress)
* [exitItemFull](_src_parser_ergoformlistener_.ergoformlistener.md#exititemfull)
* [exitItemRow](_src_parser_ergoformlistener_.ergoformlistener.md#exititemrow)
* [exitItemRows](_src_parser_ergoformlistener_.ergoformlistener.md#exititemrows)
* [exitItemType](_src_parser_ergoformlistener_.ergoformlistener.md#exititemtype)
* [exitItems](_src_parser_ergoformlistener_.ergoformlistener.md#exititems)
* [exitKey](_src_parser_ergoformlistener_.ergoformlistener.md#exitkey)
* [exitObj](_src_parser_ergoformlistener_.ergoformlistener.md#exitobj)
* [exitPair](_src_parser_ergoformlistener_.ergoformlistener.md#exitpair)
* [exitValue](_src_parser_ergoformlistener_.ergoformlistener.md#exitvalue)
* [visitErrorNode](_src_parser_ergoformlistener_.ergoformlistener.md#visiterrornode)
* [visitTerminal](_src_parser_ergoformlistener_.ergoformlistener.md#visitterminal)

---

## Properties

<a id="enterarray"></a>

### `<Optional>` enterArray

**● enterArray**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:121](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L121)*

Enter a parse tree produced by `ErgoFormParser.array`.
*__param__*: the parse tree

___
<a id="enterergoform"></a>

### `<Optional>` enterErgoForm

**● enterErgoForm**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:33](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L33)*

Enter a parse tree produced by `ErgoFormParser.ergoForm`.
*__param__*: the parse tree

___
<a id="entereveryrule"></a>

### `<Optional>` enterEveryRule

**● enterEveryRule**: * `undefined` &#124; `function`
*

*Inherited from ParseTreeListener.enterEveryRule*

*Defined in node_modules/antlr4ts/tree/ParseTreeListener.d.ts:22*

___
<a id="enterexpressvalue"></a>

### `<Optional>` enterExpressValue

**● enterExpressValue**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:176](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L176)*

Enter a parse tree produced by `ErgoFormParser.expressValue`.
*__param__*: the parse tree

___
<a id="enteritem"></a>

### `<Optional>` enterItem

**● enterItem**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:77](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L77)*

Enter a parse tree produced by `ErgoFormParser.item`.
*__param__*: the parse tree

___
<a id="enteritemexpress"></a>

### `<Optional>` enterItemExpress

**● enterItemExpress**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:154](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L154)*

Enter a parse tree produced by `ErgoFormParser.itemExpress`.
*__param__*: the parse tree

___
<a id="enteritemfull"></a>

### `<Optional>` enterItemFull

**● enterItemFull**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:88](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L88)*

Enter a parse tree produced by `ErgoFormParser.itemFull`.
*__param__*: the parse tree

___
<a id="enteritemrow"></a>

### `<Optional>` enterItemRow

**● enterItemRow**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:66](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L66)*

Enter a parse tree produced by `ErgoFormParser.itemRow`.
*__param__*: the parse tree

___
<a id="enteritemrows"></a>

### `<Optional>` enterItemRows

**● enterItemRows**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:55](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L55)*

Enter a parse tree produced by `ErgoFormParser.itemRows`.
*__param__*: the parse tree

___
<a id="enteritemtype"></a>

### `<Optional>` enterItemType

**● enterItemType**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:165](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L165)*

Enter a parse tree produced by `ErgoFormParser.itemType`.
*__param__*: the parse tree

___
<a id="enteritems"></a>

### `<Optional>` enterItems

**● enterItems**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:44](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L44)*

Enter a parse tree produced by `ErgoFormParser.items`.
*__param__*: the parse tree

___
<a id="enterkey"></a>

### `<Optional>` enterKey

**● enterKey**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:132](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L132)*

Enter a parse tree produced by `ErgoFormParser.key`.
*__param__*: the parse tree

___
<a id="enterobj"></a>

### `<Optional>` enterObj

**● enterObj**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:99](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L99)*

Enter a parse tree produced by `ErgoFormParser.obj`.
*__param__*: the parse tree

___
<a id="enterpair"></a>

### `<Optional>` enterPair

**● enterPair**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:110](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L110)*

Enter a parse tree produced by `ErgoFormParser.pair`.
*__param__*: the parse tree

___
<a id="entervalue"></a>

### `<Optional>` enterValue

**● enterValue**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:143](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L143)*

Enter a parse tree produced by `ErgoFormParser.value`.
*__param__*: the parse tree

___
<a id="exitarray"></a>

### `<Optional>` exitArray

**● exitArray**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:126](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L126)*

Exit a parse tree produced by `ErgoFormParser.array`.
*__param__*: the parse tree

___
<a id="exitergoform"></a>

### `<Optional>` exitErgoForm

**● exitErgoForm**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:38](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L38)*

Exit a parse tree produced by `ErgoFormParser.ergoForm`.
*__param__*: the parse tree

___
<a id="exiteveryrule"></a>

### `<Optional>` exitEveryRule

**● exitEveryRule**: * `undefined` &#124; `function`
*

*Inherited from ParseTreeListener.exitEveryRule*

*Defined in node_modules/antlr4ts/tree/ParseTreeListener.d.ts:23*

___
<a id="exitexpressvalue"></a>

### `<Optional>` exitExpressValue

**● exitExpressValue**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:181](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L181)*

Exit a parse tree produced by `ErgoFormParser.expressValue`.
*__param__*: the parse tree

___
<a id="exititem"></a>

### `<Optional>` exitItem

**● exitItem**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:82](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L82)*

Exit a parse tree produced by `ErgoFormParser.item`.
*__param__*: the parse tree

___
<a id="exititemexpress"></a>

### `<Optional>` exitItemExpress

**● exitItemExpress**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:159](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L159)*

Exit a parse tree produced by `ErgoFormParser.itemExpress`.
*__param__*: the parse tree

___
<a id="exititemfull"></a>

### `<Optional>` exitItemFull

**● exitItemFull**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:93](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L93)*

Exit a parse tree produced by `ErgoFormParser.itemFull`.
*__param__*: the parse tree

___
<a id="exititemrow"></a>

### `<Optional>` exitItemRow

**● exitItemRow**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:71](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L71)*

Exit a parse tree produced by `ErgoFormParser.itemRow`.
*__param__*: the parse tree

___
<a id="exititemrows"></a>

### `<Optional>` exitItemRows

**● exitItemRows**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:60](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L60)*

Exit a parse tree produced by `ErgoFormParser.itemRows`.
*__param__*: the parse tree

___
<a id="exititemtype"></a>

### `<Optional>` exitItemType

**● exitItemType**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:170](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L170)*

Exit a parse tree produced by `ErgoFormParser.itemType`.
*__param__*: the parse tree

___
<a id="exititems"></a>

### `<Optional>` exitItems

**● exitItems**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:49](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L49)*

Exit a parse tree produced by `ErgoFormParser.items`.
*__param__*: the parse tree

___
<a id="exitkey"></a>

### `<Optional>` exitKey

**● exitKey**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:137](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L137)*

Exit a parse tree produced by `ErgoFormParser.key`.
*__param__*: the parse tree

___
<a id="exitobj"></a>

### `<Optional>` exitObj

**● exitObj**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:104](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L104)*

Exit a parse tree produced by `ErgoFormParser.obj`.
*__param__*: the parse tree

___
<a id="exitpair"></a>

### `<Optional>` exitPair

**● exitPair**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:115](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L115)*

Exit a parse tree produced by `ErgoFormParser.pair`.
*__param__*: the parse tree

___
<a id="exitvalue"></a>

### `<Optional>` exitValue

**● exitValue**: * `undefined` &#124; `function`
*

*Defined in [src/parser/ErgoFormListener.ts:148](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormListener.ts#L148)*

Exit a parse tree produced by `ErgoFormParser.value`.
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

