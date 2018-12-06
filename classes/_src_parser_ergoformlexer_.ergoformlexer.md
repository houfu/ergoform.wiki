[ergoform](../README.md) > ["src/parser/ErgoFormLexer"](../modules/_src_parser_ergoformlexer_.md) > [ErgoFormLexer](../classes/_src_parser_ergoformlexer_.ergoformlexer.md)

# Class: ErgoFormLexer

## Hierarchy

 `Lexer`

**↳ ErgoFormLexer**

## Implements

* `TokenSource`

## Index

### Constructors

* [constructor](_src_parser_ergoformlexer_.ergoformlexer.md#constructor)

### Properties

* [_channel](_src_parser_ergoformlexer_.ergoformlexer.md#_channel)
* [_factory](_src_parser_ergoformlexer_.ergoformlexer.md#_factory)
* [_hitEOF](_src_parser_ergoformlexer_.ergoformlexer.md#_hiteof)
* [_input](_src_parser_ergoformlexer_.ergoformlexer.md#_input)
* [_interp](_src_parser_ergoformlexer_.ergoformlexer.md#_interp)
* [_mode](_src_parser_ergoformlexer_.ergoformlexer.md#_mode)
* [_modeStack](_src_parser_ergoformlexer_.ergoformlexer.md#_modestack)
* [_text](_src_parser_ergoformlexer_.ergoformlexer.md#_text)
* [_token](_src_parser_ergoformlexer_.ergoformlexer.md#_token)
* [_tokenFactorySourcePair](_src_parser_ergoformlexer_.ergoformlexer.md#_tokenfactorysourcepair)
* [_tokenStartCharIndex](_src_parser_ergoformlexer_.ergoformlexer.md#_tokenstartcharindex)
* [_tokenStartCharPositionInLine](_src_parser_ergoformlexer_.ergoformlexer.md#_tokenstartcharpositioninline)
* [_tokenStartLine](_src_parser_ergoformlexer_.ergoformlexer.md#_tokenstartline)
* [_type](_src_parser_ergoformlexer_.ergoformlexer.md#_type)
* [atn](_src_parser_ergoformlexer_.ergoformlexer.md#atn)
* [channel](_src_parser_ergoformlexer_.ergoformlexer.md#channel)
* [charIndex](_src_parser_ergoformlexer_.ergoformlexer.md#charindex)
* [charPositionInLine](_src_parser_ergoformlexer_.ergoformlexer.md#charpositioninline)
* [inputStream](_src_parser_ergoformlexer_.ergoformlexer.md#inputstream)
* [interpreter](_src_parser_ergoformlexer_.ergoformlexer.md#interpreter)
* [line](_src_parser_ergoformlexer_.ergoformlexer.md#line)
* [parseInfo](_src_parser_ergoformlexer_.ergoformlexer.md#parseinfo)
* [sourceName](_src_parser_ergoformlexer_.ergoformlexer.md#sourcename)
* [state](_src_parser_ergoformlexer_.ergoformlexer.md#state)
* [text](_src_parser_ergoformlexer_.ergoformlexer.md#text)
* [token](_src_parser_ergoformlexer_.ergoformlexer.md#token)
* [tokenFactory](_src_parser_ergoformlexer_.ergoformlexer.md#tokenfactory)
* [type](_src_parser_ergoformlexer_.ergoformlexer.md#type)
* [COLON](_src_parser_ergoformlexer_.ergoformlexer.md#colon)
* [DEFAULT_MODE](_src_parser_ergoformlexer_.ergoformlexer.md#default_mode)
* [DEFAULT_TOKEN_CHANNEL](_src_parser_ergoformlexer_.ergoformlexer.md#default_token_channel)
* [EOF](_src_parser_ergoformlexer_.ergoformlexer.md#eof)
* [HIDDEN](_src_parser_ergoformlexer_.ergoformlexer.md#hidden)
* [MAX_CHAR_VALUE](_src_parser_ergoformlexer_.ergoformlexer.md#max_char_value)
* [MIN_CHAR_VALUE](_src_parser_ergoformlexer_.ergoformlexer.md#min_char_value)
* [MORE](_src_parser_ergoformlexer_.ergoformlexer.md#more)
* [NUMBER](_src_parser_ergoformlexer_.ergoformlexer.md#number)
* [SKIP](_src_parser_ergoformlexer_.ergoformlexer.md#skip)
* [STRING](_src_parser_ergoformlexer_.ergoformlexer.md#string)
* [T__0](_src_parser_ergoformlexer_.ergoformlexer.md#t__0)
* [T__1](_src_parser_ergoformlexer_.ergoformlexer.md#t__1)
* [T__2](_src_parser_ergoformlexer_.ergoformlexer.md#t__2)
* [T__3](_src_parser_ergoformlexer_.ergoformlexer.md#t__3)
* [T__4](_src_parser_ergoformlexer_.ergoformlexer.md#t__4)
* [T__5](_src_parser_ergoformlexer_.ergoformlexer.md#t__5)
* [T__6](_src_parser_ergoformlexer_.ergoformlexer.md#t__6)
* [VOCABULARY](_src_parser_ergoformlexer_.ergoformlexer.md#vocabulary)
* [WS](_src_parser_ergoformlexer_.ergoformlexer.md#ws)
* [_LITERAL_NAMES](_src_parser_ergoformlexer_.ergoformlexer.md#_literal_names)
* [_SYMBOLIC_NAMES](_src_parser_ergoformlexer_.ergoformlexer.md#_symbolic_names)
* [__ATN](_src_parser_ergoformlexer_.ergoformlexer.md#__atn)
* [_serializedATN](_src_parser_ergoformlexer_.ergoformlexer.md#_serializedatn)
* [modeNames](_src_parser_ergoformlexer_.ergoformlexer.md#modenames)
* [ruleNames](_src_parser_ergoformlexer_.ergoformlexer.md#rulenames)

### Accessors

* [grammarFileName](_src_parser_ergoformlexer_.ergoformlexer.md#grammarfilename)
* [modeNames](_src_parser_ergoformlexer_.ergoformlexer.md#modenames-1)
* [ruleNames](_src_parser_ergoformlexer_.ergoformlexer.md#rulenames-1)
* [serializedATN](_src_parser_ergoformlexer_.ergoformlexer.md#serializedatn)
* [vocabulary](_src_parser_ergoformlexer_.ergoformlexer.md#vocabulary-1)
* [_ATN](_src_parser_ergoformlexer_.ergoformlexer.md#_atn)

### Methods

* [action](_src_parser_ergoformlexer_.ergoformlexer.md#action)
* [addErrorListener](_src_parser_ergoformlexer_.ergoformlexer.md#adderrorlistener)
* [emit](_src_parser_ergoformlexer_.ergoformlexer.md#emit)
* [emitEOF](_src_parser_ergoformlexer_.ergoformlexer.md#emiteof)
* [getAllTokens](_src_parser_ergoformlexer_.ergoformlexer.md#getalltokens)
* [getCharErrorDisplay](_src_parser_ergoformlexer_.ergoformlexer.md#getcharerrordisplay)
* [getErrorDisplay](_src_parser_ergoformlexer_.ergoformlexer.md#geterrordisplay)
* [getErrorHeader](_src_parser_ergoformlexer_.ergoformlexer.md#geterrorheader)
* [getErrorListenerDispatch](_src_parser_ergoformlexer_.ergoformlexer.md#geterrorlistenerdispatch)
* [getErrorListeners](_src_parser_ergoformlexer_.ergoformlexer.md#geterrorlisteners)
* [getRuleIndexMap](_src_parser_ergoformlexer_.ergoformlexer.md#getruleindexmap)
* [getTokenType](_src_parser_ergoformlexer_.ergoformlexer.md#gettokentype)
* [getTokenTypeMap](_src_parser_ergoformlexer_.ergoformlexer.md#gettokentypemap)
* [mode](_src_parser_ergoformlexer_.ergoformlexer.md#mode)
* [more](_src_parser_ergoformlexer_.ergoformlexer.md#more-1)
* [nextToken](_src_parser_ergoformlexer_.ergoformlexer.md#nexttoken)
* [notifyListeners](_src_parser_ergoformlexer_.ergoformlexer.md#notifylisteners)
* [popMode](_src_parser_ergoformlexer_.ergoformlexer.md#popmode)
* [precpred](_src_parser_ergoformlexer_.ergoformlexer.md#precpred)
* [pushMode](_src_parser_ergoformlexer_.ergoformlexer.md#pushmode)
* [recover](_src_parser_ergoformlexer_.ergoformlexer.md#recover)
* [removeErrorListener](_src_parser_ergoformlexer_.ergoformlexer.md#removeerrorlistener)
* [removeErrorListeners](_src_parser_ergoformlexer_.ergoformlexer.md#removeerrorlisteners)
* [reset](_src_parser_ergoformlexer_.ergoformlexer.md#reset)
* [sempred](_src_parser_ergoformlexer_.ergoformlexer.md#sempred)
* [skip](_src_parser_ergoformlexer_.ergoformlexer.md#skip-1)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new ErgoFormLexer**(input: *`CharStream`*): [ErgoFormLexer](_src_parser_ergoformlexer_.ergoformlexer.md)

*Overrides Lexer.__constructor*

*Defined in [src/parser/ErgoFormLexer.ts:50](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L50)*

**Parameters:**

| Name | Type |
| ------ | ------ |
| input | `CharStream` |

**Returns:** [ErgoFormLexer](_src_parser_ergoformlexer_.ergoformlexer.md)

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
<a id="colon"></a>

### `<Static>` COLON

**● COLON**: *`8`* = 8

*Defined in [src/parser/ErgoFormLexer.ts:24](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L24)*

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
<a id="number"></a>

### `<Static>` NUMBER

**● NUMBER**: *`10`* = 10

*Defined in [src/parser/ErgoFormLexer.ts:26](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L26)*

___
<a id="skip"></a>

### `<Static>` SKIP

**● SKIP**: *`number`*

*Inherited from Lexer.SKIP*

*Defined in node_modules/antlr4ts/Lexer.d.ts:22*

___
<a id="string"></a>

### `<Static>` STRING

**● STRING**: *`9`* = 9

*Defined in [src/parser/ErgoFormLexer.ts:25](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L25)*

___
<a id="t__0"></a>

### `<Static>` T__0

**● T__0**: *`1`* = 1

*Defined in [src/parser/ErgoFormLexer.ts:17](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L17)*

___
<a id="t__1"></a>

### `<Static>` T__1

**● T__1**: *`2`* = 2

*Defined in [src/parser/ErgoFormLexer.ts:18](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L18)*

___
<a id="t__2"></a>

### `<Static>` T__2

**● T__2**: *`3`* = 3

*Defined in [src/parser/ErgoFormLexer.ts:19](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L19)*

___
<a id="t__3"></a>

### `<Static>` T__3

**● T__3**: *`4`* = 4

*Defined in [src/parser/ErgoFormLexer.ts:20](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L20)*

___
<a id="t__4"></a>

### `<Static>` T__4

**● T__4**: *`5`* = 5

*Defined in [src/parser/ErgoFormLexer.ts:21](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L21)*

___
<a id="t__5"></a>

### `<Static>` T__5

**● T__5**: *`6`* = 6

*Defined in [src/parser/ErgoFormLexer.ts:22](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L22)*

___
<a id="t__6"></a>

### `<Static>` T__6

**● T__6**: *`7`* = 7

*Defined in [src/parser/ErgoFormLexer.ts:23](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L23)*

___
<a id="vocabulary"></a>

### `<Static>` VOCABULARY

**● VOCABULARY**: *`Vocabulary`* =  new VocabularyImpl(ErgoFormLexer._LITERAL_NAMES, ErgoFormLexer._SYMBOLIC_NAMES, [])

*Defined in [src/parser/ErgoFormLexer.ts:44](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L44)*

___
<a id="ws"></a>

### `<Static>` WS

**● WS**: *`11`* = 11

*Defined in [src/parser/ErgoFormLexer.ts:27](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L27)*

___
<a id="_literal_names"></a>

### `<Static>``<Private>` _LITERAL_NAMES

**● _LITERAL_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, "'['", "','", "']'", "'\r'", "'\n'", "'{'", "'}'", "':'"
	]

*Defined in [src/parser/ErgoFormLexer.ts:37](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L37)*

___
<a id="_symbolic_names"></a>

### `<Static>``<Private>` _SYMBOLIC_NAMES

**● _SYMBOLIC_NAMES**: *( `undefined` &#124; `string`)[]* =  [
		undefined, undefined, undefined, undefined, undefined, undefined, undefined, 
		undefined, "COLON", "STRING", "NUMBER", "WS"
	]

*Defined in [src/parser/ErgoFormLexer.ts:40](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L40)*

___
<a id="__atn"></a>

### `<Static>` __ATN

**● __ATN**: *`ATN`*

*Defined in [src/parser/ErgoFormLexer.ts:120](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L120)*

___
<a id="_serializedatn"></a>

### `<Static>` _serializedATN

**● _serializedATN**: *`string`* = 
		"\x03\uAF6F\u8320\u479D\uB75C\u4880\u1605\u191C\uAB37\x02\rt\b\x01\x04"+
		"\x02\t\x02\x04\x03\t\x03\x04\x04\t\x04\x04\x05\t\x05\x04\x06\t\x06\x04"+
		"\x07\t\x07\x04\b\t\b\x04\t\t\t\x04\n\t\n\x04\v\t\v\x04\f\t\f\x04\r\t\r"+
		"\x04\x0E\t\x0E\x04\x0F\t\x0F\x04\x10\t\x10\x04\x11\t\x11\x04\x12\t\x12"+
		"\x03\x02\x03\x02\x03\x03\x03\x03\x03\x04\x03\x04\x03\x05\x03\x05\x03\x06"+
		"\x03\x06\x03\x07\x03\x07\x03\b\x03\b\x03\t\x03\t\x03\n\x03\n\x03\n\x07"+
		"\n9\n\n\f\n\x0E\n<\v\n\x03\n\x03\n\x03\v\x03\v\x03\v\x05\vC\n\v\x03\f"+
		"\x03\f\x03\f\x03\f\x03\f\x03\f\x03\r\x03\r\x03\x0E\x03\x0E\x03\x0F\x05"+
		"\x0FP\n\x0F\x03\x0F\x03\x0F\x03\x0F\x06\x0FU\n\x0F\r\x0F\x0E\x0FV\x05"+
		"\x0FY\n\x0F\x03\x0F\x05\x0F\\\n\x0F\x03\x10\x03\x10\x03\x10\x07\x10a\n"+
		"\x10\f\x10\x0E\x10d\v\x10\x05\x10f\n\x10\x03\x11\x03\x11\x05\x11j\n\x11"+
		"\x03\x11\x03\x11\x03\x12\x06\x12o\n\x12\r\x12\x0E\x12p\x03\x12\x03\x12"+
		"\x02\x02\x02\x13\x03\x02\x03\x05\x02\x04\x07\x02\x05\t\x02\x06\v\x02\x07"+
		"\r\x02\b\x0F\x02\t\x11\x02\n\x13\x02\v\x15\x02\x02\x17\x02\x02\x19\x02"+
		"\x02\x1B\x02\x02\x1D\x02\f\x1F\x02\x02!\x02\x02#\x02\r\x03\x02\n\n\x02"+
		"$$11^^ddhhppttvv\x05\x022;CHch\x05\x02\x02!$$^^\x03\x022;\x03\x023;\x04"+
		"\x02GGgg\x04\x02--//\x05\x02\v\f\x0F\x0F\"\"x\x02\x03\x03\x02\x02\x02"+
		"\x02\x05\x03\x02\x02\x02\x02\x07\x03\x02\x02\x02\x02\t\x03\x02\x02\x02"+
		"\x02\v\x03\x02\x02\x02\x02\r\x03\x02\x02\x02\x02\x0F\x03\x02\x02\x02\x02"+
		"\x11\x03\x02\x02\x02\x02\x13\x03\x02\x02\x02\x02\x1D\x03\x02\x02\x02\x02"+
		"#\x03\x02\x02\x02\x03%\x03\x02\x02\x02\x05\'\x03\x02\x02\x02\x07)\x03"+
		"\x02\x02\x02\t+\x03\x02\x02\x02\v-\x03\x02\x02\x02\r/\x03\x02\x02\x02"+
		"\x0F1\x03\x02\x02\x02\x113\x03\x02\x02\x02\x135\x03\x02\x02\x02\x15?\x03"+
		"\x02\x02\x02\x17D\x03\x02\x02\x02\x19J\x03\x02\x02\x02\x1BL\x03\x02\x02"+
		"\x02\x1DO\x03\x02\x02\x02\x1Fe\x03\x02\x02\x02!g\x03\x02\x02\x02#n\x03"+
		"\x02\x02\x02%&\x07]\x02\x02&\x04\x03\x02\x02\x02\'(\x07.\x02\x02(\x06"+
		"\x03\x02\x02\x02)*\x07_\x02\x02*\b\x03\x02\x02\x02+,\x07\x0F\x02\x02,"+
		"\n\x03\x02\x02\x02-.\x07\f\x02\x02.\f\x03\x02\x02\x02/0\x07}\x02\x020"+
		"\x0E\x03\x02\x02\x0212\x07\x7F\x02\x022\x10\x03\x02\x02\x0234\x07<\x02"+
		"\x024\x12\x03\x02\x02\x025:\x07$\x02\x0269\x05\x15\v\x0279\x05\x1B\x0E"+
		"\x0286\x03\x02\x02\x0287\x03\x02\x02\x029<\x03\x02\x02\x02:8\x03\x02\x02"+
		"\x02:;\x03\x02\x02\x02;=\x03\x02\x02\x02<:\x03\x02\x02\x02=>\x07$\x02"+
		"\x02>\x14\x03\x02\x02\x02?B\x07^\x02\x02@C\t\x02\x02\x02AC\x05\x17\f\x02"+
		"B@\x03\x02\x02\x02BA\x03\x02\x02\x02C\x16\x03\x02\x02\x02DE\x07w\x02\x02"+
		"EF\x05\x19\r\x02FG\x05\x19\r\x02GH\x05\x19\r\x02HI\x05\x19\r\x02I\x18"+
		"\x03\x02\x02\x02JK\t\x03\x02\x02K\x1A\x03\x02\x02\x02LM\n\x04\x02\x02"+
		"M\x1C\x03\x02\x02\x02NP\x07/\x02\x02ON\x03\x02\x02\x02OP\x03\x02\x02\x02"+
		"PQ\x03\x02\x02\x02QX\x05\x1F\x10\x02RT\x070\x02\x02SU\t\x05\x02\x02TS"+
		"\x03\x02\x02\x02UV\x03\x02\x02\x02VT\x03\x02\x02\x02VW\x03\x02\x02\x02"+
		"WY\x03\x02\x02\x02XR\x03\x02\x02\x02XY\x03\x02\x02\x02Y[\x03\x02\x02\x02"+
		"Z\\\x05!\x11\x02[Z\x03\x02\x02\x02[\\\x03\x02\x02\x02\\\x1E\x03\x02\x02"+
		"\x02]f\x072\x02\x02^b\t\x06\x02\x02_a\t\x05\x02\x02`_\x03\x02\x02\x02"+
		"ad\x03\x02\x02\x02b`\x03\x02\x02\x02bc\x03\x02\x02\x02cf\x03\x02\x02\x02"+
		"db\x03\x02\x02\x02e]\x03\x02\x02\x02e^\x03\x02\x02\x02f \x03\x02\x02\x02"+
		"gi\t\x07\x02\x02hj\t\b\x02\x02ih\x03\x02\x02\x02ij\x03\x02\x02\x02jk\x03"+
		"\x02\x02\x02kl\x05\x1F\x10\x02l\"\x03\x02\x02\x02mo\t\t\x02\x02nm\x03"+
		"\x02\x02\x02op\x03\x02\x02\x02pn\x03\x02\x02\x02pq\x03\x02\x02\x02qr\x03"+
		"\x02\x02\x02rs\b\x12\x02\x02s$\x03\x02\x02\x02\x0E\x028:BOVX[beip\x03"+
		"\b\x02\x02"

*Defined in [src/parser/ErgoFormLexer.ts:70](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L70)*

___
<a id="modenames"></a>

### `<Static>` modeNames

**● modeNames**: *`string`[]* =  [
		"DEFAULT_MODE"
	]

*Defined in [src/parser/ErgoFormLexer.ts:28](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L28)*

___
<a id="rulenames"></a>

### `<Static>` ruleNames

**● ruleNames**: *`string`[]* =  [
		"T__0", "T__1", "T__2", "T__3", "T__4", "T__5", "T__6", "COLON", "STRING", 
		"ESC", "UNICODE", "HEX", "SAFECODEPOINT", "NUMBER", "INT", "EXP", "WS"
	]

*Defined in [src/parser/ErgoFormLexer.ts:32](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L32)*

___

## Accessors

<a id="grammarfilename"></a>

###  grammarFileName

getgrammarFileName(): `string`

*Overrides Recognizer.grammarFileName*

*Defined in [src/parser/ErgoFormLexer.ts:59](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L59)*

**Returns:** `string`

___
<a id="modenames-1"></a>

###  modeNames

getmodeNames(): `string`[]

*Overrides Lexer.modeNames*

*Defined in [src/parser/ErgoFormLexer.ts:68](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L68)*

**Returns:** `string`[]

___
<a id="rulenames-1"></a>

###  ruleNames

getruleNames(): `string`[]

*Overrides Recognizer.ruleNames*

*Defined in [src/parser/ErgoFormLexer.ts:62](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L62)*

**Returns:** `string`[]

___
<a id="serializedatn"></a>

###  serializedATN

getserializedATN(): `string`

*Overrides Recognizer.serializedATN*

*Defined in [src/parser/ErgoFormLexer.ts:65](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L65)*

**Returns:** `string`

___
<a id="vocabulary-1"></a>

###  vocabulary

getvocabulary(): `Vocabulary`

*Overrides Recognizer.vocabulary*

*Defined in [src/parser/ErgoFormLexer.ts:48](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L48)*

**Returns:** `Vocabulary`

___
<a id="_atn"></a>

### `<Static>` _ATN

get_ATN(): `ATN`

*Defined in [src/parser/ErgoFormLexer.ts:121](https://github.com/houfu/ergoform/blob/8edae96/src/parser/ErgoFormLexer.ts#L121)*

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

