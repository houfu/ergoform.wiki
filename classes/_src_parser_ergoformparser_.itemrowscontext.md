[ergoform](../README.md) > ["src/parser/ErgoFormParser"](../modules/_src_parser_ergoformparser_.md) > [ItemRowsContext](../classes/_src_parser_ergoformparser_.itemrowscontext.md)

# Class: ItemRowsContext

## Hierarchy

 `ParserRuleContext`

**↳ ItemRowsContext**

## Implements

* `ParseTree`

## Index

### Constructors

* [constructor](_src_parser_ergoformparser_.itemrowscontext.md#constructor)

### Properties

* [_parent](_src_parser_ergoformparser_.itemrowscontext.md#_parent)
* [_start](_src_parser_ergoformparser_.itemrowscontext.md#_start)
* [_stop](_src_parser_ergoformparser_.itemrowscontext.md#_stop)
* [altNumber](_src_parser_ergoformparser_.itemrowscontext.md#altnumber)
* [childCount](_src_parser_ergoformparser_.itemrowscontext.md#childcount)
* [children](_src_parser_ergoformparser_.itemrowscontext.md#children)
* [exception](_src_parser_ergoformparser_.itemrowscontext.md#exception)
* [invokingState](_src_parser_ergoformparser_.itemrowscontext.md#invokingstate)
* [isEmpty](_src_parser_ergoformparser_.itemrowscontext.md#isempty)
* [parent](_src_parser_ergoformparser_.itemrowscontext.md#parent)
* [payload](_src_parser_ergoformparser_.itemrowscontext.md#payload)
* [ruleContext](_src_parser_ergoformparser_.itemrowscontext.md#rulecontext)
* [sourceInterval](_src_parser_ergoformparser_.itemrowscontext.md#sourceinterval)
* [start](_src_parser_ergoformparser_.itemrowscontext.md#start)
* [stop](_src_parser_ergoformparser_.itemrowscontext.md#stop)
* [text](_src_parser_ergoformparser_.itemrowscontext.md#text)

### Accessors

* [ruleIndex](_src_parser_ergoformparser_.itemrowscontext.md#ruleindex)

### Methods

* [accept](_src_parser_ergoformparser_.itemrowscontext.md#accept)
* [addChild](_src_parser_ergoformparser_.itemrowscontext.md#addchild)
* [addErrorNode](_src_parser_ergoformparser_.itemrowscontext.md#adderrornode)
* [copyFrom](_src_parser_ergoformparser_.itemrowscontext.md#copyfrom)
* [depth](_src_parser_ergoformparser_.itemrowscontext.md#depth)
* [enterRule](_src_parser_ergoformparser_.itemrowscontext.md#enterrule)
* [exitRule](_src_parser_ergoformparser_.itemrowscontext.md#exitrule)
* [getChild](_src_parser_ergoformparser_.itemrowscontext.md#getchild)
* [getRuleContext](_src_parser_ergoformparser_.itemrowscontext.md#getrulecontext)
* [getRuleContexts](_src_parser_ergoformparser_.itemrowscontext.md#getrulecontexts)
* [getToken](_src_parser_ergoformparser_.itemrowscontext.md#gettoken)
* [getTokens](_src_parser_ergoformparser_.itemrowscontext.md#gettokens)
* [itemRow](_src_parser_ergoformparser_.itemrowscontext.md#itemrow)
* [removeLastChild](_src_parser_ergoformparser_.itemrowscontext.md#removelastchild)
* [toInfoString](_src_parser_ergoformparser_.itemrowscontext.md#toinfostring)
* [toString](_src_parser_ergoformparser_.itemrowscontext.md#tostring)
* [toStringTree](_src_parser_ergoformparser_.itemrowscontext.md#tostringtree)
* [tryGetChild](_src_parser_ergoformparser_.itemrowscontext.md#trygetchild)
* [tryGetRuleContext](_src_parser_ergoformparser_.itemrowscontext.md#trygetrulecontext)
* [tryGetToken](_src_parser_ergoformparser_.itemrowscontext.md#trygettoken)
* [emptyContext](_src_parser_ergoformparser_.itemrowscontext.md#emptycontext)
* [getChildContext](_src_parser_ergoformparser_.itemrowscontext.md#getchildcontext)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ItemRowsContext**(parent: *`ParserRuleContext`*, invokingState: *`number`*): [ItemRowsContext](_src_parser_ergoformparser_.itemrowscontext.md)

*Overrides ParserRuleContext.__constructor*

*Defined in [src/parser/ErgoFormParser.ts:750](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L750)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| parent | `ParserRuleContext` |
| invokingState | `number` |

**Returns:** [ItemRowsContext](_src_parser_ergoformparser_.itemrowscontext.md)

___

## Properties

<a id="_parent"></a>

###  _parent

**● _parent**: * `RuleContext` &#124; `undefined`
*

*Inherited from RuleContext._parent*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:12*

___
<a id="_start"></a>

###  _start

**● _start**: *`Token`*

*Inherited from ParserRuleContext._start*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:63*

For debugging/tracing purposes, we want to track all of the nodes in the ATN traversed by the parser for a particular rule. This list indicates the sequence of ATN nodes used to match the elements of the children list. This list does not include ATN nodes and other rules used to match rule invocations. It traces the rule invocation node itself but nothing inside that other rule's ATN submachine.

There is NOT a one-to-one correspondence between the children and states list. There are typically many nodes in the ATN traversed for each element in the children list. For example, for a rule invocation there is the invoking state and the following state.

The parser state property updates field s and adds it to this list if we are debugging/tracing.

This does not trace states visited during prediction.

___
<a id="_stop"></a>

###  _stop

**● _stop**: * `Token` &#124; `undefined`
*

*Inherited from ParserRuleContext._stop*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:64*

___
<a id="altnumber"></a>

###  altNumber

**● altNumber**: *`number`*

*Inherited from RuleContext.altNumber*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:52*

Set the outer alternative number for this context node. Default implementation does nothing to avoid backing field overhead for trees that don't need it. Create a subclass of ParserRuleContext with backing field and set option contextSuperClass.

@since 4.5.3

___
<a id="childcount"></a>

###  childCount

**● childCount**: *`number`*

*Inherited from ParserRuleContext.childCount*

*Overrides RuleContext.childCount*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:118*

___
<a id="children"></a>

### `<Optional>` children

**● children**: *`ParseTree`[]*

*Inherited from ParserRuleContext.children*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:44*

If we are debugging or building a parse tree for a visitor, we need to track all of the tokens and rule invocations associated with this rule's context. This is empty for parsing w/o tree constr. operation because we don't the need to track the details about how we parse this rule.

___
<a id="exception"></a>

### `<Optional>` exception

**● exception**: *`RecognitionException`*

*Inherited from ParserRuleContext.exception*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:69*

The exception that forced this rule to return. If the rule successfully completed, this is {@code null}.

___
<a id="invokingstate"></a>

###  invokingState

**● invokingState**: *`number`*

*Inherited from RuleContext.invokingState*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:13*

___
<a id="isempty"></a>

###  isEmpty

**● isEmpty**: *`boolean`*

*Inherited from RuleContext.isEmpty*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:21*

A context is empty if there is no invoking state; meaning nobody called current context.

___
<a id="parent"></a>

###  parent

**● parent**: * `ParserRuleContext` &#124; `undefined`
*

*Inherited from ParserRuleContext.parent*

*Overrides RuleContext.parent*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:97*

___
<a id="payload"></a>

###  payload

**● payload**: *`RuleContext`*

*Inherited from RuleContext.payload*

*Overrides RuleNode.payload*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:25*

___
<a id="rulecontext"></a>

###  ruleContext

**● ruleContext**: *`this`*

*Inherited from ParserRuleContext.ruleContext*

*Overrides RuleContext.ruleContext*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:108*

___
<a id="sourceinterval"></a>

###  sourceInterval

**● sourceInterval**: *`Interval`*

*Inherited from ParserRuleContext.sourceInterval*

*Overrides RuleContext.sourceInterval*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:119*

___
<a id="start"></a>

###  start

**● start**: *`Token`*

*Inherited from ParserRuleContext.start*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:125*

Get the initial token in this context. Note that the range from start to stop is inclusive, so for rules that do not consume anything (for example, zero length or error productions) this token may exceed stop.

___
<a id="stop"></a>

###  stop

**● stop**: * `Token` &#124; `undefined`
*

*Inherited from ParserRuleContext.stop*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:131*

Get the final token in this context. Note that the range from start to stop is inclusive, so for rules that do not consume anything (for example, zero length or error productions) this token may precede start.

___
<a id="text"></a>

###  text

**● text**: *`string`*

*Inherited from RuleContext.text*

*Overrides RuleNode.text*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:33*

Return the combined text of all child nodes. This method only considers tokens which have been added to the parse tree.

Since tokens on hidden channels (e.g. whitespace or comments) are not added to the parse trees, they will not appear in the output of this method.

___

## Accessors

<a id="ruleindex"></a>

###  ruleIndex

getruleIndex(): `number`

*Overrides RuleContext.ruleIndex*

*Defined in [src/parser/ErgoFormParser.ts:756](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L756)*

**Returns:** `number`

___

## Methods

<a id="accept"></a>

###  accept

▸ **accept**<`Result`>(visitor: *[ErgoFormVisitor](../interfaces/_src_parser_ergoformvisitor_.ergoformvisitor.md)<`Result`>*): `Result`

*Overrides RuleContext.accept*

*Defined in [src/parser/ErgoFormParser.ts:766](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L766)*

**Type parameters:**

#### Result 
**Parameters:**

| Name | Type |
| ------ | ------ |
| visitor | [ErgoFormVisitor](../interfaces/_src_parser_ergoformvisitor_.ergoformvisitor.md)<`Result`> |

**Returns:** `Result`

___
<a id="addchild"></a>

###  addChild

▸ **addChild**(t: *`TerminalNode`*): `void`

▸ **addChild**(ruleInvocation: *`RuleContext`*): `void`

▸ **addChild**(matchedToken: *`Token`*): `TerminalNode`

*Inherited from ParserRuleContext.addChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:88*

**Parameters:**

| Name | Type |
| ------ | ------ |
| t | `TerminalNode` |

**Returns:** `void`

*Inherited from ParserRuleContext.addChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:89*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ruleInvocation | `RuleContext` |

**Returns:** `void`

*Inherited from ParserRuleContext.addChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:90*

**Parameters:**

| Name | Type |
| ------ | ------ |
| matchedToken | `Token` |

**Returns:** `TerminalNode`

___
<a id="adderrornode"></a>

###  addErrorNode

▸ **addErrorNode**(badToken: *`Token`*): `ErrorNode`

*Inherited from ParserRuleContext.addErrorNode*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:96*

**Parameters:**

| Name | Type |
| ------ | ------ |
| badToken | `Token` |

**Returns:** `ErrorNode`

___
<a id="copyfrom"></a>

###  copyFrom

▸ **copyFrom**(ctx: *`ParserRuleContext`*): `void`

*Inherited from ParserRuleContext.copyFrom*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:85*

COPY a ctx (I'm deliberately not using copy constructor) to avoid confusion with creating node with parent. Does not copy children.

This is used in the generated parser code to flip a generic XContext node for rule X to a YContext for alt label Y. In that sense, it is not really a generic copy function.

If we do an error sync() at start of a rule, we might add error nodes to the generic XContext so this function must copy those nodes to the YContext as well else they are lost!

**Parameters:**

| Name | Type |
| ------ | ------ |
| ctx | `ParserRuleContext` |

**Returns:** `void`

___
<a id="depth"></a>

###  depth

▸ **depth**(): `number`

*Inherited from RuleContext.depth*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:17*

**Returns:** `number`

___
<a id="enterrule"></a>

###  enterRule

▸ **enterRule**(listener: *[ErgoFormListener](../interfaces/_src_parser_ergoformlistener_.ergoformlistener.md)*): `void`

*Overrides ParserRuleContext.enterRule*

*Defined in [src/parser/ErgoFormParser.ts:758](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L758)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| listener | [ErgoFormListener](../interfaces/_src_parser_ergoformlistener_.ergoformlistener.md) |

**Returns:** `void`

___
<a id="exitrule"></a>

###  exitRule

▸ **exitRule**(listener: *[ErgoFormListener](../interfaces/_src_parser_ergoformlistener_.ergoformlistener.md)*): `void`

*Overrides ParserRuleContext.exitRule*

*Defined in [src/parser/ErgoFormParser.ts:762](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L762)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| listener | [ErgoFormListener](../interfaces/_src_parser_ergoformlistener_.ergoformlistener.md) |

**Returns:** `void`

___
<a id="getchild"></a>

###  getChild

▸ **getChild**(i: *`number`*): `ParseTree`

▸ **getChild**<`T`>(i: *`number`*, ctxType: *`object`*): `T`

*Inherited from ParserRuleContext.getChild*

*Overrides RuleContext.getChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:98*

**Parameters:**

| Name | Type |
| ------ | ------ |
| i | `number` |

**Returns:** `ParseTree`

*Inherited from ParserRuleContext.getChild*

*Overrides RuleContext.getChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:99*

**Type parameters:**

#### T :  `ParseTree`
**Parameters:**

**i: `number`**

**ctxType: `object`**

| Name | Type |
| ------ | ------ |
| constructor |  |

**Returns:** `T`

___
<a id="getrulecontext"></a>

###  getRuleContext

▸ **getRuleContext**<`T`>(i: *`number`*, ctxType: *`object`*): `T`

*Inherited from ParserRuleContext.getRuleContext*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:109*

**Type parameters:**

#### T :  `ParserRuleContext`
**Parameters:**

**i: `number`**

**ctxType: `object`**

| Name | Type |
| ------ | ------ |
| constructor |  |

**Returns:** `T`

___
<a id="getrulecontexts"></a>

###  getRuleContexts

▸ **getRuleContexts**<`T`>(ctxType: *`object`*): `T`[]

*Inherited from ParserRuleContext.getRuleContexts*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:115*

**Type parameters:**

#### T :  `ParserRuleContext`
**Parameters:**

**ctxType: `object`**

| Name | Type |
| ------ | ------ |
| constructor |  |

**Returns:** `T`[]

___
<a id="gettoken"></a>

###  getToken

▸ **getToken**(ttype: *`number`*, i: *`number`*): `TerminalNode`

*Inherited from ParserRuleContext.getToken*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:105*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ttype | `number` |
| i | `number` |

**Returns:** `TerminalNode`

___
<a id="gettokens"></a>

###  getTokens

▸ **getTokens**(ttype: *`number`*): `TerminalNode`[]

*Inherited from ParserRuleContext.getTokens*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:107*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ttype | `number` |

**Returns:** `TerminalNode`[]

___
<a id="itemrow"></a>

###  itemRow

▸ **itemRow**(): [ItemRowContext](_src_parser_ergoformparser_.itemrowcontext.md)[]

▸ **itemRow**(i: *`number`*): [ItemRowContext](_src_parser_ergoformparser_.itemrowcontext.md)

*Defined in [src/parser/ErgoFormParser.ts:742](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L742)*

**Returns:** [ItemRowContext](_src_parser_ergoformparser_.itemrowcontext.md)[]

*Defined in [src/parser/ErgoFormParser.ts:743](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L743)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| i | `number` |

**Returns:** [ItemRowContext](_src_parser_ergoformparser_.itemrowcontext.md)

___
<a id="removelastchild"></a>

###  removeLastChild

▸ **removeLastChild**(): `void`

*Inherited from ParserRuleContext.removeLastChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:95*

Used by enterOuterAlt to toss out a RuleContext previously added as we entered a rule. If we have # label, we will need to remove generic ruleContext object.

**Returns:** `void`

___
<a id="toinfostring"></a>

###  toInfoString

▸ **toInfoString**(recognizer: *`Parser`*): `string`

*Inherited from ParserRuleContext.toInfoString*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:133*

Used for rule context info debugging during parse-time, not so much for ATN debugging

**Parameters:**

| Name | Type |
| ------ | ------ |
| recognizer | `Parser` |

**Returns:** `string`

___
<a id="tostring"></a>

###  toString

▸ **toString**(): `string`

▸ **toString**(recog: * `Recognizer`<`any`, `any`> &#124; `undefined`*): `string`

▸ **toString**(ruleNames: * `string`[] &#124; `undefined`*): `string`

▸ **toString**(recog: * `Recognizer`<`any`, `any`> &#124; `undefined`*, stop: * `RuleContext` &#124; `undefined`*): `string`

▸ **toString**(ruleNames: * `string`[] &#124; `undefined`*, stop: * `RuleContext` &#124; `undefined`*): `string`

*Inherited from RuleContext.toString*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:66*

**Returns:** `string`

*Inherited from RuleContext.toString*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:67*

**Parameters:**

| Name | Type |
| ------ | ------ |
| recog |  `Recognizer`<`any`, `any`> &#124; `undefined`|

**Returns:** `string`

*Inherited from RuleContext.toString*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:68*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ruleNames |  `string`[] &#124; `undefined`|

**Returns:** `string`

*Inherited from RuleContext.toString*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:69*

**Parameters:**

| Name | Type |
| ------ | ------ |
| recog |  `Recognizer`<`any`, `any`> &#124; `undefined`|
| stop |  `RuleContext` &#124; `undefined`|

**Returns:** `string`

*Inherited from RuleContext.toString*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:70*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ruleNames |  `string`[] &#124; `undefined`|
| stop |  `RuleContext` &#124; `undefined`|

**Returns:** `string`

___
<a id="tostringtree"></a>

###  toStringTree

▸ **toStringTree**(recog: *`Parser`*): `string`

▸ **toStringTree**(ruleNames: * `string`[] &#124; `undefined`*): `string`

▸ **toStringTree**(): `string`

*Inherited from RuleContext.toStringTree*

*Overrides RuleNode.toStringTree*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:60*

Print out a whole tree, not just a node, in LISP format (root child1 .. childN). Print just a node if this is a leaf. We have to know the recognizer so we can get rule names.

**Parameters:**

| Name | Type |
| ------ | ------ |
| recog | `Parser` |

**Returns:** `string`

*Inherited from RuleContext.toStringTree*

*Overrides RuleNode.toStringTree*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:64*

Print out a whole tree, not just a node, in LISP format (root child1 .. childN). Print just a node if this is a leaf.

**Parameters:**

| Name | Type |
| ------ | ------ |
| ruleNames |  `string`[] &#124; `undefined`|

**Returns:** `string`

*Inherited from RuleContext.toStringTree*

*Overrides RuleNode.toStringTree*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:65*

**Returns:** `string`

___
<a id="trygetchild"></a>

###  tryGetChild

▸ **tryGetChild**<`T`>(i: *`number`*, ctxType: *`object`*):  `T` &#124; `undefined`

*Inherited from ParserRuleContext.tryGetChild*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:102*

**Type parameters:**

#### T :  `ParseTree`
**Parameters:**

**i: `number`**

**ctxType: `object`**

| Name | Type |
| ------ | ------ |
| constructor |  |

**Returns:**  `T` &#124; `undefined`

___
<a id="trygetrulecontext"></a>

###  tryGetRuleContext

▸ **tryGetRuleContext**<`T`>(i: *`number`*, ctxType: *`object`*):  `T` &#124; `undefined`

*Inherited from ParserRuleContext.tryGetRuleContext*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:112*

**Type parameters:**

#### T :  `ParserRuleContext`
**Parameters:**

**i: `number`**

**ctxType: `object`**

| Name | Type |
| ------ | ------ |
| constructor |  |

**Returns:**  `T` &#124; `undefined`

___
<a id="trygettoken"></a>

###  tryGetToken

▸ **tryGetToken**(ttype: *`number`*, i: *`number`*):  `TerminalNode` &#124; `undefined`

*Inherited from ParserRuleContext.tryGetToken*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:106*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ttype | `number` |
| i | `number` |

**Returns:**  `TerminalNode` &#124; `undefined`

___
<a id="emptycontext"></a>

### `<Static>` emptyContext

▸ **emptyContext**(): `ParserRuleContext`

*Inherited from ParserRuleContext.emptyContext*

*Defined in node_modules/antlr4ts/ParserRuleContext.d.ts:72*

**Returns:** `ParserRuleContext`

___
<a id="getchildcontext"></a>

### `<Static>` getChildContext

▸ **getChildContext**(parent: *`RuleContext`*, invokingState: *`number`*): `RuleContext`

*Inherited from RuleContext.getChildContext*

*Defined in node_modules/antlr4ts/RuleContext.d.ts:16*

**Parameters:**

| Name | Type |
| ------ | ------ |
| parent | `RuleContext` |
| invokingState | `number` |

**Returns:** `RuleContext`

___

