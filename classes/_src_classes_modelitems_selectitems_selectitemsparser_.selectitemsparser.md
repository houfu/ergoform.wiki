[ergoform](../README.md) > ["src/classes/ModelItems/SelectItems/SelectItemsParser"](../modules/_src_classes_modelitems_selectitems_selectitemsparser_.md) > [SelectItemsParser](../classes/_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md)

# Class: SelectItemsParser

## Hierarchy

 `Parser`

**↳ SelectItemsParser**

## Index

### Constructors

* [constructor](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#constructor)

### Properties

* [_ctx](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_ctx)
* [_errHandler](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_errhandler)
* [_input](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_input)
* [_interp](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_interp)
* [_parseListeners](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_parselisteners)
* [_precedenceStack](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_precedencestack)
* [_syntaxErrors](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_syntaxerrors)
* [atn](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#atn)
* [buildParseTree](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#buildparsetree)
* [context](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#context)
* [currentToken](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#currenttoken)
* [errorHandler](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#errorhandler)
* [inputStream](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#inputstream)
* [interpreter](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#interpreter)
* [isMatchedEOF](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#ismatchedeof)
* [isTrace](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#istrace)
* [matchedEOF](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#matchedeof)
* [numberOfSyntaxErrors](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#numberofsyntaxerrors)
* [parseInfo](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#parseinfo)
* [precedence](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#precedence)
* [ruleContext](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rulecontext)
* [sourceName](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#sourcename)
* [state](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#state)
* [tokenFactory](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#tokenfactory)
* [EOF](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#eof)
* [RULE_item](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rule_item)
* [RULE_key](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rule_key)
* [RULE_pair](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rule_pair)
* [RULE_selectItems](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rule_selectitems)
* [RULE_value](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rule_value)
* [STRING](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#string)
* [T__0](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#t__0)
* [T__1](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#t__1)
* [T__2](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#t__2)
* [T__3](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#t__3)
* [VOCABULARY](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#vocabulary)
* [WS](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#ws)
* [_LITERAL_NAMES](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_literal_names)
* [_SYMBOLIC_NAMES](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_symbolic_names)
* [__ATN](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#__atn)
* [_serializedATN](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_serializedatn)
* [ruleNames](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rulenames)

### Accessors

* [grammarFileName](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#grammarfilename)
* [ruleNames](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#rulenames-1)
* [serializedATN](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#serializedatn)
* [vocabulary](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#vocabulary-1)
* [_ATN](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#_atn)

### Methods

* [action](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#action)
* [addContextToParseTree](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#addcontexttoparsetree)
* [addErrorListener](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#adderrorlistener)
* [addParseListener](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#addparselistener)
* [compileParseTreePattern](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#compileparsetreepattern)
* [consume](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#consume)
* [dumpDFA](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#dumpdfa)
* [enterLeftFactoredRule](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#enterleftfactoredrule)
* [enterOuterAlt](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#enterouteralt)
* [enterRecursionRule](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#enterrecursionrule)
* [enterRule](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#enterrule)
* [exitRule](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#exitrule)
* [getATNWithBypassAlts](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getatnwithbypassalts)
* [getDFAStrings](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getdfastrings)
* [getErrorHeader](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#geterrorheader)
* [getErrorListenerDispatch](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#geterrorlistenerdispatch)
* [getErrorListeners](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#geterrorlisteners)
* [getExpectedTokens](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getexpectedtokens)
* [getExpectedTokensWithinCurrentRule](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getexpectedtokenswithincurrentrule)
* [getInvokingContext](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getinvokingcontext)
* [getParseListeners](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getparselisteners)
* [getRuleIndex](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getruleindex)
* [getRuleIndexMap](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getruleindexmap)
* [getRuleInvocationStack](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#getruleinvocationstack)
* [getTokenType](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#gettokentype)
* [getTokenTypeMap](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#gettokentypemap)
* [inContext](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#incontext)
* [isExpectedToken](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#isexpectedtoken)
* [item](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#item)
* [key](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#key)
* [match](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#match)
* [matchWildcard](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#matchwildcard)
* [notifyErrorListeners](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#notifyerrorlisteners)
* [pair](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#pair)
* [precpred](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#precpred)
* [pushNewRecursionContext](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#pushnewrecursioncontext)
* [removeErrorListener](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#removeerrorlistener)
* [removeErrorListeners](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#removeerrorlisteners)
* [removeParseListener](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#removeparselistener)
* [removeParseListeners](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#removeparselisteners)
* [reset](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#reset)
* [selectItems](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#selectitems)
* [sempred](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#sempred)
* [setProfile](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#setprofile)
* [triggerEnterRuleEvent](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#triggerenterruleevent)
* [triggerExitRuleEvent](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#triggerexitruleevent)
* [unrollRecursionContexts](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#unrollrecursioncontexts)
* [value](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md#value)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new SelectItemsParser**(input: *`TokenStream`*): [SelectItemsParser](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md)

*Overrides Parser.__constructor*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:60](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L60)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| input | `TokenStream` |

**Returns:** [SelectItemsParser](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemsparser.md)

___

## Properties

<a id="_ctx"></a>

### `<Protected>` _ctx

**● _ctx**: *`ParserRuleContext`*

*Inherited from Parser._ctx*

*Defined in node_modules/antlr4ts/Parser.d.ts:52*

The {@link ParserRuleContext} object for the currently executing rule.

This is always non-null during the parsing process.

___
<a id="_errhandler"></a>

### `<Protected>` _errHandler

**● _errHandler**: *`ANTLRErrorStrategy`*

*Inherited from Parser._errHandler*

*Defined in node_modules/antlr4ts/Parser.d.ts:38*

The error handling strategy for the parser. The default value is a new instance of {@link DefaultErrorStrategy}.
*__see__*: #getErrorHandler

*__see__*: #setErrorHandler

___
<a id="_input"></a>

### `<Protected>` _input

**● _input**: *`TokenStream`*

*Inherited from Parser._input*

*Defined in node_modules/antlr4ts/Parser.d.ts:45*

The input stream.
*__see__*: #getInputStream

*__see__*: #setInputStream

___
<a id="_interp"></a>

### `<Protected>` _interp

**● _interp**: *`ParserATNSimulator`*

*Inherited from Recognizer._interp*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:18*

___
<a id="_parselisteners"></a>

### `<Protected>` _parseListeners

**● _parseListeners**: *`ParseTreeListener`[]*

*Inherited from Parser._parseListeners*

*Defined in node_modules/antlr4ts/Parser.d.ts:74*

The list of {@link ParseTreeListener} listeners registered to receive events during the parse.
*__see__*: #addParseListener

___
<a id="_precedencestack"></a>

### `<Protected>` _precedenceStack

**● _precedenceStack**: *`IntegerStack`*

*Inherited from Parser._precedenceStack*

*Defined in node_modules/antlr4ts/Parser.d.ts:46*

___
<a id="_syntaxerrors"></a>

### `<Protected>` _syntaxErrors

**● _syntaxErrors**: *`number`*

*Inherited from Parser._syntaxErrors*

*Defined in node_modules/antlr4ts/Parser.d.ts:79*

The number of syntax errors reported during parsing. This value is incremented each time {@link #notifyErrorListeners} is called.

___
<a id="atn"></a>

###  atn

**● atn**: *`ATN`*

*Inherited from Recognizer.atn*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:58*

Get the {@link ATN} used by the recognizer for prediction.
*__returns__*: The {@link ATN} used by the recognizer for prediction.

___
<a id="buildparsetree"></a>

###  buildParseTree

**● buildParseTree**: *`boolean`*

*Inherited from Parser.buildParseTree*

*Defined in node_modules/antlr4ts/Parser.d.ts:145*

Track the {@link ParserRuleContext} objects during the parse and hook them up using the {@link ParserRuleContext#children} list so that it forms a parse tree. The {@link ParserRuleContext} returned from the start rule represents the root of the parse tree.

Note that if we are not building parse trees, rule contexts only point upwards. When a rule exits, it returns the context but that gets garbage collected if nobody holds a reference. It points upwards but nobody points at it.

When we build parse trees, we are adding all of these contexts to {@link ParserRuleContext#children} list. Contexts are then not candidates for garbage collection.

___
<a id="context"></a>

###  context

**● context**: *`ParserRuleContext`*

*Inherited from Parser.context*

*Defined in node_modules/antlr4ts/Parser.d.ts:293*

___
<a id="currenttoken"></a>

###  currentToken

**● currentToken**: *`Token`*

*Inherited from Parser.currentToken*

*Defined in node_modules/antlr4ts/Parser.d.ts:245*

Match needs to return the current input symbol, which gets put into the label for the associated token ref; e.g., x=ID.

___
<a id="errorhandler"></a>

###  errorHandler

**● errorHandler**: *`ANTLRErrorStrategy`*

*Inherited from Parser.errorHandler*

*Defined in node_modules/antlr4ts/Parser.d.ts:239*

___
<a id="inputstream"></a>

###  inputStream

**● inputStream**: *`TokenStream`*

*Inherited from Parser.inputStream*

*Overrides Recognizer.inputStream*

*Defined in node_modules/antlr4ts/Parser.d.ts:241*

Set the token stream and reset the parser.

___
<a id="interpreter"></a>

###  interpreter

**● interpreter**: *`ParserATNSimulator`*

*Inherited from Recognizer.interpreter*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:70*

Set the ATN interpreter used by the recognizer for prediction.
*__param__*: The ATN interpreter used by the recognizer for prediction.

___
<a id="ismatchedeof"></a>

###  isMatchedEOF

**● isMatchedEOF**: *`boolean`*

*Inherited from Parser.isMatchedEOF*

*Defined in node_modules/antlr4ts/Parser.d.ts:312*

___
<a id="istrace"></a>

###  isTrace

**● isTrace**: *`boolean`*

*Inherited from Parser.isTrace*

*Defined in node_modules/antlr4ts/Parser.d.ts:350*

During a parse is sometimes useful to listen in on the rule entry and exit events as well as token matches. This is for quick and dirty debugging.

___
<a id="matchedeof"></a>

### `<Protected>` matchedEOF

**● matchedEOF**: *`boolean`*

*Inherited from Parser.matchedEOF*

*Defined in node_modules/antlr4ts/Parser.d.ts:81*

Indicates parser has match()ed EOF token. See {@link #exitRule()}.

___
<a id="numberofsyntaxerrors"></a>

###  numberOfSyntaxErrors

**● numberOfSyntaxErrors**: *`number`*

*Inherited from Parser.numberOfSyntaxErrors*

*Defined in node_modules/antlr4ts/Parser.d.ts:212*

Gets the number of syntax errors reported during parsing. This value is incremented each time {@link #notifyErrorListeners} is called.
*__see__*: #notifyErrorListeners

___
<a id="parseinfo"></a>

###  parseInfo

**● parseInfo**: * `ParseInfo` &#124; `undefined`
*

*Inherited from Parser.parseInfo*

*Overrides Recognizer.parseInfo*

*Defined in node_modules/antlr4ts/Parser.d.ts:338*

___
<a id="precedence"></a>

###  precedence

**● precedence**: *`number`*

*Inherited from Parser.precedence*

*Defined in node_modules/antlr4ts/Parser.d.ts:285*

Get the precedence level for the top-most precedence rule.
*__returns__*: The precedence level for the top-most precedence rule, or -1 if the parser context is not nested within a precedence rule.

___
<a id="rulecontext"></a>

###  ruleContext

**● ruleContext**: *`ParserRuleContext`*

*Inherited from Parser.ruleContext*

*Defined in node_modules/antlr4ts/Parser.d.ts:324*

___
<a id="sourcename"></a>

###  sourceName

**● sourceName**: *`string`*

*Inherited from Parser.sourceName*

*Defined in node_modules/antlr4ts/Parser.d.ts:337*

___
<a id="state"></a>

###  state

**● state**: *`number`*

*Inherited from Recognizer.state*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:97*

Indicate that the recognizer has changed internal state that is consistent with the ATN state passed in. This way we always know where we are in the ATN as the parser goes along. The rule context objects form a stack that lets us see the stack of invoking rules. Combine this and we have complete ATN configuration information.

___
<a id="tokenfactory"></a>

###  tokenFactory

**● tokenFactory**: *`TokenFactory`*

*Inherited from Parser.tokenFactory*

*Defined in node_modules/antlr4ts/Parser.d.ts:213*

___
<a id="eof"></a>

### `<Static>` EOF

**● EOF**: *`number`*

*Inherited from Recognizer.EOF*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:14*

___
<a id="rule_item"></a>

### `<Static>` RULE_item

**● RULE_item**: *`1`* = 1

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:31](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L31)*

___
<a id="rule_key"></a>

### `<Static>` RULE_key

**● RULE_key**: *`4`* = 4

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L34)*

___
<a id="rule_pair"></a>

### `<Static>` RULE_pair

**● RULE_pair**: *`2`* = 2

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:32](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L32)*

___
<a id="rule_selectitems"></a>

### `<Static>` RULE_selectItems

**● RULE_selectItems**: *`0`* = 0

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L30)*

___
<a id="rule_value"></a>

### `<Static>` RULE_value

**● RULE_value**: *`3`* = 3

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:33](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L33)*

___
<a id="string"></a>

### `<Static>` STRING

**● STRING**: *`5`* = 5

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:28](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L28)*

___
<a id="t__0"></a>

### `<Static>` T__0

**● T__0**: *`1`* = 1

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:24](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L24)*

___
<a id="t__1"></a>

### `<Static>` T__1

**● T__1**: *`2`* = 2

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L25)*

___
<a id="t__2"></a>

### `<Static>` T__2

**● T__2**: *`3`* = 3

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:26](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L26)*

___
<a id="t__3"></a>

### `<Static>` T__3

**● T__3**: *`4`* = 4

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:27](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L27)*

___
<a id="vocabulary"></a>

### `<Static>` VOCABULARY

**● VOCABULARY**: *`Vocabulary`* =  new VocabularyImpl(SelectItemsParser._LITERAL_NAMES, SelectItemsParser._SYMBOLIC_NAMES, [])

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:45](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L45)*

___
<a id="ws"></a>

### `<Static>` WS

**● WS**: *`6`* = 6

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L29)*

___
<a id="_literal_names"></a>

### `<Static>``<Private>` _LITERAL_NAMES

**● _LITERAL_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, "'['", "','", "']'", "':'"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:39](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L39)*

___
<a id="_symbolic_names"></a>

### `<Static>``<Private>` _SYMBOLIC_NAMES

**● _SYMBOLIC_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, undefined, undefined, undefined, undefined, "STRING", "WS"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:42](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L42)*

___
<a id="__atn"></a>

### `<Static>` __ATN

**● __ATN**: *`ATN`*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:279](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L279)*

___
<a id="_serializedatn"></a>

### `<Static>` _serializedATN

**● _serializedATN**: *`string`* = 
		"\x03\uAF6F\u8320\u479D\uB75C\u4880\u1605\u191C\uAB37\x03\b)\x04\x02\t"+
		"\x02\x04\x03\t\x03\x04\x04\t\x04\x04\x05\t\x05\x04\x06\t\x06\x03\x02\x03"+
		"\x02\x03\x02\x03\x02\x07\x02\x11\n\x02\f\x02\x0E\x02\x14\v\x02\x03\x02"+
		"\x03\x02\x03\x02\x03\x02\x03\x02\x05\x02\x1B\n\x02\x03\x03\x03\x03\x05"+
		"\x03\x1F\n\x03\x03\x04\x03\x04\x03\x04\x03\x04\x03\x05\x03\x05\x03\x06"+
		"\x03\x06\x03\x06\x02\x02\x02\x07\x02\x02\x04\x02\x06\x02\b\x02\n\x02\x02"+
		"\x02\'\x02\x1A\x03\x02\x02\x02\x04\x1E\x03\x02\x02\x02\x06 \x03\x02\x02"+
		"\x02\b$\x03\x02\x02\x02\n&\x03\x02\x02\x02\f\r\x07\x03\x02\x02\r\x12\x05"+
		"\x04\x03\x02\x0E\x0F\x07\x04\x02\x02\x0F\x11\x05\x04\x03\x02\x10\x0E\x03"+
		"\x02\x02\x02\x11\x14\x03\x02\x02\x02\x12\x10\x03\x02\x02\x02\x12\x13\x03"+
		"\x02\x02\x02\x13\x15\x03\x02\x02\x02\x14\x12\x03\x02\x02\x02\x15\x16\x07"+
		"\x05\x02\x02\x16\x1B\x03\x02\x02\x02\x17\x18\x07\x03\x02\x02\x18\x1B\x07"+
		"\x05\x02\x02\x19\x1B\x05\x04\x03\x02\x1A\f\x03\x02\x02\x02\x1A\x17\x03"+
		"\x02\x02\x02\x1A\x19\x03\x02\x02\x02\x1B\x03\x03\x02\x02\x02\x1C\x1F\x05"+
		"\b\x05\x02\x1D\x1F\x05\x06\x04\x02\x1E\x1C\x03\x02\x02\x02\x1E\x1D\x03"+
		"\x02\x02\x02\x1F\x05\x03\x02\x02\x02 !\x05\n\x06\x02!\"\x07\x06\x02\x02"+
		"\"#\x05\b\x05\x02#\x07\x03\x02\x02\x02$%\x07\x07\x02\x02%\t\x03\x02\x02"+
		"\x02&\'\x07\x07\x02\x02\'\v\x03\x02\x02\x02\x05\x12\x1A\x1E"

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:260](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L260)*

___
<a id="rulenames"></a>

### `<Static>` ruleNames

**● ruleNames**: *`string`[]* =  [
		"selectItems", "item", "pair", "value", "key"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L35)*

___

## Accessors

<a id="grammarfilename"></a>

###  grammarFileName

getgrammarFileName(): `string`

*Overrides Recognizer.grammarFileName*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:54](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L54)*

**Returns:** `string`

___
<a id="rulenames-1"></a>

###  ruleNames

getruleNames(): `string`[]

*Overrides Recognizer.ruleNames*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:57](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L57)*

**Returns:** `string`[]

___
<a id="serializedatn"></a>

###  serializedATN

getserializedATN(): `string`

*Overrides Recognizer.serializedATN*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:60](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L60)*

**Returns:** `string`

___
<a id="vocabulary-1"></a>

###  vocabulary

getvocabulary(): `Vocabulary`

*Overrides Recognizer.vocabulary*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:49](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L49)*

**Returns:** `Vocabulary`

___
<a id="_atn"></a>

### `<Static>` _ATN

get_ATN(): `ATN`

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:280](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L280)*

**Returns:** `ATN`

___

## Methods

<a id="action"></a>

###  action

▸ **action**(_localctx: * `RuleContext` &#124; `undefined`*, ruleIndex: *`number`*, actionIndex: *`number`*): `void`

*Inherited from Recognizer.action*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:89*

**Parameters:**

| Name | Type |
| ------ | ------ |
| _localctx |  `RuleContext` &#124; `undefined`|
| ruleIndex | `number` |
| actionIndex | `number` |

**Returns:** `void`

___
<a id="addcontexttoparsetree"></a>

### `<Protected>` addContextToParseTree

▸ **addContextToParseTree**(): `void`

*Inherited from Parser.addContextToParseTree*

*Defined in node_modules/antlr4ts/Parser.d.ts:270*

**Returns:** `void`

___
<a id="adderrorlistener"></a>

###  addErrorListener

▸ **addErrorListener**(listener: *`ANTLRErrorListener`<`Token`>*): `void`

*Inherited from Recognizer.addErrorListener*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:82*

*__exception__*: NullPointerException if {@code listener} is {@code null}.

**Parameters:**

| Name | Type |
| ------ | ------ |
| listener | `ANTLRErrorListener`<`Token`> |

**Returns:** `void`

___
<a id="addparselistener"></a>

###  addParseListener

▸ **addParseListener**(listener: *`ParseTreeListener`*): `void`

*Inherited from Parser.addParseListener*

*Defined in node_modules/antlr4ts/Parser.d.ts:176*

Registers {@code listener} to receive events during the parsing process.

To support output-preserving grammar transformations (including but not limited to left-recursion removal, automated left-factoring, and optimized code generation), calls to listener methods during the parse may differ substantially from calls made by {@link ParseTreeWalker#DEFAULT} used after the parse is complete. In particular, rule entry and exit events may occur in a different order during the parse than after the parser. In addition, calls to certain rule entry methods may be omitted.

With the following specific exceptions, calls to listener events are _deterministic_, i.e. for identical input the calls to listener methods will be the same.

*   Alterations to the grammar used to generate code may change the behavior of the listener calls.
*   Alterations to the command line options passed to ANTLR 4 when generating the parser may change the behavior of the listener calls.
*   Changing the version of the ANTLR Tool used to generate the parser may change the behavior of the listener calls.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| listener | `ParseTreeListener` |  the listener to add<br><br>@ if {@code} listener is {@code null} |

**Returns:** `void`

___
<a id="compileparsetreepattern"></a>

###  compileParseTreePattern

▸ **compileParseTreePattern**(pattern: *`string`*, patternRuleIndex: *`number`*): `ParseTreePattern`

▸ **compileParseTreePattern**(pattern: *`string`*, patternRuleIndex: *`number`*, lexer?: *`Lexer`*): `ParseTreePattern`

*Inherited from Parser.compileParseTreePattern*

*Defined in node_modules/antlr4ts/Parser.d.ts:233*

The preferred method of getting a tree pattern. For example, here's a sample use:

ParseTree t = parser.expr();
ParseTreePattern p = parser.compileParseTreePattern("<ID>+0", MyParser.RULE\_expr);
ParseTreeMatch m = p.match(t);
String id = m.get("ID");

**Parameters:**

| Name | Type |
| ------ | ------ |
| pattern | `string` |
| patternRuleIndex | `number` |

**Returns:** `ParseTreePattern`

*Inherited from Parser.compileParseTreePattern*

*Defined in node_modules/antlr4ts/Parser.d.ts:238*

The same as {@link #compileParseTreePattern(String, int)} but specify a {@link Lexer} rather than trying to deduce it from this parser.

**Parameters:**

| Name | Type |
| ------ | ------ |
| pattern | `string` |
| patternRuleIndex | `number` |
| `Optional` lexer | `Lexer` |

**Returns:** `ParseTreePattern`

___
<a id="consume"></a>

###  consume

▸ **consume**(): `Token`

*Inherited from Parser.consume*

*Defined in node_modules/antlr4ts/Parser.d.ts:269*

Consume and return the [current symbol](%60currentToken%60).

E.g., given the following input with {@code A} being the current lookahead symbol, this function moves the cursor to {@code B} and returns {@code A}.

 A B
 ^

If the parser is not in error recovery mode, the consumed symbol is added to the parse tree using {@link ParserRuleContext#addChild(Token)}, and {@link ParseTreeListener#visitTerminal} is called on any parse listeners. If the parser _is_ in error recovery mode, the consumed symbol is added to the parse tree using {@link ParserRuleContext#addErrorNode(Token)}, and {@link ParseTreeListener#visitErrorNode} is called on any parse listeners.

**Returns:** `Token`

___
<a id="dumpdfa"></a>

###  dumpDFA

▸ **dumpDFA**(): `void`

*Inherited from Parser.dumpDFA*

*Defined in node_modules/antlr4ts/Parser.d.ts:336*

For debugging and other purposes.

**Returns:** `void`

___
<a id="enterleftfactoredrule"></a>

###  enterLeftFactoredRule

▸ **enterLeftFactoredRule**(localctx: *`ParserRuleContext`*, state: *`number`*, ruleIndex: *`number`*): `void`

*Inherited from Parser.enterLeftFactoredRule*

*Defined in node_modules/antlr4ts/Parser.d.ts:276*

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx | `ParserRuleContext` |
| state | `number` |
| ruleIndex | `number` |

**Returns:** `void`

___
<a id="enterouteralt"></a>

###  enterOuterAlt

▸ **enterOuterAlt**(localctx: *`ParserRuleContext`*, altNum: *`number`*): `void`

*Inherited from Parser.enterOuterAlt*

*Defined in node_modules/antlr4ts/Parser.d.ts:278*

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx | `ParserRuleContext` |
| altNum | `number` |

**Returns:** `void`

___
<a id="enterrecursionrule"></a>

###  enterRecursionRule

▸ **enterRecursionRule**(localctx: *`ParserRuleContext`*, state: *`number`*, ruleIndex: *`number`*, precedence: *`number`*): `void`

*Inherited from Parser.enterRecursionRule*

*Defined in node_modules/antlr4ts/Parser.d.ts:286*

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx | `ParserRuleContext` |
| state | `number` |
| ruleIndex | `number` |
| precedence | `number` |

**Returns:** `void`

___
<a id="enterrule"></a>

###  enterRule

▸ **enterRule**(localctx: *`ParserRuleContext`*, state: *`number`*, ruleIndex: *`number`*): `void`

*Inherited from Parser.enterRule*

*Defined in node_modules/antlr4ts/Parser.d.ts:275*

Always called by generated parsers upon entry to a rule. Access field {@link #\_ctx} get the current context.

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx | `ParserRuleContext` |
| state | `number` |
| ruleIndex | `number` |

**Returns:** `void`

___
<a id="exitrule"></a>

###  exitRule

▸ **exitRule**(): `void`

*Inherited from Parser.exitRule*

*Defined in node_modules/antlr4ts/Parser.d.ts:277*

**Returns:** `void`

___
<a id="getatnwithbypassalts"></a>

###  getATNWithBypassAlts

▸ **getATNWithBypassAlts**(): `ATN`

*Inherited from Parser.getATNWithBypassAlts*

*Defined in node_modules/antlr4ts/Parser.d.ts:221*

The ATN with bypass alternatives is expensive to create so we create it lazily.

@ if the current parser does not implement the `serializedATN` property.

**Returns:** `ATN`

___
<a id="getdfastrings"></a>

###  getDFAStrings

▸ **getDFAStrings**(): `string`[]

*Inherited from Parser.getDFAStrings*

*Defined in node_modules/antlr4ts/Parser.d.ts:334*

For debugging and other purposes.

**Returns:** `string`[]

___
<a id="geterrorheader"></a>

###  getErrorHeader

▸ **getErrorHeader**(e: *`RecognitionException`*): `string`

*Inherited from Recognizer.getErrorHeader*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:78*

What is the error header, normally line/character position information?

**Parameters:**

| Name | Type |
| ------ | ------ |
| e | `RecognitionException` |

**Returns:** `string`

___
<a id="geterrorlistenerdispatch"></a>

###  getErrorListenerDispatch

▸ **getErrorListenerDispatch**(): `ParserErrorListener`

*Inherited from Parser.getErrorListenerDispatch*

*Overrides Recognizer.getErrorListenerDispatch*

*Defined in node_modules/antlr4ts/Parser.d.ts:295*

**Returns:** `ParserErrorListener`

___
<a id="geterrorlisteners"></a>

###  getErrorListeners

▸ **getErrorListeners**(): `ANTLRErrorListener`<`Token`>[]

*Inherited from Recognizer.getErrorListeners*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:85*

**Returns:** `ANTLRErrorListener`<`Token`>[]

___
<a id="getexpectedtokens"></a>

###  getExpectedTokens

▸ **getExpectedTokens**(): `IntervalSet`

*Inherited from Parser.getExpectedTokens*

*Defined in node_modules/antlr4ts/Parser.d.ts:320*

Computes the set of input symbols which could follow the current parser state and context, as given by {@link #getState} and {@link #getContext}, respectively.
*__see__*: ATN#getExpectedTokens(int, RuleContext)

**Returns:** `IntervalSet`

___
<a id="getexpectedtokenswithincurrentrule"></a>

###  getExpectedTokensWithinCurrentRule

▸ **getExpectedTokensWithinCurrentRule**(): `IntervalSet`

*Inherited from Parser.getExpectedTokensWithinCurrentRule*

*Defined in node_modules/antlr4ts/Parser.d.ts:321*

**Returns:** `IntervalSet`

___
<a id="getinvokingcontext"></a>

###  getInvokingContext

▸ **getInvokingContext**(ruleIndex: *`number`*):  `ParserRuleContext` &#124; `undefined`

*Inherited from Parser.getInvokingContext*

*Defined in node_modules/antlr4ts/Parser.d.ts:292*

**Parameters:**

| Name | Type |
| ------ | ------ |
| ruleIndex | `number` |

**Returns:**  `ParserRuleContext` &#124; `undefined`

___
<a id="getparselisteners"></a>

###  getParseListeners

▸ **getParseListeners**(): `ParseTreeListener`[]

*Inherited from Parser.getParseListeners*

*Defined in node_modules/antlr4ts/Parser.d.ts:146*

**Returns:** `ParseTreeListener`[]

___
<a id="getruleindex"></a>

###  getRuleIndex

▸ **getRuleIndex**(ruleName: *`string`*): `number`

*Inherited from Parser.getRuleIndex*

*Defined in node_modules/antlr4ts/Parser.d.ts:323*

Get a rule's index (i.e., {@code RULE\_ruleName} field) or -1 if not found.

**Parameters:**

| Name | Type |
| ------ | ------ |
| ruleName | `string` |

**Returns:** `number`

___
<a id="getruleindexmap"></a>

###  getRuleIndexMap

▸ **getRuleIndexMap**(): `ReadonlyMap`<`string`, `number`>

*Inherited from Recognizer.getRuleIndexMap*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:39*

Get a map from rule names to rule indexes.

Used for XPath and tree pattern compilation.

**Returns:** `ReadonlyMap`<`string`, `number`>

___
<a id="getruleinvocationstack"></a>

###  getRuleInvocationStack

▸ **getRuleInvocationStack**(ctx?: *`RuleContext`*): `string`[]

*Inherited from Parser.getRuleInvocationStack*

*Defined in node_modules/antlr4ts/Parser.d.ts:332*

Return List<String> of the rule names in your parser instance leading up to a call to the current rule. You could override if you want more details such as the file/line info of where in the ATN a rule is invoked.

This is very useful for error messages.

**Parameters:**

| Name | Type |
| ------ | ------ |
| `Optional` ctx | `RuleContext` |

**Returns:** `string`[]

___
<a id="gettokentype"></a>

###  getTokenType

▸ **getTokenType**(tokenName: *`string`*): `number`

*Inherited from Recognizer.getTokenType*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:40*

**Parameters:**

| Name | Type |
| ------ | ------ |
| tokenName | `string` |

**Returns:** `number`

___
<a id="gettokentypemap"></a>

###  getTokenTypeMap

▸ **getTokenTypeMap**(): `ReadonlyMap`<`string`, `number`>

*Inherited from Recognizer.getTokenTypeMap*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:33*

Get a map from token names to token types.

Used for XPath and tree pattern compilation.

**Returns:** `ReadonlyMap`<`string`, `number`>

___
<a id="incontext"></a>

###  inContext

▸ **inContext**(context: *`string`*): `boolean`

*Inherited from Parser.inContext*

*Defined in node_modules/antlr4ts/Parser.d.ts:296*

**Parameters:**

| Name | Type |
| ------ | ------ |
| context | `string` |

**Returns:** `boolean`

___
<a id="isexpectedtoken"></a>

###  isExpectedToken

▸ **isExpectedToken**(symbol: *`number`*): `boolean`

*Inherited from Parser.isExpectedToken*

*Defined in node_modules/antlr4ts/Parser.d.ts:311*

Checks whether or not {@code symbol} can follow the current state in the ATN. The behavior of this method is equivalent to the following, but is implemented such that the complete context-sensitive follow set does not need to be explicitly constructed.

return getExpectedTokens().contains(symbol);

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| symbol | `number` |  the symbol type to check |

**Returns:** `boolean`
if {@code symbol} can follow the current state in
the ATN, otherwise {@code false}.

___
<a id="item"></a>

###  item

▸ **item**(): [ItemContext](_src_classes_modelitems_selectitems_selectitemsparser_.itemcontext.md)

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:139](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L139)*

**Returns:** [ItemContext](_src_classes_modelitems_selectitems_selectitemsparser_.itemcontext.md)

___
<a id="key"></a>

###  key

▸ **key**(): [KeyContext](_src_classes_modelitems_selectitems_selectitemsparser_.keycontext.md)

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:235](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L235)*

**Returns:** [KeyContext](_src_classes_modelitems_selectitems_selectitemsparser_.keycontext.md)

___
<a id="match"></a>

###  match

▸ **match**(ttype: *`number`*): `Token`

*Inherited from Parser.match*

*Defined in node_modules/antlr4ts/Parser.d.ts:104*

Match current input symbol against {@code ttype}. If the symbol type matches, {@link ANTLRErrorStrategy#reportMatch} and {@link #consume} are called to complete the match process.

If the symbol type does not match, {@link ANTLRErrorStrategy#recoverInline} is called on the current error strategy to attempt recovery. If {@link #getBuildParseTree} is {@code true} and the token index of the symbol returned by {@link ANTLRErrorStrategy#recoverInline} is -1, the symbol is added to the parse tree by calling {@link ParserRuleContext#addErrorNode}.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| ttype | `number` |  the token type to match |

**Returns:** `Token`
the matched symbol
@ if the current input symbol did not match
{@code ttype} and the error strategy could not recover from the
mismatched symbol

___
<a id="matchwildcard"></a>

###  matchWildcard

▸ **matchWildcard**(): `Token`

*Inherited from Parser.matchWildcard*

*Defined in node_modules/antlr4ts/Parser.d.ts:122*

Match current input symbol as a wildcard. If the symbol type matches (i.e. has a value greater than 0), {@link ANTLRErrorStrategy#reportMatch} and {@link #consume} are called to complete the match process.

If the symbol type does not match, {@link ANTLRErrorStrategy#recoverInline} is called on the current error strategy to attempt recovery. If {@link #getBuildParseTree} is {@code true} and the token index of the symbol returned by {@link ANTLRErrorStrategy#recoverInline} is -1, the symbol is added to the parse tree by calling {@link ParserRuleContext#addErrorNode}.

**Returns:** `Token`
the matched symbol
@ if the current input symbol did not match
a wildcard and the error strategy could not recover from the mismatched
symbol

___
<a id="notifyerrorlisteners"></a>

###  notifyErrorListeners

▸ **notifyErrorListeners**(msg: *`string`*): `void`

▸ **notifyErrorListeners**(msg: *`string`*, offendingToken: * `Token` &#124; `null`*, e: * `RecognitionException` &#124; `undefined`*): `void`

*Inherited from Parser.notifyErrorListeners*

*Defined in node_modules/antlr4ts/Parser.d.ts:246*

**Parameters:**

| Name | Type |
| ------ | ------ |
| msg | `string` |

**Returns:** `void`

*Inherited from Parser.notifyErrorListeners*

*Defined in node_modules/antlr4ts/Parser.d.ts:247*

**Parameters:**

| Name | Type |
| ------ | ------ |
| msg | `string` |
| offendingToken |  `Token` &#124; `null`|
| e |  `RecognitionException` &#124; `undefined`|

**Returns:** `void`

___
<a id="pair"></a>

###  pair

▸ **pair**(): [PairContext](_src_classes_modelitems_selectitems_selectitemsparser_.paircontext.md)

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:179](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L179)*

**Returns:** [PairContext](_src_classes_modelitems_selectitems_selectitemsparser_.paircontext.md)

___
<a id="precpred"></a>

###  precpred

▸ **precpred**(localctx: *`RuleContext`*, precedence: *`number`*): `boolean`

*Inherited from Parser.precpred*

*Overrides Recognizer.precpred*

*Defined in node_modules/antlr4ts/Parser.d.ts:294*

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx | `RuleContext` |
| precedence | `number` |

**Returns:** `boolean`

___
<a id="pushnewrecursioncontext"></a>

###  pushNewRecursionContext

▸ **pushNewRecursionContext**(localctx: *`ParserRuleContext`*, state: *`number`*, ruleIndex: *`number`*): `void`

*Inherited from Parser.pushNewRecursionContext*

*Defined in node_modules/antlr4ts/Parser.d.ts:290*

Like {@link #enterRule} but for recursive rules. Make the current context the child of the incoming localctx.

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx | `ParserRuleContext` |
| state | `number` |
| ruleIndex | `number` |

**Returns:** `void`

___
<a id="removeerrorlistener"></a>

###  removeErrorListener

▸ **removeErrorListener**(listener: *`ANTLRErrorListener`<`Token`>*): `void`

*Inherited from Recognizer.removeErrorListener*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:83*

**Parameters:**

| Name | Type |
| ------ | ------ |
| listener | `ANTLRErrorListener`<`Token`> |

**Returns:** `void`

___
<a id="removeerrorlisteners"></a>

###  removeErrorListeners

▸ **removeErrorListeners**(): `void`

*Inherited from Recognizer.removeErrorListeners*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:84*

**Returns:** `void`

___
<a id="removeparselistener"></a>

###  removeParseListener

▸ **removeParseListener**(listener: *`ParseTreeListener`*): `void`

*Inherited from Parser.removeParseListener*

*Defined in node_modules/antlr4ts/Parser.d.ts:187*

Remove {@code listener} from the list of parse listeners.

If {@code listener} is {@code null} or has not been added as a parse listener, this method does nothing.
*__see__*: #addParseListener

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| listener | `ParseTreeListener` |  the listener to remove |

**Returns:** `void`

___
<a id="removeparselisteners"></a>

###  removeParseListeners

▸ **removeParseListeners**(): `void`

*Inherited from Parser.removeParseListeners*

*Defined in node_modules/antlr4ts/Parser.d.ts:193*

Remove all parse listeners.
*__see__*: #addParseListener

**Returns:** `void`

___
<a id="reset"></a>

###  reset

▸ **reset**(): `void`

▸ **reset**(resetInput: *`boolean`*): `void`

*Inherited from Parser.reset*

*Defined in node_modules/antlr4ts/Parser.d.ts:84*

reset the parser's state

**Returns:** `void`

*Inherited from Parser.reset*

*Defined in node_modules/antlr4ts/Parser.d.ts:85*

**Parameters:**

| Name | Type |
| ------ | ------ |
| resetInput | `boolean` |

**Returns:** `void`

___
<a id="selectitems"></a>

###  selectItems

▸ **selectItems**(): [SelectItemsContext](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemscontext.md)

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:68](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L68)*

**Returns:** [SelectItemsContext](_src_classes_modelitems_selectitems_selectitemsparser_.selectitemscontext.md)

___
<a id="sempred"></a>

###  sempred

▸ **sempred**(_localctx: * `RuleContext` &#124; `undefined`*, ruleIndex: *`number`*, actionIndex: *`number`*): `boolean`

*Inherited from Recognizer.sempred*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:87*

**Parameters:**

| Name | Type |
| ------ | ------ |
| _localctx |  `RuleContext` &#124; `undefined`|
| ruleIndex | `number` |
| actionIndex | `number` |

**Returns:** `boolean`

___
<a id="setprofile"></a>

###  setProfile

▸ **setProfile**(profile: *`boolean`*): `void`

*Inherited from Parser.setProfile*

*Defined in node_modules/antlr4ts/Parser.d.ts:342*

*__since__*: 4.3

**Parameters:**

| Name | Type |
| ------ | ------ |
| profile | `boolean` |

**Returns:** `void`

___
<a id="triggerenterruleevent"></a>

### `<Protected>` triggerEnterRuleEvent

▸ **triggerEnterRuleEvent**(): `void`

*Inherited from Parser.triggerEnterRuleEvent*

*Defined in node_modules/antlr4ts/Parser.d.ts:199*

Notify any parse listeners of an enter rule event.
*__see__*: #addParseListener

**Returns:** `void`

___
<a id="triggerexitruleevent"></a>

### `<Protected>` triggerExitRuleEvent

▸ **triggerExitRuleEvent**(): `void`

*Inherited from Parser.triggerExitRuleEvent*

*Defined in node_modules/antlr4ts/Parser.d.ts:205*

Notify any parse listeners of an exit rule event.
*__see__*: #addParseListener

**Returns:** `void`

___
<a id="unrollrecursioncontexts"></a>

###  unrollRecursionContexts

▸ **unrollRecursionContexts**(_parentctx: *`ParserRuleContext`*): `void`

*Inherited from Parser.unrollRecursionContexts*

*Defined in node_modules/antlr4ts/Parser.d.ts:291*

**Parameters:**

| Name | Type |
| ------ | ------ |
| _parentctx | `ParserRuleContext` |

**Returns:** `void`

___
<a id="value"></a>

###  value

▸ **value**(): [ValueContext](_src_classes_modelitems_selectitems_selectitemsparser_.valuecontext.md)

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsParser.ts:209](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsParser.ts#L209)*

**Returns:** [ValueContext](_src_classes_modelitems_selectitems_selectitemsparser_.valuecontext.md)

___

