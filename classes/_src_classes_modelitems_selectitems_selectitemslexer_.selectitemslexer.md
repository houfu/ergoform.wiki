[ergoform](../README.md) > ["src/classes/ModelItems/SelectItems/SelectItemsLexer"](../modules/_src_classes_modelitems_selectitems_selectitemslexer_.md) > [SelectItemsLexer](../classes/_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md)

# Class: SelectItemsLexer

## Hierarchy

 `Lexer`

**↳ SelectItemsLexer**

## Implements

* `TokenSource`

## Index

### Constructors

* [constructor](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#constructor)

### Properties

* [_channel](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_channel)
* [_factory](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_factory)
* [_hitEOF](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_hiteof)
* [_input](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_input)
* [_interp](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_interp)
* [_mode](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_mode)
* [_modeStack](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_modestack)
* [_text](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_text)
* [_token](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_token)
* [_tokenFactorySourcePair](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_tokenfactorysourcepair)
* [_tokenStartCharIndex](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_tokenstartcharindex)
* [_tokenStartCharPositionInLine](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_tokenstartcharpositioninline)
* [_tokenStartLine](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_tokenstartline)
* [_type](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_type)
* [atn](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#atn)
* [channel](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#channel)
* [charIndex](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#charindex)
* [charPositionInLine](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#charpositioninline)
* [inputStream](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#inputstream)
* [interpreter](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#interpreter)
* [line](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#line)
* [parseInfo](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#parseinfo)
* [sourceName](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#sourcename)
* [state](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#state)
* [text](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#text)
* [token](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#token)
* [tokenFactory](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#tokenfactory)
* [type](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#type)
* [DEFAULT_MODE](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#default_mode)
* [DEFAULT_TOKEN_CHANNEL](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#default_token_channel)
* [EOF](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#eof)
* [HIDDEN](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#hidden)
* [MAX_CHAR_VALUE](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#max_char_value)
* [MIN_CHAR_VALUE](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#min_char_value)
* [MORE](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#more)
* [SKIP](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#skip)
* [STRING](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#string)
* [T__0](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#t__0)
* [T__1](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#t__1)
* [T__2](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#t__2)
* [T__3](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#t__3)
* [VOCABULARY](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#vocabulary)
* [WS](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#ws)
* [_LITERAL_NAMES](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_literal_names)
* [_SYMBOLIC_NAMES](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_symbolic_names)
* [__ATN](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#__atn)
* [_serializedATN](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_serializedatn)
* [modeNames](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#modenames)
* [ruleNames](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#rulenames)

### Accessors

* [grammarFileName](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#grammarfilename)
* [modeNames](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#modenames-1)
* [ruleNames](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#rulenames-1)
* [serializedATN](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#serializedatn)
* [vocabulary](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#vocabulary-1)
* [_ATN](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#_atn)

### Methods

* [action](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#action)
* [addErrorListener](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#adderrorlistener)
* [emit](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#emit)
* [emitEOF](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#emiteof)
* [getAllTokens](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#getalltokens)
* [getCharErrorDisplay](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#getcharerrordisplay)
* [getErrorDisplay](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#geterrordisplay)
* [getErrorHeader](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#geterrorheader)
* [getErrorListenerDispatch](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#geterrorlistenerdispatch)
* [getErrorListeners](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#geterrorlisteners)
* [getRuleIndexMap](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#getruleindexmap)
* [getTokenType](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#gettokentype)
* [getTokenTypeMap](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#gettokentypemap)
* [mode](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#mode)
* [more](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#more-1)
* [nextToken](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#nexttoken)
* [notifyListeners](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#notifylisteners)
* [popMode](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#popmode)
* [precpred](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#precpred)
* [pushMode](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#pushmode)
* [recover](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#recover)
* [removeErrorListener](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#removeerrorlistener)
* [removeErrorListeners](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#removeerrorlisteners)
* [reset](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#reset)
* [sempred](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#sempred)
* [skip](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md#skip-1)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new SelectItemsLexer**(input: *`CharStream`*): [SelectItemsLexer](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md)

*Overrides Lexer.__constructor*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:44](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L44)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| input | `CharStream` |

**Returns:** [SelectItemsLexer](_src_classes_modelitems_selectitems_selectitemslexer_.selectitemslexer.md)

___

## Properties

<a id="_channel"></a>

###  _channel

**● _channel**: *`number`*

*Inherited from Lexer._channel*

*Defined in node_modules/antlr4ts/Lexer.d.ts:57*

The channel number for the current token

___
<a id="_factory"></a>

### `<Protected>` _factory

**● _factory**: *`TokenFactory`*

*Inherited from Lexer._factory*

*Defined in node_modules/antlr4ts/Lexer.d.ts:33*

How to create token objects

___
<a id="_hiteof"></a>

###  _hitEOF

**● _hitEOF**: *`boolean`*

*Inherited from Lexer._hitEOF*

*Defined in node_modules/antlr4ts/Lexer.d.ts:55*

Once we see EOF on char stream, next token will be EOF. If you have DONE : EOF ; then you see DONE EOF.

___
<a id="_input"></a>

###  _input

**● _input**: *`CharStream`*

*Inherited from Lexer._input*

*Defined in node_modules/antlr4ts/Lexer.d.ts:27*

___
<a id="_interp"></a>

### `<Protected>` _interp

**● _interp**: *`LexerATNSimulator`*

*Inherited from Recognizer._interp*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:18*

___
<a id="_mode"></a>

###  _mode

**● _mode**: *`number`*

*Inherited from Lexer._mode*

*Defined in node_modules/antlr4ts/Lexer.d.ts:61*

___
<a id="_modestack"></a>

###  _modeStack

**● _modeStack**: *`IntegerStack`*

*Inherited from Lexer._modeStack*

*Defined in node_modules/antlr4ts/Lexer.d.ts:60*

___
<a id="_text"></a>

###  _text

**● _text**: * `string` &#124; `undefined`
*

*Inherited from Lexer._text*

*Defined in node_modules/antlr4ts/Lexer.d.ts:65*

You can set the text for the current token to override what is in the input char buffer. Set `text` or can set this instance var.

___
<a id="_token"></a>

###  _token

**● _token**: * `Token` &#124; `undefined`
*

*Inherited from Lexer._token*

*Defined in node_modules/antlr4ts/Lexer.d.ts:42*

The goal of all lexer rules/methods is to create a token object. This is an instance variable as multiple rules may collaborate to create a single token. nextToken will return this object after matching lexer rule(s). If you subclass to allow multiple token emissions, then set this to the last token to be matched or something nonnull so that the auto token emit mechanism will not emit another token.

___
<a id="_tokenfactorysourcepair"></a>

### `<Protected>` _tokenFactorySourcePair

**● _tokenFactorySourcePair**: *`object`*

*Inherited from Lexer._tokenFactorySourcePair*

*Defined in node_modules/antlr4ts/Lexer.d.ts:28*

#### Type declaration

 source: `TokenSource`

 stream: `CharStream`

___
<a id="_tokenstartcharindex"></a>

###  _tokenStartCharIndex

**● _tokenStartCharIndex**: *`number`*

*Inherited from Lexer._tokenStartCharIndex*

*Defined in node_modules/antlr4ts/Lexer.d.ts:47*

What character index in the stream did the current token start at? Needed, for example, to get the text for current token. Set at the start of nextToken.

___
<a id="_tokenstartcharpositioninline"></a>

###  _tokenStartCharPositionInLine

**● _tokenStartCharPositionInLine**: *`number`*

*Inherited from Lexer._tokenStartCharPositionInLine*

*Defined in node_modules/antlr4ts/Lexer.d.ts:51*

The character position of first character within the line

___
<a id="_tokenstartline"></a>

###  _tokenStartLine

**● _tokenStartLine**: *`number`*

*Inherited from Lexer._tokenStartLine*

*Defined in node_modules/antlr4ts/Lexer.d.ts:49*

The line on which the first character of the token resides

___
<a id="_type"></a>

###  _type

**● _type**: *`number`*

*Inherited from Lexer._type*

*Defined in node_modules/antlr4ts/Lexer.d.ts:59*

The token type for the current token

___
<a id="atn"></a>

###  atn

**● atn**: *`ATN`*

*Inherited from Recognizer.atn*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:58*

Get the {@link ATN} used by the recognizer for prediction.
*__returns__*: The {@link ATN} used by the recognizer for prediction.

___
<a id="channel"></a>

###  channel

**● channel**: *`number`*

*Inherited from Lexer.channel*

*Defined in node_modules/antlr4ts/Lexer.d.ts:116*

___
<a id="charindex"></a>

###  charIndex

**● charIndex**: *`number`*

*Inherited from Lexer.charIndex*

*Defined in node_modules/antlr4ts/Lexer.d.ts:105*

What is the index of the current character of lookahead?

___
<a id="charpositioninline"></a>

###  charPositionInLine

**● charPositionInLine**: *`number`*

*Inherited from Lexer.charPositionInLine*

*Defined in node_modules/antlr4ts/Lexer.d.ts:103*

___
<a id="inputstream"></a>

###  inputStream

**● inputStream**: *`CharStream`*

*Inherited from Lexer.inputStream*

*Overrides Recognizer.inputStream*

*Defined in node_modules/antlr4ts/Lexer.d.ts:86*

Set the char stream and reset the lexer

___
<a id="interpreter"></a>

###  interpreter

**● interpreter**: *`LexerATNSimulator`*

*Inherited from Recognizer.interpreter*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:70*

Set the ATN interpreter used by the recognizer for prediction.
*__param__*: The ATN interpreter used by the recognizer for prediction.

___
<a id="line"></a>

###  line

**● line**: *`number`*

*Inherited from Lexer.line*

*Defined in node_modules/antlr4ts/Lexer.d.ts:102*

___
<a id="parseinfo"></a>

###  parseInfo

**● parseInfo**: * `ParseInfo` &#124; `undefined`
*

*Inherited from Recognizer.parseInfo*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:76*

If profiling during the parse/lex, this will return DecisionInfo records for each decision in recognizer in a ParseInfo object.
*__since__*: 4.3

___
<a id="sourcename"></a>

###  sourceName

**● sourceName**: *`string`*

*Inherited from Lexer.sourceName*

*Defined in node_modules/antlr4ts/Lexer.d.ts:87*

___
<a id="state"></a>

###  state

**● state**: *`number`*

*Inherited from Recognizer.state*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:97*

Indicate that the recognizer has changed internal state that is consistent with the ATN state passed in. This way we always know where we are in the ATN as the parser goes along. The rule context objects form a stack that lets us see the stack of invoking rules. Combine this and we have complete ATN configuration information.

___
<a id="text"></a>

###  text

**● text**: *`string`*

*Inherited from Lexer.text*

*Defined in node_modules/antlr4ts/Lexer.d.ts:112*

Set the complete text of this token; it wipes any previous changes to the text.

___
<a id="token"></a>

###  token

**● token**: * `Token` &#124; `undefined`
*

*Inherited from Lexer.token*

*Defined in node_modules/antlr4ts/Lexer.d.ts:114*

Override if emitting multiple tokens.

___
<a id="tokenfactory"></a>

###  tokenFactory

**● tokenFactory**: *`TokenFactory`*

*Inherited from Lexer.tokenFactory*

*Defined in node_modules/antlr4ts/Lexer.d.ts:84*

___
<a id="type"></a>

###  type

**● type**: *`number`*

*Inherited from Lexer.type*

*Defined in node_modules/antlr4ts/Lexer.d.ts:115*

___
<a id="default_mode"></a>

### `<Static>` DEFAULT_MODE

**● DEFAULT_MODE**: *`number`*

*Inherited from Lexer.DEFAULT_MODE*

*Defined in node_modules/antlr4ts/Lexer.d.ts:20*

___
<a id="default_token_channel"></a>

### `<Static>` DEFAULT_TOKEN_CHANNEL

**● DEFAULT_TOKEN_CHANNEL**: *`number`*

*Inherited from Lexer.DEFAULT_TOKEN_CHANNEL*

*Defined in node_modules/antlr4ts/Lexer.d.ts:23*

___
<a id="eof"></a>

### `<Static>` EOF

**● EOF**: *`number`*

*Inherited from Recognizer.EOF*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:14*

___
<a id="hidden"></a>

### `<Static>` HIDDEN

**● HIDDEN**: *`number`*

*Inherited from Lexer.HIDDEN*

*Defined in node_modules/antlr4ts/Lexer.d.ts:24*

___
<a id="max_char_value"></a>

### `<Static>` MAX_CHAR_VALUE

**● MAX_CHAR_VALUE**: *`number`*

*Inherited from Lexer.MAX_CHAR_VALUE*

*Defined in node_modules/antlr4ts/Lexer.d.ts:26*

___
<a id="min_char_value"></a>

### `<Static>` MIN_CHAR_VALUE

**● MIN_CHAR_VALUE**: *`number`*

*Inherited from Lexer.MIN_CHAR_VALUE*

*Defined in node_modules/antlr4ts/Lexer.d.ts:25*

___
<a id="more"></a>

### `<Static>` MORE

**● MORE**: *`number`*

*Inherited from Lexer.MORE*

*Defined in node_modules/antlr4ts/Lexer.d.ts:21*

___
<a id="skip"></a>

### `<Static>` SKIP

**● SKIP**: *`number`*

*Inherited from Lexer.SKIP*

*Defined in node_modules/antlr4ts/Lexer.d.ts:22*

___
<a id="string"></a>

### `<Static>` STRING

**● STRING**: *`5`* = 5

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:21](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L21)*

___
<a id="t__0"></a>

### `<Static>` T__0

**● T__0**: *`1`* = 1

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:17](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L17)*

___
<a id="t__1"></a>

### `<Static>` T__1

**● T__1**: *`2`* = 2

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:18](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L18)*

___
<a id="t__2"></a>

### `<Static>` T__2

**● T__2**: *`3`* = 3

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:19](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L19)*

___
<a id="t__3"></a>

### `<Static>` T__3

**● T__3**: *`4`* = 4

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:20](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L20)*

___
<a id="vocabulary"></a>

### `<Static>` VOCABULARY

**● VOCABULARY**: *`Vocabulary`* =  new VocabularyImpl(SelectItemsLexer._LITERAL_NAMES, SelectItemsLexer._SYMBOLIC_NAMES, [])

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:38](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L38)*

___
<a id="ws"></a>

### `<Static>` WS

**● WS**: *`6`* = 6

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:22](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L22)*

___
<a id="_literal_names"></a>

### `<Static>``<Private>` _LITERAL_NAMES

**● _LITERAL_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, "'['", "','", "']'", "':'"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:32](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L32)*

___
<a id="_symbolic_names"></a>

### `<Static>``<Private>` _SYMBOLIC_NAMES

**● _SYMBOLIC_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, undefined, undefined, undefined, undefined, "STRING", "WS"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:35](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L35)*

___
<a id="__atn"></a>

### `<Static>` __ATN

**● __ATN**: *`ATN`*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:92](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L92)*

___
<a id="_serializedatn"></a>

### `<Static>` _serializedATN

**● _serializedATN**: *`string`* = 
		"\x03\uAF6F\u8320\u479D\uB75C\u4880\u1605\u191C\uAB37\x02\b?\b\x01\x04"+
		"\x02\t\x02\x04\x03\t\x03\x04\x04\t\x04\x04\x05\t\x05\x04\x06\t\x06\x04"+
		"\x07\t\x07\x04\b\t\b\x04\t\t\t\x04\n\t\n\x04\v\t\v\x03\x02\x03\x02\x03"+
		"\x03\x03\x03\x03\x04\x03\x04\x03\x05\x03\x05\x03\x06\x03\x06\x03\x06\x07"+
		"\x06#\n\x06\f\x06\x0E\x06&\v\x06\x03\x06\x03\x06\x03\x07\x03\x07\x03\x07"+
		"\x05\x07-\n\x07\x03\b\x03\b\x03\b\x03\b\x03\b\x03\b\x03\t\x03\t\x03\n"+
		"\x03\n\x03\v\x06\v:\n\v\r\v\x0E\v;\x03\v\x03\v\x02\x02\x02\f\x03\x02\x03"+
		"\x05\x02\x04\x07\x02\x05\t\x02\x06\v\x02\x07\r\x02\x02\x0F\x02\x02\x11"+
		"\x02\x02\x13\x02\x02\x15\x02\b\x03\x02\x06\n\x02$$11^^ddhhppttvv\x05\x02"+
		"2;CHch\x05\x02\x02!$$^^\x05\x02\v\f\x0F\x0F\"\">\x02\x03\x03\x02\x02\x02"+
		"\x02\x05\x03\x02\x02\x02\x02\x07\x03\x02\x02\x02\x02\t\x03\x02\x02\x02"+
		"\x02\v\x03\x02\x02\x02\x02\x15\x03\x02\x02\x02\x03\x17\x03\x02\x02\x02"+
		"\x05\x19\x03\x02\x02\x02\x07\x1B\x03\x02\x02\x02\t\x1D\x03\x02\x02\x02"+
		"\v\x1F\x03\x02\x02\x02\r)\x03\x02\x02\x02\x0F.\x03\x02\x02\x02\x114\x03"+
		"\x02\x02\x02\x136\x03\x02\x02\x02\x159\x03\x02\x02\x02\x17\x18\x07]\x02"+
		"\x02\x18\x04\x03\x02\x02\x02\x19\x1A\x07.\x02\x02\x1A\x06\x03\x02\x02"+
		"\x02\x1B\x1C\x07_\x02\x02\x1C\b\x03\x02\x02\x02\x1D\x1E\x07<\x02\x02\x1E"+
		"\n\x03\x02\x02\x02\x1F$\x07$\x02\x02 #\x05\r\x07\x02!#\x05\x13\n\x02\""+
		" \x03\x02\x02\x02\"!\x03\x02\x02\x02#&\x03\x02\x02\x02$\"\x03\x02\x02"+
		"\x02$%\x03\x02\x02\x02%\'\x03\x02\x02\x02&$\x03\x02\x02\x02\'(\x07$\x02"+
		"\x02(\f\x03\x02\x02\x02),\x07^\x02\x02*-\t\x02\x02\x02+-\x05\x0F\b\x02"+
		",*\x03\x02\x02\x02,+\x03\x02\x02\x02-\x0E\x03\x02\x02\x02./\x07w\x02\x02"+
		"/0\x05\x11\t\x0201\x05\x11\t\x0212\x05\x11\t\x0223\x05\x11\t\x023\x10"+
		"\x03\x02\x02\x0245\t\x03\x02\x025\x12\x03\x02\x02\x0267\n\x04\x02\x02"+
		"7\x14\x03\x02\x02\x028:\t\x05\x02\x0298\x03\x02\x02\x02:;\x03\x02\x02"+
		"\x02;9\x03\x02\x02\x02;<\x03\x02\x02\x02<=\x03\x02\x02\x02=>\b\v\x02\x02"+
		">\x16\x03\x02\x02\x02\x07\x02\"$,;\x03\b\x02\x02"

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:64](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L64)*

___
<a id="modenames"></a>

### `<Static>` modeNames

**● modeNames**: *`string`[]* =  [
		"DEFAULT_MODE"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:23](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L23)*

___
<a id="rulenames"></a>

### `<Static>` ruleNames

**● ruleNames**: *`string`[]* =  [
		"T__0", "T__1", "T__2", "T__3", "STRING", "ESC", "UNICODE", "HEX", "SAFECODEPOINT", 
		"WS"
	]

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:27](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L27)*

___

## Accessors

<a id="grammarfilename"></a>

###  grammarFileName

getgrammarFileName(): `string`

*Overrides Recognizer.grammarFileName*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:53](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L53)*

**Returns:** `string`

___
<a id="modenames-1"></a>

###  modeNames

getmodeNames(): `string`[]

*Overrides Lexer.modeNames*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:62](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L62)*

**Returns:** `string`[]

___
<a id="rulenames-1"></a>

###  ruleNames

getruleNames(): `string`[]

*Overrides Recognizer.ruleNames*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:56](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L56)*

**Returns:** `string`[]

___
<a id="serializedatn"></a>

###  serializedATN

getserializedATN(): `string`

*Overrides Recognizer.serializedATN*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:59](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L59)*

**Returns:** `string`

___
<a id="vocabulary-1"></a>

###  vocabulary

getvocabulary(): `Vocabulary`

*Overrides Recognizer.vocabulary*

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:42](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L42)*

**Returns:** `Vocabulary`

___
<a id="_atn"></a>

### `<Static>` _ATN

get_ATN(): `ATN`

*Defined in [src/classes/ModelItems/SelectItems/SelectItemsLexer.ts:93](https://github.com/houfu/ergoform/blob/8edae96/src/classes/ModelItems/SelectItems/SelectItemsLexer.ts#L93)*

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
<a id="adderrorlistener"></a>

###  addErrorListener

▸ **addErrorListener**(listener: *`ANTLRErrorListener`<`number`>*): `void`

*Inherited from Recognizer.addErrorListener*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:82*

*__exception__*: NullPointerException if {@code listener} is {@code null}.

**Parameters:**

| Name | Type |
| ------ | ------ |
| listener | `ANTLRErrorListener`<`number`> |

**Returns:** `void`

___
<a id="emit"></a>

###  emit

▸ **emit**(token: *`Token`*): `Token`

▸ **emit**(): `Token`

*Inherited from Lexer.emit*

*Defined in node_modules/antlr4ts/Lexer.d.ts:94*

The standard method called to automatically emit a token at the outermost lexical rule. The token object should point into the char buffer start..stop. If there is a text override in 'text', use that to set the token's text. Override this method to emit custom Token objects or provide a new factory.

**Parameters:**

| Name | Type |
| ------ | ------ |
| token | `Token` |

**Returns:** `Token`

*Inherited from Lexer.emit*

*Defined in node_modules/antlr4ts/Lexer.d.ts:100*

By default does not support multiple emits per nextToken invocation for efficiency reasons. Subclass and override this method, nextToken, and getToken (to push tokens into a list and pull from that list rather than a single variable as this implementation does).

**Returns:** `Token`

___
<a id="emiteof"></a>

###  emitEOF

▸ **emitEOF**(): `Token`

*Inherited from Lexer.emitEOF*

*Defined in node_modules/antlr4ts/Lexer.d.ts:101*

**Returns:** `Token`

___
<a id="getalltokens"></a>

###  getAllTokens

▸ **getAllTokens**(): `Token`[]

*Inherited from Lexer.getAllTokens*

*Defined in node_modules/antlr4ts/Lexer.d.ts:121*

Return a list of all Token objects in input char stream. Forces load of all tokens. Does not include EOF token.

**Returns:** `Token`[]

___
<a id="getcharerrordisplay"></a>

###  getCharErrorDisplay

▸ **getCharErrorDisplay**(c: *`number`*): `string`

*Inherited from Lexer.getCharErrorDisplay*

*Defined in node_modules/antlr4ts/Lexer.d.ts:124*

**Parameters:**

| Name | Type |
| ------ | ------ |
| c | `number` |

**Returns:** `string`

___
<a id="geterrordisplay"></a>

###  getErrorDisplay

▸ **getErrorDisplay**(s: * `string` &#124; `number`*): `string`

*Inherited from Lexer.getErrorDisplay*

*Defined in node_modules/antlr4ts/Lexer.d.ts:123*

**Parameters:**

| Name | Type |
| ------ | ------ |
| s |  `string` &#124; `number`|

**Returns:** `string`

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

▸ **getErrorListenerDispatch**(): `ANTLRErrorListener`<`number`>

*Inherited from Recognizer.getErrorListenerDispatch*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:86*

**Returns:** `ANTLRErrorListener`<`number`>

___
<a id="geterrorlisteners"></a>

###  getErrorListeners

▸ **getErrorListeners**(): `ANTLRErrorListener`<`number`>[]

*Inherited from Recognizer.getErrorListeners*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:85*

**Returns:** `ANTLRErrorListener`<`number`>[]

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
<a id="mode"></a>

###  mode

▸ **mode**(m: *`number`*): `void`

*Inherited from Lexer.mode*

*Defined in node_modules/antlr4ts/Lexer.d.ts:81*

**Parameters:**

| Name | Type |
| ------ | ------ |
| m | `number` |

**Returns:** `void`

___
<a id="more-1"></a>

###  more

▸ **more**(): `void`

*Inherited from Lexer.more*

*Defined in node_modules/antlr4ts/Lexer.d.ts:80*

**Returns:** `void`

___
<a id="nexttoken"></a>

###  nextToken

▸ **nextToken**(): `Token`

*Inherited from Lexer.nextToken*

*Defined in node_modules/antlr4ts/Lexer.d.ts:72*

Return a token from this source; i.e., match a token on the char stream.

**Returns:** `Token`

___
<a id="notifylisteners"></a>

###  notifyListeners

▸ **notifyListeners**(e: *`LexerNoViableAltException`*): `void`

*Inherited from Lexer.notifyListeners*

*Defined in node_modules/antlr4ts/Lexer.d.ts:122*

**Parameters:**

| Name | Type |
| ------ | ------ |
| e | `LexerNoViableAltException` |

**Returns:** `void`

___
<a id="popmode"></a>

###  popMode

▸ **popMode**(): `number`

*Inherited from Lexer.popMode*

*Defined in node_modules/antlr4ts/Lexer.d.ts:83*

**Returns:** `number`

___
<a id="precpred"></a>

###  precpred

▸ **precpred**(localctx: * `RuleContext` &#124; `undefined`*, precedence: *`number`*): `boolean`

*Inherited from Recognizer.precpred*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:88*

**Parameters:**

| Name | Type |
| ------ | ------ |
| localctx |  `RuleContext` &#124; `undefined`|
| precedence | `number` |

**Returns:** `boolean`

___
<a id="pushmode"></a>

###  pushMode

▸ **pushMode**(m: *`number`*): `void`

*Inherited from Lexer.pushMode*

*Defined in node_modules/antlr4ts/Lexer.d.ts:82*

**Parameters:**

| Name | Type |
| ------ | ------ |
| m | `number` |

**Returns:** `void`

___
<a id="recover"></a>

###  recover

▸ **recover**(re: *`RecognitionException`*): `void`

▸ **recover**(re: *`LexerNoViableAltException`*): `void`

*Inherited from Lexer.recover*

*Defined in node_modules/antlr4ts/Lexer.d.ts:130*

Lexers can normally match any char in it's vocabulary after matching a token, so do the easy thing and just kill a character and hope it all works out. You can instead use the rule invocation stack to do sophisticated error recovery if you are in a fragment rule.

**Parameters:**

| Name | Type |
| ------ | ------ |
| re | `RecognitionException` |

**Returns:** `void`

*Inherited from Lexer.recover*

*Defined in node_modules/antlr4ts/Lexer.d.ts:131*

**Parameters:**

| Name | Type |
| ------ | ------ |
| re | `LexerNoViableAltException` |

**Returns:** `void`

___
<a id="removeerrorlistener"></a>

###  removeErrorListener

▸ **removeErrorListener**(listener: *`ANTLRErrorListener`<`number`>*): `void`

*Inherited from Recognizer.removeErrorListener*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:83*

**Parameters:**

| Name | Type |
| ------ | ------ |
| listener | `ANTLRErrorListener`<`number`> |

**Returns:** `void`

___
<a id="removeerrorlisteners"></a>

###  removeErrorListeners

▸ **removeErrorListeners**(): `void`

*Inherited from Recognizer.removeErrorListeners*

*Defined in node_modules/antlr4ts/Recognizer.d.ts:84*

**Returns:** `void`

___
<a id="reset"></a>

###  reset

▸ **reset**(): `void`

▸ **reset**(resetInput: *`boolean`*): `void`

*Inherited from Lexer.reset*

*Defined in node_modules/antlr4ts/Lexer.d.ts:67*

**Returns:** `void`

*Inherited from Lexer.reset*

*Defined in node_modules/antlr4ts/Lexer.d.ts:68*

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
<a id="skip-1"></a>

###  skip

▸ **skip**(): `void`

*Inherited from Lexer.skip*

*Defined in node_modules/antlr4ts/Lexer.d.ts:79*

Instruct the lexer to skip creating a token for current lexer rule and look for another token. nextToken() knows to keep looking when a lexer rule finishes with token set to SKIP\_TOKEN. Recall that if token==null at end of any token rule, it creates one for you and emits it.

**Returns:** `void`

___

