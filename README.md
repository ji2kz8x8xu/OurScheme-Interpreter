# OurScheme Interpreter

本專案是一個使用 **C++** 實作的 **OurScheme Interpreter**。
OurScheme 是一個簡化版的 Scheme / Lisp 語言，本專案從基本的 **Scanner / Parser / Pretty Printer** 開始，逐步擴充到 **Evaluator、Primitive Functions、User-defined Functions、Lambda、Let、Set!、Eval** 與 **Error Object** 等功能。

目前版本整合 **OurScheme Project 1 ~ Project 4** 的需求，能夠讀取使用者輸入的 S-expression，建立內部資料結構，進行求值，並依照指定格式輸出結果。

---

## Project Overview

這個專案的核心目標是完成一個互動式 OurScheme 直譯器。
使用者可以在命令列輸入 Scheme-like 的 S-expression，系統會依序完成：

1. **Scanning**：將輸入字元切成 Token  
2. **Parsing**：根據 OurScheme grammar 建立 S-expression tree  
3. **Pretty Printing**：將內部資料結構以指定格式印出  
4. **Evaluation**：對 S-expression 進行求值  
5. **Environment Management**：管理變數、函式與 local scope  
6. **Error Handling**：處理 syntax error 與 evaluation error  

---

## Project Stages

本專案是依照 OurScheme Project 1 到 Project 4 逐步擴充而成。

### Project 1 - Scanner, Parser and Pretty Printer

Project 1 主要完成 OurScheme 的基本讀取與輸出功能。

包含：

- Scanner：將輸入切成 Token
- Parser：根據 grammar 建立 S-expression
- Pretty Printer：以指定格式輸出 S-expression
- 支援 atom、list、dotted pair、quote
- 支援 syntax error 偵測

---

### Project 2 - Basic Evaluation and Primitive Functions

Project 2 開始加入求值功能，讓 OurScheme 不只是讀取資料，而是能真正執行 expression。

包含：

- Primitive functions
- `define`
- `quote`
- `if`
- `cond`
- `begin`
- `and`
- `or`
- `clean-environment`
- 基本 arithmetic、comparison、string operation
- Evaluation error handling

---

### Project 3 - User-defined Functions, Lambda and Let

Project 3 加入使用者自訂函數與區域變數，使 OurScheme 更接近真正的 functional language。

包含：

- `lambda`
- `let`
- function-style `define`
- user-defined function
- lexical scoping / static scoping
- local environment
- function call parameter binding
- lambda format error
- let format error

---

### Project 4 - Error Object, I/O Functions, Eval and Set!

Project 4 是目前的最終版本，加入更多 Scheme-like 的進階功能。

包含：

- `create-error-object`
- `error-object?`
- `read`
- `write`
- `display-string`
- `newline`
- `symbol->string`
- `number->string`
- `eval`
- `set!`
- error object handling

---

## File Structure

```text
project4.cpp      # Main source code of the OurScheme interpreter
README.md         # Project documentation
```

目前所有程式邏輯都寫在 `project4.cpp` 中。

---

## Development Environment

建議使用以下環境編譯與執行：

```text
Language: C++
Standard: C++11 or later
Compiler: g++ / MinGW / MSYS2 / Linux g++
Operating System: Windows / Linux / macOS
```

本專案主要使用標準 C++ library，沒有額外第三方套件需求。

---

## Build Instructions

### Linux / macOS

```bash
g++ -std=c++11 -O2 -o OurScheme project4.cpp
```

執行：

```bash
./OurScheme
```

---

### Windows MinGW / MSYS2

```bash
g++ -std=c++11 -O2 -o OurScheme.exe project4.cpp
```

執行：

```bash
OurScheme.exe
```

如果檔名仍是 `project4(4).cpp`，可以使用：

```bash
g++ -std=c++11 -O2 -o OurScheme "project4(4).cpp"
```

---

## How to Run

程式啟動後會進入互動式 REPL。

畫面會先顯示：

```text
Welcome to OurScheme!
```

接著會出現提示符號：

```text
>
```

使用者可以直接輸入 OurScheme expression：

```scheme
(+ 1 2)
```

輸出：

```scheme
3
```

若要離開系統，請輸入：

```scheme
(exit)
```

---

## Input Format Notice

目前程式的 `main()` 一開始會先讀取一行測資編號。
這通常是為了配合作業測資格式。

因此如果自己手動測試，第一行可以先輸入任意數字，例如：

```text
1
(+ 1 2)
(exit)
```

完整執行概念如下：

```text
1
Welcome to OurScheme!

> (+ 1 2)
3

> (exit)

Thanks for using OurScheme!
```

如果使用 input file 測試，也可以寫成：

```text
1
(+ 1 2)
(define x 10)
(+ x 5)
(exit)
```

---

## Supported Data Types

本直譯器支援以下 OurScheme data types：

| Type | Example |
|---|---|
| Integer | `123`, `+123`, `-123` |
| Float | `3.14`, `3.`, `.5`, `-.25` |
| String | `"hello"` |
| Symbol | `abc`, `hello`, `+`, `myVar` |
| Boolean true | `#t`, `t` |
| Boolean false / nil | `nil`, `#f`, `()` |
| List | `(1 2 3)` |
| Dotted pair | `(1 . 2)`, `(1 2 . 3)` |
| Primitive procedure | `#<procedure cons>` |
| User-defined procedure | `#<procedure lambda>` |
| Error object | created by `create-error-object` or `read` |

---

## Scanner

Scanner 負責將原始輸入字元轉換成 token stream。
這一層會處理空白、註解、字串、數字、symbol 與特殊符號。

支援功能：

- 跳過 whitespace
- 跳過以 `;` 開頭的 line comment
- 辨識 `(`、`)`、`.`、`'`
- 辨識 integer、float、string、symbol
- 辨識 `nil`、`#f`、`()`
- 辨識 `t`、`#t`
- 處理 string escape sequence
- 記錄 token 的 line 與 column
- 在 syntax error 發生時提供錯誤位置

---

## String Handling

OurScheme string 支援部分 escape sequence：

| Escape | Meaning |
|---|---|
| `\n` | newline |
| `\t` | tab |
| `\"` | double quote |
| `\\` | backslash |

例如：

```scheme
"Hello\nWorld"
```

會被視為包含換行的 string。

若字串沒有正確關閉，會產生：

```text
ERROR (no closing quote) : END-OF-LINE encountered at Line X Column Y
```

---

## Parser

Parser 負責將 token stream 轉換成內部 S-expression tree。

支援的 grammar 概念如下：

```scheme
<S-exp> ::= <ATOM>
          | '(' <S-exp> { <S-exp> } [ '.' <S-exp> ] ')'
          | '\'' <S-exp>
```

其中 quote syntax：

```scheme
'abc
```

會被轉換成：

```scheme
(quote abc)
```

例如：

```scheme
'(1 2 3)
```

等價於：

```scheme
(quote (1 2 3))
```

---

## Internal Representation

程式使用 `Node` 表示 OurScheme 的 S-expression。

概念上：

- Atom 直接存在 `token`
- List 使用 cons-cell-like 結構
- `left` 表示 car
- `right` 表示 cdr
- Lambda / user-defined function 會保存 closure environment

簡化概念：

```cpp
struct Node {
  Token token;
  Node* left;
  Node* right;
  Environment* closureEnv;
};
```

這樣可以同時表示：

```scheme
1
"hello"
abc
(1 2 3)
(1 . 2)
(lambda (x) (+ x 1))
```

---

## Pretty Printer

Pretty Printer 會將內部 S-expression tree 印成指定格式。

例如：

```scheme
'(1 2 3)
```

輸出：

```scheme
( 1
  2
  3
)
```

Dotted pair 會盡量印成 list-like format。

例如：

```scheme
'(1 . (2 . (3 . nil)))
```

會輸出：

```scheme
( 1
  2
  3
)
```

而：

```scheme
'(1 . (2 . 3))
```

會輸出：

```scheme
( 1
  2
  .
  3
)
```

Float 會固定輸出到小數點後三位：

```scheme
3.5
```

輸出：

```scheme
3.500
```

---

## Evaluation Model

Evaluator 會依照 expression 的類型進行求值。

| Expression Type | Evaluation Rule |
|---|---|
| Integer | returns itself |
| Float | returns itself |
| String | returns itself |
| Boolean | returns itself |
| Nil | returns itself |
| Symbol | lookup binding in environment |
| List | function call or special form |
| Error object | returns itself |

例如：

```scheme
(+ 1 2)
```

求值流程概念：

1. 找出 `+` 的 binding
2. 確認 `+` 是 primitive function
3. 分別求值參數 `1` 和 `2`
4. 執行加法
5. 回傳 `3`

---

## Environment

Environment 用來管理 symbol binding。
本專案支援 global environment 與 local environment。

主要功能：

- 儲存 primitive functions
- 儲存 user-defined variables
- 儲存 user-defined functions
- 支援 nested environment
- 支援 lexical scoping
- 支援 `define`
- 支援 `let`
- 支援 `lambda`
- 支援 `set!`

當查詢 symbol 時，系統會先從目前 environment 找，若找不到再往 parent environment 找。

---

## Special Forms

Special form 不會像一般 function 一樣先 evaluate 所有 arguments。
它們有自己的 evaluation rule。

目前支援：

| Special Form | Description |
|---|---|
| `quote` | return expression without evaluation |
| `'` | shorthand for `quote` |
| `define` | define variable or function |
| `if` | conditional expression |
| `cond` | multiple conditional branches |
| `begin` | sequence execution |
| `and` | short-circuit logical AND |
| `or` | short-circuit logical OR |
| `lambda` | create anonymous function |
| `let` | create local bindings |
| `set!` | set or update binding |

---

## Primitive Functions

### Constructors

| Function | Argument Count | Description |
|---|---:|---|
| `cons` | 2 | construct a dotted pair |
| `list` | 0 or more | construct a list |

Example:

```scheme
(cons 1 2)
```

Output:

```scheme
( 1
  .
  2
)
```

Example:

```scheme
(list 1 2 3)
```

Output:

```scheme
( 1
  2
  3
)
```

---

### Accessors

| Function | Argument Count | Description |
|---|---:|---|
| `car` | 1 | get the left part of a pair/list |
| `cdr` | 1 | get the right part of a pair/list |

Example:

```scheme
(car '(1 2 3))
```

Output:

```scheme
1
```

Example:

```scheme
(cdr '(1 2 3))
```

Output:

```scheme
( 2
  3
)
```

---

### Type Predicates

| Function | Argument Count | Description |
|---|---:|---|
| `atom?` | 1 | check whether argument is atom |
| `pair?` | 1 | check whether argument is pair |
| `list?` | 1 | check whether argument is proper list |
| `null?` | 1 | check whether argument is nil |
| `integer?` | 1 | check whether argument is integer |
| `real?` | 1 | check whether argument is number |
| `number?` | 1 | check whether argument is number |
| `string?` | 1 | check whether argument is string or error object |
| `boolean?` | 1 | check whether argument is boolean |
| `symbol?` | 1 | check whether argument is symbol |
| `error-object?` | 1 | check whether argument is error object |

Example:

```scheme
(integer? 3)
```

Output:

```scheme
#t
```

Example:

```scheme
(list? '(1 2 . 3))
```

Output:

```scheme
nil
```

---

### Arithmetic Operations

| Function | Argument Count |
|---|---:|
| `+` | 2 or more |
| `-` | 2 or more |
| `*` | 2 or more |
| `/` | 2 or more |

Example:

```scheme
(+ 1 2 3)
```

Output:

```scheme
6
```

Example:

```scheme
(/ 10 2)
```

Output:

```scheme
5
```

若除以零，會產生：

```text
ERROR (division by zero) : /
```

---

### Number Comparisons

| Function | Argument Count |
|---|---:|
| `>` | 2 or more |
| `>=` | 2 or more |
| `<` | 2 or more |
| `<=` | 2 or more |
| `=` | 2 or more |

Example:

```scheme
(> 5 3 1)
```

Output:

```scheme
#t
```

Example:

```scheme
(< 1 3 2)
```

Output:

```scheme
nil
```

---

### Logical Operations

| Function | Argument Count | Description |
|---|---:|---|
| `not` | 1 | logical NOT |
| `and` | 2 or more | short-circuit AND |
| `or` | 2 or more | short-circuit OR |

Example:

```scheme
(not #t)
```

Output:

```scheme
nil
```

Example:

```scheme
(and #f (/ 1 0))
```

因為第一個參數已經是 false，所以 `(/ 1 0)` 不會被 evaluate。

Example:

```scheme
(or #t (/ 1 0))
```

因為第一個參數已經是 true，所以 `(/ 1 0)` 不會被 evaluate。

---

### String Operations

| Function | Argument Count | Description |
|---|---:|---|
| `string-append` | 2 or more | concatenate strings |
| `string>?` | 2 or more | string greater-than comparison |
| `string<?` | 2 or more | string less-than comparison |
| `string=?` | 2 or more | string equality comparison |
| `symbol->string` | 1 | convert symbol to string |
| `number->string` | 1 | convert number to string |

Example:

```scheme
(string-append "Hello" " " "World")
```

Output:

```scheme
"Hello World"
```

Example:

```scheme
(symbol->string 'abc)
```

Output:

```scheme
"abc"
```

Example:

```scheme
(number->string 3.14)
```

Output:

```scheme
"3.140"
```

---

### Equality Testers

| Function | Argument Count | Description |
|---|---:|---|
| `eqv?` | 2 | compare atomic values or object identity |
| `equal?` | 2 | recursively compare S-expressions |

Example:

```scheme
(equal? '(1 2 3) '(1 2 3))
```

Output:

```scheme
#t
```

---

## Define

### Variable Definition

```scheme
(define x 5)
```

Output:

```scheme
x defined
```

Then:

```scheme
x
```

Output:

```scheme
5
```

---

### Function Definition

```scheme
(define (square x)
  (* x x)
)
```

Output:

```scheme
square defined
```

Call:

```scheme
(square 5)
```

Output:

```scheme
25
```

---

### Lambda Definition

```scheme
(define add-one
  (lambda (x)
    (+ x 1)
  )
)
```

Call:

```scheme
(add-one 10)
```

Output:

```scheme
11
```

---

## Lambda

`lambda` 用來建立 anonymous function。

Syntax:

```scheme
(lambda (parameter1 parameter2 ...)
  body1
  body2
  ...
)
```

Example:

```scheme
((lambda (x) (+ x 1)) 5)
```

Output:

```scheme
6
```

當 body 有多個 expression 時，會依序執行，最後一個 expression 的結果就是整個 lambda call 的結果。

Example:

```scheme
((lambda (x)
   (+ x 1)
   (* x 2)
 ) 5)
```

Output:

```scheme
10
```

---

## Let

`let` 用來建立 local bindings。
這些變數只存在於 `let` 的 local environment 中。

Syntax:

```scheme
(let ((var1 expr1)
      (var2 expr2))
  body1
  body2
)
```

Example:

```scheme
(let ((x 3)
      (y '(1 2 3)))
  (cons x (cdr y))
)
```

Output:

```scheme
( 3
  2
  3
)
```

`let` 內部定義的 symbol 不會影響外部 environment。

---

## If

Syntax:

```scheme
(if condition then-expression else-expression)
```

`else-expression` 可以省略。
在 OurScheme 中，只有 `nil` 被視為 false，其他值都視為 true。

Example:

```scheme
(if (> 5 3) 'yes 'no)
```

Output:

```scheme
yes
```

---

## Cond

`cond` 用來處理多分支條件判斷。

Syntax:

```scheme
(cond
  (condition1 expression1)
  (condition2 expression2)
  (else expression3)
)
```

Example:

```scheme
(cond
  ((> 3 5) 'wrong)
  ((< 3 5) 'correct)
  (else 'unknown)
)
```

Output:

```scheme
correct
```

---

## Begin

`begin` 會依序 evaluate 多個 expressions，並回傳最後一個 expression 的結果。

Example:

```scheme
(begin
  (+ 1 2)
  (+ 3 4)
)
```

Output:

```scheme
7
```

---

## Set!

`set!` 用來設定或更新 symbol binding。

Syntax:

```scheme
(set! symbol expression)
```

Example:

```scheme
(set! a '(1 2 3))
```

Output:

```scheme
( 1
  2
  3
)
```

Then:

```scheme
a
```

Output:

```scheme
( 1
  2
  3
)
```

`set!` 和 `define` 的主要差異：

| Feature | define | set! |
|---|---|---|
| Return value | no normal return value | returns assigned value |
| Top-level only | yes | no |
| Can be used inside expression | no | yes |
| Purpose | create binding | update or set binding |

---

## Eval

`eval` 會對傳入的 S-expression 再執行一次 evaluation。

Example:

```scheme
(eval '(+ 1 2))
```

Output:

```scheme
3
```

Example:

```scheme
(eval '(car '(1 2 3)))
```

Output:

```scheme
1
```

---

## Error Object

Project 4 新增 error object。
error object 行為上接近 string，但可以透過 `error-object?` 判斷。

### create-error-object

```scheme
(create-error-object "something wrong")
```

會建立一個 error object。

### error-object?

```scheme
(error-object? (create-error-object "something wrong"))
```

Output:

```scheme
#t
```

error object 可以像 string 一樣被輸出或比較，但它不是一般輸入能直接讀到的資料型別，只能由特定函式建立。

---

## I/O Functions

### read

`read` 不接受參數。
它會讀取下一個 S-expression 並回傳其內部表示。

Example:

```scheme
(define a (read)) (1 2 3)
```

Result:

```scheme
a defined
```

Then:

```scheme
a
```

Output:

```scheme
( 1
  2
  3
)
```

若 `read` 遇到 input error，會回傳 error object。

---

### write

`write` 接受一個參數，並使用類似 Pretty Printer 的方式輸出它。
它的 return value 是原本的 argument。

Example:

```scheme
(write '(1 2 3))
```

會先印出 list，然後回傳該 list。

---

### display-string

`display-string` 只能接受 string 或 error object。
它會輸出字串內容，但不印出外層雙引號。

Example:

```scheme
(display-string "hello")
```

Output:

```text
hello
```

---

### newline

`newline` 不接受參數。
它會輸出換行，並回傳 `nil`。

Example:

```scheme
(newline)
```

Output:

```scheme
nil
```

---

## Clean Environment

`clean-environment` 會清空使用者自訂的變數與函數，並重新初始化 primitive functions。

Example:

```scheme
(clean-environment)
```

Output:

```text
environment cleaned
```

---

## Verbose

目前程式也支援 verbose mode。

| Function | Argument Count | Description |
|---|---:|---|
| `verbose` | 1 | turn verbose mode on or off |
| `verbose?` | 0 | check current verbose mode |

Example:

```scheme
(verbose #f)
```

會關閉部分提示輸出。

Example:

```scheme
(verbose?)
```

會回傳目前 verbose 狀態。

---

## Error Handling

本專案處理兩大類錯誤：

1. **Syntax Error**
2. **Evaluation Error**

---

### Syntax Errors

可能的 syntax error 包含：

```text
ERROR (unexpected token) : atom or '(' expected when token at Line X Column Y is >>...<<
ERROR (unexpected token) : ')' expected when token at Line X Column Y is >>...<<
ERROR (no closing quote) : END-OF-LINE encountered at Line X Column Y
ERROR (no more input) : END-OF-FILE encountered
```

Example:

```scheme
.
```

Output:

```text
ERROR (unexpected token) : atom or '(' expected when token at Line 1 Column 1 is >>.<<
```

---

### Evaluation Errors

可能的 evaluation error 包含：

```text
ERROR (unbound symbol) : symbol
ERROR (non-list) : expression
ERROR (attempt to apply non-function) : expression
ERROR (incorrect number of arguments) : function
ERROR (division by zero) : /
ERROR (DEFINE format) : expression
ERROR (LET format) : expression
ERROR (LAMBDA format) : expression
ERROR (SET! format) : expression
ERROR (COND format) : expression
ERROR (no return value) : expression
ERROR (level of DEFINE)
ERROR (level of EXIT)
ERROR (level of CLEAN-ENVIRONMENT)
ERROR (car with incorrect argument type) : expression
ERROR (cdr with incorrect argument type) : expression
ERROR (+ with incorrect argument type) : expression
ERROR (string-append with incorrect argument type) : expression
```

Example:

```scheme
(+ 1 "hi")
```

Output:

```text
ERROR (+ with incorrect argument type) : "hi"
```

Example:

```scheme
(car 3)
```

Output:

```text
ERROR (car with incorrect argument type) : 3
```

---

## No Return Value

有些 expression 在 OurScheme 中可能沒有回傳值。
例如：

```scheme
(if #f 3)
```

因為 condition 是 false，而且沒有 else expression，所以整個 `if` 沒有 return value。

在 top-level 遇到這種情況時，系統會輸出：

```text
ERROR (no return value) : ...
```

在 `begin` 這類 sequence 中，如果不是最後一個 expression，某些 no return value 情況可以被忽略。

---

## Lexical Scoping

本專案的 user-defined function 使用 lexical scoping，也就是 static scoping。
函數會記住自己定義時的 environment，而不是呼叫時的 environment。

Example:

```scheme
(define x 10)

(define (f y)
  (+ x y)
)

(f 5)
```

Output:

```scheme
15
```

這表示 `f` 裡面的 `x` 會根據 function 定義時的 environment 進行查找。

---

## Example Test Cases

### Basic Arithmetic

Input:

```scheme
1
(+ 1 2)
(* 3 4)
(/ 10 2)
(exit)
```

Output concept:

```scheme
Welcome to OurScheme!

> 3

> 12

> 5

>
Thanks for using OurScheme!
```

---

### List Operations

Input:

```scheme
1
(cons 1 2)
(list 1 2 3)
(car '(1 2 3))
(cdr '(1 2 3))
(exit)
```

Output concept:

```scheme
( 1
  .
  2
)

( 1
  2
  3
)

1

( 2
  3
)
```

---

### Define and Function Call

Input:

```scheme
1
(define x 10)
(+ x 5)
(define (square n) (* n n))
(square 6)
(exit)
```

Output concept:

```scheme
x defined

15

square defined

36
```

---

### Lambda

Input:

```scheme
1
((lambda (x) (+ x 1)) 9)
(exit)
```

Output concept:

```scheme
10
```

---

### Let

Input:

```scheme
1
(let ((x 3) (y 4)) (+ x y))
(exit)
```

Output concept:

```scheme
7
```

---

### Set!

Input:

```scheme
1
(set! a 5)
a
(set! a (+ a 10))
a
(exit)
```

Output concept:

```scheme
5

5

15

15
```

---

### Eval

Input:

```scheme
1
(eval '(+ 10 20))
(eval '(car '(1 2 3)))
(exit)
```

Output concept:

```scheme
30

1
```

---

### Display String and Newline

Input:

```scheme
1
(begin
  (display-string "Hello")
  (newline)
  (display-string "World")
  (newline)
)
(exit)
```

Output concept:

```text
Hello
World
nil
```

---

## Program Architecture

### TokenType

使用 enum 定義 token 與內部節點類型。

包含：

```cpp
LEFT_PAREN
RIGHT_PAREN
INT_TOKEN
FLOAT_TOKEN
STRING_TOKEN
SYMBOL_TOKEN
NIL_TOKEN
T_TOKEN
QUOTE_TOKEN
INTERNAL_NODE
PRIMITIVE_FUNCTION
USER_DEFINED_FUNCTION
NO_RETURN_VALUE
OK_NO_RETURN_VALUE
ERROR_OBJECT
```

---

### Scanner

Scanner 負責處理原始輸入字元。

主要功能：

- `getChar()`
- `ungetChar()`
- `skipWhiteSpaceAndComment()`
- `getToken()`
- `peekToken()`
- `skipToNextLine()`

---

### Parser

Parser 負責建立 S-expression tree。

主要功能：

- `ReadSExp()`
- parse atom
- parse quote
- parse list
- parse dotted pair
- handle syntax error

---

### Printer

Printer 負責輸出 S-expression。

主要功能：

- `PrintSExp()`
- `PrintSExpNoFinalNewline()`

---

### Environment

Environment 負責管理 symbol binding。

主要功能：

- `defineVariable()`
- `findVariable()`
- `setVariable()`
- `clearVariables()`
- `initGlobalEnvironment()`

---

### Evaluator / Interpreter

Interpreter 是整個 OurScheme 的核心。

主要功能：

- evaluate S-expression
- handle special forms
- execute primitive functions
- execute user-defined functions
- manage environments
- handle evaluation errors
- control REPL loop

---

## Important Notes

1. 本專案是 OurScheme subset，不是完整 Scheme。
2. `define` 只能出現在 top-level。
3. `exit` 只能在 top-level 使用。
4. `clean-environment` 只能在 top-level 使用。
5. `and`、`or`、`if`、`cond` 都有特殊求值規則。
6. 在 condition 中，只有 `nil` 被視為 false。
7. 除了 `nil` 以外，其餘值都視為 true。
8. Float 輸出固定為小數點後三位。
9. String 支援部分 escape sequence。
10. Error object 只能透過 `create-error-object` 或 `read` 的錯誤結果產生。
11. 目前程式使用 raw pointer 建立節點，未完整處理所有記憶體釋放，較適合作業測資情境使用。
12. 手動測試時，第一行建議先輸入測資編號，例如 `1`。

---

## Exit Program

輸入：

```scheme
(exit)
```

即可正常離開系統。

若遇到 EOF，系統會輸出：

```text
ERROR (no more input) : END-OF-FILE encountered
Thanks for using OurScheme!
```

---

## Author

This project is an implementation of the OurScheme interpreter using C++.
It includes scanner, parser, pretty printer, evaluator, environment management, primitive functions, user-defined functions, lexical scoping, I/O functions, error objects, and Project 4 extended features.
