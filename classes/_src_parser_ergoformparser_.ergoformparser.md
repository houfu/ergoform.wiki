[ergoform](../README.md) > ["src/parser/ErgoFormParser"](../modules/_src_parser_ergoformparser_.md) > [ErgoFormParser](../classes/_src_parser_ergoformparser_.ergoformparser.md)

# Class: ErgoFormParser

## Hierarchy

 `Parser`

**↳ ErgoFormParser**

## Index

### Constructors

* [constructor](_src_parser_ergoformparser_.ergoformparser.md#constructor)

### Properties

* [_ctx](_src_parser_ergoformparser_.ergoformparser.md#_ctx)
* [_errHandler](_src_parser_ergoformparser_.ergoformparser.md#_errhandler)
* [_input](_src_parser_ergoformparser_.ergoformparser.md#_input)
* [_interp](_src_parser_ergoformparser_.ergoformparser.md#_interp)
* [_parseListeners](_src_parser_ergoformparser_.ergoformparser.md#_parselisteners)
* [_precedenceStack](_src_parser_ergoformparser_.ergoformparser.md#_precedencestack)
* [_syntaxErrors](_src_parser_ergoformparser_.ergoformparser.md#_syntaxerrors)
* [atn](_src_parser_ergoformparser_.ergoformparser.md#atn)
* [buildParseTree](_src_parser_ergoformparser_.ergoformparser.md#buildparsetree)
* [context](_src_parser_ergoformparser_.ergoformparser.md#context)
* [currentToken](_src_parser_ergoformparser_.ergoformparser.md#currenttoken)
* [errorHandler](_src_parser_ergoformparser_.ergoformparser.md#errorhandler)
* [inputStream](_src_parser_ergoformparser_.ergoformparser.md#inputstream)
* [interpreter](_src_parser_ergoformparser_.ergoformparser.md#interpreter)
* [isMatchedEOF](_src_parser_ergoformparser_.ergoformparser.md#ismatchedeof)
* [isTrace](_src_parser_ergoformparser_.ergoformparser.md#istrace)
* [matchedEOF](_src_parser_ergoformparser_.ergoformparser.md#matchedeof)
* [numberOfSyntaxErrors](_src_parser_ergoformparser_.ergoformparser.md#numberofsyntaxerrors)
* [parseInfo](_src_parser_ergoformparser_.ergoformparser.md#parseinfo)
* [precedence](_src_parser_ergoformparser_.ergoformparser.md#precedence)
* [ruleContext](_src_parser_ergoformparser_.ergoformparser.md#rulecontext)
* [sourceName](_src_parser_ergoformparser_.ergoformparser.md#sourcename)
* [state](_src_parser_ergoformparser_.ergoformparser.md#state)
* [tokenFactory](_src_parser_ergoformparser_.ergoformparser.md#tokenfactory)
* [COLON](_src_parser_ergoformparser_.ergoformparser.md#colon)
* [EOF](_src_parser_ergoformparser_.ergoformparser.md#eof)
* [NUMBER](_src_parser_ergoformparser_.ergoformparser.md#number)
* [RULE_array](_src_parser_ergoformparser_.ergoformparser.md#rule_array)
* [RULE_ergoForm](_src_parser_ergoformparser_.ergoformparser.md#rule_ergoform)
* [RULE_expressValue](_src_parser_ergoformparser_.ergoformparser.md#rule_expressvalue)
* [RULE_item](_src_parser_ergoformparser_.ergoformparser.md#rule_item)
* [RULE_itemExpress](_src_parser_ergoformparser_.ergoformparser.md#rule_itemexpress)
* [RULE_itemFull](_src_parser_ergoformparser_.ergoformparser.md#rule_itemfull)
* [RULE_itemRow](_src_parser_ergoformparser_.ergoformparser.md#rule_itemrow)
* [RULE_itemRows](_src_parser_ergoformparser_.ergoformparser.md#rule_itemrows)
* [RULE_itemType](_src_parser_ergoformparser_.ergoformparser.md#rule_itemtype)
* [RULE_items](_src_parser_ergoformparser_.ergoformparser.md#rule_items)
* [RULE_key](_src_parser_ergoformparser_.ergoformparser.md#rule_key)
* [RULE_obj](_src_parser_ergoformparser_.ergoformparser.md#rule_obj)
* [RULE_pair](_src_parser_ergoformparser_.ergoformparser.md#rule_pair)
* [RULE_value](_src_parser_ergoformparser_.ergoformparser.md#rule_value)
* [STRING](_src_parser_ergoformparser_.ergoformparser.md#string)
* [T__0](_src_parser_ergoformparser_.ergoformparser.md#t__0)
* [T__1](_src_parser_ergoformparser_.ergoformparser.md#t__1)
* [T__2](_src_parser_ergoformparser_.ergoformparser.md#t__2)
* [T__3](_src_parser_ergoformparser_.ergoformparser.md#t__3)
* [T__4](_src_parser_ergoformparser_.ergoformparser.md#t__4)
* [T__5](_src_parser_ergoformparser_.ergoformparser.md#t__5)
* [T__6](_src_parser_ergoformparser_.ergoformparser.md#t__6)
* [VOCABULARY](_src_parser_ergoformparser_.ergoformparser.md#vocabulary)
* [WS](_src_parser_ergoformparser_.ergoformparser.md#ws)
* [_LITERAL_NAMES](_src_parser_ergoformparser_.ergoformparser.md#_literal_names)
* [_SYMBOLIC_NAMES](_src_parser_ergoformparser_.ergoformparser.md#_symbolic_names)
* [__ATN](_src_parser_ergoformparser_.ergoformparser.md#__atn)
* [_serializedATN](_src_parser_ergoformparser_.ergoformparser.md#_serializedatn)
* [ruleNames](_src_parser_ergoformparser_.ergoformparser.md#rulenames)

### Accessors

* [grammarFileName](_src_parser_ergoformparser_.ergoformparser.md#grammarfilename)
* [ruleNames](_src_parser_ergoformparser_.ergoformparser.md#rulenames-1)
* [serializedATN](_src_parser_ergoformparser_.ergoformparser.md#serializedatn)
* [vocabulary](_src_parser_ergoformparser_.ergoformparser.md#vocabulary-1)
* [_ATN](_src_parser_ergoformparser_.ergoformparser.md#_atn)

### Methods

* [action](_src_parser_ergoformparser_.ergoformparser.md#action)
* [addContextToParseTree](_src_parser_ergoformparser_.ergoformparser.md#addcontexttoparsetree)
* [addErrorListener](_src_parser_ergoformparser_.ergoformparser.md#adderrorlistener)
* [addParseListener](_src_parser_ergoformparser_.ergoformparser.md#addparselistener)
* [array](_src_parser_ergoformparser_.ergoformparser.md#array)
* [compileParseTreePattern](_src_parser_ergoformparser_.ergoformparser.md#compileparsetreepattern)
* [consume](_src_parser_ergoformparser_.ergoformparser.md#consume)
* [dumpDFA](_src_parser_ergoformparser_.ergoformparser.md#dumpdfa)
* [enterLeftFactoredRule](_src_parser_ergoformparser_.ergoformparser.md#enterleftfactoredrule)
* [enterOuterAlt](_src_parser_ergoformparser_.ergoformparser.md#enterouteralt)
* [enterRecursionRule](_src_parser_ergoformparser_.ergoformparser.md#enterrecursionrule)
* [enterRule](_src_parser_ergoformparser_.ergoformparser.md#enterrule)
* [ergoForm](_src_parser_ergoformparser_.ergoformparser.md#ergoform)
* [exitRule](_src_parser_ergoformparser_.ergoformparser.md#exitrule)
* [expressValue](_src_parser_ergoformparser_.ergoformparser.md#expressvalue)
* [getATNWithBypassAlts](_src_parser_ergoformparser_.ergoformparser.md#getatnwithbypassalts)
* [getDFAStrings](_src_parser_ergoformparser_.ergoformparser.md#getdfastrings)
* [getErrorHeader](_src_parser_ergoformparser_.ergoformparser.md#geterrorheader)
* [getErrorListenerDispatch](_src_parser_ergoformparser_.ergoformparser.md#geterrorlistenerdispatch)
* [getErrorListeners](_src_parser_ergoformparser_.ergoformparser.md#geterrorlisteners)
* [getExpectedTokens](_src_parser_ergoformparser_.ergoformparser.md#getexpectedtokens)
* [getExpectedTokensWithinCurrentRule](_src_parser_ergoformparser_.ergoformparser.md#getexpectedtokenswithincurrentrule)
* [getInvokingContext](_src_parser_ergoformparser_.ergoformparser.md#getinvokingcontext)
* [getParseListeners](_src_parser_ergoformparser_.ergoformparser.md#getparselisteners)
* [getRuleIndex](_src_parser_ergoformparser_.ergoformparser.md#getruleindex)
* [getRuleIndexMap](_src_parser_ergoformparser_.ergoformparser.md#getruleindexmap)
* [getRuleInvocationStack](_src_parser_ergoformparser_.ergoformparser.md#getruleinvocationstack)
* [getTokenType](_src_parser_ergoformparser_.ergoformparser.md#gettokentype)
* [getTokenTypeMap](_src_parser_ergoformparser_.ergoformparser.md#gettokentypemap)
* [inContext](_src_parser_ergoformparser_.ergoformparser.md#incontext)
* [isExpectedToken](_src_parser_ergoformparser_.ergoformparser.md#isexpectedtoken)
* [item](_src_parser_ergoformparser_.ergoformparser.md#item)
* [itemExpress](_src_parser_ergoformparser_.ergoformparser.md#itemexpress)
* [itemFull](_src_parser_ergoformparser_.ergoformparser.md#itemfull)
* [itemRow](_src_parser_ergoformparser_.ergoformparser.md#itemrow)
* [itemRows](_src_parser_ergoformparser_.ergoformparser.md#itemrows)
* [itemType](_src_parser_ergoformparser_.ergoformparser.md#itemtype)
* [items](_src_parser_ergoformparser_.ergoformparser.md#items)
* [key](_src_parser_ergoformparser_.ergoformparser.md#key)
* [match](_src_parser_ergoformparser_.ergoformparser.md#match)
* [matchWildcard](_src_parser_ergoformparser_.ergoformparser.md#matchwildcard)
* [notifyErrorListeners](_src_parser_ergoformparser_.ergoformparser.md#notifyerrorlisteners)
* [obj](_src_parser_ergoformparser_.ergoformparser.md#obj)
* [pair](_src_parser_ergoformparser_.ergoformparser.md#pair)
* [precpred](_src_parser_ergoformparser_.ergoformparser.md#precpred)
* [pushNewRecursionContext](_src_parser_ergoformparser_.ergoformparser.md#pushnewrecursioncontext)
* [removeErrorListener](_src_parser_ergoformparser_.ergoformparser.md#removeerrorlistener)
* [removeErrorListeners](_src_parser_ergoformparser_.ergoformparser.md#removeerrorlisteners)
* [removeParseListener](_src_parser_ergoformparser_.ergoformparser.md#removeparselistener)
* [removeParseListeners](_src_parser_ergoformparser_.ergoformparser.md#removeparselisteners)
* [reset](_src_parser_ergoformparser_.ergoformparser.md#reset)
* [sempred](_src_parser_ergoformparser_.ergoformparser.md#sempred)
* [setProfile](_src_parser_ergoformparser_.ergoformparser.md#setprofile)
* [triggerEnterRuleEvent](_src_parser_ergoformparser_.ergoformparser.md#triggerenterruleevent)
* [triggerExitRuleEvent](_src_parser_ergoformparser_.ergoformparser.md#triggerexitruleevent)
* [unrollRecursionContexts](_src_parser_ergoformparser_.ergoformparser.md#unrollrecursioncontexts)
* [value](_src_parser_ergoformparser_.ergoformparser.md#value)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ErgoFormParser**(input: *`TokenStream`*): [ErgoFormParser](_src_parser_ergoformparser_.ergoformparser.md)

*Overrides Parser.__constructor*

*Defined in [src/parser/ErgoFormParser.ts:78](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L78)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| input | `TokenStream` |

**Returns:** [ErgoFormParser](_src_parser_ergoformparser_.ergoformparser.md)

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
<a id="colon"></a>

### `<Static>` COLON

**● COLON**: *`8`* = 8

*Defined in [src/parser/ErgoFormParser.ts:33](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L33)*

___
<a id="eof"></a>

### `<Static>` EOF

**● EOF**: *`number`*

*Inherited from Recognizer.EOF*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:14*

___
<a id="number"></a>

### `<Static>` NUMBER

**● NUMBER**: *`10`* = 10

*Defined in [src/parser/ErgoFormParser.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L35)*

___
<a id="rule_array"></a>

### `<Static>` RULE_array

**● RULE_array**: *`8`* = 8

*Defined in [src/parser/ErgoFormParser.ts:45](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L45)*

___
<a id="rule_ergoform"></a>

### `<Static>` RULE_ergoForm

**● RULE_ergoForm**: *`0`* = 0

*Defined in [src/parser/ErgoFormParser.ts:37](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L37)*

___
<a id="rule_expressvalue"></a>

### `<Static>` RULE_expressValue

**● RULE_expressValue**: *`13`* = 13

*Defined in [src/parser/ErgoFormParser.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L50)*

___
<a id="rule_item"></a>

### `<Static>` RULE_item

**● RULE_item**: *`4`* = 4

*Defined in [src/parser/ErgoFormParser.ts:41](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L41)*

___
<a id="rule_itemexpress"></a>

### `<Static>` RULE_itemExpress

**● RULE_itemExpress**: *`11`* = 11

*Defined in [src/parser/ErgoFormParser.ts:48](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L48)*

___
<a id="rule_itemfull"></a>

### `<Static>` RULE_itemFull

**● RULE_itemFull**: *`5`* = 5

*Defined in [src/parser/ErgoFormParser.ts:42](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L42)*

___
<a id="rule_itemrow"></a>

### `<Static>` RULE_itemRow

**● RULE_itemRow**: *`3`* = 3

*Defined in [src/parser/ErgoFormParser.ts:40](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L40)*

___
<a id="rule_itemrows"></a>

### `<Static>` RULE_itemRows

**● RULE_itemRows**: *`2`* = 2

*Defined in [src/parser/ErgoFormParser.ts:39](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L39)*

___
<a id="rule_itemtype"></a>

### `<Static>` RULE_itemType

**● RULE_itemType**: *`12`* = 12

*Defined in [src/parser/ErgoFormParser.ts:49](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L49)*

___
<a id="rule_items"></a>

### `<Static>` RULE_items

**● RULE_items**: *`1`* = 1

*Defined in [src/parser/ErgoFormParser.ts:38](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L38)*

___
<a id="rule_key"></a>

### `<Static>` RULE_key

**● RULE_key**: *`9`* = 9

*Defined in [src/parser/ErgoFormParser.ts:46](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L46)*

___
<a id="rule_obj"></a>

### `<Static>` RULE_obj

**● RULE_obj**: *`6`* = 6

*Defined in [src/parser/ErgoFormParser.ts:43](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L43)*

___
<a id="rule_pair"></a>

### `<Static>` RULE_pair

**● RULE_pair**: *`7`* = 7

*Defined in [src/parser/ErgoFormParser.ts:44](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L44)*

___
<a id="rule_value"></a>

### `<Static>` RULE_value

**● RULE_value**: *`10`* = 10

*Defined in [src/parser/ErgoFormParser.ts:47](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L47)*

___
<a id="string"></a>

### `<Static>` STRING

**● STRING**: *`9`* = 9

*Defined in [src/parser/ErgoFormParser.ts:34](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L34)*

___
<a id="t__0"></a>

### `<Static>` T__0

**● T__0**: *`1`* = 1

*Defined in [src/parser/ErgoFormParser.ts:26](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L26)*

___
<a id="t__1"></a>

### `<Static>` T__1

**● T__1**: *`2`* = 2

*Defined in [src/parser/ErgoFormParser.ts:27](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L27)*

___
<a id="t__2"></a>

### `<Static>` T__2

**● T__2**: *`3`* = 3

*Defined in [src/parser/ErgoFormParser.ts:28](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L28)*

___
<a id="t__3"></a>

### `<Static>` T__3

**● T__3**: *`4`* = 4

*Defined in [src/parser/ErgoFormParser.ts:29](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L29)*

___
<a id="t__4"></a>

### `<Static>` T__4

**● T__4**: *`5`* = 5

*Defined in [src/parser/ErgoFormParser.ts:30](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L30)*

___
<a id="t__5"></a>

### `<Static>` T__5

**● T__5**: *`6`* = 6

*Defined in [src/parser/ErgoFormParser.ts:31](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L31)*

___
<a id="t__6"></a>

### `<Static>` T__6

**● T__6**: *`7`* = 7

*Defined in [src/parser/ErgoFormParser.ts:32](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L32)*

___
<a id="vocabulary"></a>

### `<Static>` VOCABULARY

**● VOCABULARY**: *`Vocabulary`* =  new VocabularyImpl(ErgoFormParser._LITERAL_NAMES, ErgoFormParser._SYMBOLIC_NAMES, [])

*Defined in [src/parser/ErgoFormParser.ts:63](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L63)*

___
<a id="ws"></a>

### `<Static>` WS

**● WS**: *`11`* = 11

*Defined in [src/parser/ErgoFormParser.ts:36](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L36)*

___
<a id="_literal_names"></a>

### `<Static>``<Private>` _LITERAL_NAMES

**● _LITERAL_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, "'['", "','", "']'", "'\r'", "'\n'", "'{'", "'}'", "':'"
	]

*Defined in [src/parser/ErgoFormParser.ts:56](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L56)*

___
<a id="_symbolic_names"></a>

### `<Static>``<Private>` _SYMBOLIC_NAMES

**● _SYMBOLIC_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, undefined, undefined, undefined, undefined, undefined, undefined, 
		undefined, "COLON", "STRING", "NUMBER", "WS"
	]

*Defined in [src/parser/ErgoFormParser.ts:59](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L59)*

___
<a id="__atn"></a>

### `<Static>` __ATN

**● __ATN**: *`ATN`*

*Defined in [src/parser/ErgoFormParser.ts:669](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L669)*

___
<a id="_serializedatn"></a>

### `<Static>` _serializedATN

**● _serializedATN**: *`string`* = 
		"\x03\uAF6F\u8320\u479D\uB75C\u4880\u1605\u191C\uAB37\x03\rp\x04\x02\t"+
		"\x02\x04\x03\t\x03\x04\x04\t\x04\x04\x05\t\x05\x04\x06\t\x06\x04\x07\t"+
		"\x07\x04\b\t\b\x04\t\t\t\x04\n\t\n\x04\v\t\v\x04\f\t\f\x04\r\t\r\x04\x0E"+
		"\t\x0E\x04\x0F\t\x0F\x03\x02\x03\x02\x05\x02!\n\x02\x03\x03\x03\x03\x03"+
		"\x03\x03\x03\x07\x03\'\n\x03\f\x03\x0E\x03*\v\x03\x03\x03\x03\x03\x03"+
		"\x03\x03\x03\x05\x030\n\x03\x03\x04\x06\x043\n\x04\r\x04\x0E\x044\x03"+
		"\x05\x03\x05\x03\x05\x03\x06\x03\x06\x05\x06<\n\x06\x03\x07\x03\x07\x03"+
		"\x07\x03\x07\x03\b\x03\b\x03\b\x03\b\x07\bF\n\b\f\b\x0E\bI\v\b\x03\b\x03"+
		"\b\x03\b\x03\b\x05\bO\n\b\x03\t\x03\t\x03\t\x03\t\x03\n\x03\n\x03\n\x03"+
		"\n\x07\nY\n\n\f\n\x0E\n\\\v\n\x03\n\x03\n\x03\n\x03\n\x05\nb\n\n\x03\v"+
		"\x03\v\x03\f\x03\f\x03\r\x03\r\x03\r\x03\r\x03\x0E\x03\x0E\x03\x0F\x03"+
		"\x0F\x03\x0F\x02\x02\x02\x10\x02\x02\x04\x02\x06\x02\b\x02\n\x02\f\x02"+
		"\x0E\x02\x10\x02\x12\x02\x14\x02\x16\x02\x18\x02\x1A\x02\x1C\x02\x02\x03"+
		"\x03\x02\x06\x07j\x02 \x03\x02\x02\x02\x04/\x03\x02\x02\x02\x062\x03\x02"+
		"\x02\x02\b6\x03\x02\x02\x02\n;\x03\x02\x02\x02\f=\x03\x02\x02\x02\x0E"+
		"N\x03\x02\x02\x02\x10P\x03\x02\x02\x02\x12a\x03\x02\x02\x02\x14c\x03\x02"+
		"\x02\x02\x16e\x03\x02\x02\x02\x18g\x03\x02\x02\x02\x1Ak\x03\x02\x02\x02"+
		"\x1Cm\x03\x02\x02\x02\x1E!\x05\x04\x03\x02\x1F!\x05\x06\x04\x02 \x1E\x03"+
		"\x02\x02\x02 \x1F\x03\x02\x02\x02!\x03\x03\x02\x02\x02\"#\x07\x03\x02"+
		"\x02#(\x05\n\x06\x02$%\x07\x04\x02\x02%\'\x05\n\x06\x02&$\x03\x02\x02"+
		"\x02\'*\x03\x02\x02\x02(&\x03\x02\x02\x02()\x03\x02\x02\x02)+\x03\x02"+
		"\x02\x02*(\x03\x02\x02\x02+,\x07\x05\x02\x02,0\x03\x02\x02\x02-.\x07\x03"+
		"\x02\x02.0\x07\x05\x02\x02/\"\x03\x02\x02\x02/-\x03\x02\x02\x020\x05\x03"+
		"\x02\x02\x0213\x05\b\x05\x0221\x03\x02\x02\x0234\x03\x02\x02\x0242\x03"+
		"\x02\x02\x0245\x03\x02\x02\x025\x07\x03\x02\x02\x0267\x05\n\x06\x0278"+
		"\t\x02\x02\x028\t\x03\x02\x02\x029<\x05\x18\r\x02:<\x05\f\x07\x02;9\x03"+
		"\x02\x02\x02;:\x03\x02\x02\x02<\v\x03\x02\x02\x02=>\x05\x1A\x0E\x02>?"+
		"\x07\n\x02\x02?@\x05\x0E\b\x02@\r\x03\x02\x02\x02AB\x07\b\x02\x02BG\x05"+
		"\x10\t\x02CD\x07\x04\x02\x02DF\x05\x10\t\x02EC\x03\x02\x02\x02FI\x03\x02"+
		"\x02\x02GE\x03\x02\x02\x02GH\x03\x02\x02\x02HJ\x03\x02\x02\x02IG\x03\x02"+
		"\x02\x02JK\x07\t\x02\x02KO\x03\x02\x02\x02LM\x07\b\x02\x02MO\x07\t\x02"+
		"\x02NA\x03\x02\x02\x02NL\x03\x02\x02\x02O\x0F\x03\x02\x02\x02PQ\x05\x14"+
		"\v\x02QR\x07\n\x02\x02RS\x05\x16\f\x02S\x11\x03\x02\x02\x02TU\x07\x03"+
		"\x02\x02UZ\x05\x16\f\x02VW\x07\x04\x02\x02WY\x05\x16\f\x02XV\x03\x02\x02"+
		"\x02Y\\\x03\x02\x02\x02ZX\x03\x02\x02\x02Z[\x03\x02\x02\x02[]\x03\x02"+
		"\x02\x02\\Z\x03\x02\x02\x02]^\x07\x05\x02\x02^b\x03\x02\x02\x02_`\x07"+
		"\x03\x02\x02`b\x07\x05\x02\x02aT\x03\x02\x02\x02a_\x03\x02\x02\x02b\x13"+
		"\x03\x02\x02\x02cd\x07\v\x02\x02d\x15\x03\x02\x02\x02ef\x07\v\x02\x02"+
		"f\x17\x03\x02\x02\x02gh\x05\x1A\x0E\x02hi\x07\n\x02\x02ij\x05\x1C\x0F"+
		"\x02j\x19\x03\x02\x02\x02kl\x07\v\x02\x02l\x1B\x03\x02\x02\x02mn\x07\v"+
		"\x02\x02n\x1D\x03\x02\x02\x02\v (/4;GNZa"

*Defined in [src/parser/ErgoFormParser.ts:627](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L627)*

___
<a id="rulenames"></a>

### `<Static>` ruleNames

**● ruleNames**: *`string`[]* =  [
		"ergoForm", "items", "itemRows", "itemRow", "item", "itemFull", "obj", 
		"pair", "array", "key", "value", "itemExpress", "itemType", "expressValue"
	]

*Defined in [src/parser/ErgoFormParser.ts:51](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L51)*

___

## Accessors

<a id="grammarfilename"></a>

###  grammarFileName

getgrammarFileName(): `string`

*Overrides Recognizer.grammarFileName*

*Defined in [src/parser/ErgoFormParser.ts:72](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L72)*

**Returns:** `string`

___
<a id="rulenames-1"></a>

###  ruleNames

getruleNames(): `string`[]

*Overrides Recognizer.ruleNames*

*Defined in [src/parser/ErgoFormParser.ts:75](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L75)*

**Returns:** `string`[]

___
<a id="serializedatn"></a>

###  serializedATN

getserializedATN(): `string`

*Overrides Recognizer.serializedATN*

*Defined in [src/parser/ErgoFormParser.ts:78](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L78)*

**Returns:** `string`

___
<a id="vocabulary-1"></a>

###  vocabulary

getvocabulary(): `Vocabulary`

*Overrides Recognizer.vocabulary*

*Defined in [src/parser/ErgoFormParser.ts:67](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L67)*

**Returns:** `Vocabulary`

___
<a id="_atn"></a>

### `<Static>` _ATN

get_ATN(): `ATN`

*Defined in [src/parser/ErgoFormParser.ts:670](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L670)*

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
<a id="array"></a>

###  array

▸ **array**(): [ArrayContext](_src_parser_ergoformparser_.arraycontext.md)

*Defined in [src/parser/ErgoFormParser.ts:431](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L431)*

**Returns:** [ArrayContext](_src_parser_ergoformparser_.arraycontext.md)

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
<a id="ergoform"></a>

###  ergoForm

▸ **ergoForm**(): [ErgoFormContext](_src_parser_ergoformparser_.ergoformcontext.md)

*Defined in [src/parser/ErgoFormParser.ts:86](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L86)*

**Returns:** [ErgoFormContext](_src_parser_ergoformparser_.ergoformcontext.md)

___
<a id="exitrule"></a>

###  exitRule

▸ **exitRule**(): `void`

*Inherited from Parser.exitRule*

*Defined in node_modules/antlr4ts/Parser.d.ts:277*

**Returns:** `void`

___
<a id="expressvalue"></a>

###  expressValue

▸ **expressValue**(): [ExpressValueContext](_src_parser_ergoformparser_.expressvaluecontext.md)

*Defined in [src/parser/ErgoFormParser.ts:602](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L602)*

**Returns:** [ExpressValueContext](_src_parser_ergoformparser_.expressvaluecontext.md)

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

▸ **item**(): [ItemContext](_src_parser_ergoformparser_.itemcontext.md)

*Defined in [src/parser/ErgoFormParser.ts:268](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L268)*

**Returns:** [ItemContext](_src_parser_ergoformparser_.itemcontext.md)

___
<a id="itemexpress"></a>

###  itemExpress

▸ **itemExpress**(): [ItemExpressContext](_src_parser_ergoformparser_.itemexpresscontext.md)

*Defined in [src/parser/ErgoFormParser.ts:546](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L546)*

**Returns:** [ItemExpressContext](_src_parser_ergoformparser_.itemexpresscontext.md)

___
<a id="itemfull"></a>

###  itemFull

▸ **itemFull**(): [ItemFullContext](_src_parser_ergoformparser_.itemfullcontext.md)

*Defined in [src/parser/ErgoFormParser.ts:308](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L308)*

**Returns:** [ItemFullContext](_src_parser_ergoformparser_.itemfullcontext.md)

___
<a id="itemrow"></a>

###  itemRow

▸ **itemRow**(): [ItemRowContext](_src_parser_ergoformparser_.itemrowcontext.md)

*Defined in [src/parser/ErgoFormParser.ts:229](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L229)*

**Returns:** [ItemRowContext](_src_parser_ergoformparser_.itemrowcontext.md)

___
<a id="itemrows"></a>

###  itemRows

▸ **itemRows**(): [ItemRowsContext](_src_parser_ergoformparser_.itemrowscontext.md)

*Defined in [src/parser/ErgoFormParser.ts:190](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L190)*

**Returns:** [ItemRowsContext](_src_parser_ergoformparser_.itemrowscontext.md)

___
<a id="itemtype"></a>

###  itemType

▸ **itemType**(): [ItemTypeContext](_src_parser_ergoformparser_.itemtypecontext.md)

*Defined in [src/parser/ErgoFormParser.ts:576](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L576)*

**Returns:** [ItemTypeContext](_src_parser_ergoformparser_.itemtypecontext.md)

___
<a id="items"></a>

###  items

▸ **items**(): [ItemsContext](_src_parser_ergoformparser_.itemscontext.md)

*Defined in [src/parser/ErgoFormParser.ts:127](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L127)*

**Returns:** [ItemsContext](_src_parser_ergoformparser_.itemscontext.md)

___
<a id="key"></a>

###  key

▸ **key**(): [KeyContext](_src_parser_ergoformparser_.keycontext.md)

*Defined in [src/parser/ErgoFormParser.ts:494](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L494)*

**Returns:** [KeyContext](_src_parser_ergoformparser_.keycontext.md)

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
<a id="obj"></a>

###  obj

▸ **obj**(): [ObjContext](_src_parser_ergoformparser_.objcontext.md)

*Defined in [src/parser/ErgoFormParser.ts:338](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L338)*

**Returns:** [ObjContext](_src_parser_ergoformparser_.objcontext.md)

___
<a id="pair"></a>

###  pair

▸ **pair**(): [PairContext](_src_parser_ergoformparser_.paircontext.md)

*Defined in [src/parser/ErgoFormParser.ts:401](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L401)*

**Returns:** [PairContext](_src_parser_ergoformparser_.paircontext.md)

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

▸ **value**(): [ValueContext](_src_parser_ergoformparser_.valuecontext.md)

*Defined in [src/parser/ErgoFormParser.ts:520](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormParser.ts#L520)*

**Returns:** [ValueContext](_src_parser_ergoformparser_.valuecontext.md)

___

