# C 标准库参考手册

> 中英对照 · 326 个函数 · 56 个类型/宏 · 数据来自 cplusplus.com C library reference

- **函数条目**：原型、功能、说明、参数、返回值、示例代码
- **译文**：本地 qwen2.5:7b 翻译，英文原文以引用块附在下方
- **示例**：完整可编译程序，保持英文原样（Linux 编译 `<math.h>` 相关需 `-lm`）
- **注意**：`<cmath>` 下的部分原型是 C++ 重载，不属于 C 标准

---

## 目录

- [`<assert.h>` / `<cassert>`](#cassert) — 函数 1 / 类型·宏 0
- [`<ctype.h>` / `<cctype>`](#cctype) — 函数 14 / 类型·宏 0
- [`<errno.h>` / `<cerrno>`](#cerrno) — 函数 1 / 类型·宏 0
- [`<fenv.h>` / `<cfenv>`](#cfenv) — 函数 23 / 类型·宏 2
- [`<locale.h>` / `<clocale>`](#clocale) — 函数 3 / 类型·宏 1
- [`<math.h>` / `<cmath>`](#cmath) — 函数 74 / 类型·宏 6
- [`<setjmp.h>` / `<csetjmp>`](#csetjmp) — 函数 2 / 类型·宏 1
- [`<signal.h>` / `<csignal>`](#csignal) — 函数 2 / 类型·宏 1
- [`<stdarg.h>` / `<cstdarg>`](#cstdarg) — 函数 4 / 类型·宏 1
- [`<stddef.h>` / `<cstddef>`](#cstddef) — 函数 2 / 类型·宏 4
- [`<stdio.h>` / `<cstdio>`](#cstdio) — 函数 49 / 类型·宏 10
- [`<stdlib.h>` / `<cstdlib>`](#cstdlib) — 函数 39 / 类型·宏 9
- [`<string.h>` / `<cstring>`](#cstring) — 函数 22 / 类型·宏 2
- [`<time.h>` / `<ctime>`](#ctime) — 函数 9 / 类型·宏 6
- [`<uchar.h>` / `<cuchar>`](#cuchar) — 函数 4 / 类型·宏 0
- [`<wchar.h>` / `<cwchar>`](#cwchar) — 函数 59 / 类型·宏 9
- [`<wctype.h>` / `<cwctype>`](#cwctype) — 函数 18 / 类型·宏 4

---

<a id="cassert"></a>

## `<assert.h>` / `<cassert>`

### `assert`

```c
void assert (int expression);
```

**功能**　评估断言

> Evaluate assertion

**说明**　如果带有函数形式的宏参数表达式与零相等（即表达式为假），则会在标准错误设备上写入一条消息，并调用 abort 函数终止程序执行。显示的消息具体内容取决于实现库的具体情况，但至少应包括：失败的断言表达式、源文件名以及发生错误的行号。通常的消息格式是：Assertion failed: expression, file filename, line line number 如果在包含 `<assert.h>` 时已经定义了一个名为 NDEBUG 的宏，则此宏会被禁用。这允许开发者在调试程序时在源代码中包含任意数量的 assert 调用，而在生产版本中只需添加一行 #define NDEBUG 即可禁用所有这些调用。因此，此宏设计用于捕获编程错误，而不是用户或运行时错误，因为通常在程序退出调试阶段后会禁用此宏。 此宏旨在捕捉编程错误，而非用户或运行时错误，因为在程序退出调试阶段后通常会禁用此宏。

> If the argument expression of this macro with functional form compares equal to zero (i.e., the expression is false), a message is written to the standard error device and abort is called, terminating the program execution. The specifics of the message shown depend on the particular library implementation, but it shall at least include: the expression whose assertion failed, the name of the source file, and the line number where it happened. A usual expression format is: Assertion failed: expression, file filename, line line number This macro is disabled if, at the moment of including `<assert.h>`, a macro with the name NDEBUG has already been defined. This allows for a coder to include as many assert calls as needed in a source code while debugging the program and then disable all of them for the production version by simply including a line like: 1 #define NDEBUG at the beginning of the code, before the inclusion of `<assert.h>`. Therefore, this macro is designed to capture programming errors, not user or run-time errors, since it is generally disabled after a program exits its debugging phase.

**参数**　表达式 : 要评估的表达式。如果该表达式评估为 0，则会导致断言失败并终止程序。

> expression : Expression to be evaluated. If this expression evaluates to 0, this causes an assertion failure that terminates the program.

**返回**　无

> none

**示例**

```c
/* assert example */
#include <stdio.h>      /* printf */
#include <assert.h>     /* assert */

void print_number(int* myInt) {
  assert (myInt!=NULL);
  printf ("%d\n",*myInt);
}

int main ()
{
  int a=10;
  int * b = NULL;
  int * c = NULL;

  b=&a;

  print_number (b);
  print_number (c);

  return 0;
}
```

---

<a id="cctype"></a>

## `<ctype.h>` / `<cctype>`

### `isalnum`

```c
int isalnum ( int c );
```

**功能**　检查字符是否为字母数字字符

> Check if character is alphanumeric

**说明**　检查字符 c 是否为十进制数字或大写或小写字母。如果 isalpha 或 isdigit 返回 true，则结果为 true。注意，被认为是字母的字符可能取决于使用的区域设置；在默认的 "C" 区域设置中，被认为是字母的字符是通过 isupper 或 islower 返回 true 的字符。有关不同 ctype 函数对标准 ANSII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，`<locale>` 头文件中存在一个针对特定区域设置的模板版本的 isalnum 函数。

> Checks whether c is either a decimal digit or an uppercase or lowercase letter. The result is true if either isalpha or isdigit would also return true. Notice that what is considered a letter may depend on the locale being used; In the default "C" locale, what constitutes a letter is what returns true by either isupper or islower. For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isalnum) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted as an int, or EOF.

**返回**　如果 是一个数字或字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is either a digit or a letter. Zero (i.e., ) otherwise.

**示例**

```c
/* isalnum example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i;
  char str[]="c3po...";
  i=0;
  while (isalnum(str[i])) i++;
  printf ("The first %d characters are alphanumeric.\n",i);
  return 0;
}
```

---

### `isalpha`

```c
int isalpha ( int c );
```

**功能**　检查字符是否为字母

> Check if character is alphabetic

**说明**　检查字符 c 是否为字母。注意，哪些字符被视为字母取决于使用的区域设置；在默认的 "C" 区域设置中，仅由 isupper 或 islower 返回 true 的字符才被视为字母。使用其他区域设置时，字母字符是指由 isupper 或 islower 返回 true 的字符，或该区域设置中明确视为字母的其他字符（在这种情况下，该字符不能是 iscntrl、isdigit、ispunct 或 isspace）。有关不同 ctype 函数对标准 ANSII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，`<locale>` 头文件中存在一个针对特定区域设置的模板版本的 isalpha 函数。

> Checks whether c is an alphabetic letter. Notice that what is considered a letter depends on the locale being used; In the default "C" locale, what constitutes a letter is only what returns true by either isupper or islower. Using other locales, an alphabetic character is a character for which isupper or islower would return true, or another character explicitly considered alphabetic by the locale (in this case, the character cannot be iscntrl, isdigit, ispunct or isspace). For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isalpha) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是一个字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is an alphabetic letter. Zero (i.e., ) otherwise.

**示例**

```c
/* isalpha example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="C++";
  while (str[i])
  {
    if (isalpha(str[i])) printf ("character %c is alphabetic\n",str[i]);
    else printf ("character %c is not alphabetic\n",str[i]);
    i++;
  }
  return 0;
}
```

---

### `isblank`

```c
int isblank ( int c );
```

**功能**　检查字符是否为空格

> Check if character is blank

**说明**　检查字符 c 是否为空格字符。空格字符用于文本行内单词之间的分隔。标准“C”区域设置将空格字符视为制表符 ('\t') 和空格 (' ')。其他区域设置可能认为空格是不同的字符集，但所有这些字符都必须为空格字符，这可通过 isspace 检查确认。有关不同 ctype 函数对标准 ASCII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，区域设置特定的模板版本 (isblank) 存在于 `<locale>` 头文件中。兼容性说明：在 C99（C++11）中标准化。

> Checks whether c is a blank character. A blank character is a space character used to separate words within a line of text. The standard "C" locale considers blank characters the tab character ('\t') and the space character (' '). Other locales may consider blank a different selection of characters, but they must all also be space characters by isspace. For a detailed chart on what the different ctype functions return for each character of the standard ASCII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isblank) exists in header `<locale>`. Compatibility note: Standardized in C99 (C++11).

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是空白字符，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a blank character. Zero (i.e., ) otherwise.

**示例**

```c
/* isblank example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  char c;
  int i=0;
  char str[]="Example sentence to test isblank\n";
  while (str[i])
  {
    c=str[i];
    if (isblank(c)) c='\n';
    putchar (c);
    i++;
  }
  return 0;
}
```

---

### `iscntrl`

```c
int iscntrl ( int c );
```

**功能**　检查字符是否为控制字符

> Check if character is a control character

**说明**　检查字符 c 是否为控制字符。控制字符是指不占据显示打印位置的字符（这与可打印字符相反，可使用 isprint 检查）。对于标准 ASCII 字符集（由 "C" 区域设置使用），控制字符是 ASCII 码 0x00（NUL）到 0x1f（US），以及 0x7f（DEL）。关于不同 ctype 函数对标准 ANSII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，存在一个区域设置特定的模板版本函数 iscntrl，位于 `<locale>` 头文件中。

> Checks whether c is a control character. A control character is a character that does not occupy a printing position on a display (this is the opposite of a printable character, checked with isprint). For the standard ASCII character set (used by the "C" locale), control characters are those between ASCII codes 0x00 (NUL) and 0x1f (US), plus 0x7f (DEL). For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (iscntrl) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是一个控制字符，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a control character. Zero (i.e., ) otherwise.

**示例**

```c
/* iscntrl example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="first line \n second line \n";
  while (!iscntrl(str[i]))
  {
    putchar (str[i]);
    i++;
  }
  return 0;
}
```

---

### `isdigit`

```c
int isdigit ( int c );
```

**功能**　检查字符是否为十进制数字

> Check if character is decimal digit

**说明**　检查字符 c 是否为十进制数字字符。十进制数字包括：0 1 2 3 4 5 6 7 8 9。关于不同ctype函数对标准ASCII字符集每个字符的返回值的详细图表，请参见`<cctype>`头文件的参考。在C++中，`<locale>`头文件中存在一个本地化特定的模板版本的isdigit函数。

> Checks whether c is a decimal digit character. Decimal digits are any of: 0 1 2 3 4 5 6 7 8 9 For a detailed chart on what the different ctype functions return for each character of the standard ASCII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isdigit) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果确实是一个十进制数字，则返回非零值（即，）。否则返回零（即，）。

> A value different from zero (i.e., ) if indeed is a decimal digit. Zero (i.e., ) otherwise.

**示例**

```c
/* isdigit example */
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>
int main ()
{
  char str[]="1776ad";
  int year;
  if (isdigit(str[0]))
  {
    year = atoi (str);
    printf ("The year that followed %d was %d.\n",year,year+1);
  }
  return 0;
}
```

---

### `isgraph`

```c
int isgraph ( int c );
```

**功能**　检查字符是否有图形表示

> Check if character has graphical representation

**说明**　检查字符 c 是否具有图形表示。具有图形表示的字符是指所有可以打印的字符（由 isprint 确定），除了空格字符 (' ')。有关不同 ctype 函数对标准 ASCII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，`<locale>` 头文件中存在一个区域设置特定的模板版本的 isgraph 函数。

> Checks whether c is a character with graphical representation. The characters with graphical representation are all those characters than can be printed (as determined by isprint) except the space character (' '). For a detailed chart on what the different ctype functions return for each character of the standard ASCII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isgraph) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　非零值（即，如果确实有图形表示作为字符），否则为零（即，）。

> A value different from zero (i.e., ) if indeed has a graphical representation as character. Zero (i.e., ) otherwise.

**示例**

```c
/* isgraph example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  FILE * pFile;
  int c;
  pFile=fopen ("myfile.txt","r");
  if (pFile)
  {
    do {
      c = fgetc (pFile);
      if (isgraph(c)) putchar (c);
    } while (c != EOF);
    fclose (pFile);
  }
}
```

---

### `islower`

```c
int islower ( int c );
```

**功能**　检查字符是否为小写字母

> Check if character is lowercase letter

**说明**　检查字符 c 是否为小写字母。注意，哪些字符被认为是字母可能取决于使用的区域设置；在默认的 "C" 区域设置中，小写字母是：a b c d e f g h i j k l m n o p q r s t u v w x y z。其他区域设置可能会认为不同的字符集为小写字母，但永远不会包括那些返回 true 的 iscntrl、isdigit、ispunct 或 isspace 函数的字符。有关不同 ctype 函数对标准 ANSII 字符集每个字符的返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，区域设置特定的模板版本 (islower) 存在于 `<locale>` 头文件中。

> Checks whether c is a lowercase letter. Notice that what is considered a letter may depend on the locale being used; In the default "C" locale, a lowercase letter is any of: a b c d e f g h i j k l m n o p q r s t u v w x y z. Other locales may consider a different selection of characters as lowercase characters, but never characters that returns true for iscntrl, isdigit, ispunct or isspace. For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (islower) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是一个小写字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is a lowercase alphabetic letter. Zero (i.e., ) otherwise.

**示例**

```c
/* islower example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="Test String.\n";
  char c;
  while (str[i])
  {
    c=str[i];
    if (islower(c)) c=toupper(c);
    putchar (c);
    i++;
  }
  return 0;
}
```

---

### `isprint`

```c
int isprint ( int c );
```

**功能**　检查字符是否可打印

> Check if character is printable

**说明**　检查字符 c 是否为可打印字符。可打印字符是指可以在显示设备上占据打印位置的字符（这与控制字符相反，可以使用 iscntrl 检查）。对于标准 ASCII 字符集（由 "C" 区域设置使用），可打印字符是所有 ASCII 码大于 0x1f（US）的字符，除了 0x7f（DEL）。isgraph 返回的情况与 isprint 相同，但不包括空格字符 (' ')，isprint 认为空格字符为真，而 isgraph 则为假。有关不同 ctype 函数在标准 ANSII 字符集中的返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，`<locale>` 头文件中存在一个针对特定区域设置的模板版本的 isprint 函数。

> Checks whether c is a printable character. A printable character is a character that occupies a printing position on a display (this is the opposite of a control character, checked with iscntrl). For the standard ASCII character set (used by the "C" locale), printing characters are all with an ASCII code greater than 0x1f (US), except 0x7f (DEL). isgraph returns true for the same cases as isprint except for the space character (' '), which returns true when checked with isprint but false when checked with isgraph. For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isprint) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是可打印字符，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is a printable character. Zero (i.e., ) otherwise.

**示例**

```c
/* isprint example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="first line \n second line \n";
  while (isprint(str[i]))
  {
    putchar (str[i]);
    i++;
  }
  return 0;
}
```

---

### `ispunct`

```c
int ispunct ( int c );
```

**功能**　检查字符是否为标点符号字符

> Check if character is a punctuation character

**说明**　检查字符 c 是否为标点符号。标准 "C" 区域设置将所有图形字符（如 isgraph 所示）但不是字母数字字符（如 isalnum 所示）视为标点符号。其他区域设置可能认为不同的字符集是标点符号，但在任何情况下，它们都是图形字符但不是字母数字字符。有关不同 ctype 函数对标准 ANSII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，区域设置特定的模板版本 (ispunct) 存在于 `<locale>` 头文件中。

> Checks whether c is a punctuation character. The standard "C" locale considers punctuation characters all graphic characters (as in isgraph) that are not alphanumeric (as in isalnum). Other locales may consider a different selection of characters as punctuation characters, but in any case they are isgraph but not isalnum. For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (ispunct) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是标点字符，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a punctuation character. Zero (i.e., ) otherwise.

**示例**

```c
/* ispunct example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  int cx=0;
  char str[]="Hello, welcome!";
  while (str[i])
  {
    if (ispunct(str[i])) cx++;
    i++;
  }
  printf ("Sentence contains %d punctuation characters.\n", cx);
  return 0;
}
```

---

### `isspace`

```c
int isspace ( int c );
```

**功能**　检查字符是否为空白字符

> Check if character is a white-space

**说明**　检查字符 c 是否为空格字符。对于"C"区域设置，空格字符包括：' '(0x20) 空格 (SPC) '\t'(0x09) 水平制表符 (TAB) '\n'(0x0a) 新行 (LF) '\v'(0x0b) 垂直制表符 (VT) '\f'(0x0c) 回车 (FF) '\r'(0x0d) 制表符 (CR) 其他区域设置可能将不同的字符视为空格字符，但永远不会将 isalnum 返回 true 的字符视为空格字符。有关不同ctype函数对标准ASCII字符集每个字符的返回值的详细图表，请参见`<cctype>`头文件的参考。在C++中，`<locale>`头文件中存在一个针对特定区域设置的模板版本的 isspace 函数。

> Checks whether c is a white-space character. For the "C" locale, white-space characters are any of: ' '(0x20)space (SPC) '\t'(0x09)horizontal tab (TAB) '\n'(0x0a)newline (LF) '\v'(0x0b)vertical tab (VT) '\f'(0x0c)feed (FF) '\r'(0x0d)carriage return (CR) Other locales may consider a different selection of characters as white-spaces, but never a character that returns true for isalnum. For a detailed chart on what the different ctype functions return for each character of the standard ASCII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isspace) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果确实是一个空白字符，则返回一个非零值（即，1）。否则返回零（即，0）。

> A value different from zero (i.e., ) if indeed is a white-space character. Zero (i.e., ) otherwise.

**示例**

```c
/* isspace example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  char c;
  int i=0;
  char str[]="Example sentence to test isspace\n";
  while (str[i])
  {
    c=str[i];
    if (isspace(c)) c='\n';
    putchar (c);
    i++;
  }
  return 0;
}
```

---

### `isupper`

```c
int isupper ( int c );
```

**功能**　检查字符是否为大写字母

> Check if character is uppercase letter

**说明**　检查参数 c 是否为大写字母。注意，哪些字符被认为是字母可能取决于使用的区域设置；在默认的 "C" 区域设置中，大写字母是 A、B、C、D、E、F、G、H、I、J、K、L、M、N、O、P、Q、R、S、T、U、V、W、X、Y、Z 中的任意一个。其他区域设置可能认为不同的字符为大写字母，但永远不会是 iscntrl、isdigit、ispunct 或 isspace 返回 true 的字符。有关不同 ctype 函数对标准 ANSII 字符集每个字符返回值的详细图表，请参见 `<cctype>` 头文件的参考。在 C++ 中，区域设置特定的模板版本 (isupper) 存在于 `<locale>` 头文件中。

> Checks if parameter c is an uppercase alphabetic letter. Notice that what is considered a letter may depend on the locale being used; In the default "C" locale, an uppercase letter is any of: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z. Other locales may consider a different selection of characters as uppercase characters, but never characters that returns true for iscntrl, isdigit, ispunct or isspace. For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isupper) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是大写字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is an uppercase alphabetic letter. Zero (i.e., ) otherwise.

**示例**

```c
/* isupper example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="Test String.\n";
  char c;
  while (str[i])
  {
    c=str[i];
    if (isupper(c)) c=tolower(c);
    putchar (c);
    i++;
  }
  return 0;
}
```

---

### `isxdigit`

```c
int isxdigit ( int c );
```

**功能**　检查字符是否为十六进制数字

> Check if character is hexadecimal digit

**说明**　检查字符 c 是否为十六进制数字字符。十六进制数字包括：0 1 2 3 4 5 6 7 8 9 a b c d e f A B C D E F 有关不同ctype函数对标准ANSII字符集每个字符返回值的详细图表，请参见`<cctype>`头文件的参考。在C++中，`<locale>`头文件中存在一个区域设置特定的模板版本的isxdigit函数。

> Checks whether c is a hexdecimal digit character. Hexadecimal digits are any of: 0 1 2 3 4 5 6 7 8 9 a b c d e f A B C D E F For a detailed chart on what the different ctype functions return for each character of the standard ANSII character set, see the reference for the `<cctype>` header. In C++, a locale-specific template version of this function (isxdigit) exists in header `<locale>`.

**参数**　c : 要检查的字符，转换为 int 类型，或 EOF。

> c : Character to be checked, casted to an int, or EOF.

**返回**　如果 是一个十六进制数字，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a hexadecimal digit. Zero (i.e., ) otherwise.

**示例**

```c
/* isxdigit example */
#include <stdio.h>
#include <stdlib.h>
#include <ctype.h>
int main ()
{
  char str[]="ffff";
  long int number;
  if (isxdigit(str[0]))
  {
    number = strtol (str,NULL,16);
    printf ("The hexadecimal number %lx is %ld.\n",number,number);
  }
  return 0;
}
```

---

### `tolower`

```c
int tolower ( int c );
```

**功能**　将大写字母转换为小写字母

> Convert uppercase letter to lowercase

**说明**　将c转换为其小写等价项，如果c是大写字母且有小写等价项。如果没有这样的转换，则返回c不变。注意，哪些字符被认为是字母可能取决于使用的区域设置；在默认的"C"区域设置中，大写字母是：A B C D E F G H I J K L M N O P Q R S T U V W X Y Z，分别对应于：a b c d e f g h i j k l m n o p q r s t u v w x y z。在其他区域设置中，如果一个大写字母有多个对应的小写字符，则此函数对相同的c值总是返回同一个字符。在C++中，区域设置特定的模板版本（tolower）存在于头文件`<locale>`中。

> Converts c to its lowercase equivalent if c is an uppercase letter and has a lowercase equivalent. If no such conversion is possible, the value returned is c unchanged. Notice that what is considered a letter may depend on the locale being used; In the default "C" locale, an uppercase letter is any of: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z, which translate respectively to: a b c d e f g h i j k l m n o p q r s t u v w x y z. In other locales, if an uppercase character has more than one correspondent lowercase character, this function always returns the same character for the same value of c. In C++, a locale-specific template version of this function (tolower) exists in header `<locale>`.

**参数**　c : 要转换的字符（_casted to an int），或 EOF。

> c : Character to be converted, casted to an int, or EOF.

**返回**　如果存在对应的小写值，则返回该值；否则，返回原值不变。返回值可以隐式转换为。

> The lowercase equivalent to , if such value exists, or (unchanged) otherwise. The value is returned as an value that can be implicitly casted to .

**示例**

```c
/* tolower example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="Test String.\n";
  char c;
  while (str[i])
  {
    c=str[i];
    putchar (tolower(c));
    i++;
  }
  return 0;
}
```

---

### `toupper`

```c
int toupper ( int c );
```

**功能**　将小写字母转换为大写字母

> Convert lowercase letter to uppercase

**说明**　如果字符c是小写字母且有对应的大写字母，则将其转换为大写。否则，返回值不变。注意，哪些字符被认为是字母可能取决于使用的区域设置；在默认的"C"区域设置中，小写字母是a b c d e f g h i j k l m n o p q r s t u v w x y z，分别对应A B C D E F G H I J K L M N O P Q R S T U V W X Y Z。在其他区域设置中，如果一个小写字母有多个对应的大写字母字符，此函数总是对相同的c值返回同一个字符。在C++中，区域设置特定的模板版本（toupper）存在于头文件`<locale>`中。

> Converts c to its uppercase equivalent if c is a lowercase letter and has an uppercase equivalent. If no such conversion is possible, the value returned is c unchanged. Notice that what is considered a letter may depend on the locale being used; In the default "C" locale, a lowercase letter is any of: a b c d e f g h i j k l m n o p q r s t u v w x y z, which translate respectively to: A B C D E F G H I J K L M N O P Q R S T U V W X Y Z. In other locales, if a lowercase character has more than one correspondent uppercase character, this function always returns the same character for the same value of c. In C++, a locale-specific template version of this function (toupper) exists in header `<locale>`.

**参数**　c : 要转换的字符（_casted to an int），或 EOF。

> c : Character to be converted, casted to an int, or EOF.

**返回**　如果存在这样的值，则返回其大写等价值，否则返回原值不变。该值以可以隐式转换为的形式返回。

> The uppercase equivalent to , if such value exists, or (unchanged) otherwise. The value is returned as an value that can be implicitly casted to .

**示例**

```c
/* toupper example */
#include <stdio.h>
#include <ctype.h>
int main ()
{
  int i=0;
  char str[]="Test String.\n";
  char c;
  while (str[i])
  {
    c=str[i];
    putchar (toupper(c));
    i++;
  }
  return 0;
}
```

---

<a id="cerrno"></a>

## `<errno.h>` / `<cerrno>`

### `errno`

```c
int
```

**功能**　上次错误编号

> Last error number

**说明**　这个宏展开为一个可修改的左值，类型为 int。因此，程序可以读取和修改它。在程序启动时，errno 被设置为零，任何标准 C 库函数都可以将其值修改为非零值，通常用于表示特定类别的错误（没有库函数会在更改后将其值重新设置为零）。程序也可以修改其值。事实上，如果这个变量打算在库函数调用后用于错误检查，那么在调用前程序应该将其重置为零（因为任何之前的库函数调用都可能已经改变了它的值）。声明 errno 的同一个头文件（`<cerrno>`）还至少声明了以下非零值的宏常量：宏意义当 errno 被设置为此 EDOM 域错误：某些数学函数只对特定实数值定义，称为其域，例如平方根函数只对非负数定义。因此，如果调用时传入负数参数，sqrt 函数将 errno 设置为 EDOM。ERANGE 范围错误：变量可以表示的值范围是有限的。例如，数学函数如 pow 可能会超出浮点变量可表示的范围，或者函数如 strtod 可能会遇到超过可表示值范围的数字序列。在这些情况下，errno 被设置为 ERANGE。EILSEQ 非法序列：多字节字符序列可能有一组有效的序列。当使用 mbrtowc 等函数将一组多字节字符翻译时，如果遇到无效序列，errno 将被设置为 EILSEQ。标准库函数可以将其值设置为任何值（不仅限于上述可移植值）。特定的库实现可以在该头文件中定义额外的名称。C++11 扩展了必须在该头文件中定义的基本值集，包括许多 POSIX 环境中也可用的名称，使可移植的 errno 值总数增加到 78 个。完整的列表请参见 errc。与 errno 值相关的特定错误消息可以通过 strerror 函数获取，也可以直接使用函数 perror 打印。在 C++ 中，errno 总是声明为宏，但在 C 中，它也可能实现为具有外部链接的 int 对象。

> This macro expands to a modifiable lvalue of type int. Therefore, it can be both read and modified by a program. errno is set to zero at program startup, and any function of the standard C library can modify its value to some value different from zero, generally to signal specific categories of error (no library function sets its value back to zero once changed). A program can also modify its value. In fact, if this variable is intended to be used for error checking after a library function call, it should be reset by the program to zero before the call (since any previous call to a library function may have altered its value). The same header that declares errno (`<cerrno>`) also declares at least the following macro constants with values different from zero: macromeaning when errno is set to this EDOMDomain error: Some mathematical functions are only defined for certain real values, which is called its domain, for example the square root function is only defined for non-negative numbers, therefore the sqrt function sets errno to EDOM if called with a negative argument. ERANGERange error: The range of values that can be represented with a variable is limited. For example, mathematical functions such as pow can easily outbound the range representable by a floating point variable, or functions such as strtod can encounter sequences of digits longer than the range representable values. In these cases, errno is set to ERANGE. EILSEQIllegal sequence: Multibyte character sequence may have a restricted set of valid sequences. When a set of multibyte characters is translated by functions such as mbrtowc, errno is set to EILSEQ when an invalid sequence is encountered. The functions of the standard library may set errno to any value (not only to the portable values listed above). Particular library implementations may define additional names in this header. C++11 expands the basic set of values required to be defined in this header by including many names also available in POSIX environments, increasing the total number of portable errno values to 78. For a full list, see errc. The particular error messages associated with values of errno can be obtained using strerror or directly printed using function perror. In C++, errno is always declared as a macro, but in C it may also be implemented as an int object with external linkage.

*（原站未提供示例）*

---

<a id="cfenv"></a>

## `<fenv.h>` / `<cfenv>`

### `FE_ALL_EXCEPT`

```c
int
```

**功能**　所有异常

> All exceptions

**说明**　此宏展开为一个 int 类型的值，该值通过按位或运算组合了 `<cfenv>` 中定义的所有可能的浮点异常值。如果实现不支持任何浮点异常，则此宏定义为 0（零）。它可用于期望一个位掩码作为其参数之一的函数：feclearexcept、fegetexceptflag、feraiseexcept、fesetexceptflag 或 fetestexcept。它是实现支持的所有可能浮点异常宏值的组合，包括以下所有内容（加上其他任何特定于实现的异常）： 宏值描述 FE_DIVBYZERO 奇异错误：除以零，或某些其他无穷大结果（由有限参数引起）。 FE_INEXACT 不精确：结果不精确。 FE_INVALID 域错误：至少一个参数是函数未定义的值。 FE_OVERFLOW 溢出范围错误：结果在 magnitude 上太大，无法表示为返回类型的一个值。 FE_UNDERFLOW 下溢范围错误：结果在 magnitude 上太小，无法表示为返回类型的一个值。

> This macro expands to a value of type int that combines the value of all the possible floating-point exceptions defined in `<cfenv>` (with bitwise OR). If no floating-point exceptions are supported by the implementation, this macro is defined as 0 (zero). It can be used on functions that expect a bitmask of possible floating point exceptions as one of its arguments: feclearexcept, fegetexceptflag, feraiseexcept, fesetexceptflag, or fetestexcept. It is a combination of all of the possible floating-point exception macro values supported by the implementation, which may include any of following (plus any other additional implementation-specific exception): It is a combination of all of the possible floating-point exception macro values supported by the implementation, which includes all of the following (plus any other additional implementation-specific exception): macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type.

*（原站未提供示例）*

---

### `FE_DFL_ENV`

```c
fenv_t*
```

**功能**　默认环境设置

> Default environment

**说明**　此宏展开为一个指向 fenv_t 的指针，可用于选择 fesetenv 和 feupdateenv 函数的默认环境。默认环境是在程序启动时浮点环境的状态。

> This macro expands to a pointer to fenv_t that can be used to select the default environment for functions fesetenv and feupdateenv. The default environment is the state of the floating-point environment on program startup.

*（原站未提供示例）*

---

### `FE_DIVBYZERO`

```c
int
```

**功能**　错误异常

> Pole error exception

**说明**　此宏展开为一个整数值，该值标识因极点错误而引发的浮点异常。极点错误发生在运算结果为无穷大时，例如除以零或 log(0.0)。它定义为一个确切的2的幂次方值，允许将多个浮点异常通过按位或操作符（|）组合成单一值：宏值描述FE_DIVBYZERO极点错误：除以零或其他无穷大的结果（来自有限参数）。FE_INEXACT不精确：结果不是精确的。FE_INVALID域错误：至少一个参数是函数未定义的值。FE_OVERFLOW溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。FE_UNDERFLOW下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。FE_ALL_EXCEPT所有异常（选择实现支持的所有异常）。某些库实现可能支持额外的浮点异常值（其对应的宏也以FE_开头）。库在`<fenv.h>`中仅定义它们支持的宏值（其他宏可能未定义）。如果 math_errhandling 设置了 MATH_ERREXCEPT，则 FE_DIVBYZERO 总是被定义。至少所有上述宏值在`<cfenv>`中都被定义（即使实现不支持这些值）。

> This macro expands to a value of type int that identifies the floating-point exception raised on pole errors. Pole errors occur when an operation has a result that is asymptotically infinite, such as divisions by zero, or log(0.0). It is defined as a value that is an exact power of two, allowing several floating-point exceptions to be combined (using the bitwise OR operator: |) into a single value: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). FE_DIVBYZERO is always defined if math_errhandling has MATH_ERREXCEPT set. At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

*（原站未提供示例）*

---

### `FE_DOWNWARD`

```c
int
```

**功能**　向下取整方向模式

> Downward rounding direction mode

**说明**　此宏展开为一个整数值，标识函数 fegetround 和 fesetround 的向下舍入方向模式。将 x 向下舍入选择不大于 x 的最大可能值。可能的舍入方向模式包括： - FE_DOWNWARD 向下舍入 - FE_TONEAREST 舍入到最接近 - FE_TOWARDZERO 朝零舍入 - FE_UPWARD 向上舍入

> This macro expands to a value of type int that identifies the downward rounding direction mode for functions fegetround and fesetround. Rounding x downward selects the largest possible value that is not greater than x. Possible rounding direction modes are: macro valuedescription FE_DOWNWARDRound downward. FE_TONEARESTRound to nearest. FE_TOWARDZERORound toward zero. FE_UPWARDRound upward.

*（原站未提供示例）*

---

### `FE_INEXACT`

```c
int
```

**功能**　不准确结果异常

> Inexact result exception

**说明**　此宏展开为一种整数类型值，该值标识因不准确结果而引发的浮点异常。不准确异常用于指示当运算的结果无法用精确的精度表示（例如大多数实现中的1.0/3.0或sqrt(2.0)）或函数因其他原因无法产生精确结果时。它定义为一个确切的2的幂值，允许将多个浮点异常结合成单一值（使用按位或运算符：|）。宏值描述如下： - FE_DIVBYZERO：极值错误：除以零，或从有限参数得到的无穷大结果。 - FE_INEXACT：不准确：结果不是精确的。 - FE_INVALID：域错误：至少一个参数是函数未定义的值。 - FE_OVERFLOW：溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。 - FE_UNDERFLOW：下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。 - FE_ALL_EXCEPT：所有异常（选择实现支持的所有异常）。 某些库实现可能支持额外的浮点异常值（其对应的宏也以FE_开头）。库在`<fenv.h>`中仅定义它们支持的宏值（其他宏可能未定义）。至少所有上述宏值在`<cfenv>`中被定义（即使未由实现支持）。

> This macro expands to a value of type int that identifies the floating-point exception raised on inexact results. Inexact exceptions are raised to signal when the return type of an operation cannot represent the result with exact accuracy (such as 1.0/3.0 or sqrt(2.0) on most implementations), or when a function cannot produce an exact result for some other reason. It is defined as a value that is an exact power of two, allowing several floating-point exceptions to be combined (using the bitwise OR operator: |) into a single value: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

*（原站未提供示例）*

---

### `FE_INVALID`

```c
int
```

**功能**　无效参数异常

> Invalid argument exception

**说明**　此宏展开为一个整数值，该值标识因无效参数引发的浮点异常。无效参数异常用于信号传递给函数的参数超出了其定义域（即，该函数对该值未定义），例如 sqrt(-1.0)。引发此异常的函数返回值是未指定的。FE_INVALID 定义为一个确切的2的幂值，允许将多个浮点异常结合成单一值（使用按位或运算符：|）：宏值描述 FE_DIVBYZERO 奇异错误：除以零，或从有限参数得到的其他渐近无穷结果。FE_INEXACT 不精确：结果不是精确的。FE_INVALID 域错误：至少有一个参数是函数未定义的值。FE_OVERFLOW 溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。FE_UNDERFLOW 下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库在 `<fenv.h>` 中仅定义它们支持的上述宏值（其他宏值可能未定义）。如果 math_errhandling 设置了 MATH_ERREXCEPT，则 FE_INVALID 总是被定义。至少所有上述宏值在 `<cfenv>` 中都被定义（即使实现不支持这些值）。

> This macro expands to a value of type int that identifies the floating-point exception raised on invalid arguments. Invalid argument exceptions are raised to signal that the argument passed to a function is out of its domain (i.e., the function is not defined for that value), such as sqrt(-1.0). The value returned by a function that raises this exception is unspecified. FE_INVALID is defined as a value that is an exact power of two, allowing several floating-point exceptions to be combined (using the bitwise OR operator: |) into a single value: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). FE_INVALID is always defined if math_errhandling has MATH_ERREXCEPT set. At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

*（原站未提供示例）*

---

### `FE_OVERFLOW`

```c
int
```

**功能**　溢出范围错误异常

> Overflow range error exception

**说明**　此宏展开为一种 int 类型的值，该值标识在溢出范围错误时引发的浮点异常。溢出范围错误发生在运算结果无法表示为其返回类型值的情况，因为其大小超出范围（无论是正号还是负号）。当默认舍入模式生效且运算溢出时，返回一个正或负的 HUGE_VAL（或 HUGE_VALF 或 HUGE_VALL）。FE_OVERFLOW 定义为一个确切的 2 的幂值，允许将多个浮点异常结合（使用按位或运算符：|）成单一值。宏值描述如下： - FE_DIVBYZERO 奇点错误：除以零，或从有限参数得到的渐近无穷结果。 - FE_INEXACT 不精确：结果不精确。 - FE_INVALID 域错误：至少一个参数是函数未定义的值。 - FE_OVERFLOW 溢出范围错误：结果的大小超出返回类型值的表示范围。 - FE_UNDERFLOW 下溢范围错误：结果的大小太小，无法表示为返回类型的值。 - FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。 某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库在 `<fenv.h>` 中仅定义它们支持的宏值（其他宏可能未定义）。如果 math_errhandling 设置了 MATH_ERREXCEPT，则 FE_OVERFLOW 总是被定义。至少所有上述宏值在 `<cfenv>` 中被定义（即使未由实现支持）。

> This macro expands to a value of type int that identifies the floating-point exception raised on overflow range errors. Overflow range errors occur when the result of an operation cannot be represented as a value of its return type because its magnitude is too large (with either positive or negative sign). Operations that overflow while the default rounding mode is in effect, return a positive or a negative HUGE_VAL (or HUGE_VALF or HUGE_VALL). FE_OVERFLOW is defined as a value that is an exact power of two, allowing several floating-point exceptions to be combined (using the bitwise OR operator: |) into a single value: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). FE_OVERFLOW is always defined if math_errhandling has MATH_ERREXCEPT set. At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

*（原站未提供示例）*

---

### `FE_TONEAREST`

```c
int
```

**功能**　就近舍入模式

> To-nearest rounding direction mode

**说明**　此宏展开为一个整数值，标识函数 fegetround 和 fesetround 的舍入方向模式。将 x 舍入到最接近的选择该值 closest 到 x，并且在中间情况向下舍入。可能的舍入方向模式包括： - FE_DOWNWARD：向下舍入。 - FE_TONEAREST：舍入到最接近。 - FE_TOWARDZERO：朝零舍入。 - FE_UPWARD：向上舍入。

> This macro expands to a value of type int that identifies the to-nearest rounding direction mode for functions fegetround and fesetround. Rounding x to-nearest selects the possible value that is nearest to x, with halfway cases rounded away from zero. Possible rounding direction modes are: macro valuedescription FE_DOWNWARDRound downward. FE_TONEARESTRound to nearest. FE_TOWARDZERORound toward zero. FE_UPWARDRound upward.

*（原站未提供示例）*

---

### `FE_TOWARDZERO`

```c
int
```

**功能**　朝零舍入模式

> Toward-zero rounding direction mode

**说明**　此宏展开为一个值，该值的类型为int，用于标识函数fegetround和fesetround的舍入方向模式。将x向零舍入选择的是不大于x的绝对值最近的可能值。可能的舍入方向模式包括： - 宏值描述 FE_DOWNWARD 向下舍入 FE_TONEAREST 舍入到最接近 FE_TOWARDZERO 向零舍入 FE_UPWARD 向上舍入

> This macro expands to a value of type int that identifies the toward-zero rounding direction mode for functions fegetround and fesetround. Rounding x toward zero selects the nearest possible value that is not larger in magnitude than x. Possible rounding direction modes are: macro valuedescription FE_DOWNWARDRound downward. FE_TONEARESTRound to nearest. FE_TOWARDZERORound toward zero. FE_UPWARDRound upward.

*（原站未提供示例）*

---

### `FE_UNDERFLOW`

```c
int
```

**功能**　下溢范围错误异常

> Underflow range error exception

**说明**　此宏展开为一种 int 类型的值，该值标识因下溢范围错误而引发的浮点异常。下溢范围错误发生在运算结果无法表示为其返回类型值时，因为其大小（无论是正号还是负号）太小。溢出操作返回一个未指定的值，其大小不超过最小归一化正数。是否引发此异常由实现定义：没有必须引发此异常的操作，但实现可以选择这样做。FE_UNDERFLOW 定义为一个确切的 2 的幂次方值，允许将多个浮点异常（使用按位或运算符 |）组合成单一值：宏值描述 FE_DIVBYZERO 奇异错误：除以零，或从有限参数得到的其他渐近无穷结果。FE_INEXACT 不精确：结果不是精确的。FE_INVALID 域错误：至少有一个参数是函数未定义的值。FE_OVERFLOW 超出范围错误：结果的大小超过返回类型所能表示的最大值。FE_UNDERFLOW 下溢范围错误：结果的大小太小，无法表示为返回类型的值。FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库仅在 `<fenv.h>` 中定义它们支持的宏值（其他宏值可能未被定义）。至少所有上述宏值在 `<cfenv>` 中被定义（即使实现不支持这些值）。

> This macro expands to a value of type int that identifies the floating-point exception raised on underflow range errors. Underflow range errors occur when the result of an operation cannot be represented as a value of its return type because its magnitude is too small (with either positive or negative sign). Operations that overflow return an unspecified value whose magnitude is no greater than the smallest normalized positive number. Whether an operation raises this exception is implementation-defined: there are no operations required to raise this exception, but an implementation may choose to do so. FE_UNDERFLOW is defined as a value that is an exact power of two, allowing several floating-point exceptions to be combined (using the bitwise OR operator: |) into a single value: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

*（原站未提供示例）*

---

### `FE_UPWARD`

```c
int
```

**功能**　向上取整方向模式

> Upward rounding direction mode

**说明**　此宏展开为一个整数值，标识函数 fegetround 和 fesetround 的向上舍入方向模式。将 x 向上舍入选择不大于 x 的最小可能值。可能的舍入方向模式包括： - FE_DOWNWARD：向下舍入。 - FE_TONEAREST：四舍五入。 - FE_TOWARDZERO：朝零舍入。 - FE_UPWARD：向上舍入。

> This macro expands to a value of type int that identifies the upward rounding direction mode for functions fegetround and fesetround. Rounding x upward selects the smallest possible value that is not less than x. Possible rounding direction modes are: macro valuedescription FE_DOWNWARDRound downward. FE_TONEARESTRound to nearest. FE_TOWARDZERORound toward zero. FE_UPWARDRound upward.

*（原站未提供示例）*

---

### `feclearexcept`

```c
int feclearexcept (int excepts);
```

**功能**　清除浮点异常

> Clear floating-point exceptions

**说明**　尝试清除由 excepts 指定的浮点异常。调用此函数的程序应确保在调用时启用了 pragma FENV_ACCESS。

> Attempts to clear the floating-point exceptions specified by excepts. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　excepts: 位掩码值：通过按位或操作组合的任何数量的浮点异常值，由实现支持：宏值描述 FE_DIVBYZERO 奇点错误：除以零，或从有限参数得到的无穷大结果。 FE_INEXACT 不精确：结果不精确。 FE_INVALID 域错误：至少一个参数是函数未定义的值。 FE_OVERFLOW 溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。 FE_UNDERFLOW 下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。 FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。 某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库可以在 `<fenv.h>` 中仅定义它们支持的上述宏值（其他宏值可能未定义）。至少，`<cfenv>` 中定义了上述所有宏值（即使这些值未由实现支持）。

> excepts : Bitmask value: A combination (with bitwise OR) of any number of floating-point exception values supported by the implementation: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

**返回**　0，如果中的所有异常都成功清除（或为零）。否则为非零值。

> Zero, if all exceptions in were successfully cleared (or if was zero). A non-zero value otherwise.

**示例**

```c
/* feclearexcept, fetestexcept example */
#include <stdio.h>      /* printf */
#include <math.h>       /* sqrt */
#include <fenv.h>       /* feclearexcept, fetestexcept, FE_ALL_EXCEPT, FE_INVALID */
#pragma STDC FENV_ACCESS on

int main ()
{
  feclearexcept (FE_ALL_EXCEPT);
  sqrt(-1);
  if (fetestexcept(FE_INVALID)) printf ("sqrt(-1) raises FE_INVALID\n");
  return 0;
}
```

---

### `fegetenv`

```c
int fegetenv (fenv_t* envp);
```

**功能**　获取浮点环境

> Get floating-point environment

**说明**　尝试将浮点环境的当前状态存储在由envp指向的对象中。浮点环境是一组影响浮点计算的状态标志和控制模式（包括浮点异常和舍入方向模式）。调用此函数的程序应确保在调用时启用了pragma FENV_ACCESS。

> Attempts to store the current state of the floating-point environment in the object pointed by envp. The floating point environment is a set of status flags and control modes affecting floating-point calculations (including both floating-point exceptions and the rounding direction mode). Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　envp：指向用于存储浮点环境状态的 fenv_t 对象的指针。

> envp : Pointer to a fenv_t object where the state of the floating-point environment is stored.

**返回**　如果状态成功存储，则返回 0；否则返回非零值。

> Zero, if the state was successfully stored. A non-zero value otherwise.

*（原站未提供示例）*

---

### `fegetexceptflag`

```c
int fegetexceptflag (fexcept_t* flagp, int excepts);
```

**功能**　获取浮点异常标志

> Get floating-point exception flags

**说明**　尝试将由 excepts 指定的浮点异常表示存储到由 flagp 指向的 fexcept_t 对象中。

> Attempts to store a representation of the floating-point exceptions specified by excepts into the fexcept_t object pointed by flagp.

**参数**　flagp : 指向存储表示的 fexcept_t 对象的指针。 excepts : 位掩码值：通过按位 OR 组合的任意数量的浮点异常值，由实现支持：宏值描述 FE_DIVBYZERO 极限错误：除以零，或某些其他无穷大结果（来自有限参数）。FE_INEXACT 不精确：结果不精确。FE_INVALID 域错误：至少一个参数是函数未定义的值。FE_OVERFLOW 溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。FE_UNDERFLOW 下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库可能仅在 `<fenv.h>` 中定义它们支持的上述宏值（其他宏值可能未定义）。至少所有上述宏值在 `<cfenv>` 中定义（即使未由实现支持）。

> flagp : Pointer to a fexcept_t object where the representation is stored. excepts : Bitmask value: A combination (with bitwise OR) of any number of floating-point exception values supported by the implementation: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

**返回**　0，表示表示成功存储。否则返回非零值。

> Zero, if the representation was successfully stored. A non-zero value otherwise.

*（原站未提供示例）*

---

### `fegetround`

```c
int fegetround (void);
```

**功能**　获取舍入方向模式

> Get rounding direction mode

**说明**　返回一个值，表示当前浮点环境中的舍入方向模式。此函数返回的值是否与`<cfloat>`中的FLT_ROUNDS相同是未定义的。

> Returns a value that indicates the rounding direction mode, as specified in the current floating point environment. Whether the value returned by this function is the same as FLT_ROUNDS in `<cfloat>` is unspecified.

**返回**　如果当前舍入模式由函数成功确定并且被实现支持，函数将返回一个值，对于该值定义了一个相应的宏：某些库实现可能支持额外的值（这些值对应的宏也以相同前缀开头）。

> If the current rounding mode was successfully determined by the function and is supported by the implementation, the function returns a value for which a corresponding macro is defined: Certain library implementations may support additional values (with their corresponding macros also beginning with ).

**示例**

```c
/* fegetround / rint example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* fegetround, FE_* */
#include <math.h>       /* rint */

int main ()
{
  printf ("rounding using ");
  switch (fegetround()) {
    case FE_DOWNWARD: printf ("downward"); break;
    case FE_TONEAREST: printf ("to-nearest"); break;
    case FE_TOWARDZERO: printf ("toward-zero"); break;
    case FE_UPWARD: printf ("upward"); break;
    default: printf ("unknown");
  }
  printf (" rounding:\n");

  printf ( "rint (2.3) = %.1f\n", rint(2.3) );
  printf ( "rint (3.8) = %.1f\n", rint(3.8) );
  printf ( "rint (-2.3) = %.1f\n", rint(-2.3) );
  printf ( "rint (-3.8) = %.1f\n", rint(-3.8) );
  return 0;
}
```

---

### `feholdexcept`

```c
int feholdexcept (fenv_t* envp);
```

**功能**　抑制浮点异常

> Hold floating-point exceptions

**说明**　将浮点环境的当前状态保存到由 envp 指向的对象中。然后重置当前状态，并在支持的情况下将环境置于非停止模式。非停止模式可防止浮点异常在触发时（通过陷阱或终止）中断程序的正常流程。调用此函数的程序应确保在调用时启用了 pragma FENV_ACCESS。

> Saves the current state of the floating-point environment in the object pointed by envp. It then resets the current state and -if supported- puts the environment in non-stop mode. The non-stop mode prevents floating-point exceptions from stopping the normal flow of the program when raised (with traps or abortions). Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　envp：指向用于存储浮点环境状态的 fenv_t 对象的指针。

> envp : Pointer to a fenv_t object where the state of the floating-point environment is stored.

**返回**　如果函数成功完成并设置环境到模式，则返回0；否则返回非零值。

> Zero, if the function completed successfully, including setting the environment to mode. A non-zero value otherwise.

**示例**

```c
/* feholdexcept/feupdateenv example */
#include <stdio.h>      /* printf, puts */
#include <fenv.h>       /* feholdexcept, feclearexcept, fetestexcept, feupdateenv, FE_* */
#include <math.h>       /* log */
#pragma STDC FENV_ACCESS on

double log_zerook (double x) {
  fenv_t fe;
  feholdexcept(&fe);
  x=log(x);
  feclearexcept (FE_OVERFLOW|FE_DIVBYZERO);
  feupdateenv(&fe);
  return x;
}

int main ()
{
  feclearexcept (FE_ALL_EXCEPT);
  printf ("log(0.0): %f\n", log_zerook(0.0));
  if (!fetestexcept(FE_ALL_EXCEPT))
    puts ("no exceptions raised");
  return 0;
}
```

---

### `FENV_ACCESS`

```c
#pragma STDC FENV_ACCESS on
```

**功能**　访问浮点环境

> Access to Floating-point environment

**说明**　如果设置为on，程序会通知编译器它可能会访问浮点环境以检查其状态标志（异常）或在默认控制模式之外运行。如果设置为off，编译器可以进行某些优化，这些优化可能会破坏这些测试和模式更改，因此在这种情况下访问浮点环境会导致未定义行为。此pragma的默认状态（on或off）取决于编译器设置和库实现。pragma声明应出现在以下位置之一：外部声明之外：其效果将持续到遇到另一个FENV_ACCESS pragma，或者直到翻译单元结束。复合语句内部：在这种情况下，它应在所有显式声明和语句之前出现。其效果将持续到遇到另一个FENV_ACCESS pragma（例如在嵌套的复合语句中），或直到复合语句结束。复合语句之后，pragma的状态将恢复为进入该语句之前的条件。如果此pragma出现在其他上下文中，行为是未定义的。当此pragma指令改变状态时，浮点控制模式（如舍入方向）具有默认设置，但浮点状态标志的状态是未指定的。

> If set to on, the program informs the compiler that it might access the floating-point environment to test its status flags (exceptions) or run under control modes other than the one by default. If set to off, the compiler may perform certain optimizations that can subvert these tests and mode changes, and thus accessing the floating-point environment in the cases described above, causes undefined behavior. Whether the state of this pragma by default is on or off depends on the compiler settings and library implementation. The pragma declaration shall occur either: outside any external declaration: Its effects last until another FENV_ACCESS pragma is encountered, or until the end of the translation unit. inside a compound statement: In this case it shall precede all explicit declarations and statements. Its effects last until another FENV_ACCESS pragma is encountered (such as in a nested compound statement), or until the end of the compound statement. After the compound statement, the state of the pragma is restored to the condition it had before entering it. If this pragma appears in other contexts, the behavior is undefined. When the state is changed by this pragma directive, the floating-point control modes (such as rounding direction) have their default settings, but the state of the floating point status flags is unspecified.

*（原站未提供示例）*

---

### `feraiseexcept`

```c
int feraiseexcept (int excepts);
```

**功能**　引发浮点异常

> Raise floating-point exception

**说明**　尝试引发由 excepts 指定的浮点异常。如果指定了多个异常，它们的引发顺序是不确定的。调用此函数的程序应确保在调用时启用了 pragma FENV_ACCESS。

> Attempts to raise the floating-point exceptions specified by excepts. If more than one exception is specified, the order in which they are raised is unspecified. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　excepts: 位掩码值：通过按位或操作组合的任何数量的浮点异常值，由实现支持：宏值描述 FE_DIVBYZERO 奇点错误：除以零，或从有限参数得到的无穷大结果。 FE_INEXACT 不精确：结果不精确。 FE_INVALID 域错误：至少一个参数是函数未定义的值。 FE_OVERFLOW 溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。 FE_UNDERFLOW 下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。 FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。 某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库可以在 `<fenv.h>` 中仅定义它们支持的上述宏值（其他宏值可能未定义）。至少，`<cfenv>` 中定义了上述所有宏值（即使这些值未由实现支持）。

> excepts : Bitmask value: A combination (with bitwise OR) of any number of floating-point exception values supported by the implementation: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

**返回**　0，如果中的所有异常都成功抛出（或为零）。否则为非零值。

> Zero, if all exceptions in were successfully raised (or if was zero). A non-zero value otherwise.

**示例**

```c
/* feraiseexcept example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* feraiseexcept, fetestexcept, FE_ALL_EXCEPT, FE_INVALID */
#pragma STDC FENV_ACCESS on

double fn (double x) {  /* some function for which zero is a domain error */
  if (x==0.0) feraiseexcept(FE_INVALID);
  return x;
}

int main ()
{
  feclearexcept (FE_ALL_EXCEPT);
  fn (0.0);
  if (fetestexcept(FE_INVALID)) printf ("FE_INVALID raised\n");
  return 0;
}
```

---

### `fesetenv`

```c
int fesetenv (const fenv_t* envp);
```

**功能**　设置浮点环境

> Set floating-point environment

**说明**　尝试将由指针envp指向的对象表示的浮点环境状态进行设置。浮点环境是一组影响浮点计算的状态标志和控制模式（包括浮点异常和舍入方向模式）。如果成功，该函数会改变当前的浮点环境状态，而不实际引发此类状态下指定的异常。调用此函数的程序应确保在调用时启用了pragma FENV_ACCESS。

> Attempts to establish the state of the floating-point environment as represented by the object pointed by envp. The floating point environment is a set of status flags and control modes affecting floating-point calculations (including both floating-point exceptions and the rounding direction mode). If successful, the function changes the current state of the floating-point environment without actually raising the exceptions specified in such state. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　envp : 一个指向 fenv_t 值的指针（由之前的 fegetenv 或 feholdexcept 调用填充），或者一个浮点环境宏值：描述 FE_DFL_ENV 默认浮点环境（与程序启动时相同）。某些库实现可能支持额外的浮点环境状态值（其对应的宏也以 FE_ 开头）。

> envp : Either a pointer to a fenv_t value (filled by a previous call to fegetenv or feholdexcept), or one of the floating-point environment macro values: valuedescription FE_DFL_ENVDefault floating-point environment (the same as at program startup). Certain library implementations may support additional floating-point environment state values (with their corresponding macros also beginning with FE_).

**返回**　如果状态成功建立，则返回 0；否则返回非零值。

> Zero, if the state was successfully established. A non-zero value otherwise.

*（原站未提供示例）*

---

### `fesetexceptflag`

```c
int fesetexceptflag (const fexcept_t* flagp, int excepts);
```

**功能**　设置浮点异常标志

> Set floating-point exception flags

**说明**　尝试使用由 excepts 指示的异常，并将状态设置为 flagp 所指向的对象中的状态。如果成功，该函数会更改当前的浮点环境状态，设置请求的异常标志，但不会实际引发这些异常。调用此函数的程序应确保在调用时启用了 pragma FENV_ACCESS。

> Attempts to set the exceptions indicated by excepts with the states stored in the object pointed by flagp. If successful, the function changes the current state of the floating-point environment, setting the requested exception flags, but without actually raising the exceptions. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　flagp : 指向一个 fexcept_t 对象的指针，该对象表示浮点异常。flagp 所指向的值应当是通过调用 fegetexceptflag 函数设置的，并且至少包含了 excepts 指定的异常。 excepts : 位掩码值：使用按位或组合的任意数量的由实现支持的浮点异常值：宏值描述 FE_DIVBYZERO 奇异错误：除零或其他从有限参数得到的无穷结果。FE_INEXACT 不精确：结果不是精确的。FE_INVALID 域错误：至少一个参数是函数未定义的值。FE_OVERFLOW 溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。FE_UNDERFLOW 下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库可能仅在 `<fenv.h>` 中定义它们支持的上述宏值（其他宏值可能未定义）。即使不被实现支持，`<cfenv>` 中至少定义了上述所有宏值。

> flagp : Pointer to a fexcept_t object with a representation of floating-point exceptions. The value pointed by flagp shall have been previously set by a call to fegetexceptflag with at least the exceptions specified by excepts. excepts : Bitmask value: A combination (with bitwise OR) of any number of floating-point exception values supported by the implementation: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

**返回**　如果函数成功设置了标志（或其原本为零），则返回0。否则返回非零值。

> Zero, if the function successfully set the flags in the (or if was zero). A non-zero value otherwise.

*（原站未提供示例）*

---

### `fesetround`

```c
int fesetround (int rdir);
```

**功能**　设置舍入方向模式

> Set rounding direction mode

**说明**　将rdir设置为当前浮点环境的舍入方向模式。调用此函数的程序应确保在调用时启用了pragma FENV_ACCESS。

> Sets rdir as the current rounding direction mode for the floating point environment. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　rdir : 一种定义的舍入方向模式：宏值描述 FE_DOWNWARD 向下舍入。 FE_TONEAREST 向最接近的数舍入。 FE_TOWARDZERO 向零舍入。 FE_UPWARD 向上舍入。 某些库实现可能支持额外的浮点舍入方向值（其对应的宏也以 FE_ 开头）。库在 `<fenv.h>` 中仅定义它们支持的上述宏值（其他宏值可能未被定义）。`<cfenv>` 至少定义了上述所有宏值。如果传递的 int 值不是这些宏定义的值，函数不会改变舍入方向模式并返回非零值。

> rdir : One of the values defined as rounding direction mode: macro valuedescription FE_DOWNWARDRound downward. FE_TONEARESTRound to nearest. FE_TOWARDZERORound toward zero. FE_UPWARDRound upward. Certain library implementations may support additional floating-point rounding directions values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>`. If an int value other than those defined by these macros is passed, the function does not change the rounding direction mode and returns a non-zero value.

**返回**　如果请求的舍入方向设置成功，则返回 0。否则返回非零值。

> Zero, if the requested rounding direction was successfully set. Otherwise, a non-zero value.

**示例**

```c
/* fesetround example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* fesetround, FE_* */
#include <math.h>       /* rint */
#pragma STDC FENV_ACCESS on

int main ()
{
  printf ("rounding -3.8:\n");

  fesetround(FE_DOWNWARD);
  printf ("FE_DOWNWARD: %.1f\n", rint(-3.8));

  fesetround(FE_TONEAREST);
  printf ("FE_TONEAREST: %.1f\n", rint(-3.8));

  fesetround(FE_TOWARDZERO);
  printf ("FE_TOWARDZERO: %.1f\n", rint(-3.8));

  fesetround(FE_UPWARD);
  printf ("FE_UPWARD: %.1f\n", rint(-3.8));
  return 0;
}
```

---

### `fetestexcept`

```c
int fetestexcept (int excepts);
```

**功能**　测试浮点异常

> Test for floating-point exceptions

**说明**　返回当前设置的异常，其中异常由 excepts 指定。返回值是 floating 点环境当前设置的 excepts 子集的按位或表示。如果没有在 excepts 中指定的异常当前被设置，则返回零。调用此函数的程序应确保在调用时启用了 pragma FENV_ACCESS。

> Returns the exceptions currently set, among those specified by excepts. The value returned is the bitwise OR representation of the subset of excepts that are currently set in the floating point environment. Or zero, if none of the exceptions in excepts are currently set. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　excepts: 位掩码值：通过按位或操作组合的任何数量的浮点异常值，由实现支持：宏值描述 FE_DIVBYZERO 奇点错误：除以零，或从有限参数得到的无穷结果。 FE_INEXACT 不精确：结果不精确。 FE_INVALID 域错误：至少一个参数是函数未定义的值。 FE_OVERFLOW 溢出范围错误：结果的绝对值太大，无法表示为返回类型的值。 FE_UNDERFLOW 下溢范围错误：结果的绝对值太小，无法表示为返回类型的值。 FE_ALL_EXCEPT 所有异常（选择实现支持的所有异常）。 某些库实现可能支持额外的浮点异常值（其对应的宏也以 FE_ 开头）。库可以在 `<fenv.h>` 中仅定义它们支持的上述宏值（其他宏值可能未定义）。至少，`<cfenv>` 中定义了上述所有宏值（即使这些值未由实现支持）。

> excepts : Bitmask value: A combination (with bitwise OR) of any number of floating-point exception values supported by the implementation: macro valuedescription FE_DIVBYZEROPole error: division by zero, or some other asymptotically infinite result (from finite arguments). FE_INEXACTInexact: the result is not exact. FE_INVALIDDomain error: At least one of the arguments is a value for which the function is not defined. FE_OVERFLOWOverflow range error: The result is too large in magnitude to be represented as a value of the return type. FE_UNDERFLOWUnderflow range error: The result is too small in magnitude to be represented as a value of the return type. FE_ALL_EXCEPTAll exceptions (selects all of the exceptions supported by the implementation). Certain library implementations may support additional floating-point exception values (with their corresponding macros also beginning with FE_). Libraries may define in `<fenv.h>` only the macro values above they support (the others may not be defined). At least all of the above macro values are defined in `<cfenv>` (even if not supported by the implementation).

**返回**　如果中的任何异常未设置，则返回0。否则，返回当前设置的异常（在 中）。

> Zero, if none of the exceptions in are set. Otherwise, the exceptions (among those of ) currently set.

**示例**

```c
/* fetestexcept example */
#include <stdio.h>      /* puts */
#include <fenv.h>       /* feraiseexcept, fetestexcept, FE_* */
#pragma STDC FENV_ACCESS on

double fn (double x) {
  /* some function for which zero is a domain and range error */
  if (x==0.0) feraiseexcept(FE_INVALID|FE_OVERFLOW);
  return x;
}

int main ()
{
  int fe;

  feclearexcept (FE_ALL_EXCEPT);
  fn (0.0);

  /* testing for single exception: */
  if (fetestexcept(FE_OVERFLOW)) puts ("FE_OVERFLOW is set");

  /* testing multiple exceptions: */
  fe = fetestexcept (FE_ALL_EXCEPT);

  puts ("The following exceptions are set:");
  if (fe & FE_DIVBYZERO) puts ("FE_DIVBYZERO");
  if (fe & FE_INEXACT)   puts ("FE_INEXACT");
  if (fe & FE_INVALID)   puts ("FE_INVALID");
  if (fe & FE_OVERFLOW)  puts ("FE_OVERFLOW");
  if (fe & FE_UNDERFLOW) puts ("FE_UNDERFLOW");

  return 0;
}
```

---

### `feupdateenv`

```c
int feupdateenv (const fenv_t* envp);
```

**功能**　更新浮点环境

> Update floating-point environment

**说明**　尝试将由指针envp指向的对象表示的浮点环境状态进行设置。然后，尝试引发在调用前浮点环境中设置的异常。调用此函数的程序应确保在调用时启用了pragma FENV_ACCESS。

> Attempts to establish the state of the floating-point environment as represented by the object pointed by envp. It then attempts to raise the exceptions that were set in the floating-point environment before the call. Programs calling this function shall ensure that pragma FENV_ACCESS is enabled for the call.

**参数**　envp : 一个指向 fenv_t 值的指针（由之前的 fegetenv 或 feholdexcept 调用填充），或者一个浮点环境宏值：描述 FE_DFL_ENV 默认浮点环境（与程序启动时相同）。某些库实现可能支持额外的浮点环境状态值（其对应的宏也以 FE_ 开头）。

> envp : Either a pointer to a fenv_t value (filled by a previous call to fegetenv or feholdexcept), or one of the floating-point environment macro values: valuedescription FE_DFL_ENVDefault floating-point environment (the same as at program startup). Certain library implementations may support additional floating-point environment state values (with their corresponding macros also beginning with FE_).

**返回**　如果成功，返回 0。否则返回非零值。

> Zero, if successful. A non-zero value otherwise.

**示例**

```c
/* feholdexcept/feupdateenv example */
#include <stdio.h>      /* printf, puts */
#include <fenv.h>       /* feholdexcept, feclearexcept, fetestexcept, feupdateenv, FE_* */
#include <math.h>       /* log */
#pragma STDC FENV_ACCESS on

double log_zerook (double x) {
  fenv_t fe;
  feholdexcept(&fe);
  x=log(x);
  feclearexcept (FE_OVERFLOW|FE_DIVBYZERO);
  feupdateenv(&fe);
  return x;
}

int main ()
{
  feclearexcept (FE_ALL_EXCEPT);
  printf ("log(0.0): %f\n", log_zerook(0.0));
  if (!fetestexcept(FE_ALL_EXCEPT))
    puts ("no exceptions raised");
  return 0;
}
```

---

### 类型 / 宏

#### `fenv_t`

**说明**　可以表示浮点环境完整状态的类型，包括其状态标志（如活跃的浮点异常）和控制模式（如舍入方向模式）。关于此类型的具体细节取决于库的实现：其值应通过调用 fegetenv 或 feholdexcept 设置，并可通过调用 fesetenv 或 feupdateenv 应用。

> Type that can represent the entire state of the floating-point environment, including its status flags (such as the active floating-point exceptions) and control modes (such as the rounding direction mode). Specifics about this type depend on the library implementation: Its value shall be set by calling either fegetenv or feholdexcept, and can be applied by calling fesetenv or feupdateenv.

#### `fexcept_t`

**说明**　可以表示所有浮点状态标志（包括活动的浮点异常以及实现与此状态相关的任何附加信息）的类型。关于此类型的具体细节取决于库的实现：其值应通过调用 fegetexceptflag 设置，并可通过调用 fesetexceptflag 应用。

> Type that can represent the state of all floating-point status flags collectively, including the active floating-point exceptions along with any additional information the implementation associates with their status. Specifics about this type depend on the library implementation: Its value shall be set by calling fegetexceptflag, and can be applied by calling fesetexceptflag.

---

<a id="clocale"></a>

## `<locale.h>` / `<clocale>`

### `localeconv`

```c
struct lconv* localeconv (void);
```

**功能**　获取数量的区域设置格式参数

> Get locale formatting parameters for quantities

**说明**　获取当前区域设置对象中提供的用于格式化数量参数的值。这些值以 struct lconv 类型的对象形式返回（参见 lconv 了解其成员的描述）。

> Retrieves the values provided in the current locale object to format parameters for quantities. These are returned in an object of type struct lconv (see lconv for the description of its members).

**返回**　指向一个结构体对象的指针，该对象的结构体类型与当前区域设置对应的值已填充。程序不应修改由该指针指向的数据。其数据可能在调用同一函数或影响这些设置的类别函数后被覆盖。

> A pointer to a structure object of the structure type with the corresponding values for the current locale filled in. The data pointed by this should not be modified by the program. Its data may be overriden by a further call to this same function or to with a category affecting these settings.

**示例**

```c
/* localeconv example */
#include <stdio.h>      /* printf */
#include <locale.h>     /* setlocale, LC_MONETARY, struct lconv, localeconv */

int main ()
{
  setlocale (LC_MONETARY,"");
  struct lconv * lc;
  lc=localeconv();
  printf ("Local Currency Symbol: %s\n",lc->currency_symbol);
  printf ("International Currency Symbol: %s\n",lc->int_curr_symbol);
  return 0;
}
```

---

### `setlocale`

```c
char* setlocale (int category, const char* locale);
```

**功能**　设置或获取区域设置

> Set or retrieve locale

**说明**　设置当前程序使用的区域设置信息，可以更改整个区域设置或其中的部分。该函数还可以通过将参数 locale 设为 NULL 来检索当前区域设置的名称。区域设置包含如何根据地理位置和语言特定设置来解释和执行某些输入/输出和转换操作的信息。大多数运行环境中，区域设置信息会根据用户偏好或本地化设置进行配置。但无论系统区域设置如何，在程序启动时，所有 C 程序都会默认设置为 "C" 区域设置，这是一种相对中立的区域设置，具有最少的区域设置信息，使得程序的结果可以预测。为了使用环境中的默认区域设置，可以将 "" 作为参数 locale 调用该函数。在程序启动时，默认选择的是 "C" 区域设置，这与调用 setlocale(LC_ALL,"C") 设置的效果相同。通过调用 setlocale(LC_ALL,"") 可以选择环境中的区域设置。此函数调用所影响的当前区域设置部分由参数 category 指定。

> Sets locale information to be used by the current program, either changing the entire locale or portions of it. The function can also be used to retrieve the current locale's name by passing NULL as the value for argument locale. Locales contain information on how to interpret and perform certain input/output and transformation operations taking into consideration location and language specific settings. Most running environments have certain locale information set according to the user preferences or localization. But, independently of this system locale, on start, all C programs have the "C" locale set, which is a rather neutral locale with minimal locale information that allows the result of programs to be predictable. In order to use the default locale set in the environment, this function can be called with "" as argument locale. On program startup, the locale selected is the "C" locale, which is the same as would be set by calling setlocale(LC_ALL,"C"). The locale settings selected in the environment can be selected by calling setlocale(LC_ALL,""). The portions of the current locale affected by a call to this function are specified by argument category.

**参数**　类别：受影响的区域设置部分。它是以下在`<clocale>`中定义的常量值之一： - LC_ALL：整个区域设置。 - LC_COLLATE：影响strcoll和strxfrm的行为。 - LC_CTYPE：影响字符处理函数（`<cctype>`中的所有函数，除了isdigit和isxdigit），以及多字节和宽字符函数。 - LC_MONETARY：影响localeconv返回的货币格式信息。 - LC_NUMERIC：影响格式化输入/输出操作和字符串格式化函数中的小数点字符，以及localeconv返回的非货币信息。 - LC_TIME：影响strftime的行为。 区域设置：包含C区域设置名称的C字符串。这些是系统特定的，但至少必须存在以下两个区域设置： - "C"：最小的"C"区域设置 - ""：环境默认区域设置 如果此参数的值为NULL，函数不会对当前区域设置进行任何更改，但当前区域设置的名称仍然由函数返回。

> category : Portion of the locale affected. It is one of the following constant values defined as macros in `<clocale>`: valuePortion of the locale affected LC_ALLThe entire locale. LC_COLLATEAffects the behavior of strcoll and strxfrm. LC_CTYPEAffects character handling functions (all functions of `<cctype>`, except isdigit and isxdigit), and the multibyte and wide character functions. LC_MONETARYAffects monetary formatting information returned by localeconv. LC_NUMERICAffects the decimal-point character in formatted input/output operations and string formatting functions, as well as non-monetary information returned by localeconv. LC_TIMEAffects the behavior of strftime. locale : C string containing the name of a C locale. These are system specific, but at least the two following locales must exist: locale namedescription "C"Minimal "C" locale ""Environment's default locale If the value of this parameter is NULL, the function does not make any changes to the current locale, but the name of the current locale is still returned by the function.

**返回**　成功时，返回一个指向C字符串的指针，该字符串标识当前设置的区域设置。如果不同部分的区域设置设置为不同的值，返回的字符串将以库实现可能不同的格式给出这些信息。如果函数未能设置新的区域设置，则不会修改此指针，并返回空指针。

> On success, A pointer to a C string identifying the locale currently set for the . If is and different portions of the locale are set to different values, the string returned gives this information in a format which may vary between library implementations. If the function failed to set a new locale, this is not modified and a null pointer is returned.

**示例**

```c
/* setlocale example */
#include <stdio.h>      /* printf */
#include <time.h>       /* time_t, struct tm, time, localtime, strftime */
#include <locale.h>     /* struct lconv, setlocale, localeconv */

int main ()
{
  time_t rawtime;
  struct tm * timeinfo;
  char buffer [80];

  struct lconv * lc;

  time ( &rawtime );
  timeinfo = localtime ( &rawtime );

  int twice=0;

  do {
    printf ("Locale is: %s\n", setlocale(LC_ALL,NULL) );

    strftime (buffer,80,"%c",timeinfo);
    printf ("Date is: %s\n",buffer);

    lc = localeconv ();
    printf ("Currency symbol is: %s\n-\n",lc->currency_symbol);

    setlocale (LC_ALL,"");
  } while (!twice++);

  return 0;
}
```

---

### `struct lconv`

```c
struct lconv;
```

**功能**　数值的格式信息

> Formatting info for numeric values

**说明**　此结构体用于存储数值格式信息，包括货币值和非货币值的写法。函数localeconv返回此类型的对象。它包含以下成员（不一定按此顺序排列）：

> This structure holds formatting information on how numeric values, both monetary and non-monetary, are to be written. The function localeconv returns an object of this type. It contains the following members (not necessarily in this in order):

*（原站未提供示例）*

---

### 类型 / 宏

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

---

<a id="cmath"></a>

## `<math.h>` / `<cmath>`

### `abs`

```c
double abs (double x); float abs (float x);long double abs (long double x);
```

**功能**　计算绝对值

> Compute absolute value

**说明**　返回 x 的绝对值：|x|。这些方便的 abs 重载仅适用于 C，而不适用于 C++。在 C 中，abs 只在 `<stdlib.h>` 中声明（操作整数值）。从 C++11 开始，此头文件 `<cmath>` 提供了针对整数类型的额外重载：这些重载在计算前将 x 显式转换为 double（T 为任何整数类型时定义）。

> Returns the absolute value of x: |x|. These convenience abs overloads are exclusive of C++. In C, abs is only declared in `<stdlib.h>` (and operates on int values). Since C++11, additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 返回其绝对值的值。

> x : Value whose absolute value is returned.

**返回**　绝对值。

> The absolute value of .

**示例**

```c
// cmath's abs example
#include <iostream>     // std::cout
#include <cmath>        // std::abs

int main ()
{
  std::cout << "abs (3.1416) = " << std::abs (3.1416) << '\n';
  std::cout << "abs (-10.6)  = " << std::abs (-10.6) << '\n';
  return 0;
}
```

---

### `acos`

```c
double acos (double x);
```

**功能**　计算反余弦

> Compute arc cosine

**说明**　返回 x 的反余弦值的主值，单位为弧度。在三角学中，反余弦是余弦的逆运算。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此函数在 ``<valarray>`` 中被重载（参见 ``<valarray>`` 的 `acos`）。此外，本头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double 类型（定义于 T 为任何整数类型时）。此函数在 ``<complex>`` 和 ``<valarray>`` 中也有重载（参见 `complex acos` 和 ``<valarray>`` 的 `acos`）。

> Returns the principal value of the arc cosine of x, expressed in radians. In trigonometrics, arc cosine is the inverse operation of cosine. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<valarray>` (see valarray acos). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex acos and valarray acos).

**参数**　x : 在区间 [-1, +1] 内的值，用于计算反余弦。如果参数超出此区间，则会发生域错误。

> x : Value whose arc cosine is computed, in the interval [-1,+1]. If the argument is out of this interval, a domain error occurs.

**返回**　主反余弦值，范围在[0,π]弧度。1 等价于 acos(1)。

> Principal arc cosine of , in the interval [0,pi] radians. One is equivalent to .

**示例**

```c
/* acos example */
#include <stdio.h>      /* printf */
#include <math.h>       /* acos */

#define PI 3.14159265

int main ()
{
  double param, result;
  param = 0.5;
  result = acos (param) * 180.0 / PI;
  printf ("The arc cosine of %f is %f degrees.\n", param, result);
  return 0;
}
```

---

### `acosh`

```c
double acosh (double x); float acoshf (float x);long double acoshl (long double x);
```

**功能**　计算反双曲余弦值

> Compute area hyperbolic cosine

**说明**　返回 x 的非负面积双曲余弦值。面积双曲余弦是双曲余弦的逆运算。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。该函数在 ``<complex>`` 中也有重载（参见 complex acosh）。

> Returns the nonnegative area hyperbolic cosine of x. The area hyperbolic cosine is the inverse operation of the hyperbolic cosine. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` (see complex acosh).

**参数**　x : 要计算反双曲余弦值的值。如果参数小于1，将发生域错误。

> x : Value whose area hyperbolic cosine is computed. If the argument is less than 1, a domain error occurs.

**返回**　非负区域双曲余弦值，范围在[0,+∞]内。注意，该值的负数也是有效的双曲余弦值。如果发生a情况： - 并且已设置：全局变量被设置为。 - 并且已设置：抛出异常。

> Nonnegative area hyperbolic cosine of , in the interval [0,+INFINITY]. Note that the negative of this value is also a valid area hyperbolic cosine of If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* acosh example */
#include <stdio.h>      /* printf */
#include <math.h>       /* acosh, exp, sinh */

int main ()
{
  double param, result;
  param = exp(2) - sinh(2);
  result = acosh(param) ;
  printf ("The area hyperbolic cosine of %f is %f radians.\n", param, result);
  return 0;
}
```

---

### `asin`

```c
double asin(double x);
```

**功能**　计算反正弦值

> Compute arc sine

**说明**　返回 x 的反正弦值，单位为弧度。在三角学中，反正弦是正弦的逆运算。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此函数在 ``<valarray>`` 中被重载（参见 ``<valarray>`` 中的 `asin`）。此外，本头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double 类型（定义于 T 为任何整数类型时）。此函数还在 ``<complex>`` 和 ``<valarray>`` 中被重载（参见 ``<complex>`` 中的 `asin` 和 ``<valarray>`` 中的 `asin`）。

> Returns the principal value of the arc sine of x, expressed in radians. In trigonometrics, arc sine is the inverse operation of sine. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<valarray>` (see valarray asin). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex asin and valarray asin).

**参数**　x : 计算反正弦值的参数，范围在[-1, +1]之间。如果参数超出此范围，则会发生域错误。

> x : Value whose arc sine is computed, in the interval [-1,+1]. If the argument is out of this interval, a domain error occurs.

**返回**　反正弦值，范围在[-π/2, +π/2]弧度。一个相当于 asin(1)。

> Principal arc sine of , in the interval [-pi/2,+pi/2] radians. One is equivalent to .

**示例**

```c
/* asin example */
#include <stdio.h>      /* printf */
#include <math.h>       /* asin */

#define PI 3.14159265

int main ()
{
  double param, result;
  param = 0.5;
  result = asin (param) * 180.0 / PI;
  printf ("The arc sine of %f is %f degrees\n", param, result);
  return 0;
}
```

---

### `asinh`

```c
double asinh (double x); float asinhf (float x);long double asinhl (long double x);
```

**功能**　计算反双曲正弦值

> Compute area hyperbolic sine

**说明**　返回 x 的反双曲正弦值。反双曲正弦是双曲正弦的逆运算。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。该函数在 ``<complex>`` 中也有重载（参见 complex asinh）。

> Returns the area hyperbolic sine of x. The area hyperbolic sine is the inverse operation of the hyperbolic sine. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` (see complex asinh).

**参数**　x : 要计算反双曲正弦值的值。

> x : Value whose area hyperbolic sine is computed.

**返回**　反双曲正弦值。

> Area hyperbolic sine of .

**示例**

```c
/* asinh example */
#include <stdio.h>      /* printf */
#include <math.h>       /* asinh, exp, cosh */

int main ()
{
  double param, result;
  param = exp(2) - cosh(2);
  result = asinh(param) ;
  printf ("The area hyperbolic sine of %f is %f.\n", param, result);
  return 0;
}
```

---

### `atan`

```c
double atan(double x);
```

**功能**　计算反正切

> Compute arc tangent

**说明**　返回 x 的反正切的主值，单位为弧度。在三角学中，反正切是正切的逆运算。请注意，由于符号的不确定性，仅凭正切值无法确定角度所在的象限。参见 atan2 以获取一个接受分数参数的替代函数。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<valarray>` 中被重载（参见 valarray atan）。此外，本头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义于 T 为任何整数类型时）。此函数还在 `<complex>` 和 `<valarray>` 中被重载（参见 complex atan 和 valarray atan）。

> Returns the principal value of the arc tangent of x, expressed in radians. In trigonometrics, arc tangent is the inverse operation of tangent. Notice that because of the sign ambiguity, the function cannot determine with certainty in which quadrant the angle falls only by its tangent value. See atan2 for an alternative that takes a fractional argument instead. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<valarray>` (see valarray atan). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex atan and valarray atan).

**参数**　x : 要计算反正切的值。

> x : Value whose arc tangent is computed.

**返回**　主反正切值，范围在[-π/2, +π/2]弧度。一个等价于atan。

> Principal arc tangent of , in the interval [-pi/2,+pi/2] radians. One is equivalent to .

**示例**

```c
/* atan example */
#include <stdio.h>      /* printf */
#include <math.h>       /* atan */

#define PI 3.14159265

int main ()
{
  double param, result;
  param = 1.0;
  result = atan (param) * 180 / PI;
  printf ("The arc tangent of %f is %f degrees\n", param, result );
  return 0;
}
```

---

### `atan2`

```c
double atan2(double y, double x);
```

**功能**　使用两个参数计算反正切

> Compute arc tangent with two parameters

**说明**　返回 y/x 的反正切的主值，单位为弧度。计算时，函数会考虑两个参数的符号以确定象限。在 C++ 中，此函数在 ``<valarray>`` 中重载（参见 valarray atan2）。头文件 ``<tgmath.h>`` 提供了该函数的类型泛化宏版本。此函数在 ``<valarray>`` 中也重载（参见 valarray atan2）。此外，本头文件 ``<cmath>`` 还为其他组合的算术类型提供了额外的重载：这些重载会在计算前将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都会被转换为 long double）。此函数在 ``<valarray>`` 中也重载（参见 valarray atan2）。

> Returns the principal value of the arc tangent of y/x, expressed in radians. To compute the value, the function takes into account the sign of both arguments in order to determine the quadrant. In C++, this function is overloaded in `<valarray>` (see valarray atan2). Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<valarray>` (see valarray atan2). Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead). This function is also overloaded in `<valarray>` (see valarray atan2).

**参数**　y : 表示纵坐标的比例值。 x : 表示横坐标的比例值。

> y : Value representing the proportion of the y-coordinate. x : Value representing the proportion of the x-coordinate.

**返回**　主反正切值，范围在[-π, +π]弧度。一个等价于atan2(, )。

> Principal arc tangent of / , in the interval [-pi,+pi] radians. One is equivalent to .

**示例**

```c
/* atan2 example */
#include <stdio.h>      /* printf */
#include <math.h>       /* atan2 */

#define PI 3.14159265

int main ()
{
  double x, y, result;
  x = -10.0;
  y = 10.0;
  result = atan2 (y,x) * 180 / PI;
  printf ("The arc tangent for (x=%f, y=%f) is %f degrees\n", x, y, result );
  return 0;
}
```

---

### `atanh`

```c
double atanh (double x); float atanhf (float x);long double atanhl (long double x);
```

**功能**　计算反双曲正切值

> Compute area hyperbolic tangent

**说明**　返回 x 的反双曲正切值。反双曲正切是双曲正切的逆运算。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。该函数在 ``<complex>`` 中也有重载（参见 complex atanh）。

> Returns the area hyperbolic tangent of x. The area hyperbolic tangent is the inverse operation of the hyperbolic tangent. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` (see complex atanh).

**参数**　x : 计算反双曲正切值的参数，范围在[-1,+1]之间。如果参数超出此范围，将发生域错误。对于-1和+1的值，可能会发生极点错误。

> x : Value whose area hyperbolic tangent is computed, in the interval [-1,+1]. If the argument is out of this interval, a domain error occurs. For values of -1 and +1, a pole error may occur.

**返回**　反双曲正切函数的值。如果发生错误a：- 如果errno已设置：将全局变量errno设置为EDOM。- 如果errno已设置：抛出异常。如果发生错误a：- 如果errno已设置：将全局变量errno设置为EDOM。- 如果ERANGE已设置：抛出异常。

> Area hyperbolic tangent of . If a occurs: - And has set: the global variable is set to . - And has set: is raised. If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* atanh example */
#include <stdio.h>      /* printf */
#include <math.h>       /* tanh, atanh */

int main ()
{
  double param, result;
  param = tanh(1);
  result = atanh(param) ;
  printf ("The area hyperbolic tangent of %f is %f.\n", param, result);
  return 0;
}
```

---

### `cbrt`

```c
double cbrt (double x); float cbrtf (float x);long double cbrtl (long double x);
```

**功能**　计算立方根

> Compute cubic root

**说明**　返回 x 的立方根。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（定义为 T 为任何整数类型）。

> Returns the cubic root of x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要计算立方根的值。

> x : Value whose cubic root is computed.

**返回**　三次方根 của .

> Cubic root of .

**示例**

```c
/* cbrt example */
#include <stdio.h>      /* printf */
#include <math.h>       /* cbrt */

int main ()
{
  double param, result;
  param = 27.0;
  result = cbrt (param);
  printf ("cbrt (%f) = %f\n", param, result);
  return 0;
}
```

---

### `ceil`

```c
double ceil (double x);
```

**功能**　向上取整值

> Round up value

**说明**　将x向上取整，返回不小于x的最小整数值。头文件 ``<tgmath.h>`` 提供了此函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将x显式转换为double（定义为T为任何整数类型）。

> Rounds x upward, returning the smallest integral value that is not less than x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要向上取整的值。

> x : Value to round up.

**返回**　最小的整数值，其作为浮点值不小于该值。

> The smallest integral value that is not less than (as a floating-point value).

**示例**

```c
/* ceil example */
#include <stdio.h>      /* printf */
#include <math.h>       /* ceil */

int main ()
{
  printf ( "ceil of 2.3 is %.1f\n", ceil(2.3) );
  printf ( "ceil of 3.8 is %.1f\n", ceil(3.8) );
  printf ( "ceil of -2.3 is %.1f\n", ceil(-2.3) );
  printf ( "ceil of -3.8 is %.1f\n", ceil(-3.8) );
  return 0;
}
```

---

### `copysign`

```c
double copysign (double x , double y); float copysignf (float x , float y);long double copysignl (long double x, long double y);
```

**功能**　复制符号

> Copy sign

**说明**　返回一个值，其大小与 x 相同，符号与 y 相同。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前会将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都会被转换为 long double）。

> Returns a value with the magnitude of x and the sign of y. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　x : 具有结果值的幅度的值。 y : 具有结果值的符号的值。

> x : Value with the magnitude of the resulting value. y : Value with the sign of the resulting value.

**返回**　具有给定绝对值和符号的值。

> The value with a magnitude of and the sign of .

**示例**

```c
/* copysign example */
#include <stdio.h>      /* printf */
#include <math.h>       /* copysign */

int main ()
{
  printf ("copysign ( 10.0,-1.0) = %f\n", copysign( 10.0,-1.0));
  printf ("copysign (-10.0,-1.0) = %f\n", copysign(-10.0,-1.0));
  printf ("copysign (-10.0, 1.0) = %f\n", copysign(-10.0, 1.0));

  return 0;
}
```

---

### `cos`

```c
double cos (double x);
```

**功能**　计算余弦值

> Compute cosine

**说明**　返回角度为 x 弧度的余弦值。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中被重载（参见 complex cos 和 valarray cos）。此外，本头文件 `<cmath>` 还为整数类型提供了重载：这些重载在计算前将 x 显式地转换为 double 类型（定义了 T 为任何整数类型的情况）。此函数在 `<complex>` 和 `<valarray>` 中也被重载（参见 complex cos 和 valarray cos）。

> Returns the cosine of an angle of x radians. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex cos and valarray cos). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex cos and valarray cos).

**参数**　x : 表示以弧度为单位的角度的值。1 弧度等于 180/PI 度。

> x : Value representing an angle expressed in radians. One radian is equivalent to 180/PI degrees.

**返回**　弧度的余弦。

> Cosine of radians.

**示例**

```c
/* cos example */
#include <stdio.h>      /* printf */
#include <math.h>       /* cos */

#define PI 3.14159265

int main ()
{
  double param, result;
  param = 60.0;
  result = cos ( param * PI / 180.0 );
  printf ("The cosine of %f degrees is %f.\n", param, result );
  return 0;
}
```

---

### `cosh`

```c
double cosh (double x);
```

**功能**　计算双曲余弦

> Compute hyperbolic cosine

**说明**　返回x的双曲余弦值。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此函数在`<complex>`和`<valarray>`中重载（参见complex cosh和valarray cosh）。此外，本头文件`<cmath>`还为整数类型提供了重载：这些重载在计算前将x显式地转换为double（定义为T为任何整数类型）。此函数在`<complex>`和`<valarray>`中也有重载（参见complex cosh和valarray cosh）。

> Returns the hyperbolic cosine of x. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex cosh and valarray cosh). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex cosh and valarray cosh).

**参数**　x : 表示双曲角的值。

> x : Value representing a hyperbolic angle.

**返回**　双曲余弦值。如果结果的大小超出了返回类型所能表示的范围，函数将返回适当的正号或负号，并发生溢出。

> Hyperbolic cosine of . If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow occurs:

**示例**

```c
/* cosh example */
#include <stdio.h>      /* printf */
#include <math.h>       /* cosh, log */

int main ()
{
  double param, result;
  param = log(2.0);
  result = cosh (param);
  printf ("The hyperbolic cosine of %f is %f.\n", param, result );
  return 0;
}
```

---

### `erf`

```c
double erf (double x); float erff (float x);long double erfl (long double x);
```

**功能**　计算误差函数

> Compute error function

**说明**　返回错误函数值 x。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（定义为 T 为任何整数类型）。

> Returns the error function value for x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x：传给错误函数的参数。

> x : Parameter for the error function.

**返回**　错误函数的返回值

> Error function value for .

**示例**

```c
/* erf example */
#include <stdio.h>      /* printf */
#include <math.h>       /* erf */

int main ()
{
  double param, result;
  param = 1.0;
  result = erf (param);
  printf ("erf (%f) = %f\n", param, result );
  return 0;
}
```

---

### `erfc`

```c
double erfc (double x); float erfcf (float x);long double erfcl (long double x);
```

**功能**　计算余误差函数

> Compute complementary error function

**说明**　返回 x 的互补误差函数值。互补误差函数等价于：erfc(x) = 1 - erf(x) 头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 是任何整数类型）。

> Returns the complementary error function value for x. The complementary error function is equivalent to: erfc(x) = 1-erf(x) Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x：互补误差函数的参数。

> x : Parameter for the complementary error function.

**返回**　对于 的互补误差函数值。如果 太大，会发生下溢。如果发生下溢： - 如果 已设置：全局变量被设置为 。 - 如果 已设置：抛出异常。

> Complementary error function value for . If is too large, an underflow occurs. If an underflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* erfc example */
#include <stdio.h>      /* printf */
#include <math.h>       /* erfc */

int main ()
{
  double param, result;
  param = 1.0;
  result = erfc (param);
  printf ("erfc(%f) = %f\n", param, result );
  return 0;
}
```

---

### `exp`

```c
double exp (double x);
```

**功能**　计算指数函数

> Compute exponential function

**说明**　返回以 e 为底的 x 的指数函数，即 ex。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中被重载（参见 complex exp 和 valarray exp）。此外，本头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double 类型。此函数在 `<complex>` 和 `<valarray>` 中也被重载（参见 complex exp 和 valarray exp）。

> Returns the base-e exponential function of x, which is e raised to the power x: ex. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex exp and valarray exp). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations. This function is also overloaded in `<complex>` and `<valarray>` (see complex exp and valarray exp).

**参数**　x : 指数的值。

> x : Value of the exponent.

**返回**　结果的指数值。如果结果的 magnitude 无法由返回类型表示，函数将返回正号或负号适当的值，并发生溢出：

> Exponential value of . If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow occurs:

**示例**

```c
/* exp example */
#include <stdio.h>      /* printf */
#include <math.h>       /* exp */

int main ()
{
  double param, result;
  param = 5.0;
  result = exp (param);
  printf ("The exponential value of %f is %f.\n", param, result );
  return 0;
}
```

---

### `exp2`

```c
double exp2 (double x); float exp2f (float x);long double exp2l (long double x);
```

**功能**　计算二进制指数函数

> Compute binary exponential function

**说明**　返回以2为底的指数函数值，即 2 的 x 次方：2^x。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载版本：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。

> Returns the base-2 exponential function of x, which is 2 raised to the power x: 2x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 指数的值。

> x : Value of the exponent.

**返回**　提升到幂次。如果结果的 magnitude 无法由返回类型表示，函数返回 (或 或 ) 并带有正确的符号，同时发生溢出：若发生溢出：- 若已设置：全局变量被设置为 。- 若已设置：被提升。

> raised to the power of . If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow occurs: If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* exp2 example */
#include <stdio.h>      /* printf */
#include <math.h>       /* exp2 */

int main ()
{
  double param, result;
  param = 8.0;
  result = exp2 (param);
  printf ("2 ^ %f = %f.\n", param, result );
  return 0;
}
```

---

### `expm1`

```c
double expm1 (double x); float expm1f (float x);long double expm1l (long double x);
```

**功能**　计算指数减一

> Compute exponential minus one

**说明**　返回 e 的 x 次方减 1：ex-1。对于 x 的绝对值较小的情况，expm1 可能比 exp(x)-1 更准确。头文件 `<tgmath.h>` 提供了该函数的类型泛化宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。

> Returns e raised to the power x minus one: ex-1. For small magnitude values of x, expm1 may be more accurate than exp(x)-1. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 指数的值。

> x : Value of the exponent.

**返回**　提升到幂次减一。如果结果的 magnitude 超过了返回类型所能表示的范围，函数返回 (或 或 ) 并带有正确的符号，同时发生溢出：若发生溢出： - 若 设置了：全局变量被设置为 。 - 若 设置了：抛出异常。

> raised to the power of , minus one. If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow occurs: If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* expm1 example */
#include <stdio.h>      /* printf */
#include <math.h>       /* expm1 */

int main ()
{
  double param, result;
  param = 1.0;
  result = expm1 (param);
  printf ("expm1 (%f) = %f.\n", param, result );
  return 0;
}
```

---

### `fabs`

```c
double fabs (double x);
```

**功能**　计算绝对值

> Compute absolute value

**说明**　返回 x 的绝对值：|x|。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载将 x 有效地转换为 double（对于 T 为任何整数类型时定义）。

> Returns the absolute value of x: |x|. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double (defined for T being any integral type).

**参数**　x : 返回其绝对值的值。

> x : Value whose absolute value is returned.

**返回**　绝对值。

> The absolute value of .

**示例**

```c
/* fabs example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fabs */

int main ()
{
  printf ("The absolute value of 3.1416 is %f\n", fabs (3.1416) );
  printf ("The absolute value of -10.6 is %f\n", fabs (-10.6) );
  return 0;
}
```

---

### `fdim`

```c
double fdim (double x , double y); float fdimf (float x , float y);long double fdiml (long double x, long double y);
```

**功能**　正差值

> Positive difference

**说明**　返回 x 和 y 之间的正差值。如果 x > y，则函数返回 x-y，否则返回零。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前会将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都会被转换为 long double）。

> Returns the positive difference between x and y. The function returns x-y if x>y, and zero otherwise. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　x, y : 要计算差值的值。

> x, y : Values whose difference is calculated.

**返回**　介于和之间。

> The between and .

**示例**

```c
/* fdim example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fdim */

int main ()
{
  printf ("fdim (2.0, 1.0) = %f\n", fdim(2.0,1.0));
  printf ("fdim (1.0, 2.0) = %f\n", fdim(1.0,2.0));
  printf ("fdim (-2.0, -1.0) = %f\n", fdim(-2.0,-1.0));
  printf ("fdim (-1.0, -2.0) = %f\n", fdim(-1.0,-2.0));
  return 0;
}
```

---

### `floor`

```c
double floor (double x);
```

**功能**　向下取整值

> Round down value

**说明**　将x向下取整，返回不大于x的最大整数。头文件 ``<tgmath.h>`` 提供了此函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将x显式转换为double（定义为T为任何整数类型）。

> Rounds x downward, returning the largest integral value that is not greater than x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要向下取整的值。

> x : Value to round down.

**返回**　向下取整后的值（作为浮点值）。

> The value of rounded downward (as a floating-point value).

**示例**

```c
/* floor example */
#include <stdio.h>      /* printf */
#include <math.h>       /* floor */

int main ()
{
  printf ( "floor of 2.3 is %.1lf\n", floor (2.3) );
  printf ( "floor of 3.8 is %.1lf\n", floor (3.8) );
  printf ( "floor of -2.3 is %.1lf\n", floor (-2.3) );
  printf ( "floor of -3.8 is %.1lf\n", floor (-3.8) );
  return 0;
}
```

---

### `fma`

```c
double fma (double x , double y , double z); float fmaf (float x , float y , float z);long double fmal (long double x, long double y, long double z);
```

**功能**　乘加运算

> Multiply-add

**说明**　返回 x*y+z 的结果。该函数计算过程中不会损失精度。实现中可以定义以下宏常量来表示该函数通常比直接执行 x*y+z 的算术运算更高效（例如，当使用硬件乘加指令时）：宏描述 FP_FAST_FMA 对于 double 类型的参数，它通常与 x*y+z 执行速度相同或更快。FP_FAST_FMAF 对于 float 类型的参数，它通常与 x*y+z 执行速度相同或更快。FP_FAST_FMAL 对于 long double 类型的参数，它通常与 x*y+z 执行速度相同或更快。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为其他组合的算术类型（Type1、Type2 和 Type3）提供了额外的重载：这些重载在计算前通常将参数强制转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，所有参数都强制转换为 long double）。

> Returns x*y+z. The function computes the result without losing precision in any intermediate result. The following macro constants may be defined in an implementation to signal that this function generally provides an efficiency improvement over performing the arithmetic operations in x*y+z (such as when a hardware multiply-add instruction is used): macrodescription FP_FAST_FMAFor arguments of type double, it generally executes about as fast as, or faster than, x*y+z. FP_FAST_FMAFFor arguments of type float, it generally executes about as fast as, or faster than, x*y+z. FP_FAST_FMALFor arguments of type long double, it generally executes about as fast as, or faster than, x*y+z. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1, Type2 and Type3): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case all of them are casted to long double instead).

**参数**　x, y : 要相乘的值。 z : 要相加的值。

> x, y : Values to be multiplied. z : Value to be added.

**返回**　结果为

> The result of

**示例**

```c
/* fma example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fma, FP_FAST_FMA */

int main ()
{
  double x,y,z,result;
  x = 10.0, y = 20.0, z = 30.0;

#ifdef FP_FAST_FMA
  result = fma(x,y,z);
#else
  result = x*y+z;
#endif

  printf ("10.0 * 20.0 + 30.0 = %f\n", result);
  return 0;
}
```

---

### `fmax`

```c
double fmax (double x , double y); float fmaxf (float x , float y);long double fmaxl (long double x, long double y);
```

**功能**　最大值

> Maximum value

**说明**　返回其参数中的较大值：要么 x，要么 y。如果任一参数为 NaN，则返回另一参数。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还提供了其他组合的算术类型（Type1 和 Type2）的附加重载：这些重载在计算前会将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都会被转换为 long double）。

> Returns the larger of its arguments: either x or y. If one of the arguments in a NaN, the other is returned. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　x, y : 函数从中选择最大值的值。

> x, y : Values among which the function selects a maximum.

**返回**　其参数的最大数值。

> The maximum numeric value of its arguments.

**示例**

```c
/* fmax example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fmax */

int main ()
{
  printf ("fmax (100.0, 1.0) = %f\n", fmax(100.0,1.0));
  printf ("fmax (-100.0, 1.0) = %f\n", fmax(-100.0,1.0));
  printf ("fmax (-100.0, -1.0) = %f\n", fmax(-100.0,-1.0));
  return 0;
}
```

---

### `fmin`

```c
double fmin (double x , double y); float fminf (float x , float y);long double fminl (long double x, long double y);
```

**功能**　最小值

> Minimum value

**说明**　返回其参数中的较小值：要么是 x，要么是 y。如果任一参数为 NaN，则返回另一参数。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还提供了其他组合的算术类型（Type1 和 Type2）的附加重载：这些重载在计算前会将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都会被转换为 long double）。

> Returns the smaller of its arguments: either x or y. If one of the arguments in a NaN, the other is returned. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　x, y : 函数从中选择最小值的值。

> x, y : Values among which the function selects a minimum.

**返回**　其参数的最小数值。

> The minimum numeric value of its arguments.

**示例**

```c
/* fmin example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fmin */

int main ()
{
  printf ("fmin (100.0, 1.0) = %f\n", fmin(100.0,1.0));
  printf ("fmin (-100.0, 1.0) = %f\n", fmin(-100.0,1.0));
  printf ("fmin (-100.0, -1.0) = %f\n", fmin(-100.0,-1.0));
  return 0;
}
```

---

### `fmod`

```c
double fmod (double numer, double denom);
```

**功能**　计算除法的余数

> Compute remainder of division

**说明**　返回 numer/denom 的浮点余数（朝零取整）：fmod = numer - tquot * denom，其中 tquot 是 numer/denom 朝零取整的结果。类似函数 remainder 返回相同结果，但商是四舍五入到最接近的整数（而不是朝零取整）。头文件 `<tgmath.h>` 提供了此函数的类型通用宏版本。此头文件 `<cmath>` 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都转换为 long double）。

> Returns the floating-point remainder of numer/denom (rounded towards zero): fmod = numer - tquot * denom Where tquot is the truncated (i.e., rounded towards zero) result of: numer/denom. A similar function, remainder, returns the same but with the quotient rounded to the nearest integer (instead of truncated). Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　数值 : 商的分子值。 分母 : 商的分母值。

> numer : Value of the quotient numerator. denom : Value of the quotient denominator.

**返回**　除法运算的余数。如果余数为零，该函数可能会返回零，也可能引起（取决于库的实现）。

> The remainder of dividing the arguments. If is zero, the function may either return zero or cause a (depending on the library implementation).

**示例**

```c
/* fmod example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fmod */

int main ()
{
  printf ( "fmod of 5.3 / 2 is %f\n", fmod (5.3,2) );
  printf ( "fmod of 18.5 / 4.2 is %f\n", fmod (18.5,4.2) );
  return 0;
}
```

---

### `fpclassify`

```c
fpclassify(x)
```

**功能**　分类浮点值

> Classify floating-point value

**说明**　返回一个整数类型值，该值与x的值匹配其中一个分类宏常量： - FP_INFINITE：正无穷或负无穷（溢出） - FP_NAN：非数字（Not-A-Number） - FP_ZERO：零值 - FP_SUBNORMAL：次正常值（下溢） - FP_NORMAL：正常值（以上都不是） 注意，每个值仅对应一个类别：零不是正常值。这些整数类型的宏常量在头文件`<cmath>`（`<math.h>`）中定义。在C中，这是通过宏实现的，但x的类型应为float、double或long double。在C++中，这是通过为每种浮点类型提供函数重载实现的。

> Returns a value of type int that matches one of the classification macro constants, depending on the value of x: valuedescription FP_INFINITEPositive or negative infinity (overflow) FP_NANNot-A-Number FP_ZEROValue of zero FP_SUBNORMALSub-normal value (underflow) FP_NORMALNormal value (none of the above) Note that each value pertains to a single category: zero is not a normal value. These macro constants of type int are defined in header `<cmath>` (`<math.h>`). In C, this is implemented as a macro, but the type of x shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type.

**参数**　x :

> x :

**返回**　其中一个值：, , , 或 。

> One of the followoing values: , , , or .

**示例**

```c
/* fpclassify example */
#include <stdio.h>      /* printf */
#include <math.h>       /* fpclassify, signbit, FP_* */

int main()
{
  double d = 1.0 / 0.0;
  switch (fpclassify(d)) {
    case FP_INFINITE:  printf ("infinite");  break;
    case FP_NAN:       printf ("NaN");       break;
    case FP_ZERO:      printf ("zero");      break;
    case FP_SUBNORMAL: printf ("subnormal"); break;
    case FP_NORMAL:    printf ("normal");    break;
  }
  if (signbit(d)) printf (" negative\n");
  else printf (" positive or unsigned\n");
  return 0;
}
```

---

### `frexp`

```c
double frexp (double x, int* exp);
```

**功能**　获取 significand 和 exponent

> Get significand and exponent

**说明**　将浮点数 x 分解为其二进制有效值（绝对值在 0.5（包含）和 1.0（不包含）之间的一个浮点数）和一个 2 的指数，使得：x = 有效值 * 2^指数。指数存储在 exp 指向的位置，有效值是函数返回的值。如果 x 为零，则两部分（有效值和指数）都为零。如果 x 为负数，则此函数返回的有效值也为负数。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。

> Breaks the floating point number x into its binary significand (a floating point with an absolute value between 0.5(included) and 1.0(excluded)) and an integral exponent for 2, such that: x = significand * 2 exponent The exponent is stored in the location pointed by exp, and the significand is the value returned by the function. If x is zero, both parts (significand and exponent) are zero. If x is negative, the significand returned by this function is negative. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要分解的值。 exp : 用于存储指数值的 int 类型指针。

> x : Value to be decomposed. exp : Pointer to an int where the value of the exponent is stored.

**返回**　该二进制尾数的值是其绝对值位于区间内的浮点数，一旦该浮点数与的幂相乘，即可得到。

> The binary significand of . This value is the floating point value whose absolute value lays in the interval which, once multiplied by raised to the power of , yields .

**示例**

```c
/* frexp example */
#include <stdio.h>      /* printf */
#include <math.h>       /* frexp */

int main ()
{
  double param, result;
  int n;

  param = 8.0;
  result = frexp (param , &n);
  printf ("%f = %f * 2^%d\n", param, result, n);
  return 0;
}
```

---

### `hypot`

```c
double hypot (double x , double y); float hypotf (float x , float y);long double hypotl (long double x, long double y);
```

**功能**　计算斜边长度

> Compute hypotenuse

**说明**　返回直角三角形斜边的长度，其两条直角边分别为 x 和 y。该函数返回 x 和 y 的平方和的平方根（根据勾股定理），但不会导致中间值的溢出或下溢。头文件 ``<tgmath.h>`` 提供了此函数的类型通用宏版本。此头文件 ``<cmath>`` 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前会将参数隐式转换为 double，除非至少有一个参数是 long double 类型（在这种情况下，两个参数都会被转换为 long double）。

> Returns the hypotenuse of a right-angled triangle whose legs are x and y. The function returns what would be the square root of the sum of the squares of x and y (as per the Pythagorean theorem), but without incurring in undue overflow or underflow of intermediate values. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　x, y : 作为直角三角形的两条直角边的浮点值，用于计算斜边。

> x, y : Floating point values corresponding to the legs of a right-angled triangle for which the hypotenuse is computed.

**返回**　如果结果的 magnitude 超过了返回类型所能表示的范围，函数可能会返回一个带有正确符号的值（在这种情况下发生溢出）： 如果发生溢出： - 如果设置了：全局变量会被设置为。 - 如果设置了：会引发。

> The of . If the magnitude of the result is too large to be represented by a value of the return type, the function may return (or or ) with the proper sign (in which case, an overflow occurs): If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* hypot example */
#include <stdio.h>      /* printf */
#include <math.h>       /* hypot */

int main ()
{
  double leg_x, leg_y, result;
  leg_x = 3;
  leg_y = 4;
  result = hypot (leg_x, leg_y);
  printf ("%f, %f and %f form a right-angled triangle.\n",leg_x,leg_y,result);
  return 0;
}
```

---

### `ilogb`

```c
int ilogb (double x);int ilogbf (float x);int ilogbl (long double x);
```

**功能**　整数二进制对数

> Integer binary logarithm

**说明**　返回 |x| 的对数的整数部分，使用 FLT_RADIX 作为对数的底。这是机器内部表示浮点值 x 时使用的指数，当它使用介于 1.0 和 FLT_RADIX 之间的有效数时。对于正数 x：x = 有效数 * FLT_RADIX 指数通常情况下，FLT_RADIX 是 2，而此函数返回的值比 frexp 函数返回的指数少 1（因为有效数的规范化范围不同，[1.0,2.0) 而不是 [0.5,1.0)）。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（T 为任何整数类型时定义）。此函数可能返回两个特定的宏常量以表示以下特殊情况：宏描述FP_ILOGB0x 是零FP_ILOGBNANx 是 NaN 这些宏常量在此相同头文件 `<cmath>` 中定义。

> Returns the integral part of the logarithm of |x|, using FLT_RADIX as base for the logarithm. This is the exponent used internally by the machine to express the floating-point value x, when it uses a significand between 1.0 and FLT_RADIX, so that, for a positive x: x = significand * FLT_RADIX exponent Generally, FLT_RADIX is 2, and the value returned by this function is one less than the exponent obtained with frexp (because of the different significand normalization as [1.0,2.0) instead of [0.5,1.0)). Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). Two specific macro constants may be returned by this function to indicate the following special cases: macrodescription FP_ILOGB0x is zero FP_ILOGBNANx is NaN These macro constants are defined in this same header (`<cmath>`).

**参数**　x : 用于返回其 ilogb 值的值。

> x : Value whose ilogb is returned.

**返回**　如果，的对数（底为）结果。如果是次正规数，返回对应于规范化表示的结果（负）。如果是零，返回一个特殊值（仅此函数返回，定义在中）。如果是无穷大，返回。如果是NaN，返回另一个特殊值（仅此函数返回，定义在中）。如果结果的绝对值太大，无法由返回类型表示，函数返回未指定值，并发生溢出。可能是零、无穷大或NaN值，也可能导致或溢出。如果发生错误： - 如果设置了，则全局变量被设置为。 - 如果设置了，则抛出。如果发生溢出： - 如果设置了，则全局变量被设置为。 - 如果设置了，则抛出。

> If , the base- logarithm of . If is subnormal, the value returned is the one corresponding to the normalized representation (negative ). If is zero, it returns (a special value, only returned by this function, defined in ). If is infinite, it returns . If is NaN, it returns (a special value, only returned by this function, defined in ). If the magnitude of the result is too large to be represented by a value of the return type, the function returns an unspecified value, and an overflow occurs. A zero, infinite or NaN value of may also cause either a or an overflow . If an occurs: - And has set: the global variable is set to . - And has set: is raised. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* ilogb example */
#include <stdio.h>      /* printf */
#include <math.h>       /* ilogb */

int main ()
{
  double param;
  int result;

  param = 10.0;
  result = ilogb (param);
  printf ("ilogb(%f) = %d\n", param, result);
  return 0;
}
```

---

### `isfinite`

```c
isfinite(x)
```

**功能**　是有穷值

> Is finite value

**说明**　返回 x 是否为有限值。有限值是指既不是无穷大也不是 NaN（非数字）的任何浮点数。在 C 中，这通过一个宏实现，该宏返回一个 int 类型的值。x 的类型应当是 float、double 或 long double。在 C++ 中，这通过为每种浮点数类型提供函数重载实现，并且每个函数返回一个 bool 类型的值。

> Returns whether x is a finite value. A finite value is any floating-point value that is neither infinite nor NaN (Not-A-Number). In C, this is implemented as a macro that returns an int value. The type of x shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x：一个浮点值。

> x : A floating-point value.

**返回**　如果有限，则返回非零值（）；否则返回零（）。

> A non-zero value ( ) if is finite; and zero ( ) otherwise.

**示例**

```c
/* isfinite example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isfinite, sqrt */

int main()
{
  printf ("isfinite(0.0)       : %d\n",isfinite(0.0));
  printf ("isfinite(1.0/0.0)   : %d\n",isfinite(1.0/0.0));
  printf ("isfinite(-1.0/0.0)  : %d\n",isfinite(-1.0/0.0));
  printf ("isfinite(sqrt(-1.0)): %d\n",isfinite(sqrt(-1.0)));
  return 0;
}
```

---

### `isgreater`

```c
isgreater(x,y)
```

**功能**　大于

> Is greater

**说明**　返回 x 是否大于 y。如果一个或两个参数是 NaN，函数返回 false，但不会引发 FE_INVALID 异常（注意在这种情况下表达式 x>y 可能会引发此类异常）。在 C 中，这是通过返回 int 值的宏实现的。x 和 y 的类型都应为 float、double 或 long double。在 C++ 中，它是通过为每种浮点类型提供函数重载实现的，每个函数返回一个 bool 值。

> Returns whether x is greater than y. If one or both arguments are NaN, the function returns false, but no FE_INVALID exception is raised (note that the expression x>y may raise such an exception in this case). In C, this is implemented as a macro that returns an int value. The type of both x and y shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x, y : 要比较的值。

> x, y : Values to be compared.

**返回**　与 ( ) 相同，如果大于 ( )；否则，与 ( ) 相同。

> The same as : ( ) if is greater than . ( ) otherwise.

**示例**

```c
/* isgreater example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isgreater, log */

int main ()
{
  double result;
  result = log (10.0);

  if (isgreater(result,0.0))
    printf ("log(10.0) is positive");
  else
    printf ("log(10.0) is not positive");

  return 0;
}
```

---

### `isgreaterequal`

```c
isgreaterequal(x,y)
```

**功能**　大于或等于

> Is greater or equal

**说明**　返回 x 是否大于或等于 y。如果一个或两个参数是 NaN，函数返回 false，但不会引发 FE_INVALID 异常（注意在这种情况下表达式 x>=y 可能会引发此类异常）。在 C 中，这通过一个宏实现，该宏返回 int 类型的值。x 和 y 的类型都应为 float、double 或 long double。在 C++ 中，这通过为每种浮点类型提供函数重载实现，每个函数返回 bool 类型的值。

> Returns whether x is greater than or equal to y. If one or both arguments are NaN, the function returns false, but no FE_INVALID exception is raised (note that the expression x>=y may raise such an exception in this case). In C, this is implemented as a macro that returns an int value. The type of both x and y shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x, y : 要比较的值。

> x, y : Values to be compared.

**返回**　与 ( ) 相同，如果大于或等于 。否则，与 ( ) 相同。

> The same as : ( ) if is greater than or equal to . ( ) otherwise.

**示例**

```c
/* isgreaterequal example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isgreaterequal, log */

int main ()
{
  double result;
  result = log (10.0);

  if (isgreaterequal(result,0.0))
    printf ("log(10.0) is not negative");
  else
    printf ("log(10.0) is negative");

  return 0;
}
```

---

### `isinf`

```c
isinf(x)
```

**功能**　无穷大

> Is infinity

**说明**　返回 x 是否为无穷大值（正无穷大或负无穷大）。在 C 中，这通过一个宏实现，该宏返回一个 int 类型的值。x 的类型应当为 float、double 或 long double。在 C++ 中，这通过为每种浮点类型提供重载函数实现，每个函数返回一个 bool 类型的值。

> Returns whether x is an infinity value (either positive infinity or negative infinity). In C, this is implemented as a macro that returns an int value. The type of x shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x：一个浮点值。

> x : A floating-point value.

**返回**　如果值是无穷大，则返回非零值；否则返回零。

> A non-zero value ( ) if is an infinity; and zero ( ) otherwise.

**示例**

```c
/* isinf example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isinf, sqrt */

int main()
{
  printf ("isinf(0.0)       : %d\n",isinf(0.0));
  printf ("isinf(1.0/0.0)   : %d\n",isinf(1.0/0.0));
  printf ("isinf(-1.0/0.0)  : %d\n",isinf(-1.0/0.0));
  printf ("isinf(sqrt(-1.0)): %d\n",isinf(sqrt(-1.0)));
  return 0;
}
```

---

### `isless`

```c
isless(x,y)
```

**功能**　较少

> Is less

**说明**　返回 x 是否小于 y。如果一个或两个参数是 NaN，函数返回 false，但不会引发 FE_INVALID 异常（注意在这种情况下表达式 x<y 可能会引发此类异常）。在 C 中，这是通过返回 int 值的宏实现的。x 和 y 的类型都应为 float、double 或 long double。在 C++ 中，它是通过为每种浮点类型提供函数重载实现的，每个函数返回一个 bool 值。

> Returns whether x is less than y. If one or both arguments are NaN, the function returns false, but no FE_INVALID exception is raised (note that the expression x<y may raise such an exception in this case). In C, this is implemented as a macro that returns an int value. The type of both x and y shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x, y : 要比较的值。

> x, y : Values to be compared.

**返回**　与 ( ) 相同，如果小于 ( )；否则为 ( )。

> The same as : ( ) if is less than . ( ) otherwise.

**示例**

```c
/* isless example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isless, log */

int main ()
{
  double result;
  result = log (10.0);

  if (isless(result,0.0))
    printf ("log(10.0) is negative");
  else
    printf ("log(10.0) is not negative");

  return 0;
}
```

---

### `islessequal`

```c
islessequal(x,y)
```

**功能**　小于或等于

> Is less or equal

**说明**　返回 x 是否小于或等于 y。如果一个或两个参数是 NaN，函数返回 false，但不会引发 FE_INVALID 异常（注意在这种情况下表达式 x<=y 可能会引发此类异常）。在 C 中，这通过一个宏实现，该宏返回 int 类型的值。x 和 y 的类型都应为 float、double 或 long double。在 C++ 中，这通过为每种浮点类型提供函数重载实现，每个函数返回 bool 类型的值。

> Returns whether x is less than or equal to y. If one or both arguments are NaN, the function returns false, but no FE_INVALID exception is raised (note that the expression x<=y may raise such an exception in this case). In C, this is implemented as a macro that returns an int value. The type of both x and y shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x, y : 要比较的值。

> x, y : Values to be compared.

**返回**　与 ( ) 相同，如果小于或等于 。否则，与 ( ) 相同。

> The same as : ( ) if is less than or equal to . ( ) otherwise.

**示例**

```c
/* islessequal example */
#include <stdio.h>      /* printf */
#include <math.h>       /* islessequal, log */

int main ()
{
  double result;
  result = log (10.0);

  if (islessequal(result,0.0))
    printf ("log(10.0) is not positive");
  else
    printf ("log(10.0) is positive");

  return 0;
}
```

---

### `islessgreater`

```c
islessgreater(x,y)
```

**功能**　较小或较大

> Is less or greater

**说明**　返回 x 是否小于或大于 y。如果一个或两个参数是 NaN，函数返回 false，但不会引发 FE_INVALID 异常（注意表达式 x<y || x>y 在这种情况下可能会引发此类异常）。在 C 中，这通过一个宏实现，该宏返回 int 类型的值。x 和 y 的类型都应为 float、double 或 long double。在 C++ 中，这通过为每种浮点类型提供函数重载实现，每个函数返回 bool 类型的值。

> Returns whether x is less than or greater than y. If one or both arguments are NaN, the function returns false, but no FE_INVALID exception is raised (note that the expression x<y||x>y may raise such an exception in this case). In C, this is implemented as a macro that returns an int value. The type of both x and y shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x, y : 要比较的值。

> x, y : Values to be compared.

**返回**　与 ( ) 相同，如果小于或大于 。否则，( )。

> The same as : ( ) if is less than or greater than . ( ) otherwise.

**示例**

```c
/* islessgreater example */
#include <stdio.h>      /* printf */
#include <math.h>       /* islessgreater, log */

int main ()
{
  double result;
  result = log (10.0);

  if (islessgreater(result,0.0))
    printf ("log(10.0) is not zero");
  else
    printf ("log(10.0) is zero");

  return 0;
}
```

---

### `isnan`

```c
isnan(x)
```

**功能**　非数字（NaN）

> Is Not-A-Number

**说明**　返回 x 是否为 NaN（非数字）值。NaN 值用于标识浮点元素的未定义或不可表示值，例如负数的平方根或 0/0 的结果。在 C 中，这通过一个宏实现，该宏返回一个 int 类型的值。x 的类型应当为 float、double 或 long double。在 C++ 中，这通过为每种浮点类型提供函数重载实现，并且每个函数返回一个 bool 类型的值。

> Returns whether x is a NaN (Not-A-Number) value. The NaN values are used to identify undefined or non-representable values for floating-point elements, such as the square root of negative numbers or the result of 0/0. In C, this is implemented as a macro that returns an int value. The type of x shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x：一个浮点值。

> x : A floating-point value.

**返回**　如果为真，则返回非零值；否则返回零。

> A non-zero value ( ) if is a value; and zero ( ) otherwise.

**示例**

```c
/* isnan example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isnan, sqrt */

int main()
{
  printf ("isnan(0.0)       : %d\n",isnan(0.0));
  printf ("isnan(1.0/0.0)   : %d\n",isnan(1.0/0.0));
  printf ("isnan(-1.0/0.0)  : %d\n",isnan(-1.0/0.0));
  printf ("isnan(sqrt(-1.0)): %d\n",isnan(sqrt(-1.0)));
  return 0;
}
```

---

### `isnormal`

```c
isnormal(x)
```

**功能**　正常

> Is normal

**说明**　返回x是否为正常值，即是否既不是正无穷、不是非数（NaN）、不是零也不是次normal。在C中，这通过一个宏实现，该宏返回一个int值。x的类型应当是float、double或long double。在C++中，这通过为每种浮点类型提供函数重载实现，每个函数返回一个bool值。

> Returns whether x is a normal value: i.e., whether it is neither infinity, NaN, zero or subnormal. In C, this is implemented as a macro that returns an int value. The type of x shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x：一个浮点值。

> x : A floating-point value.

**返回**　非零值（）如果为真；否则为零（）。

> A non-zero value ( ) if is ; and zero ( ) otherwise.

**示例**

```c
/* isnormal example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isnormal */

int main()
{
  printf ("isnormal(1.0)    : %d\n",isnormal(1.0));
  printf ("isnormal(0.0)    : %d\n",isnormal(0.0));
  printf ("isnormal(1.0/0.0): %d\n",isnormal(1.0/0.0));
  return 0;
}
```

---

### `isunordered`

```c
isunordered(x,y)
```

**功能**　无序

> Is unordered

**说明**　返回 x 或 y 是否为无序值：如果一个或两个参数是 NaN，那么参数是无序的，函数返回 true。函数不会引发 FE_INVALID 异常。在 C 中，这是通过一个宏实现的，该宏返回 int 类型的值。x 和 y 的类型都应为 float、double 或 long double。在 C++ 中，这是通过为每种浮点类型提供重载函数实现的，每个函数返回 bool 类型的值。

> Returns whether x or y are unordered values: If one or both arguments are NaN, the arguments are unordered and the function returns true. In no case the function raises a FE_INVALID exception. In C, this is implemented as a macro that returns an int value. The type of both x and y shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x, y : 要检查是否无序的值。

> x, y : Values to check whether they are unordered.

**返回**　( ) 如果 或 是 。 ( ) 否则。

> ( ) if either or is . ( ) otherwise.

**示例**

```c
/* isunordered example */
#include <stdio.h>      /* printf */
#include <math.h>       /* isunordered, sqrt */

int main ()
{
  double result;
  result = sqrt (-1.0);

  if (isunordered(result,0.0))
    printf ("sqrt(-1.0) and 0.0 cannot be ordered");
  else
    printf ("sqrt(-1.0) and 0.0 can be ordered");

  return 0;
}
```

---

### `ldexp`

```c
double ldexp (double x, int exp);
```

**功能**　从 significand 和 exponent 生成值

> Generate value from significand and exponent

**说明**　返回将 significand x 与 2 的 exponent 次方相乘的结果。lexpr(x,exp) = x * 2^exp 头文件 `<tgmath.h>` 提供了此函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（定义为 T 为任何整数类型）。

> Returns the result of multiplying x (the significand) by 2 raised to the power of exp (the exponent). lexpr(x,exp) = x * 2 exp Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 表示有效数的浮点值。 exp : 指数的值。

> x : Floating point value representing the significand. exp : Value of the exponent.

**返回**　函数返回：* 2 如果结果的大小超出了返回类型所能表示的范围，函数返回具有适当符号的(或)，并且发生溢出：

> The function returns: * 2 If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow occurs:

**示例**

```c
/* ldexp example */
#include <stdio.h>      /* printf */
#include <math.h>       /* ldexp */

int main ()
{
  double param, result;
  int n;

  param = 0.95;
  n = 4;
  result = ldexp (param , n);
  printf ("%f * 2^%d = %f\n", param, n, result);
  return 0;
}
```

---

### `lgamma`

```c
double lgamma (double x); float lgammaf (float x);long double lgammal (long double x);
```

**功能**　计算对数伽马函数

> Compute log-gamma function

**说明**　返回x的伽马函数的绝对值的自然对数。头文件 ``<tgmath.h>`` 提供了该函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将x显式地转换为double（定义为T为任何整数类型）。

> Returns the natural logarithm of the absolute value of the gamma function of x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : log-γ函数的参数。

> x : Parameter for the log-gamma function.

**返回**　对数伽马函数。如果输入过大，会发生溢出。如果输入为零或负整数（对于这些值函数呈渐近态），可能会引发（取决于实现）。如果发生溢出：- 如果设置了，则全局变量被设置为。- 如果设置了，则抛出异常。如果发生：- 如果设置了，则全局变量被设置为。- 如果设置了，则抛出异常。

> Log-gamma function of . If is too large, an overflow occurs. If is zero or a negative integer for which the function is asymptotic, it may cause a (depending on implementation). If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised. If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* lgamma example */
#include <stdio.h>      /* printf */
#include <math.h>       /* lgamma */

int main ()
{
  double param, result;
  param = 0.5;
  result = lgamma (param);
  printf ("lgamma(%f) = %f\n", param, result );
  return 0;
}
```

---

### `llrint`

```c
long long int llrint (double x);long long int llrintf (float x);long long int llrintl (long double x);
```

**功能**　四舍五入并转换为长整型

> Round and cast to long long integer

**说明**　将x四舍五入到一个整数值，并使用fegetround指定的舍入方向返回该值，类型为long long int。参见lrint，该函数等价且返回long int。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此头文件(`<cmath>`)还为整数类型提供了额外的重载：这些重载在计算前将x显式转换为double（定义为T为任何整数类型）。

> Rounds x to an integral value, using the rounding direction specified by fegetround, and returns it as a value of type long long int. See lrint for an equivalent function that returns a long int. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　将四舍五入到最近的整数，然后转换为类型 的值。如果四舍五入后的值超出了返回类型的范围，返回值是未定义的，并且可能会发生溢出（或不会发生，取决于实现）。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。

> The value of rounded to a nearby integral, casted to a value of type . If the rounded value is outside the range of the return type, the value returned is unspecified, and a or an overflow may occur (or none, depending on implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* llrint example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* fegetround, FE_* */
#include <math.h>       /* llrint */

int main ()
{
  printf ("rounding using ");
  switch (fegetround()) {
    case FE_DOWNWARD: printf ("downward"); break;
    case FE_TONEAREST: printf ("to-nearest"); break;
    case FE_TOWARDZERO: printf ("toward-zero"); break;
    case FE_UPWARD: printf ("upward"); break;
    default: printf ("unknown");
  }
  printf (" rounding:\n");

  printf ( "llrint (2.3) = %lld\n", llrint(2.3) );
  printf ( "llrint (3.8) = %lld\n", llrint(3.8) );
  printf ( "llrint (-2.3) = %lld\n", llrint(-2.3) );
  printf ( "llrint (-3.8) = %lld\n", llrint(-3.8) );
  return 0;
}
```

---

### `llround`

```c
long long int llround (double x);long long int llroundf (float x);long long int llroundl (long double x);
```

**功能**　四舍五入并转换为 long long 整数

> Round to nearest and cast to long long integer

**说明**　返回与 x 最接近的整数值，半整数情况朝远离零的方向舍入。舍入值以 long long int 类型返回。Header `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（T 为任何整数类型时定义）。

> Returns the integer value that is nearest in value to x, with halfway cases rounded away from zero. The rounded value is returned as a value of type long long int. See lround for an equivalent function that returns a long int instead. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　将四舍五入到最近的整数，然后转换为类型 的值。如果四舍五入后的值超出了返回类型的范围，返回值是未定义的，并且可能会发生溢出（或不会发生，取决于实现）。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。

> The value of rounded to the nearest integral, casted to a value of type . If the rounded value is outside the range of the return type, the value returned is unspecified, and a or an overflow may occur (or none, depending on implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* llround example */
#include <stdio.h>      /* printf */
#include <math.h>       /* lround */

int main ()
{
  printf ( "llround (2.3) = %lld\n", llround(2.3) );
  printf ( "llround (3.8) = %lld\n", llround(3.8) );
  printf ( "llround (-2.3) = %lld\n", llround(-2.3) );
  printf ( "llround (-3.8) = %lld\n", llround(-3.8) );
  return 0;
}
```

---

### `log`

```c
double log (double x);
```

**功能**　计算自然对数

> Compute natural logarithm

**说明**　返回 x 的自然对数。自然对数是以 e 为底的对数：自然指数函数（exp）的逆函数。对于以 10 为底的对数，参见 log10。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中被重载（参见 complex log 和 valarray log）。此外，本头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double 类型。此函数在 `<complex>` 和 `<valarray>` 中也被重载（参见 complex log 和 valarray log）。

> Returns the natural logarithm of x. The natural logarithm is the base-e logarithm: the inverse of the natural exponential function (exp). For common (base-10) logarithms, see log10. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex log and valarray log). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations. This function is also overloaded in `<complex>` and `<valarray>` (see complex log and valarray log).

**参数**　x : 要计算对数的值。如果参数为负，则会发生域错误。

> x : Value whose logarithm is calculated. If the argument is negative, a domain error occurs.

**返回**　自然对数。如果x为负数，会导致未定义行为。如果x为零，可能会导致未定义行为（取决于库的实现）。

> Natural logarithm of . If is negative, it causes a . If is zero, it may cause a (depending on the library implementation).

**示例**

```c
/* log example */
#include <stdio.h>      /* printf */
#include <math.h>       /* log */

int main ()
{
  double param, result;
  param = 5.5;
  result = log (param);
  printf ("log(%f) = %f\n", param, result );
  return 0;
}
```

---

### `log10`

```c
double log10 (double x);
```

**功能**　计算常用对数

> Compute common logarithm

**说明**　返回 x 的常用对数（底数为 10）。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中被重载（参见 complex log10 和 valarray log10）。此外，本头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double 类型。此函数在 `<complex>` 和 `<valarray>` 中也被重载（参见 complex log10 和 valarray log10）。

> Returns the common (base-10) logarithm of x. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex log10 and valarray log10). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations. This function is also overloaded in `<complex>` and `<valarray>` (see complex log10 and valarray log10).

**参数**　x : 要计算对数的值。如果参数为负，则会发生域错误。

> x : Value whose logarithm is calculated. If the argument is negative, a domain error occurs.

**返回**　常用对数。如果x为负数，会导致未定义行为。如果x为零，可能会导致未定义行为（取决于库的实现）。

> Common logarithm of . If is negative, it causes a . If is zero, it may cause a (depending on the library implementation).

**示例**

```c
/* log10 example */
#include <stdio.h>      /* printf */
#include <math.h>       /* log10 */

int main ()
{
  double param, result;
  param = 1000.0;
  result = log10 (param);
  printf ("log10(%f) = %f\n", param, result );
  return 0;
}
```

---

### `log1p`

```c
double log1p (double x); float log1pf (float x);long double log1pl (long double x);
```

**功能**　计算对数再加一

> Compute logarithm plus one

**说明**　返回 1 加上 x 的自然对数。对于 x 的绝对值较小的情况，logp1 可能比 log(1+x) 更准确。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。

> Returns the natural logarithm of one plus x. For small magnitude values of x, logp1 may be more accurate than log(1+x). Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要计算对数的值。如果参数小于 -1，将发生域错误。

> x : Value whose logarithm is calculated. If the argument is less than -1, a domain error occurs.

**返回**　如果小于，会导致。如果等于，可能会导致（取决于库的实现）。如果发生：- 并已设置，则全局变量被设置为。- 并已设置，则被抛出。如果发生：- 并已设置，则全局变量被设置为。- 并已设置，则被抛出。

> The of . If is less than , it causes a . If is , it may cause a (depending on the library implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* log1p example */
#include <stdio.h>      /* printf */
#include <math.h>       /* log1p */

int main ()
{
  double param, result;
  param = 1.0;
  result = log1p (param);
  printf ("log1p (%f) = %f.\n", param, result );
  return 0;
}
```

---

### `log2`

```c
double log2 (double x); float log2f (float x);long double log2l (long double x);
```

**功能**　计算二进制对数

> Compute binary logarithm

**说明**　返回 x 的二进制对数。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（定义为 T 为任何整数类型）。

> Returns the binary (base-2) logarithm of x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要计算对数的值。如果参数为负，则会发生域错误。

> x : Value whose logarithm is calculated. If the argument is negative, a domain error occurs.

**返回**　The of : 如果为负数，会导致一个 : 如果为零，可能会导致一个（取决于库的实现）。如果发生： - 并已设置，则全局变量被设置为 。 - 并已设置，则抛出。如果发生： - 并已设置，则全局变量被设置为 。 - 并已设置，则抛出。

> The of : . If is negative, it causes a : If is zero, it may cause a (depending on the library implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* log2 example */
#include <stdio.h>      /* printf */
#include <math.h>       /* log2 */

int main ()
{
  double param, result;
  param = 1024.0;
  result = log2 (param);
  printf ("log2 (%f) = %f.\n", param, result );
  return 0;
}
```

---

### `logb`

```c
double logb (double x); float logbf (float x);long double logbl (long double x);
```

**功能**　计算浮点数基数对数

> Compute floating-point base logarithm

**说明**　返回 |x| 的对数，使用 FLT_RADIX 作为对数的底。在大多数平台上，FLT_RADIX 为 2，因此该函数对于正数与 log2 等效。头文件 `<tgmath.h>` 提供了此函数的类型泛化宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（T 为任何整数类型时定义）。

> Returns the logarithm of |x|, using FLT_RADIX as base for the logarithm. On most platforms, FLT_RADIX is 2, and thus this function is equivalent to log2 for positive values. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要计算对数的值。

> x : Value whose logarithm is calculated.

**返回**　以.为底的对数。如果为零，可能会导致或（或者不产生错误，取决于库的实现）。如果发生错误： - 如果设置了，则全局变量被设置为。 - 如果设置了，则抛出异常。如果发生错误： - 如果设置了，则全局变量被设置为。 - 如果设置了，则抛出异常。

> The base- logarithm of . If is zero it may cause a or a (or no error, depending on the library implementation). If an occurs: - And has set: the global variable is set to . - And has set: is raised. If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* logb example */
#include <stdio.h>      /* printf */
#include <math.h>       /* logb */

int main ()
{
  double param, result;
  param = 1024.0;
  result = logb (param);
  printf ("logb (%f) = %f.\n", param, result );
  return 0;
}
```

---

### `lrint`

```c
long int lrint (double x);long int lrintf (float x);long int lrintl (long double x);
```

**功能**　四舍五入并转换为长整数

> Round and cast to long integer

**说明**　将x四舍五入到一个整数值，使用fegetround指定的舍入方向，并返回long int类型的值。参见llrint，该函数等价且返回long long int类型。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此头文件(`<cmath>`)还为整数类型提供了额外的重载：这些重载在计算前将x显式转换为double（定义为T为任何整数类型）。

> Rounds x to an integral value, using the rounding direction specified by fegetround, and returns it as a value of type long int. See llrint for an equivalent function that returns a long long int. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　将四舍五入到最近的整数，然后转换为类型 的值。如果四舍五入后的值超出了返回类型的范围，返回值是未定义的，并且可能会发生溢出（或不会发生，取决于实现）。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。

> The value of rounded to a nearby integral, casted to a value of type . If the rounded value is outside the range of the return type, the value returned is unspecified, and a or an overflow may occur (or none, depending on implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* lrint example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* fegetround, FE_* */
#include <math.h>       /* lrint */

int main ()
{
  printf ("rounding using ");
  switch (fegetround()) {
    case FE_DOWNWARD: printf ("downward"); break;
    case FE_TONEAREST: printf ("to-nearest"); break;
    case FE_TOWARDZERO: printf ("toward-zero"); break;
    case FE_UPWARD: printf ("upward"); break;
    default: printf ("unknown");
  }
  printf (" rounding:\n");

  printf ( "lrint (2.3) = %ld\n", lrint(2.3) );
  printf ( "lrint (3.8) = %ld\n", lrint(3.8) );
  printf ( "lrint (-2.3) = %ld\n", lrint(-2.3) );
  printf ( "lrint (-3.8) = %ld\n", lrint(-3.8) );
  return 0;
}
```

---

### `lround`

```c
long int lround (double x);long int lroundf (float x);long int lroundl (long double x);
```

**功能**　四舍五入并转换为长整数

> Round to nearest and cast to long integer

**说明**　返回与 x 最接近的整数值，半整数情况朝远离零的方向舍入。舍入值以 long int 类型返回。Header `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（T 为任何整数类型时定义）。

> Returns the integer value that is nearest in value to x, with halfway cases rounded away from zero. The rounded value is returned as a value of type long int. See llround for an equivalent function that returns a long long int instead. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　将四舍五入到最近的整数，然后转换为类型 的值。如果四舍五入后的值超出了返回类型的范围，返回值是未定义的，并且可能会发生溢出（或不会发生，取决于实现）。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。如果发生溢出： - 如果设置了：全局变量被设置为 。 - 如果设置了：抛出异常。

> The value of rounded to the nearest integral, casted to a value of type . If the rounded value is outside the range of the return type, the value returned is unspecified, and a or an overflow may occur (or none, depending on implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* lround example */
#include <stdio.h>      /* printf */
#include <math.h>       /* lround */

int main ()
{
  printf ( "lround (2.3) = %ld\n", lround(2.3) );
  printf ( "lround (3.8) = %ld\n", lround(3.8) );
  printf ( "lround (-2.3) = %ld\n", lround(-2.3) );
  printf ( "lround (-3.8) = %ld\n", lround(-3.8) );
  return 0;
}
```

---

### `math_errhandling`

```c
int
```

**功能**　错误处理

> Error handling

**说明**　展开为一个标识错误处理机制的表达式：constantvaluedescription MATH_ERRNO1errno用于信号错误： - 在域错误时：errno设置为EDOM。 - 在范围错误（包括极点错误、溢出，可能还包括下溢）时：errno设置为ERANGE。 MATH_ERREXCEPT2抛出适当的C异常： - 在域错误时：FE_INVALID被抛出。 - 在极点错误时：FE_DIVBYZERO被抛出。 - 在溢出时：FE_OVERFLOW被抛出。 - 在下溢时：FE_UNDERFLOW可能被抛出。 MATH_ERRNO|MATH_ERREXCEPT3两者兼有 MATH_ERRNO和MATH_ERREXCEPT都是在`<cmath>`中定义的宏常量表达式，分别对应1和2。

> Expands to an expression that identifies the error handling mechanism employed by the functions in the `<cmath>` header: constantvaluedescription MATH_ERRNO1errno is used to signal errors: - On domain error: errno is set to EDOM. - On range error (including pole error, overflow, and possibly underflow): errno is set to ERANGE. MATH_ERREXCEPT2The proper C exception is raised: - On domain error: FE_INVALID is raised. - On pole error: FE_DIVBYZERO is raised. - On overflow: FE_OVERFLOW is raised. - On underflow: FE_UNDERFLOW may be raised. MATH_ERRNO|MATH_ERREXCEPT3Both of the above Both MATH_ERRNO and MATH_ERREXCEPT are macro constant expressions defined in `<cmath>` as 1 and 2 respectivelly.

**示例**

```c
/* math_errhandling example */
#include <stdio.h>      /* printf */
#include <math.h>       /* math_errhandling */
#include <errno.h>      /* errno, EDOM */
#include <fenv.h>       /* feclearexcept, fetestexcept, FE_ALL_EXCEPT, FE_INVALID */
#pragma STDC FENV_ACCESS on

int main () {
  errno = 0;
  if (math_errhandling & MATH_ERREXCEPT) feclearexcept(FE_ALL_EXCEPT);

  printf ("Error handling: %d",math_errhandling);

  sqrt (-1);
  if (math_errhandling & MATH_ERRNO) {
    if (errno==EDOM) printf("errno set to EDOM\n");
  }
  if (math_errhandling  &MATH_ERREXCEPT) {
    if (fetestexcept(FE_INVALID)) printf("FE_INVALID raised\n");
  }

  return 0;
}
```

---

### `modf`

```c
double modf (double x, double* intpart);
```

**功能**　分解为小数和整数部分

> Break into fractional and integral parts

**说明**　将x分解为整数部分和小数部分。整数部分存储在intpart指针所指向的对象中，小数部分由函数返回。两部分的符号与x相同。此头文件（`<cmath>`）还为整数类型提供了额外的重载：这些重载在计算前将x隐式转换为double类型（定义为T为任何整数类型）。

> Breaks x into an integral and a fractional part. The integer part is stored in the object pointed by intpart, and the fractional part is returned by the function. Both parts have the same sign as x. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要拆分的浮点值。 intpart : 指向一个对象（与 x 类型相同）的指针，用于存储 x 的整数部分，且符号与 x 一致。

> x : Floating point value to break into parts. intpart : Pointer to an object (of the same type as x) where the integral part is stored with the same sign as x.

**返回**　同号的小数部分。

> The fractional part of , with the same sign.

**示例**

```c
/* modf example */
#include <stdio.h>      /* printf */
#include <math.h>       /* modf */

int main ()
{
  double param, fractpart, intpart;

  param = 3.14159265;
  fractpart = modf (param , &intpart);
  printf ("%f = %f + %f \n", param, intpart, fractpart);
  return 0;
}
```

---

### `nan`

```c
double nan (const char* tagp);
```

**功能**　生成安静的 NaN

> Generate quiet NaN

**说明**　返回一种双精度的静默NaN值。NaN值用于标识浮点元素中未定义或不可表示的值，例如负数的平方根或0/0的结果。参数可以由库实现用来以实现特定的方式区分不同的NaN值。类似地，nanf和nanl分别返回单精度和长双精度的NaN值。

> Returns a quiet NaN (Not-A-Number) value of type double. The NaN values are used to identify undefined or non-representable values for floating-point elements, such as the square root of negative numbers or the result of 0/0. The argument can be used by library implementations to distinguish different NaN values in a implementation-specific manner. Similarly, nanf and nanl return NaN values of type float and long double, respectively.

**参数**　tagp：实现特定的C字符串。如果这是一个空字符串（""），函数将返回一个通用的NaN值（与通过传递"NAN"给strtod得到的返回值相同）。

> tagp : An implementation-specific C-string. If this is an empty string (""), the function returns a generic NaN value (the same as returned by passing "NAN" to strtod).

**返回**　一个静默的值。

> A quiet value.

*（原站未提供示例）*

---

### `NAN`

```c
float
```

**功能**　非数字（NaN）

> Not-A-Number

**说明**　宏常量，展开为表示 NaN（如果实现支持静默 NaN，则为浮点类型表达式，否则未定义）。

> Macro constant that expands to an expression of type float that represents a NaN if the implementation supports quiet NaNs (otherwise, it is not defined).

*（原站未提供示例）*

---

### `nanf`

```c
float nanf (const char* tagp);
```

**功能**　生成安静的 NaN（浮点数）

> Generate quiet NaN (float)

**说明**　返回一种静默的 NaN（非数字）值，类型为 float。NaN 值用于标识浮点元素中未定义或不可表示的值，例如负数的平方根或 0/0 的结果。参数可以由库实现用来以实现特定的方式区分不同的 NaN 值。类似地，nan 和 nanl 分别返回 double 类型和 long double 类型的 NaN 值。

> Returns a quiet NaN (Not-A-Number) value of type float. The NaN values are used to identify undefined or non-representable values for floating-point elements, such as the square root of negative numbers or the result of 0/0. The argument can be used by library implementations to distinguish different NaN values in a implementation-specific manner. Similarly, nan and nanl return NaN values of type double and long double, respectively.

**参数**　tagp：实现特定的C字符串。如果这是一个空字符串（""），函数将返回一个通用的NaN值（与通过传递"NAN"给strtof得到的返回值相同）。

> tagp : An implementation-specific C-string. If this is an empty string (""), the function returns a generic NaN value (the same as returned by passing "NAN" to strtof).

**返回**　一个静默的值。

> A quiet value.

*（原站未提供示例）*

---

### `nanl`

```c
float nanl (const char* tagp);
```

**功能**　生成查询 NaN（长双精度）

> Generate quier NaN (long double)

**说明**　返回一种长双精度的静默NaN值。NaN值用于标识浮点元素的未定义或不可表示值，例如负数的平方根或0/0的结果。参数可以由库实现用来以实现特定的方式区分不同的NaN值。类似地，nan和nanf分别返回双精度和单精度的NaN值。

> Returns a quiet NaN (Not-A-Number) value of type long double. The NaN values are used to identify undefined or non-representable values for floating-point elements, such as the square root of negative numbers or the result of 0/0. The argument can be used by library implementations to distinguish different NaN values in a implementation-specific manner. Similarly, nan and nanf return NaN values of type double and float, respectively.

**参数**　tagp：实现特定的C字符串。如果这是一个空字符串（""），函数将返回一个通用的NaN值（与通过传递"NAN"给strtold得到的返回值相同）。

> tagp : An implementation-specific C-string. If this is an empty string (""), the function returns a generic NaN value (the same as returned by passing "NAN" to strtold).

**返回**　一个静默的值。

> A quiet value.

*（原站未提供示例）*

---

### `nearbyint`

```c
double nearbyint (double x); float nearbyintf (float x);long double nearbyintl (long double x);
```

**功能**　舍入到最近的整数值

> Round to nearby integral value

**说明**　将x四舍五入到一个整数值，使用由fegetround指定的舍入方向。此函数不会引发FE_INEXACT异常。参见rint，该函数可能是等效函数且可能引发FE_INEXACT异常。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此头文件(`<cmath>`)还为整数类型提供了额外的重载：这些重载在计算前将x隐式转换为double（定义为T为任何整数类型）。

> Rounds x to an integral value, using the rounding direction specified by fegetround. This function does not raise FE_INEXACT exceptions. See rint for an equivalent function that may do. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　将四舍五入为最近的整数（作为浮点值）。

> The value of rounded to a nearby integral (as a floating-point value).

**示例**

```c
/* nearbyint example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* fegetround, FE_* */
#include <math.h>       /* nearbyint */

int main ()
{
  printf ("rounding using ");
  switch (fegetround()) {
    case FE_DOWNWARD: printf ("downward"); break;
    case FE_TONEAREST: printf ("to-nearest"); break;
    case FE_TOWARDZERO: printf ("toward-zero"); break;
    case FE_UPWARD: printf ("upward"); break;
    default: printf ("unknown");
  }
  printf (" rounding:\n");

  printf ( "nearbyint (2.3) = %.1f\n", nearbyint(2.3) );
  printf ( "nearbyint (3.8) = %.1f\n", nearbyint(3.8) );
  printf ( "nearbyint (-2.3) = %.1f\n", nearbyint(-2.3) );
  printf ( "nearbyint (-3.8) = %.1f\n", nearbyint(-3.8) );
  return 0;
}
```

---

### `nextafter`

```c
double nextafter (double x , double y); float nextafterf (float x , float y);long double nextafterl (long double x, long double y);
```

**功能**　下一个可表示值

> Next representable value

**说明**　返回在 y 方向上的 x 的下一个可表示值。类似函数 nexttoward 也有相同的行为，但其第二个参数是 long double 类型。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 `<cmath>` 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前会将参数隐式转换为 double，除非至少有一个参数是 long double 类型（此时两个参数都会被转换为 long double）。

> Returns the next representable value after x in the direction of y. The similar function, nexttoward has the same behavior, but it takes a long double as second argument. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　x : 基准值。 y : 返回值近似的目标值。

> x : Base value. y : Value toward which the return value is approximated.

**返回**　在方向上的下一个可表示值。如果 是类型中可表示的最大有限值，并且结果为无穷大或不可表示，则发生溢出。如果发生溢出：- 如果 设置了 ，则全局变量 被设置为 。- 如果 设置了 ，则抛出异常。

> The next representable value after in the direction of . If is the largest finite value representable in the type, and the result is infinite or not representable, an overflow occurs. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* nextafter example */
#include <stdio.h>      /* printf */
#include <math.h>       /* nextafter */

int main ()
{
  printf ("first representable value greater than zero: %e\n", nextafter(0.0,1.0));
  printf ("first representable value less than zero: %e\n", nextafter(0.0,-1.0));
  return 0;
}
```

---

### `nexttoward`

```c
double nexttoward (double x , long double y); float nexttowardf (float x , long double y);long double nexttowardl (long double x, long double y);
```

**功能**　接近值的下一个可表示值

> Next representable value toward precise value

**说明**　返回在 y 方向上的 x 的下一个可表示值。此函数的行为类似于 nextafter，但 y 可能更精确。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此头文件 (`<cmath>`) 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。

> Returns the next representable value after x in the direction of y. This function behaves as nextafter, but with a potentially more precise y. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 基准值。 y : 返回值近似的目标值。

> x : Base value. y : Value toward which the return value is approximated.

**返回**　在方向上的下一个可表示值。如果 是类型中可表示的最大有限值，并且结果为无穷大或不可表示，则发生溢出。如果发生溢出：- 如果 设置了 ，则全局变量 被设置为 。- 如果 设置了 ，则抛出异常。

> The next representable value after in the direction of . If is the largest finite value representable in the type, and the result is infinite or not representable, an overflow occurs. If an overflow occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* nexttoward example */
#include <stdio.h>      /* printf */
#include <math.h>       /* nexttoward */

int main ()
{
  printf ("first representable value greater than zero: %e\n", nexttoward(0.0,1.0L));
  printf ("first representable value less than zero: %e\n", nexttoward(0.0,-1.0L));
  return 0;
}
```

---

### `pow`

```c
double pow (double base, double exponent);
```

**功能**　求幂

> Raise to power

**说明**　返回 base 的 exponent 次方：baseexponent 头文件 `<tgmath.h>` 提供了此函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中重载（参见 complex pow 和 valarray pow）。此头文件 `<cmath>` 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前将其实参显式转换为 double，除非至少有一个实参是 long double 类型（在这种情况下，两者都转换为 long double）。此函数在 `<complex>` 和 `<valarray>` 中也有重载（参见 complex pow 和 valarray pow）。

> Returns base raised to the power exponent: baseexponent Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex pow and valarray pow). Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead). This function is also overloaded in `<complex>` and `<valarray>` (see complex pow and valarray pow).

**参数**　基数 : 基数值。 指数 : 指数值。

> base : Base value. exponent : Exponent value.

**返回**　幂运算的结果。如果底数为负且指数不是整数值，会导致未定义行为。如果底数和指数都为零，在某些实现中可能会导致错误。如果底数为零且指数为负，在某些库实现中可能会导致错误或警告（或两者皆无）。如果结果超出了返回类型所能表示的范围，函数也可能导致错误。

> The result of raising to the power . If the negative and the but not an integer value, it causes a . If both and are zero, it may also cause a on certain implementations. If is zero and is negative, it may cause a or a (or none, depending on the library implementation). The function may also cause a if the result is too great or too small to be represented by a value of the return type.

**示例**

```c
/* pow example */
#include <stdio.h>      /* printf */
#include <math.h>       /* pow */

int main ()
{
  printf ("7 ^ 3 = %f\n", pow (7.0, 3.0) );
  printf ("4.73 ^ 12 = %f\n", pow (4.73, 12.0) );
  printf ("32.01 ^ 1.54 = %f\n", pow (32.01, 1.54) );
  return 0;
}
```

---

### `remainder`

```c
double remainder (double numer , double denom); float remainderf (float numer , float denom);long double remainderl (long double numer, long double denom);
```

**功能**　计算余数（IEC 60559）

> Compute remainder (IEC 60559)

**说明**　返回 numer/denom 的浮点余数（四舍五入到最近）：remainder = numer - rquot * denom 其中 rquot 是 numer/denom 的结果，四舍五入到最接近的整数值（中间情况四舍五入到偶数）。类似函数 fmod 返回相同的结果，但商被截断（朝零方向舍入）而不是四舍五入。函数 remquo 的行为与此函数相同，但它还提供了访问中间商值的功能。头文件 `<tgmath.h>` 提供了此函数的类型通用宏版本。此头文件 `<cmath>` 还为其他组合的算术类型（Type1 和 Type2）提供了额外的重载：这些重载在计算前将其实参有效转换为 double，除非至少有一个实参是 long double 类型（在这种情况下，两者都转换为 long double）。

> Returns the floating-point remainder of numer/denom (rounded to nearest): remainder = numer - rquot * denom Where rquot is the result of: numer/denom, rounded toward the nearest integral value (with halfway cases rounded toward the even number). A similar function, fmod, returns the same but with the quotient truncated (rounded towards zero) instead. The function remquo has a behavior identical to this function, but it additionally provides access to the intermediate quotient value used. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　数值 : 商的分子值。 分母 : 商的分母值。

> numer : Value of the quotient numerator. denom : Value of the quotient denominator.

**返回**　除法运算的余数。如果该余数为零，其符号应与 相同。如果 为零，函数可能返回零或引发一个（取决于库实现）。如果发生： - 并已设置，则全局变量被设置为 。 - 并已设置，则抛出 。

> The remainder of dividing the arguments. If this remainder is zero, its sign shall be that of . If is zero, the function may either return zero or cause a (depending on the library implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* remainder example */
#include <stdio.h>      /* printf */
#include <math.h>       /* remainder */

int main ()
{
  printf ( "remainder of 5.3 / 2 is %f\n", remainder (5.3,2) );
  printf ( "remainder of 18.5 / 4.2 is %f\n", remainder (18.5,4.2) );
  return 0;
}
```

---

### `remquo`

```c
double remquo (double numer , double denom , int* quot); float remquof (float numer , float denom , int* quot);long double remquol (long double numer, long double denom, int* quot);
```

**功能**　计算余数和商

> Compute remainder and quotient

**说明**　返回与remainder相同的结果，但还会将用于确定结果的商存储在由quot指向的对象中。quot指向的值包含与integral quotient numer/denom同余且至少有3位的模数。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此头文件(`<cmath>`)还为其他组合的算术类型（Type1和Type2）提供了额外的重载：这些重载在计算前会将参数隐式转换为double，除非至少有一个参数是long double类型（在这种情况下，两个参数都会被转换为long double）。

> Returns the same as remainder, but it additionally stores the quotient internally used to determine its result in the object pointed by quot. The value pointed by quot contains the congruent modulo with at least 3 bits of the integral quotient numer/denom. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for other combinations of arithmetic types (Type1 and Type2): These overloads effectively cast its arguments to double before calculations, except if at least one of the arguments is of type long double (in which case both are casted to long double instead).

**参数**　numerator: 用于商的浮点值的分子。 denominator: 用于商的浮点值的分母。 quot: 指向一个对象的指针，用于存储由类型为 int 的值表示的商，以确定余数。

> numer : Floating point value with the quotient numerator. denom : Floating point value with the quotient denominator. quot : Pointer to an object where the quotient internally used to determine the remainder is stored as a value of type int.

**返回**　除法运算的余数。如果该余数为零，其符号应与 相同；在这种情况下，存储在 中的值是未定义的。如果 为零，该函数可能会返回零或引发一个（取决于库的实现）。如果发生 ： - 如果 设置了 ，则全局变量 被设置为 。 - 如果 设置了 ，则 抛出。

> The remainder of dividing the arguments. If this remainder is zero, its sign shall be that of ; In this case, the value stored in is unspecified. If is zero, the function may either return zero or cause a (depending on the library implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised.

**示例**

```c
/* remquo example */
#include <stdio.h>      /* printf */
#include <math.h>       /* remquo */

int main ()
{
  double numer = 10.3;
  double denom = 4.5;
  int quot;
  double result = remquo (numer,denom,&quot);
  printf ("numerator: %f\n", numer);
  printf ("denominator: %f\n", denom);
  printf ("remainder: %f\n", result);
  printf ("quotient: %d\n", quot);
  return 0;
}
```

---

### `rint`

```c
double rint (double x); float rintf (float x);long double rintl (long double x);
```

**功能**　四舍五入到整数值

> Round to integral value

**说明**　将x四舍五入到一个整数值，使用由fegetround指定的舍入方向。如果返回值与x不同，则此函数可能会引发FE_INEXACT异常。参见nearbyint，该函数提供了一个不能引发此类异常的等效函数。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此头文件(`<cmath>`)还为整数类型提供了额外的重载：这些重载在计算前将x隐式转换为double（定义为T为任何整数类型）。

> Rounds x to an integral value, using the rounding direction specified by fegetround. This function may raise an FE_INEXACT exception if the value returned differs in value from x. See nearbyint for an equivalent function that cannot raise such exception. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　将舍入到最近的整数（作为浮点值）。如果这个值与不同，可能会抛出异常（取决于实现）。

> The value of rounded to a nearby integral (as a floating-point value). If this value differs from , a exception may be raised (depending on the implementation).

**示例**

```c
/* rint example */
#include <stdio.h>      /* printf */
#include <fenv.h>       /* fegetround, FE_* */
#include <math.h>       /* rint */

int main ()
{
  printf ("rounding using ");
  switch (fegetround()) {
    case FE_DOWNWARD: printf ("downward"); break;
    case FE_TONEAREST: printf ("to-nearest"); break;
    case FE_TOWARDZERO: printf ("toward-zero"); break;
    case FE_UPWARD: printf ("upward"); break;
    default: printf ("unknown");
  }
  printf (" rounding:\n");

  printf ( "rint (2.3) = %.1f\n", rint(2.3) );
  printf ( "rint (3.8) = %.1f\n", rint(3.8) );
  printf ( "rint (-2.3) = %.1f\n", rint(-2.3) );
  printf ( "rint (-3.8) = %.1f\n", rint(-3.8) );
  return 0;
}
```

---

### `round`

```c
double round (double x); float roundf (float x);long double roundl (long double x);
```

**功能**　舍入到最接近的值

> Round to nearest

**说明**　返回最接近 x 的整数值，半整数情况朝远离零的方向舍入。头文件 ``<tgmath.h>`` 提供了该函数的类型泛化宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式转换为 double（定义为 T 为任何整数类型）。

> Returns the integral value that is nearest to x, with halfway cases rounded away from zero. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要四舍五入的值。

> x : Value to round.

**返回**　取最接近的整数（作为浮点值）。

> The value of rounded to the nearest integral (as a floating-point value).

**示例**

```c
/* round vs floor vs ceil vs trunc */
#include <stdio.h>      /* printf */
#include <math.h>       /* round, floor, ceil, trunc */

int main ()
{
  const char * format = "%.1f \t%.1f \t%.1f \t%.1f \t%.1f\n";
  printf ("value\tround\tfloor\tceil\ttrunc\n");
  printf ("-----\t-----\t-----\t----\t-----\n");
  printf (format, 2.3,round( 2.3),floor( 2.3),ceil( 2.3),trunc( 2.3));
  printf (format, 3.8,round( 3.8),floor( 3.8),ceil( 3.8),trunc( 3.8));
  printf (format, 5.5,round( 5.5),floor( 5.5),ceil( 5.5),trunc( 5.5));
  printf (format,-2.3,round(-2.3),floor(-2.3),ceil(-2.3),trunc(-2.3));
  printf (format,-3.8,round(-3.8),floor(-3.8),ceil(-3.8),trunc(-3.8));
  printf (format,-5.5,round(-5.5),floor(-5.5),ceil(-5.5),trunc(-5.5));
  return 0;
}
```

---

### `scalbln`

```c
double scalbln (double x , long int n); float scalblnf (float x , long int n);long double scalblnl (long double x, long int n);
```

**功能**　使用浮点基数指数缩放 significand (long)

> Scale significand using floating-point base exponent (long)

**说明**　将x乘以FLT_RADIX的n次方，返回计算结果：scalbn(x,n) = x * FLT_RADIX^n。假设x和n是系统中浮点数的组成部分；在这种情况下，此函数可能被优化以比理论上的操作更高效地计算值。还存在另一个版本的此函数：scalbn，除了第二个参数是int类型外，其他都相同。头文件`<tgmath.h>`提供了此函数的类型通用宏版本。此头文件(`<cmath>`)还为整数类型提供了额外的重载：这些重载在计算前将x显式地转换为double（定义为T为任何整数类型）。

> Scales x by FLT_RADIX raised to the power of n, returning the result of computing: scalbn(x,n) = x * FLT_RADIXn Presumably, x and n are the components of a floating-point number in the system; In such a case, this function may be optimized to be more efficient than the theoretical operations to compute the value explicitly. There also exists another version of this function: scalbn, which is identical, except that it takes an int as second argument. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　值表示有效数。</dd> exp : 指数的值。

> Value representing the significand.</dd> exp : Value of the exponent. exp :

**返回**　返回*。如果结果的绝对值超出了返回类型所能表示的范围，函数将返回一个适当符号的（或或），并且可能发生溢出（如果太小，则函数返回零，并可能发生下溢）。如果发生异常：- 并已设置：全局变量被设置为。- 并已设置：则或异常被抛出。

> Returns * . If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow may occur (if too small, the function returns zero, and an underflow may occur). If a occurs: - And has set: the global variable is set to . - And has set: either or is raised.

**示例**

```c
/* scalbln example */
#include <stdio.h>      /* printf */
#include <float.h>      /* FLT_RADIX */
#include <math.h>       /* scalbn */

int main ()
{
  double param, result;
  long n;

  param = 1.50;
  n = 4L;
  result = scalbln (param , n);
  printf ("%f * %d^%d = %f\n", param, FLT_RADIX, n, result);
  return 0;
}
```

---

### `scalbn`

```c
double scalbn (double x , int n); float scalbnf (float x , int n);long double scalbnl (long double x, int n);
```

**功能**　使用浮点基数指数缩放 significand

> Scale significand using floating-point base exponent

**说明**　将 x 乘以 FLT_RADIX 的 n 次方，返回与以下相同的结果：scalbn(x,n) = x * FLT_RADIX^n 通常情况下，x 和 n 是系统中浮点数的组成部分；在这种情况下，此函数可能被优化以比理论上的计算更高效地得出值。在大多数平台上，FLT_RADIX 为 2，使该函数等同于 ldexp。头文件 `<tgmath.h>` 提供了此函数的类型通用宏版本。此头文件 `<cmath>` 还为整数类型提供了额外的重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。还存在另一个版本的此函数：scalbln，它与 scalbn 相同，只是第二个参数是 long int。

> Scales x by FLT_RADIX raised to the power of n, returning the same as: scalbn(x,n) = x * FLT_RADIXn Presumably, x and n are the components of a floating-point number in the system; In such a case, this function may be optimized to be more efficient than the theoretical operations to compute the value explicitly. On most platforms, FLT_RADIX is 2, making this function equivalent to ldexp. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). There also exists another version of this function: scalbln, which is identical, except that it takes a long int as second argument.

**参数**　x : 表示有效数的值。 exp : 指数的值。

> x : Value representing the significand. exp : Value of the exponent.

**返回**　返回*。如果结果的绝对值超出了返回类型所能表示的范围，函数将返回一个适当符号的（或或），并且可能发生溢出（如果太小，则函数返回零，并可能发生下溢）。如果发生异常：- 并已设置：全局变量被设置为。- 并已设置：则或异常被抛出。

> Returns * . If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow may occur (if too small, the function returns zero, and an underflow may occur). If a occurs: - And has set: the global variable is set to . - And has set: either or is raised.

**示例**

```c
/* scalbn example */
#include <stdio.h>      /* printf */
#include <float.h>      /* FLT_RADIX */
#include <math.h>       /* scalbn */

int main ()
{
  double param, result;
  int n;

  param = 1.50;
  n = 4;
  result = scalbn (param , n);
  printf ("%f * %d^%d = %f\n", param, FLT_RADIX, n, result);
  return 0;
}
```

---

### `signbit`

```c
signbit(x)
```

**功能**　符号位

> Sign bit

**说明**　返回x的符号是否为负。这也可以应用于无穷大、NaN和零（如果零是无符号的，则被视为正）。在C中，这是通过一个宏实现的，该宏返回一个int值。x的类型应当是float、double或long double。在C++中，这是通过为每种浮点类型提供函数重载实现的，每个函数返回一个bool值。

> Returns whether the sign of x is negative. This can be also applied to infinites, NaNs and zeroes (if zero is unsigned, it is considered positive). In C, this is implemented as a macro that returns an int value. The type of x shall be float, double or long double. In C++, it is implemented with function overloads for each floating-point type, each returning a bool value.

**参数**　x：一个浮点值。

> x : A floating-point value.

**返回**　如果的符号为负，则返回非零值（）；否则返回零（）。

> A non-zero value ( ) if the sign of is negative; and zero ( ) otherwise.

**示例**

```c
/* signbit example */
#include <stdio.h>      /* printf */
#include <math.h>       /* signbit, sqrt */

int main()
{
  printf ("signbit(0.0)       : %d\n",signbit(0.0));
  printf ("signbit(1.0/0.0)   : %d\n",signbit(1.0/0.0));
  printf ("signbit(-1.0/0.0)  : %d\n",signbit(-1.0/0.0));
  printf ("signbit(sqrt(-1.0)): %d\n",signbit(sqrt(-1.0)));
  return 0;
}
```

---

### `sin`

```c
double sin(double x);
```

**功能**　计算正弦值

> Compute sine

**说明**　返回角度为 x 弧度的正弦值。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中被重载（参见 complex sin 和 valarray sin）。此外，本头文件 `<cmath>` 还为整数类型提供了重载：这些重载在计算前将 x 显式地转换为 double 类型（定义为 T 为任何整数类型）。此函数在 `<complex>` 和 `<valarray>` 中也被重载（参见 complex sin 和 valarray sin）。

> Returns the sine of an angle of x radians. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex sin and valarray sin). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex sin and valarray sin).

**参数**　x : 表示以弧度为单位的角度的值。1 弧度等于 180/PI 度。

> x : Value representing an angle expressed in radians. One radian is equivalent to 180/PI degrees.

**返回**　弧度的正弦值。

> Sine of radians.

**示例**

```c
/* sin example */
#include <stdio.h>      /* printf */
#include <math.h>       /* sin */

#define PI 3.14159265

int main ()
{
  double param, result;
  param = 30.0;
  result = sin (param*PI/180);
  printf ("The sine of %f degrees is %f.\n", param, result );
  return 0;
}
```

---

### `sinh`

```c
double sinh (double x);
```

**功能**　计算双曲正弦

> Compute hyperbolic sine

**说明**　返回x的双曲正弦值。头文件`<tgmath.h>`提供了该函数的类型通用宏版本。此函数在`<complex>`和`<valarray>`中重载（参见complex sinh和valarray sinh）。此外，本头文件`<cmath>`还为整数类型提供了重载：这些重载在计算前将x显式地转换为double（定义了T为任何整数类型的情况）。此函数在`<complex>`和`<valarray>`中也有重载（参见complex sinh和valarray sinh）。

> Returns the hyperbolic sine of x. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex sinh and valarray sinh). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex sinh and valarray sinh).

**参数**　x : 表示双曲角的值。

> x : Value representing a hyperbolic angle.

**返回**　双曲正弦。如果结果的绝对值太大而无法由返回类型表示，函数返回适当的符号的 (或或)，并且发生溢出：

> Hyperbolic sine of . If the magnitude of the result is too large to be represented by a value of the return type, the function returns (or or ) with the proper sign, and an overflow occurs:

**示例**

```c
/* sinh example */
#include <stdio.h>      /* printf */
#include <math.h>       /* sinh, log */

int main ()
{
  double param, result;
  param = log(2.0);
  result = sinh (param);
  printf ("The hyperbolic sine of %f is %f.\n", param, result );
  return 0;
}
```

---

### `sqrt`

```c
double sqrt (double x);
```

**功能**　计算平方根

> Compute square root

**说明**　返回 x 的平方根。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中被重载（参见 complex sqrt 和 valarray sqrt）。此外，本头文件 `<cmath>` 还为整数类型提供了重载：这些重载在计算前将 x 显式地转换为 double（定义为 T 为任何整数类型）。此函数在 `<complex>` 和 `<valarray>` 中也被重载（参见 complex sqrt 和 valarray sqrt）。

> Returns the square root of x. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex sqrt and valarray sqrt). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex sqrt and valarray sqrt).

**参数**　x : 要计算平方根的值。如果参数为负，则会发生域错误。

> x : Value whose square root is computed. If the argument is negative, a domain error occurs.

**返回**　平方根。如果为负数，则会发生：

> Square root of . If is negative, a occurs:

**示例**

```c
/* sqrt example */
#include <stdio.h>      /* printf */
#include <math.h>       /* sqrt */

int main ()
{
  double param, result;
  param = 1024.0;
  result = sqrt (param);
  printf ("sqrt(%f) = %f\n", param, result );
  return 0;
}
```

---

### `tan`

```c
double tan (double x);
```

**功能**　计算正切

> Compute tangent

**说明**　返回角度为 x 弧度的正切值。头文件 `<tgmath.h>` 提供了该函数的类型通用宏版本。此函数在 `<complex>` 和 `<valarray>` 中重载（参见 complex tan 和 valarray tan）。此外，本头文件 `<cmath>` 还为整数类型提供了重载：这些重载在计算前将 x 显式转换为 double（定义了 T 为任何整数类型的情况）。此函数在 `<complex>` 和 `<valarray>` 中也有重载（参见 complex tan 和 valarray tan）。

> Returns the tangent of an angle of x radians. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex tan and valarray tan). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex tan and valarray tan).

**参数**　x : 表示角度的值，以弧度为单位。1 弧度等于 180/π 度。

> x : Value representing an angle, expressed in radians. One radian is equivalent to 180/PI degrees.

**返回**　弧度的正切。

> Tangent of radians.

**示例**

```c
/* tan example */
#include <stdio.h>      /* printf */
#include <math.h>       /* tan */

#define PI 3.14159265

int main ()
{
  double param, result;
  param = 45.0;
  result = tan ( param * PI / 180.0 );
  printf ("The tangent of %f degrees is %f.\n", param, result );
  return 0;
}
```

---

### `tanh`

```c
double tanh (double x);
```

**功能**　计算双曲正切

> Compute hyperbolic tangent

**说明**　返回x的双曲正切值。头文件`<tgmath.h>`提供了该函数的类型通用宏版本。此函数在`<complex>`和`<valarray>`中重载（参见complex tanh和valarray tanh）。此外，本头文件`<cmath>`还为整数类型提供了重载：这些重载在计算前将x显式地转换为double（定义了T为任何整数类型的情况）。此函数在`<complex>`和`<valarray>`中也有重载（参见complex tanh和valarray tanh）。

> Returns the hyperbolic tangent of x. Header `<tgmath.h>` provides a type-generic macro version of this function. This function is overloaded in `<complex>` and `<valarray>` (see complex tanh and valarray tanh). Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type). This function is also overloaded in `<complex>` and `<valarray>` (see complex tanh and valarray tanh).

**参数**　x : 表示双曲角的值。

> x : Value representing a hyperbolic angle.

**返回**　双曲正切值。

> Hyperbolic tangent of .

**示例**

```c
/* tanh example */
#include <stdio.h>      /* printf */
#include <math.h>       /* tanh, log */

int main ()
{
  double param, result;
  param = log(2.0);
  result = tanh (param);
  printf ("The hyperbolic tangent of %f is %f.\n", param, result);
  return 0;
}
```

---

### `tgamma`

```c
double tgamma ( double x); float tgammaf ( float x);long double tgammal (long double x);
```

**功能**　计算伽玛函数

> Compute gamma function

**说明**　返回x的伽马函数。头文件`<tgmath.h>`提供了该函数的类型通用宏版本。此头文件(`<cmath>`)还为整数类型提供了额外的重载：这些重载在计算前将x显式转换为double（定义为T为任何整数类型）。

> Returns the gamma function of x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 伽马函数的参数。

> x : Parameter for the gamma function.

**返回**　伽马函数。如果 的绝对值过大，会发生溢出。如果过小，则可能发生下溢。如果 为零或负整数（对于这些值函数呈渐近状态），可能会引发 或 （或两者都不引发，取决于实现）。如果发生溢出： - 如果 已设置，则全局变量 被设置为 。 - 如果 已设置，则抛出异常。如果发生下溢： - 如果 已设置，则全局变量 被设置为 。 - 如果 已设置，则抛出 或 异常。如果发生下溢： - 如果 已设置，则全局变量 被设置为 。 - 如果 已设置，则抛出 或 异常。

> Gamma function of . If the magnitude of is too large, an overflow occurs. If too small, an underflow may occur. If is zero or a negative integer for which the function is asymptotic, it may cause a or a (or none, depending on implementation). If a occurs: - And has set: the global variable is set to . - And has set: is raised. If a occurs: - And has set: the global variable is set to . - And has set: either or is raised. If a occurs: - And has set: the global variable is set to . - And has set: either is raised.

**示例**

```c
/* tgamma example */
#include <stdio.h>      /* printf */
#include <math.h>       /* tgamma */

int main ()
{
  double param, result;
  param = 0.5;
  result = tgamma (param);
  printf ("tgamma(%f) = %f\n", param, result );
  return 0;
}
```

---

### `trunc`

```c
double trunc ( double x); float truncf ( float x);long double truncl (long double x);
```

**功能**　截断值

> Truncate value

**说明**　将x朝零方向舍入，返回不大于x的绝对值的最近整数。头文件 ``<tgmath.h>`` 提供了此函数的类型通用宏版本。此头文件 ``<cmath>`` 还为整数类型提供了额外的重载：这些重载在计算前将x隐式转换为double（定义为T为任何整数类型）。

> Rounds x toward zero, returning the nearest integral value that is not larger in magnitude than x. Header `<tgmath.h>` provides a type-generic macro version of this function. Additional overloads are provided in this header (`<cmath>`) for the integral types: These overloads effectively cast x to a double before calculations (defined for T being any integral type).

**参数**　x : 要截断的值。

> x : Value to truncate.

**返回**　不大于给定浮点值的最近整数值。

> The nearest integral value that is not larger in magnitude than (as a floating-point value).

**示例**

```c
/* round vs floor vs ceil vs trunc */
#include <stdio.h>      /* printf */
#include <math.h>       /* round, floor, ceil, trunc */

int main ()
{
  const char * format = "%.1f \t%.1f \t%.1f \t%.1f \t%.1f\n";
  printf ("value\tround\tfloor\tceil\ttrunc\n");
  printf ("-----\t-----\t-----\t----\t-----\n");
  printf (format, 2.3,round( 2.3),floor( 2.3),ceil( 2.3),trunc( 2.3));
  printf (format, 3.8,round( 3.8),floor( 3.8),ceil( 3.8),trunc( 3.8));
  printf (format, 5.5,round( 5.5),floor( 5.5),ceil( 5.5),trunc( 5.5));
  printf (format,-2.3,round(-2.3),floor(-2.3),ceil(-2.3),trunc(-2.3));
  printf (format,-3.8,round(-3.8),floor(-3.8),ceil(-3.8),trunc(-3.8));
  printf (format,-5.5,round(-5.5),floor(-5.5),ceil(-5.5),trunc(-5.5));
  return 0;
}
```

---

### 类型 / 宏

#### `double_t`

**说明**　与 double 至少同样宽的基本浮点类型之一的别名。它是实现用于计算 double 类型值所用的类型，由 FLT_EVAL_METHOD 决定（0 表示直接使用 float 求值）。

> Alias of one of the fundamental floating-point types at least as wide as double. It is the type used by the implementation to evaluate values of type double, as determined by FLT_EVAL_METHOD: FLT_EVAL_METHODfloat_tdouble_t 0floatdouble 1doubledouble 2long doublelong double otherimplementation-definedimplementation-defined

#### `float_t`

**说明**　与 float 至少同样宽的基本浮点类型之一的别名。它是实现用于计算 float 类型值所用的类型，由 FLT_EVAL_METHOD 决定（0 表示直接使用 float 求值）。

> Alias of one of the fundamental floating-point types at least as wide as float. It is the type used by the implementation to evaluate values of type float, as determined by FLT_EVAL_METHOD: FLT_EVAL_METHODfloat_tdouble_t 0floatdouble 1doubledouble 2long doublelong double otherimplementation-definedimplementation-defined

#### `HUGE_VAL`

**说明**　宏常量，展开为一种类型的双精度正表达式。当数学运算的结果超出返回类型所能表示的范围时，函数会返回这个值。这是可能的范围错误之一，并通过将errno设置为ERANGE来信号通知。实际上，函数可能会返回正的或负的HUGE_VAL（HUGE_VAL或-HUGE_VAL）来指示结果的符号。

> Macro constant that expands to a positive expression of type double. A function returns this value when the result of a mathematical operation yields a value that is too large in magnitude to be representable with its return type. This is one of the possible range errors, and is signaled by setting errno to ERANGE. Actually, functions may either return a positive or a negative HUGE_VAL (HUGE_VAL or -HUGE_VAL) to indicate the sign of the result.

#### `HUGE_VALF`

**说明**　宏常量，展开为一种类型的正表达式 float。当数学运算的结果超出返回类型所能表示的范围时，函数会返回这个值。这是可能的范围错误之一，并通过将 errno 设置为 ERANGE 来信号通知。实际上，函数可能会返回正的或负的 HUGE_VALF（HUGE_VALF 或 -HUGE_VALF）来指示结果的符号。

> Macro constant that expands to a positive expression of type float. A function returns this value when the result of a mathematical operation yields a value that is too large in magnitude to be representable with its return type. This is one of the possible range errors, and is signaled by setting errno to ERANGE. Actually, functions may either return a positive or a negative HUGE_VALF (HUGE_VALF or -HUGE_VALF) to indicate the sign of the result.

#### `HUGE_VALL`

**说明**　宏常量，展开为一种长双精度类型的正表达式。当数学运算的结果超出返回类型所能表示的范围时，函数会返回这个值。这是可能的范围错误之一，并通过将errno设置为ERANGE来信号化。实际上，函数可能会返回HUGE_VAL（HUGE_VAL或-HUGE_VAL）中的任意一个来指示结果的符号。

> Macro constant that expands to a positive expression of type long double. A function returns this value when the result of a mathematical operation yields a value that is too large in magnitude to be representable with its return type. This is one of the possible range errors, and is signaled by setting errno to ERANGE. Actually, functions may either return a positive or a negative HUGE_VALL (HUGE_VALL or -HUGE_VALL) to indicate the sign of the result.

#### `INFINITY`

**说明**　宏常量，展开为类型为 float 的表达式。如果实现支持无穷大值，此宏定义为表示正无穷大或无符号无穷大的值。否则，在编译时会溢出为一个正的常量。此值可能由设置 errno 为 ERANGE 来报告范围错误的函数返回。

> Macro constant that expands to an expression of type float. If the implementation supports infinity values, this is defined as the value that represents a positive or unsigned infinity. Otherwise, it is a positive constant that overflows at translation time. This may be returned by a function that signals a range error by setting errno to ERANGE.

---

<a id="csetjmp"></a>

## `<setjmp.h>` / `<csetjmp>`

### `longjmp`

```c
void longjmp (jmp_buf env, int val);
```

**功能**　长跳转

> Long jump

**说明**　恢复环境至由env指示的状态，评估填充env的setjmp表达式为val。该函数从不会返回到被调用点。相反，控制权转移到上次使用setjmp填充env的点，并将整个表达式评估为val（除非val为0，在这种情况下评估为1）。如果env未由之前的setjmp调用填充，或包含此类调用的函数已终止执行，则会导致未定义行为。在C++中，实现可能进行堆栈回溯，销毁具有自动生命周期的对象。如果这调用了任何非平凡的析构函数，则会导致未定义行为。

> Restores the environment to the state indicated by env, evaluating the setjmp expression that filled env as val. The function never returns to the point where it has been invoked. Instead, the function transfers the control to the point where setjmp was last used to fill the env, and evaluates the whole expression as val (unless this is zero, in which case it evaluates as value of 1). If env was not filled by a previous call to setjmp or if the function with such call has terminated execution, it causes undefined behavior. In C++, the implementation may perform stack unwinding that destroys objects with automatic duration. If this invokes any non-trivial destructors, it causes undefined behavior.

**参数**　env : 由先前对 setjmp 的调用填充的 jmp_buf 类型对象，包含恢复到该点的环境信息。 val : setjmp 表达式的评估值。如果此值为零，则表达式评估为 1。

> env : Object of type jmp_buf filled by a previous call to setjmp that contains information to restore the environment to that point. val : Value to which the setjmp expression evaluates. If this is zero, the expression evaluates as 1.

**返回**　函数从不返回。

> none (the function never returns).

**示例**

```c
/* longjmp example */
#include <stdio.h>      /* printf */
#include <setjmp.h>     /* jmp_buf, setjmp, longjmp */

main()
{
  jmp_buf env;
  int val;

  val=setjmp(env);

  printf ("val is %d\n",val);

  if (!val) longjmp(env, 1);

  return 0;
}
```

---

### `setjmp`

```c
int setjmp (jmp_buf env);
```

**功能**　保存调用环境以进行长跳转

> Save calling environment for long jump

**说明**　此宏以函数形式工作，将 env 填充为当前调用环境的状态信息，以便后续对 longjmp 的调用可以恢复该状态。使用 env 中存储的信息调用 longjmp 会恢复相同的状态，并将控制权返回到 setjmp 调用的同一位置，该位置被评估为特定的非零值。调用环境的状态包括所有可访问对象的值，但不包括函数内部自动存储且未有 volatile 修饰符并在调用 longjmp 之前发生变化的对象；这些对象具有不确定的值。setjmp 的调用必须是一个单独的表达式语句，或者在选择或迭代语句中被评估为（可能取负值的）整个控制表达式或与整数常量表达式进行比较。否则，会导致未定义行为。

> This macro with functional form fills env with information about the current state of the calling environment in that point of code execution, so that it can be restored by a later call to longjmp. Calling longjmp with the information stored in env restores this same state and returns the control to that same point (the call to setjmp), which is evaluated as a particular non-zero value. The state of the calling environment includes the values of all accessible objects, except those of automatic duration local to the function which do not have volatile-qualified types and which change before the call to longjmp; these have indeterminate values. The invocation of setjmp shall be an expression statement by itself, or be evaluated in a selection or iteration statement either as the (potentially negated) entire controlling expression or compared against an integer constant expression. Otherwise, it causes undefined behavior.

**参数**　env: 存储环境信息的 jmp_buf 类型对象。

> env : Object of type jmp_buf where the environment information is stored.

**返回**　此宏可能多次返回：第一次，在直接调用时，此时它总是返回零。当信息设置为时，宏再次返回；这次如果第二个参数的值不为零，则返回该值；如果为零，则返回零。

> This macro may return more than once: A first time, on its direct invocation; In this case it always returns zero. When is called with the information set to , the macro returns again; this time it returns the value passed to as second argument if this is different from zero, or if it is zero.

**示例**

```c
/* setjmp example: error handling */
#include <stdio.h>      /* printf, scanf */
#include <stdlib.h>     /* exit */
#include <setjmp.h>     /* jmp_buf, setjmp, longjmp */

main()
{
  jmp_buf env;
  int val;

  val = setjmp (env);
  if (val) {
    fprintf (stderr,"Error %d happened",val);
    exit (val);
  }

  /* code here */

  longjmp (env,101);   /* signaling an error */

  return 0;
}
```

---

### 类型 / 宏

#### `jmp_buf`

**说明**　这是一个数组类型，用于存储调用环境的信息以便稍后恢复。这些信息通过调用宏 setjmp 填充，并可通过调用函数 longjmp 来恢复。

> This is an array type capable of storing the information of a calling environment to be restored later. This information is filled by calling macro setjmp and can be restored by calling function longjmp.

---

<a id="csignal"></a>

## `<signal.h>` / `<csignal>`

### `raise`

```c
int raise (int sig);
```

**功能**　生成一个信号

> Generates a signal

**说明**　向当前执行的程序发送信号 sig。该信号的处理方式由函数 signal 规定。

> Sends signal sig to the current executing program. The signal is handled as specified by function signal.

**参数**　sig: 要引发的信号值。以下宏常量表达式标识标准信号值： - SIGABRT (信号中止) 异常终止，如由 abort 函数启动。 - SIGFPE (信号浮点异常) 错误的算术运算，如零除或导致溢出的操作（不一定涉及浮点运算）。 - SIGILL (信号非法指令) 无效的功能图像，如非法指令。这通常由于代码损坏或尝试执行数据引起。 - SIGINT (信号中断) 交互式注意信号。通常由应用程序用户生成。 - SIGSEGV (信号段违反) 对存储的无效访问：当程序尝试读取或写入其分配内存范围之外的数据时。 - SIGTERM (信号终止) 发送给程序的终止请求。每个库实现可能提供额外的信号值宏常量，用于此函数。

> sig : The signal value to raise. The following macro constant expressions identify standard signal values: macrosignal SIGABRT(Signal Abort) Abnormal termination, such as is initiated by the abort function. SIGFPE(Signal Floating-Point Exception) Erroneous arithmetic operation, such as zero divide or an operation resulting in overflow (not necessarily with a floating-point operation). SIGILL(Signal Illegal Instruction) Invalid function image, such as an illegal instruction. This is generally due to a corruption in the code or to an attempt to execute data. SIGINT(Signal Interrupt) Interactive attention signal. Generally generated by the application user. SIGSEGV(Signal Segmentation Violation) Invalid access to storage: When a program tries to read or write outside the memory it is allocated for it. SIGTERM(Signal Terminate) Termination request sent to program. Each library implentation may provide additional signal value macro constants to be used with this function.

**返回**　如果成功返回零，否则返回非零值。

> Returns zero if successful, and a value different from zero otherwise.

*（原站未提供示例）*

---

### `signal`

```c
void (*signal(int sig, void (*func)(int)))(int);
```

**功能**　设置函数以处理信号

> Set function to handle signal

**说明**　指定一种处理由 sig 参数指定的信号的方式。参数 func 指定了程序处理信号的三种方式之一：默认处理（SIG_DFL）：信号由该特定信号的默认操作处理。忽略信号（SIG_IGN）：信号被忽略，即使不有意义代码执行也会继续。自定义处理函数：定义一个特定函数来处理信号。在程序启动时，每种受支持的信号默认设置为 SIG_DFL 或 SIG_IGN 的一种处理行为。

> Specifies a way to handle the signals with the signal number specified by sig. Parameter func specifies one of the three ways in which a signal can be handled by a program: Default handling (SIG_DFL): The signal is handled by the default action for that particular signal. Ignore signal (SIG_IGN): The signal is ignored and the code execution will continue even if not meaningful. Function handler: A specific function is defined to handle the signal. Either SIG_DFL or SIG_IGN is set as the default signal handling behavior at program startup for each of the supported signals .

**参数**　sig: 信号值，处理函数所设置的值。以下宏常量表达式标识标准信号值：宏常量 `SIGABRT`（信号中止）：异常终止，如由 abort 函数启动。`SIGFPE`（信号浮点异常）：错误的算术运算，如零除或导致溢出的操作（不一定涉及浮点运算）。`SIGILL`（信号非法指令）：无效函数图像，如非法指令。这通常由于代码损坏或尝试执行数据引起。`SIGINT`（信号中断）：交互式注意信号。通常由应用程序用户生成。`SIGSEGV`（信号段违反）：无效的存储访问：当程序尝试读取或写入其分配内存之外的数据时。`SIGTERM`（信号终止）：发送给程序的终止请求。每个库实现可能提供额外的信号值宏常量，可用于此函数。请注意，并非所有运行环境中都必须生成自动信号，即使在上述特定情况下也是如此，尽管所有运行环境都必须传递由 raise 函数显式调用生成的信号。 func: 指向函数的指针。这可以是程序员定义的函数或以下预定义函数之一：`SIG_DFL`（默认处理）：信号由该特定信号的默认操作处理。`SIG_IGN`（忽略信号）：信号被忽略。如果是一个函数，应遵循以下原型（带有 C 连接性）：1 `void handler_function (int parameter);`

> sig : The signal value to which a handling function is set. The following macro constant expressions identify standard signal values: macrosignal SIGABRT(Signal Abort) Abnormal termination, such as is initiated by the abort function. SIGFPE(Signal Floating-Point Exception) Erroneous arithmetic operation, such as zero divide or an operation resulting in overflow (not necessarily with a floating-point operation). SIGILL(Signal Illegal Instruction) Invalid function image, such as an illegal instruction. This is generally due to a corruption in the code or to an attempt to execute data. SIGINT(Signal Interrupt) Interactive attention signal. Generally generated by the application user. SIGSEGV(Signal Segmentation Violation) Invalid access to storage: When a program tries to read or write outside the memory it has allocated. SIGTERM(Signal Terminate) Termination request sent to program. Each library implementation may provide additional signal value macro constants that can be used with this function. Notice that not all running environments are required to generate automatic signals, not even in the specific cases described above, although all running environments must deliver signals generated by a explicit call to the raise function. func : A pointer to a function. This may either be a function defined by the programmer or one of the following predefined functions: SIG_DFLDefault handling: The signal is handled by the default action for that particular signal. SIG_IGNIgnore Signal: The signal is ignored. If a function, it should follow the following prototype (with C linkage): 1 void handler_function (int parameter);

**返回**　返回类型与参数类型相同。如果请求成功，函数将返回一个指向之前负责处理该信号的特定处理器函数的指针（如果有）。否则，如果在调用前该信号由默认处理器处理或被忽略，则返回空指针。如果函数未能注册新的信号处理程序，它将返回并可能设置为一个正值。

> The return type is the same as the type of parameter . If the request is successful, the function returns a pointer to the particular handler function which was in charge of handling this signal before the call, if any. Or either or if before the call the signal was being handled by the default handler or was being ignored, respectivelly. If the function was not successful in registering the new signal handling procedure, it returns and may be set to a positive value.

**示例**

```c
/* signal example */
#include <stdio.h>      /* printf */
#include <signal.h>     /* signal, raise, sig_atomic_t */

sig_atomic_t signaled = 0;

void my_handler (int param)
{
  signaled = 1;
}

int main ()
{
  void (*prev_handler)(int);

  prev_handler = signal (SIGINT, my_handler);

  /* ... */
  raise(SIGINT);
  /* ... */
  
  printf ("signaled is %d.\n",signaled);
  

  return 0;
}
```

---

### 类型 / 宏

#### `sig_atomic_t`

**说明**　可以作为原子实体访问的对象的整数类型，即使在存在异步信号的情况下。

> Integral type of an object that can be accessed as an atomic entity, even in the presence of asynchronous signals.

---

<a id="cstdarg"></a>

## `<stdarg.h>` / `<cstdarg>`

### `va_arg`

```c
type va_arg (va_list ap, type)
```

**功能**　获取下一个参数

> Retrieve next argument

**说明**　这个宏展开为一个类型为"type"的表达式，其值为由ap标识的可变参数列表中的当前参数。每次调用此宏会修改ap的状态，使得下次调用此宏时会扩展为它评估的那个参数之后的参数。请注意，va_arg无法确定传递给函数的实际参数类型，而是使用作为类型宏参数传递的类型作为其类型。此外，va_arg也无法确定检索到的参数是否是传递给函数的最后一个参数（甚至是否是列表之外的一个元素）。函数应设计成某种方式，使得通过命名参数的值或已读取的附加参数的数量可以推断出参数的数量。

> This macro expands to an expression of type type with the value of the current argument in the variable arguments list identified by ap. Each call to this macro modifies the state of ap so that the next call to this macro will expand to the argument that follows the one it evaluates to. Notice that va_arg cannot determine the actual type of the argument passed to the function, but uses whatever type is passed as the type macro argument as its type. Notice also that va_arg does not determine either whether the retrieved argument is the last argument passed to the function (or even if it is an element past the end of that list). The function should be designed in such a way that the number of parameters can be inferred in some way by the values of either the named parameters or the additional arguments already read.

**参数**　ap : 类型为 va_list 的对象，用于携带可变参数列表当前检索状态的信息。此对象必须通过调用 va_start 或 va_copy 进行初始化，并且不应通过 va_end 释放。 type : 一种类型名。此类型名作为该宏展开表达式的类型（即其返回类型）。为了使类型表达式适合与 va_arg 一起使用，它必须满足 type* 产生指向 type 的指针的条件。该类型应与提取参数的类型兼容（按默认参数促进规则处理），或者一个是另一个的无符号版本，或者一个是 void 指针而另一个是某种其他指针类型。

> ap : Object of type va_list carrying information about the current retrieval state of a variable argument list. This object shall have been initialized by an initial call to va_start or va_copy and not have been released with va_end. type : A type name. This type name is used as the type of the expression this macro expands to (i.e., its return type). For a type expression to be suitable for its use with va_arg, it must be such that type* produces a pointer to type. The type shall be compatible with type of the extracted argument (as promoted according to the default argument promotions), or one be the unsigned version of the other, or one be a void pointer and the other some other pointer type.

**返回**　返回当前附加参数，其类型为 。

> Returns the current additional argument as an expression of type .

**示例**

```c
/* va_arg example */
#include <stdio.h>      /* printf */
#include <stdarg.h>     /* va_list, va_start, va_arg, va_end */

int FindMax (int n, ...)
{
  int i,val,largest;
  va_list vl;
  va_start(vl,n);
  largest=va_arg(vl,int);
  for (i=1;i<n;i++)
  {
    val=va_arg(vl,int);
    largest=(largest>val)?largest:val;
  }
  va_end(vl);
  return largest;
}

int main ()
{
  int m;
  m= FindMax (7,702,422,631,834,892,104,772);
  printf ("The largest value is: %d\n",m);
  return 0;
}
```

---

### `va_copy`

```c
void va_copy (va_list dest, va_list src);
```

**功能**　复制可变参数列表

> Copy variable argument list

**说明**　将 dest 初始化为 src 的当前副本。从 dest 提取的下一个参数与从 src 提取的参数相同。调用 va_copy 的函数应在返回前调用 va_end 处理 dest。

> Initializes dest as a copy of src (in its current state). The next argument to be extracted from dest is the same as the one that would be extracted from src. A function that invokes va_copy, shall also invoke va_end on dest before it returns.

**参数**　dest : 未初始化的 va_list 对象。调用后，它将携带与 src 相同的附加参数信息。如果 dest 已经作为之前调用 va_start 或 va_copy 的第一个参数传递，则在调用此函数前必须先调用 va_end。 src : 已经携带 va_arg 以检索附加参数信息的 va_list 对象（即，它已经作为第一个参数传递给 va_start 或 va_copy，并且尚未通过 va_end 释放）。

> dest : Uninitialized object of type va_list. After the call, it carries the information needed to retrieve the same additional arguments as src. If dest has already been passed as first argument to a previous call to va_start or va_copy, it shall be passed to va_end before calling this function. src : Object of type va_list that already carries information to retrieve additional arguments with va_arg (i.e., it has already been passed as first argument to va_start or va_copy ans has not yet been released with va_end).

**返回**　无

> none

**示例**

```c
/* va_copy example */
#include <stdio.h>      /* printf, vprintf*/
#include <stdlib.h>     /* malloc */
#include <string.h>     /* strlen, strcat */
#include <stdarg.h>     /* va_list, va_start, va_copy, va_arg, va_end */

/* print ints until a zero is found: */
void PrintInts (int first,...)
{
  char * buffer;
  const char * format = "[%d] ";
  int count = 0;
  int val = first;
  va_list vl,vl_count;
  va_start(vl,first);
  
  /* count number of arguments: */
  va_copy(vl_count,vl);
  while (val != 0) {
    val=va_arg(vl_count,int);
    ++count;
  }
  va_end(vl_count);
  
  /* allocate storage for format string: */
  buffer = (char*) malloc (strlen(format)*count+1);
  buffer[0]='\0';
  
  /* generate format string: */
  for (;count>0;--count) {
    strcat (buffer,format);
  }
  
  /* print integers: */
  printf (format,first);
  vprintf (buffer,vl);
  
  va_end(vl);
}

int main ()
{
  PrintInts (10,20,30,40,50,0);
  return 0;
}
```

---

### `va_end`

```c
void va_end (va_list ap);
```

**功能**　结束使用可变参数列表

> End using variable argument list

**说明**　执行适当的操作以使使用va_list对象ap获取额外参数的函数能够正常返回。无论何时在该函数中调用了va_start，都应该在函数返回之前调用此宏。

> Performs the appropriate actions to facilitate a normal return by a function that has used the va_list object ap to retrieve its additional arguments. This macro should be invoked before the function returns whenever va_start has been invoked from that function.

**参数**　ap: 之前由 va_start 或 va_copy 初始化的 va_list 对象。

> ap : va_list object previously initialized by va_start or va_copy.

**返回**　无

> none

**示例**

```c
/* va_end example */
#include <stdio.h>      /* puts */
#include <stdarg.h>     /* va_list, va_start, va_arg, va_end */

void PrintLines (char* first, ...)
{
  char* str;
  va_list vl;

  str=first;

  va_start(vl,first);

  do {
    puts(str);
    str=va_arg(vl,char*);
  } while (str!=NULL);

  va_end(vl);
}

int main ()
{
  PrintLines ("First","Second","Third","Fourth",NULL);
  return 0;
}
```

---

### `va_start`

```c
void va_start (va_list ap, paramN);
```

**功能**　初始化可变参数列表

> Initialize a variable argument list

**说明**　初始化 ap 以检索参数 paramN 后的额外参数。调用 va_start 的函数应在返回前调用 va_end。

> Initializes ap to retrieve the additional arguments after parameter paramN. A function that invokes va_start, shall also invoke va_end before it returns.

**参数**　ap : 类型为 va_list 的未初始化对象。调用后，它携带使用 va_arg 获取额外参数所需的信息。如果 ap 已经作为先前调用 va_start 或 va_copy 的第一个参数传递，则在调用此函数前必须将其传递给 va_end。 paramN : 函数定义中最后一个命名参数的名称。后续调用 va_arg 提取的参数是 paramN 之后的参数。该参数不得为 register 存储类、函数或数组类型，或者与应用默认参数提升后的类型不兼容。该参数不得为引用类型，或者与传递没有对应参数的实参时的结果类型不兼容。

> ap : Uninitialized object of type va_list. After the call, it carries the information needed to retrieve the additional arguments using va_arg. If ap has already been passed as first argument to a previous call to va_start or va_copy, it shall be passed to va_end before calling this function. paramN : Name of the last named parameter in the function definition. The arguments extracted by subsequent calls to va_arg are those after paramN. The parameter shall not be a parameter declared with register storage class, with function or array type, or with a type that is not compatible with the type that results after application of the default argument promotions. The parameter shall not be of a reference type, or of a type that is not compatible with the type that results when passing an argument for which there is no parameter.

**返回**　无

> none

**示例**

```c
/* va_start example */
#include <stdio.h>      /* printf */
#include <stdarg.h>     /* va_list, va_start, va_arg, va_end */

void PrintFloats (int n, ...)
{
  int i;
  double val;
  printf ("Printing floats:");
  va_list vl;
  va_start(vl,n);
  for (i=0;i<n;i++)
  {
    val=va_arg(vl,double);
    printf (" [%.2f]",val);
  }
  va_end(vl);
  printf ("\n");
}

int main ()
{
  PrintFloats (3,3.14159,2.71828,1.41421);
  return 0;
}
```

---

### 类型 / 宏

#### `va_list`

**说明**　此类型作为`<cstdarg>`中定义的宏的参数，用于检索函数的额外参数。va_start初始化此类对象，使得后续对va_arg的调用可以顺序检索传递给函数的额外参数。在使用va_start初始化va_list对象的函数返回之前，应当调用va_end宏。此类对象的具体实现细节取决于特定库的实现。此类对象仅应作为va_start、va_arg、va_end和va_copy宏的参数，或使用这些宏的函数（如`<cstdio>`中的可变参数函数vprintf、vscanf、vsnprintf、vsprintf和vsscanf）的参数。

> This type is used as a parameter for the macros defined in `<cstdarg>` to retrieve the additional arguments of a function. va_start initializes an object of this type in such a way that subsequent calls to va_arg sequentially retrieve the additional arguments passed to the function. Before a function that has initialized a va_list object with va_start returns, the va_end macro shall be invoked. The specifics of this type depend on the particular library implementation. Objects of this type shall only be used as argument for the va_start, va_arg, va_end and va_copy macros, or functions that use them, like the variable argument functions in `<cstdio>` (vprintf, vscanf, vsnprintf, vsprintf and vsscanf).

---

<a id="cstddef"></a>

## `<stddef.h>` / `<cstddef>`

### `nullptr_t`

```c
typedef decltype(nullptr) nullptr_t;
```

**功能**　空指针类型（C++）

> Null pointer type (C++)

**说明**　nullptr常量的类型是nullptr_t。这种类型只能取一个值：nullptr，当将其转换为指针类型时，会取适当的空指针值。尽管nullptr_t不是一个关键字，但它标识一种独特的基本类型：即nullptr的类型。因此，它在重载解析中被视为不同的类型。此类型仅在C++中定义（自C++11起）。

> Type of the null pointer constant nullptr. This type can only take one value: nullptr, which when converted to a pointer type takes the proper null pointer value. Even though nullptr_t it is not a keyword, it identifies a distinct fundamental type: the type of nullptr. As such, it participates in overload resolution as a different type. This type is only defined for C++ (since C++11).

*（原站未提供示例）*

---

### `offsetof`

```c
offsetof (type,member)
```

**功能**　返回成员偏移量

> Return member offset

**说明**　此具有函数形式的宏返回数据结构或联合类型type中成员member的偏移量（以字节为单位）。返回值是一个unsigned integral类型的size_t，表示指定成员与其结构体开始处之间的字节数。

> This macro with functional form returns the offset value in bytes of member member in the data structure or union type type. The value returned is an unsigned integral value of type size_t with the number of bytes between the specified member and the beginning of its structure.

**参数**　类型：一种在其成员是有效成员标识符的类型。该类型必须是结构体或联合体。该类型必须是POD类（包括联合体）。该类型必须是标准布局类（包括联合体）。 成员：类型的一种成员。

> type : A type in which member is a valid member designator. type shall be a structure or union type. type shall be a POD class (including unions). type shall be a standard-layout class (including unions). member : A member of type.

**返回**　一个类型为具有偏移值的值。

> A value of type with the offset value of in .

**示例**

```c
/* offsetof example */
#include <stdio.h>      /* printf */
#include <stddef.h>     /* offsetof */

struct foo {
  char a;
  char b[10];
  char c;
};

int main ()
{
  printf ("offsetof(struct foo,a) is %d\n",(int)offsetof(struct foo,a));
  printf ("offsetof(struct foo,b) is %d\n",(int)offsetof(struct foo,b));
  printf ("offsetof(struct foo,c) is %d\n",(int)offsetof(struct foo,c));
  
  return 0;
}
```

---

### 类型 / 宏

#### `max_align_t`

**说明**　POD类型的一个别名，其对齐要求至少与任何可能的标量类型相同，并且在所有上下文中都支持该对齐要求。

> Alias of a POD type whose alignment requirement is at least as great as that of any possible scalar type, and whose alignment requirement is supported in every context.

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

#### `ptrdiff_t`

**说明**　一种基本的有符号整数类型别名。它可以表示任何有效指针减法操作的结果。只有对同一个数组元素（或数组最后一个元素后的元素）的指针进行减法运算时，结果才保证具有有效的定义值。

> Alias of one of the fundamental signed integer types. It is a type able to represent the result of any valid pointer subtraction operation. A pointer subtraction is only guaranteed to have a valid defined value for pointers to elements of the same array (or for the element just past the last in the array).

#### `size_t`

**说明**　一个基本无符号整数类型的别名。它可以表示任何对象的字节大小：size_t 是 sizeof 运算符返回的类型，在标准库中广泛用于表示大小和计数。

> Alias of one of the fundamental unsigned integer types. It is a type able to represent the size of any object in bytes: size_t is the type returned by the sizeof operator and is widely used in the standard library to represent sizes and counts.

---

<a id="cstdio"></a>

## `<stdio.h>` / `<cstdio>`

### `clearerr`

```c
void clearerr ( FILE * stream );
```

**功能**　清除错误指示器

> Clear error indicators

**说明**　重置流的错误指示器和结束-of-文件指示器。当输入/输出函数因错误或到达文件末尾而失败时，这些内部指示器之一可能会被设置。通过调用此函数或调用rewind、fseek、fsetpos或freopen中的任何一个函数均可清除这些指示器的状态。

> Resets both the error and the eof indicators of the stream. When a i/o function fails either because of an error or because the end of the file has been reached, one of these internal indicators may be set for the stream. The state of these indicators is cleared by a call to this function, or by a call to any of: rewind, fseek, fsetpos and freopen.

**参数**　流：指向标识流的FILE对象的指针。

> stream : Pointer to a FILE object that identifies the stream.

**返回**　无

> None

**示例**

```c
/* writing errors */
#include <stdio.h>
int main ()
{
  FILE * pFile;
  pFile = fopen("myfile.txt","r");
  if (pFile==NULL) perror ("Error opening file");
  else {
    fputc ('x',pFile);
    if (ferror (pFile)) {
      printf ("Error Writing to myfile.txt\n");
      clearerr (pFile);
    }
    fgetc (pFile);
    if (!ferror (pFile))
      printf ("No errors reading myfile.txt\n"); 
    fclose (pFile);
  }
  return 0;
}
```

---

### `fclose`

```c
int fclose ( FILE * stream );
```

**功能**　关闭文件

> Close file

**说明**　关闭与流关联的文件并解除关联。所有与流关联的内部缓冲区将从流中解除关联并刷新：任何未写入的输出缓冲区的内容将被写入，任何未读取的输入缓冲区的内容将被丢弃。即使调用失败，参数中的流将不再与文件及其缓冲区关联。

> Closes the file associated with the stream and disassociates it. All internal buffers associated with the stream are disassociated from it and flushed: the content of any unwritten output buffer is written and the content of any unread input buffer is discarded. Even if the call fails, the stream passed as parameter will no longer be associated with the file nor its buffers.

**参数**　流：指向要关闭的文件流的 FILE 类型指针。

> stream : Pointer to a FILE object that specifies the stream to be closed.

**返回**　如果流成功关闭，返回值为0。如果失败，则返回非零值。

> If the stream is successfully closed, a zero value is returned. On failure, is returned.

**示例**

```c
/* fclose example */
#include <stdio.h>
int main ()
{
  FILE * pFile;
  pFile = fopen ("myfile.txt","wt");
  fprintf (pFile, "fclose example");
  fclose (pFile);
  return 0;
}
```

---

### `feof`

```c
int feof ( FILE * stream );
```

**功能**　检查文件结束指示器

> Check end-of-file indicator

**说明**　检查与流 stream 相关联的文件结束指示器是否设置。如果设置了该指示器，则返回非零值。通常，该指示器会在尝试在文件末尾或之后读取时由之前的流操作设置。请注意，流 stream 的内部位置指示器可能在下一次操作时指向文件末尾，但直到尝试在此位置读取时，文件结束指示器才可能未设置。此指示器可以通过调用 clearerr、rewind、fseek、fsetpos 或 freopen 来清除。尽管如此，如果此类调用没有重新定位位置指示器，则下一次 I/O 操作很可能再次设置该指示器。

> Checks whether the end-of-File indicator associated with stream is set, returning a value different from zero if it is. This indicator is generally set by a previous operation on the stream that attempted to read at or past the end-of-file. Notice that stream's internal position indicator may point to the end-of-file for the next operation, but still, the end-of-file indicator may not be set until an operation attempts to read at that point. This indicator is cleared by a call to clearerr, rewind, fseek, fsetpos or freopen. Although if the position indicator is not repositioned by such a call, the next i/o operation is likely to set the indicator again.

**参数**　流：指向标识流的FILE对象的指针。

> stream : Pointer to a FILE object that identifies the stream.

**返回**　如果流的相关区域设置被修改，则返回非零值。否则，返回零。

> A non-zero value is returned in the case that the associated with the stream is set. Otherwise, zero is returned.

**示例**

```c
/* feof example: byte counter */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  int n = 0;
  pFile = fopen ("myfile.txt","rb");
  if (pFile==NULL) perror ("Error opening file");
  else
  {
    while (fgetc(pFile) != EOF) {
      ++n;
    }
    if (feof(pFile)) {
      puts ("End-of-File reached.");
      printf ("Total number of bytes read: %d\n", n);
    }
    else puts ("End-of-File was not reached.");
    fclose (pFile);
  }
  return 0;
}
```

---

### `ferror`

```c
int ferror ( FILE * stream );
```

**功能**　检查错误指示器

> Check error indicator

**说明**　检查与流关联的错误指示器是否设置。如果设置了该指示器，则返回非零值。该指示器通常在流上的先前操作失败时设置，并通过调用 clearerr、rewind 或 freopen 函数清除。

> Checks if the error indicator associated with stream is set, returning a value different from zero if it is. This indicator is generally set by a previous operation on the stream that failed, and is cleared by a call to clearerr, rewind or freopen.

**参数**　流：指向标识流的FILE对象的指针。

> stream : Pointer to a FILE object that identifies the stream.

**返回**　如果流的相关区域设置被修改，则返回非零值。否则，返回零。

> A non-zero value is returned in the case that the associated with the stream is set. Otherwise, zero is returned.

**示例**

```c
/* ferror example: writing error */
#include <stdio.h>
int main ()
{
  FILE * pFile;
  pFile=fopen("myfile.txt","r");
  if (pFile==NULL) perror ("Error opening file");
  else {
    fputc ('x',pFile);
    if (ferror (pFile))
      printf ("Error Writing to myfile.txt\n");
    fclose (pFile);
  }
  return 0;
}
```

---

### `fflush`

```c
int fflush ( FILE * stream );
```

**功能**　刷新流

> Flush stream

**说明**　如果给定的流是用于写入（或用于更新且上次I/O操作是输出操作），则其输出缓冲区中的未写数据将被写入文件。如果流是一个空指针，则所有此类流都会被刷新。在其他情况下，行为取决于特定库的实现。在某些实现中，刷新一个用于读取的流会导致其输入缓冲区被清空（但这不是可移植的预期行为）。此调用后，流仍然保持打开状态。当文件因调用fclose或程序终止而关闭时，与之关联的所有缓冲区会自动被刷新。

> If the given stream was open for writing (or if it was open for updating and the last i/o operation was an output operation) any unwritten data in its output buffer is written to the file. If stream is a null pointer, all such streams are flushed. In all other cases, the behavior depends on the specific library implementation. In some implementations, flushing a stream open for reading causes its input buffer to be cleared (but this is not portable expected behavior). The stream remains open after this call. When a file is closed, either because of a call to fclose or because the program terminates, all the buffers associated with it are automatically flushed.

**参数**　流：指向一个FILE对象的指针，该对象指定一个缓冲流。

> stream : Pointer to a FILE object that specifies a buffered stream.

**返回**　零值表示成功。如果发生错误，则返回错误码并设置错误指示器（详见相关文档）。

> A zero value indicates success. If an error occurs, is returned and the error indicator is set (see ).

**示例**

```c
/* fflush example */
#include <stdio.h>
char mybuffer[80];
int main()
{
   FILE * pFile;
   pFile = fopen ("example.txt","r+");
   if (pFile == NULL) perror ("Error opening file");
   else {
     fputs ("test",pFile);
     fflush (pFile);    // flushing or repositioning required
     fgets (mybuffer,80,pFile);
     puts (mybuffer);
     fclose (pFile);
     return 0;
  }
}
```

---

### `fgetc`

```c
int fgetc ( FILE * stream );
```

**功能**　从流中获取字符

> Get character from stream

**说明**　返回指定流的内部文件位置指示器所指向的字符。然后将内部文件位置指示器进移到下一个字符。如果在调用时流处于文件结束状态，函数返回 EOF，并设置该流的文件结束标志（feof）。如果发生读取错误，函数返回 EOF，并设置该流的错误标志（ferror）。fgetc 和 getc 相同，只是 getc 在某些库中可能实现为宏。

> Returns the character currently pointed by the internal file position indicator of the specified stream. The internal file position indicator is then advanced to the next character. If the stream is at the end-of-file when called, the function returns EOF and sets the end-of-file indicator for the stream (feof). If a read error occurs, the function returns EOF and sets the error indicator for the stream (ferror). fgetc and getc are equivalent, except that getc may be implemented as a macro in some libraries.

**参数**　流：指向FILE对象的指针，该对象标识一个输入流。

> stream : Pointer to a FILE object that identifies an input stream.

**返回**　成功时，读取的字符返回（提升为一个值）。返回类型用于容纳特殊值 ，该值表示失败：如果文件位置指示器位于末尾，函数返回并设置 的 错误码。如果发生其他读取错误，函数也会返回 ，但会设置其 错误码。

> On success, the character read is returned (promoted to an value). The return type is to accommodate for the special value , which indicates failure: If the position indicator was at the , the function returns and sets the ( ) of . If some other reading error happens, the function also returns , but sets its ( ) instead.

**示例**

```c
/* fgetc example: money counter */
#include <stdio.h>
int main ()
{
  FILE * pFile;
  int c;
  int n = 0;
  pFile=fopen ("myfile.txt","r");
  if (pFile==NULL) perror ("Error opening file");
  else
  {
    do {
      c = fgetc (pFile);
      if (c == '$') n++;
    } while (c != EOF);
    fclose (pFile);
    printf ("The file contains %d dollar sign characters ($).\n",n);
  }
  return 0;
}
```

---

### `fgetpos`

```c
int fgetpos ( FILE * stream, fpos_t * pos );
```

**功能**　获取流中的当前位置

> Get current position in stream

**说明**　获取流中的当前位置。该函数将流的位置指示器所需的信息填充到由 pos 指向的 fpos_t 对象中，以便通过调用 fsetpos 将流恢复到其当前位置（以及如果是以宽字符定向，则恢复多字节状态）。可以使用 ftell 函数获取流中的当前位置作为整数值。

> Retrieves the current position in the stream. The function fills the fpos_t object pointed by pos with the information needed from the stream's position indicator to restore the stream to its current position (and multibyte state, if wide-oriented) with a call to fsetpos. The ftell function can be used to retrieve the current position in the stream as an integer value.

**参数**　流：指向一个FILE对象的指针，该对象标识流。 位置：指向一个fpos_t对象的指针。应该指向一个已分配的对象。

> stream : Pointer to a FILE object that identifies the stream. pos : Pointer to a fpos_t object. This should point to an object already allocated.

**返回**　函数成功时返回零。发生错误时，设置为一个平台特定的正值，并返回非零值。

> On success, the function returns zero. In case of error, is set to a platform-specific positive value and the function returns a non-zero value.

**示例**

```c
/* fgetpos example */
#include <stdio.h>
int main ()
{
   FILE * pFile;
   int c;
   int n;
   fpos_t pos;

   pFile = fopen ("myfile.txt","r");
   if (pFile==NULL) perror ("Error opening file");
   else
   {
     c = fgetc (pFile);
     printf ("1st character is %c\n",c);
     fgetpos (pFile,&pos);
     for (n=0;n<3;n++)
     {
        fsetpos (pFile,&pos);
        c = fgetc (pFile);
        printf ("2nd character is %c\n",c);
     }
     fclose (pFile);
   }
   return 0;
}
```

---

### `fgets`

```c
char * fgets ( char * str, int num, FILE * stream );
```

**功能**　从流中获取字符串

> Get string from stream

**说明**　从流中读取字符，并将它们存储到字符串 str 中，直到读取了 (num-1) 个字符，或者遇到换行符或文件结束符，以先发生者为准。换行符会使 fgets 停止读取，但函数会将其视为有效字符并包含在复制到 str 的字符串中。复制到 str 的字符串后会自动附加一个终止的空字符。请注意，fgets 与 gets 非常不同：不仅 fgets 接受流作为参数，还允许指定 str 的最大长度，并将结束的新行字符包含在字符串中。

> Reads characters from stream and stores them as a C string into str until (num-1) characters have been read or either a newline or the end-of-file is reached, whichever happens first. A newline character makes fgets stop reading, but it is considered a valid character by the function and included in the string copied to str. A terminating null character is automatically appended after the characters copied to str. Notice that fgets is quite different from gets: not only fgets accepts a stream argument, but also allows to specify the maximum size of str and includes in the string any ending newline character.

**参数**　str : 指向存放读取字符串的字符数组的指针。 num : 要复制到 str 中的最大字符数（包括终止空字符）。 stream : 指向 FILE 对象的指针，标识输入流。可以使用 stdin 从标准输入读取。

> str : Pointer to an array of chars where the string read is copied. num : Maximum number of characters to be copied into str (including the terminating null-character). stream : Pointer to a FILE object that identifies an input stream. stdin can be used as argument to read from the standard input.

**返回**　函数在成功时返回。如果在尝试读取字符时遇到EOF，errno将被设置（EOF）。如果在读取任何字符之前遇到EOF，返回的指针将是空指针（且的内容保持不变）。如果发生读取错误，errno将被设置，并返回空指针（但被指向的内容可能已改变）。

> On success, the function returns . If the is encountered while attempting to read a character, the is set ( ). If this happens before any characters could be read, the pointer returned is a null pointer (and the contents of remain unchanged). If a read error occurs, the ( ) is set and a null pointer is also returned (but the contents pointed by may have changed).

**示例**

```c
/* fgets example */
#include <stdio.h>

int main()
{
   FILE * pFile;
   char mystring [100];

   pFile = fopen ("myfile.txt" , "r");
   if (pFile == NULL) perror ("Error opening file");
   else {
     if ( fgets (mystring , 100 , pFile) != NULL )
       puts (mystring);
     fclose (pFile);
   }
   return 0;
}
```

---

### `fopen`

```c
FILE * fopen ( const char * filename, const char * mode );
```

**功能**　打开文件

> Open file

**说明**　使用参数filename指定的文件名打开文件，并通过返回的FILE指针标识在未来操作中可以识别的流。允许在流上执行的操作及其执行方式由mode参数定义。如果已知该流不引用交互式设备，默认情况下返回的流将完全缓冲。可以通过调用fclose或freopen使返回的指针与文件脱钩。所有已打开的文件在正常程序终止时将自动关闭。运行环境至少支持同时打开FOPEN_MAX个文件。

> Opens the file whose name is specified in the parameter filename and associates it with a stream that can be identified in future operations by the FILE pointer returned. The operations that are allowed on the stream and how these are performed are defined by the mode parameter. The returned stream is fully buffered by default if it is known to not refer to an interactive device (see setbuf). The returned pointer can be disassociated from the file by calling fclose or freopen. All opened files are automatically closed on normal program termination. The running environment supports at least FOPEN_MAX files open simultaneously.

**参数**　filename：包含要打开的文件名的C字符串。其值应遵循运行环境的文件名规范，并可包括路径（如果系统支持）。 mode：包含文件访问模式的C字符串。它可以是："r"读：以输入操作打开文件。文件必须存在。"w"写：创建一个空文件用于输出操作。如果同名文件已存在，则其内容将被丢弃并视为新空文件。"a"追加：以追加方式打开文件，从文件末尾开始进行输出操作。每次输出操作总是将数据写到文件末尾，扩展文件。定位操作（fseek、fsetpos、rewind）将被忽略。如果文件不存在，则创建该文件。"r+"读/更新：以更新模式（同时用于输入和输出）打开文件。文件必须存在。"w+"写/更新：创建一个空文件并以更新模式（同时用于输入和输出）打开它。如果同名文件已存在，则其内容将被丢弃并视为新空文件。"a+"追加/更新：以更新模式（同时用于输入和输出）打开文件，所有输出操作都将数据写到文件末尾。定位操作（fseek、fsetpos、rewind）影响下一次输入操作，但输出操作将位置移回文件末尾。如果文件不存在，则创建该文件。上述模式下，文件将以文本文件形式打开。为了以二进制文件形式打开文件，mode字符串中必须包含一个"b"字符。这个额外的"b"字符可以附加在字符串末尾（形成复合模式："rb"、"wb"、"ab"、"r+b"、"w+b"、"a+b"）或插入字母和"+"之间（形成混合模式："rb+"、"wb+"、"ab+"）。新的C标准（C2011，不属于C++）添加了一个新的标准子规范（"x"），它可以附加到任何"w"规范后面（形成"wx"、"wbx"、"w+x"或"w+bx"/"wb+x"）。这个子规范强制函数在文件已存在时失败，而不是覆盖它。如果mode字符串后跟有额外字符，则行为取决于库的实现：某些实现可能会忽略这些额外字符，例如接受额外的"t"（有时用于明确指定文本文件）。在某些库实现中，使用更新模式打开或创建文本文件可能会将流视为二进制文件。

> filename : C string containing the name of the file to be opened. Its value shall follow the file name specifications of the running environment and can include a path (if supported by the system). mode : C string containing a file access mode. It can be: "r"read: Open file for input operations. The file must exist. "w"write: Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file. "a"append: Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. Repositioning operations (fseek, fsetpos, rewind) are ignored. The file is created if it does not exist. "r+"read/update: Open a file for update (both for input and output). The file must exist. "w+"write/update: Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. "a+"append/update: Open a file for update (both for input and output) with all output operations writing data at the end of the file. Repositioning operations (fseek, fsetpos, rewind) affects the next input operations, but output operations move the position back to the end of file. The file is created if it does not exist. With the mode specifiers above the file is open as a text file. In order to open a file as a binary file, a "b" character has to be included in the mode string. This additional "b" character can either be appended at the end of the string (thus making the following compound modes: "rb", "wb", "ab", "r+b", "w+b", "a+b") or be inserted between the letter and the "+" sign for the mixed modes ("rb+", "wb+", "ab+"). The new C standard (C2011, which is not part of C++) adds a new standard subspecifier ("x"), that can be appended to any "w" specifier (to form "wx", "wbx", "w+x" or "w+bx"/"wb+x"). This subspecifier forces the function to fail if the file exists, instead of overwriting it. If additional characters follow the sequence, the behavior depends on the library implementation: some implementations may ignore additional characters so that for example an additional "t" (sometimes used to explicitly state a text file) is accepted. On some library implementations, opening or creating a text file with update mode may treat the stream instead as a binary file.

**返回**　如果文件成功打开，函数将返回一个指向对象的指针，该对象可用于在未来操作中标识流。否则，将返回空指针。在大多数库实现中，失败时还会将变量设置为系统特定的错误代码。

> If the file is successfully opened, the function returns a pointer to a object that can be used to identify the stream on future operations. Otherwise, a null pointer is returned. On most library implementations, the variable is also set to a system-specific error code on failure.

**示例**

```c
/* fopen example */
#include <stdio.h>
int main ()
{
  FILE * pFile;
  pFile = fopen ("myfile.txt","w");
  if (pFile!=NULL)
  {
    fputs ("fopen example",pFile);
    fclose (pFile);
  }
  return 0;
}
```

---

### `fprintf`

```c
int fprintf ( FILE * stream, const char * format, ... );
```

**功能**　将格式化数据写入流

> Write formatted data to stream

**说明**　将由format指针指向的C字符串写入流中。如果format包含格式说明符（以%开头的子序列），则format后的额外参数将被格式化并插入到结果字符串中，替换相应的说明符。在format参数之后，函数至少需要与format中指定的参数数量相等的额外参数。

> Writes the C string pointed by format to the stream. If format includes format specifiers (subsequences beginning with %), the additional arguments following format are formatted and inserted in the resulting string replacing their respective specifiers. After the format parameter, the function expects at least as many additional arguments as specified by format.

**参数**　流：指向一个FILE对象的指针，该对象标识了一个输出流。 格式：包含要写入到流中的文本的C字符串。它可以可选地包含嵌入的格式说明符，这些说明符将被后续的附加参数替换并按要求格式化。格式说明符遵循此原型：`[%flags][width][.precision][length]specifier` 其中，末尾的说明符字符是最具意义的部分，因为它定义了对应参数的类型及其解释方式：`specifierOutputExample d or i` 有符号十进制整数 `392 u` 无符号十进制整数 `7235 o` 无符号八进制整数 `610 x` 无符号十六进制整数 `7fa X` 无符号大写十六进制整数 `7FA f` 十进制浮点数，小写 `392.65 F` 十进制浮点数，大写 `392.65 e` 科学记数法（指数/尾数），小写 `3.9265e+2 E` 科学记数法（指数/尾数），大写 `3.9265E+2 g` 使用最短表示形式：`%e 或 %f` `392.65 G` 使用最短表示形式：`%E 或 %F` `392.65 a` 十六进制浮点数，小写 `-0xc.90fep-2 A` 十六进制浮点数，大写 `-0XC.90FEP-2 c` 字符 `a s` 字符串 `sample p` 指针地址 `b8000000 n` 不打印任何内容。对应的参数必须是一个指向带符号整数的指针。已写入的字符数存储在所指位置中。 `%A %` 后跟另一个 `%` 字符将仅写入单个 `%` 到流中。`%` 格式说明符还可以包含子说明符：标志、宽度、.精度和修饰符（按此顺序），它们是可选的，并遵循以下规范：`flagsdescription -` 左对齐在给定字段宽度内；默认情况下，右对齐。`+` 使结果前面带有加号或减号 (+ 或 -)，即使对于正数也是如此。默认情况下，仅负数前面会加上一个 - 号。（空格）如果没有符号要写入，则在值之前插入一个空格。`#` 与 o、x 或 X 标记符一起使用时，如果值不为零，则值前面会分别加上 0、0x 或 0X。与 a、A、e、E、f、F、g 或 G 一起使用时，它会强制输出包含小数点，即使没有更多数字跟随也是如此。默认情况下，如果没有更多数字跟随，则不会写入小数点。`0` 当指定填充宽度时，用零 (0) 而不是空格左填充数字。`widthdescription (number)` 最小字符数要打印。如果要打印的值比这个数字短，则结果会用空格填充。即使结果更长，值也不会被截断。`*` 宽度未在格式字符串中指定，而是作为附加整数值参数出现在需要格式化的参数之前。`.precisiondescription .number` 对于整数标记符 (d, i, o, u, x, X)：精度指定了要写的最小数字数。如果要写入的值比这个数字短，则结果会用前导零填充。即使结果更长，值也不会被截断。对于值为 0 的情况，精度为 0 时不会写入任何字符。对于 a、A、e、E、f 和 F 标记符：这是在小数点后要打印的数字数（默认情况下，这是 6）。对于 g 和 G 标记符：这是要打印的最大有效数字数。对于 s：这是要打印的最大字符数。默认情况下，直到遇到结尾空字符为止都会打印所有字符。如果指定了点但没有显式指定精度，则假设精度为 0。`.*` 精度未在格式字符串中指定，而是作为附加整数值参数出现在需要格式化的参数之前。长度子说明符修改数据类型的长度。以下图表显示了使用和不使用长度说明符时解释相应参数的类型（如果使用不同的类型，则会进行适当的类型提升或转换，如果允许的话）：`specifiers lengthd iu o x Xf F e E g G a Acspn (none)intunsigned intdoubleintchar*void*int* hhsigned charunsigned charsigned char* hshort intunsigned short intshort int* llong intunsigned long intwint_twchar_t*long int* lllong long intunsigned long long intlong long int*jintmax_tuintmax_tintmax_t*zsize_tsize_tsize_t*tptrdiff_tptrdiff_tptrdiff_t*Llong double` 请注意，c 标记符的参数是一个 int（或 wint_t），但在格式化输出之前会进行适当的转换为 char 值（或 wchar_t）。注意：黄色行表示由 C99 引入的标记符和子标记符。有关扩展类型，请参见 `<cinttypes>`。 ... （附加参数）：根据格式字符串，函数可能期望一系列附加参数，每个参数包含一个值以替换格式字符串中的格式说明符（或 n 用于指针到存储位置）。这些参数的数量应不少于格式说明符中指定的值数量。附加参数由函数忽略。

> stream : Pointer to a FILE object that identifies an output stream. format : C string that contains the text to be written to the stream. It can optionally contain embedded format specifiers that are replaced by the values specified in subsequent additional arguments and formatted as requested. A format specifier follows this prototype: %[flags][width][.precision][length]specifier Where the specifier character at the end is the most significant component, since it defines the type and the interpretation of its corresponding argument: specifierOutputExample d or iSigned decimal integer392 uUnsigned decimal integer7235 oUnsigned octal610 xUnsigned hexadecimal integer7fa XUnsigned hexadecimal integer (uppercase)7FA fDecimal floating point, lowercase392.65 FDecimal floating point, uppercase392.65 eScientific notation (mantissa/exponent), lowercase3.9265e+2 EScientific notation (mantissa/exponent), uppercase3.9265E+2 gUse the shortest representation: %e or %f392.65 GUse the shortest representation: %E or %F392.65 aHexadecimal floating point, lowercase-0xc.90fep-2 AHexadecimal floating point, uppercase-0XC.90FEP-2 cCharactera sString of characterssample pPointer addressb8000000 nNothing printed. The corresponding argument must be a pointer to a signed int. The number of characters written so far is stored in the pointed location. %A % followed by another % character will write a single % to the stream.% The format specifier can also contain sub-specifiers: flags, width, .precision and modifiers (in that order), which are optional and follow these specifications: flagsdescription -Left-justify within the given field width; Right justification is the default (see width sub-specifier). +Forces to preceed the result with a plus or minus sign (+ or -) even for positive numbers. By default, only negative numbers are preceded with a - sign. (space)If no sign is going to be written, a blank space is inserted before the value. #Used with o, x or X specifiers the value is preceeded with 0, 0x or 0X respectively for values different than zero. Used with a, A, e, E, f, F, g or G it forces the written output to contain a decimal point even if no more digits follow. By default, if no digits follow, no decimal point is written. 0Left-pads the number with zeroes (0) instead of spaces when padding is specified (see width sub-specifier). widthdescription (number)Minimum number of characters to be printed. If the value to be printed is shorter than this number, the result is padded with blank spaces. The value is not truncated even if the result is larger. *The width is not specified in the format string, but as an additional integer value argument preceding the argument that has to be formatted. .precisiondescription .numberFor integer specifiers (d, i, o, u, x, X): precision specifies the minimum number of digits to be written. If the value to be written is shorter than this number, the result is padded with leading zeros. The value is not truncated even if the result is longer. A precision of 0 means that no character is written for the value 0. For a, A, e, E, f and F specifiers: this is the number of digits to be printed after the decimal point (by default, this is 6). For g and G specifiers: This is the maximum number of significant digits to be printed. For s: this is the maximum number of characters to be printed. By default all characters are printed until the ending null character is encountered. If the period is specified without an explicit value for precision, 0 is assumed. .*The precision is not specified in the format string, but as an additional integer value argument preceding the argument that has to be formatted. The length sub-specifier modifies the length of the data type. This is a chart showing the types used to interpret the corresponding arguments with and without length specifier (if a different type is used, the proper type promotion or conversion is performed, if allowed): specifiers lengthd iu o x Xf F e E g G a Acspn (none)intunsigned intdoubleintchar*void*int* hhsigned charunsigned charsigned char* hshort intunsigned short intshort int* llong intunsigned long intwint_twchar_t*long int* lllong long intunsigned long long intlong long int* jintmax_tuintmax_tintmax_t* zsize_tsize_tsize_t* tptrdiff_tptrdiff_tptrdiff_t* Llong double Note that the c specifier takes an int (or wint_t) as argument, but performs the proper conversion to a char value (or a wchar_t) before formatting it for output. Note: Yellow rows indicate specifiers and sub-specifiers introduced by C99. See `<cinttypes>` for the specifiers for extended types. ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* fprintf example */
#include <stdio.h>

int main ()
{
   FILE * pFile;
   int n;
   char name [100];

   pFile = fopen ("myfile.txt","w");
   for (n=0 ; n<3 ; n++)
   {
     puts ("please, enter a name: ");
     gets (name);
     fprintf (pFile, "Name %d [%-10.10s]\n",n+1,name);
   }
   fclose (pFile);

   return 0;
}
```

---

### `fputc`

```c
int fputc ( int character, FILE * stream );
```

**功能**　向流写入字符

> Write character to stream

**说明**　将一个字符写入流，并自动将文件位置指示器向前移动一位。

> Writes a character to the stream and advances the position indicator. The character is written at the position indicated by the internal position indicator of the stream, which is then automatically advanced by one.

**参数**　字符：要写的字符的 int 促进值。写入时，该值内部转换为无符号 char。 流：指向一个 FILE 对象的指针，该对象标识一个输出流。

> character : The int promotion of the character to be written. The value is internally converted to an unsigned char when written. stream : Pointer to a FILE object that identifies an output stream.

**返回**　成功时，返回写入的字节数。如果发生写错误，则返回并设置。

> On success, the written is returned. If a writing error occurs, is returned and the ( ) is set.

**示例**

```c
/* fputc example: alphabet writer */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  char c;

  pFile = fopen ("alphabet.txt","w");
  if (pFile!=NULL) {

    for (c = 'A' ; c <= 'Z' ; c++)
      fputc ( c , pFile );

    fclose (pFile);
  }
  return 0;
}
```

---

### `fputs`

```c
int fputs ( const char * str, FILE * stream );
```

**功能**　将字符串写入流

> Write string to stream

**说明**　将由指针str指向的C字符串写入流。函数从指定地址（str）开始复制，直到遇到终止空字符（'\0'）为止。终止空字符不会被复制到流中。请注意，fputs不仅与puts不同，因为它可以指定目标流，而且fputs不会附加额外字符，而puts会在末尾自动添加一个换行符。

> Writes the C string pointed by str to the stream. The function begins copying from the address specified (str) until it reaches the terminating null character ('\0'). This terminating null-character is not copied to the stream. Notice that fputs not only differs from puts in that the destination stream can be specified, but also fputs does not write additional characters, while puts appends a newline character at the end automatically.

**参数**　str : 要写入流中的 C 字符串。 stream : 指向 FILE 对象的指针，该对象标识输出流。

> str : C string with the content to be written to stream. stream : Pointer to a FILE object that identifies an output stream.

**返回**　成功时返回非负值。出错时，函数返回并设置( )。

> On success, a non-negative value is returned. On error, the function returns and sets the ( ).

**示例**

```c
/* fputs example */
#include <stdio.h>

int main ()
{
   FILE * pFile;
   char sentence [256];

   printf ("Enter sentence to append: ");
   fgets (sentence,256,stdin);
   pFile = fopen ("mylog.txt","a");
   fputs (sentence,pFile);
   fclose (pFile);
   return 0;
}
```

---

### `fread`

```c
size_t fread ( void * ptr, size_t size, size_t count, FILE * stream );
```

**功能**　从流中读取内存块数据

> Read block of data from stream

**说明**　从流中读取 count 个元素，每个元素的大小为 size 字节，并将它们存储在由 ptr 指定的内存块中。流的位置指示器会向前移动总共读取的字节数。如果成功，读取的总字节数为 (size*count)。

> Reads an array of count elements, each one with a size of size bytes, from the stream and stores them in the block of memory specified by ptr. The position indicator of the stream is advanced by the total amount of bytes read. The total amount of bytes read if successful is (size*count).

**参数**　ptr : 指向一个大小至少为 (size*count) 字节的内存块的指针，转换为 void* 类型。 size : 每个待读取元素的字节大小。size_t 是无符号整数类型。 count : 元素的数量，每个元素的大小为 size 字节。size_t 是无符号整数类型。 stream : 指向一个 FILE 对象的指针，指定输入流。

> ptr : Pointer to a block of memory with a size of at least (size*count) bytes, converted to a void*. size : Size, in bytes, of each element to be read. size_t is an unsigned integral type. count : Number of elements, each one with a size of size bytes. size_t is an unsigned integral type. stream : Pointer to a FILE object that specifies an input stream.

**返回**　成功读取的元素总数返回。如果这个数目与参数不同，可能是读取错误或在读取过程中到达了文件末尾。在这两种情况下，都会设置相应的指示器，可以分别通过和检查。如果或为零，函数返回零，并且流状态和被指向的内容保持不变。是无符号整数类型。

> The total number of elements successfully read is returned. If this number differs from the parameter, either a reading error occurred or the was reached while reading. In both cases, the proper indicator is set, which can be checked with and , respectively. If either or is zero, the function returns zero and both the stream state and the content pointed by remain unchanged. is an unsigned integral type.

**示例**

```c
/* fread example: read an entire file */
#include <stdio.h>
#include <stdlib.h>

int main () {
  FILE * pFile;
  long lSize;
  char * buffer;
  size_t result;

  pFile = fopen ( "myfile.bin" , "rb" );
  if (pFile==NULL) {fputs ("File error",stderr); exit (1);}

  // obtain file size:
  fseek (pFile , 0 , SEEK_END);
  lSize = ftell (pFile);
  rewind (pFile);

  // allocate memory to contain the whole file:
  buffer = (char*) malloc (sizeof(char)*lSize);
  if (buffer == NULL) {fputs ("Memory error",stderr); exit (2);}

  // copy the file into the buffer:
  result = fread (buffer,1,lSize,pFile);
  if (result != lSize) {fputs ("Reading error",stderr); exit (3);}

  /* the whole file is now loaded in the memory buffer. */

  // terminate
  fclose (pFile);
  free (buffer);
  return 0;
}
```

---

### `freopen`

```c
FILE * freopen ( const char * filename, const char * mode, FILE * stream );
```

**功能**　使用不同的文件或模式重新打开流

> Reopen stream with different file or mode

**说明**　重用流来打开由filename指定的文件或更改其访问模式。如果指定了新的filename，函数首先尝试关闭与stream（第三个参数）关联的任何文件，并解除关联。然后，无论之前的流是否成功关闭，freopen都会打开由filename指定的文件，并将其与流关联，就像fopen使用指定模式那样做一样。如果filename是空指针，则函数尝试更改流的模式。尽管特定库实现可以限制允许的更改及其情况，但错误指示器和结束指示器会自动清零（就像调用了clearerr一样）。此函数特别适用于将预定义的流（如stdin、stdout和stderr）重定向到特定文件（参见下面的例子）。

> Reuses stream to either open the file specified by filename or to change its access mode. If a new filename is specified, the function first attempts to close any file already associated with stream (third parameter) and disassociates it. Then, independently of whether that stream was successfuly closed or not, freopen opens the file specified by filename and associates it with the stream just as fopen would do using the specified mode. If filename is a null pointer, the function attempts to change the mode of the stream. Although a particular library implementation is allowed to restrict the changes permitted, and under which circumstances. The error indicator and eof indicator are automatically cleared (as if clearerr was called). This function is especially useful for redirecting predefined streams like stdin, stdout and stderr to specific files (see the example below).

**参数**　filename: 包含要打开的文件名的 C 字符串。其值应遵循运行环境的文件名规范，并可包含路径（如果系统支持）。如果此参数为空指针，则函数尝试更改流的模式，就好像使用了与该流当前关联的文件名一样。 mode: 包含文件访问模式的 C 字符串。它可以是："r" 读取：以输入操作打开文件。文件必须存在。"w" 写入：创建一个空文件以进行输出操作。如果同名文件已存在，则其内容将被丢弃并视为新空文件。"a" 追加：以追加模式打开文件，从文件末尾开始进行输出操作。每次输出操作总是将数据写到文件末尾，扩展文件。定位操作（fseek、fsetpos、rewind）将被忽略。如果文件不存在，则创建该文件。"r+" 读取/更新：以更新模式（同时进行输入和输出）打开文件。文件必须存在。"w+" 写入/更新：创建一个空文件并以更新模式（同时进行输入和输出）打开它。如果同名文件已存在，则其内容将被丢弃并视为新空文件。"a+" 追加/更新：以更新模式（同时进行输入和输出）打开文件，所有输出操作都将数据写到文件末尾。定位操作（fseek、fsetpos、rewind）仅影响下一次输入操作，但输出操作将位置重新设置为文件末尾。如果文件不存在，则创建该文件。以上模式下，文件将以文本文件形式打开。为了以二进制文件形式打开文件，mode 字符串中必须包含一个 "b" 字符。此额外的 "b" 字符可以附加在字符串末尾（形成 "rb"、"wb"、"ab"、"r+b"、"w+b"、"a+b"）或插入在字母和 "+" 之间（形成 "rb+"、"wb+"、"ab+"）。新的 C 标准（C2011，不属于 C++）添加了一个新的标准子规范 ("x")，可以附加到任何 "w" 规范后面（形成 "wx"、"wbx"、"w+x" 或 "w+bx"/"wb+x"）。此子规范要求如果文件已存在，则函数将失败而不是覆盖它。如果 mode 字符串后跟有额外字符，则行为取决于库的实现：某些实现可能会忽略这些额外字符，例如接受额外的 "t"（有时用于明确指定文本文件）。在某些库实现中，使用更新模式打开或创建文本文件可能会使流被视为二进制文件。 stream: 指向标识要重新打开的流的 FILE 对象的指针。

> filename : C string containing the name of the file to be opened. Its value shall follow the file name specifications of the running environment and can include a path (if supported by the system). If this parameter is a null pointer, the function attempts to change the mode of the stream, as if the file name currently associated with that stream had been used. mode : C string containing a file access mode. It can be: "r"read: Open file for input operations. The file must exist. "w"write: Create an empty file for output operations. If a file with the same name already exists, its contents are discarded and the file is treated as a new empty file. "a"append: Open file for output at the end of a file. Output operations always write data at the end of the file, expanding it. Repositioning operations (fseek, fsetpos, rewind) are ignored. The file is created if it does not exist. "r+"read/update: Open a file for update (both for input and output). The file must exist. "w+"write/update: Create an empty file and open it for update (both for input and output). If a file with the same name already exists its contents are discarded and the file is treated as a new empty file. "a+"append/update: Open a file for update (both for input and output) with all output operations writing data at the end of the file. Repositioning operations (fseek, fsetpos, rewind) affects the next input operations, but output operations move the position back to the end of file. The file is created if it does not exist. With the mode specifiers above the file is open as a text file. In order to open a file as a binary file, a "b" character has to be included in the mode string. This additional "b" character can either be appended at the end of the string (thus making the following compound modes: "rb", "wb", "ab", "r+b", "w+b", "a+b") or be inserted between the letter and the "+" sign for the mixed modes ("rb+", "wb+", "ab+"). The new C standard (C2011, which is not part of C++) adds a new standard subspecifier ("x"), that can be appended to any "w" specifier (to form "wx", "wbx", "w+x" or "w+bx"/"wb+x"). This subspecifier forces the function to fail if the file exists, instead of overwriting it. If additional characters follow the sequence, the behavior depends on the library implementation: some implementations may ignore additional characters so that for example an additional "t" (sometimes used to explicitly state a text file) is accepted. On some library implementations, opening or creating a text file with update mode may treat the stream instead as a binary file. stream : pointer to a FILE object that identifies the stream to be reopened.

**返回**　如果文件成功重新打开，函数将返回传入的指针，该指针可用于标识重新打开的流。否则，将返回空指针。在大多数库实现中，失败时还会将变量设置为系统特定的错误代码。

> If the file is successfully reopened, the function returns the pointer passed as parameter , which can be used to identify the reopened stream. Otherwise, a null pointer is returned. On most library implementations, the variable is also set to a system-specific error code on failure.

**示例**

```c
/* freopen example: redirecting stdout */
#include <stdio.h>

int main ()
{
  freopen ("myfile.txt","w",stdout);
  printf ("This sentence is redirected to a file.");
  fclose (stdout);
  return 0;
}
```

---

### `fscanf`

```c
int fscanf ( FILE * stream, const char * format, ... );
```

**功能**　从流中读取格式化数据

> Read formatted data from stream

**说明**　根据参数格式从流中读取数据，并将这些数据存储到附加参数所指向的位置。附加参数应指向已分配且类型与格式字符串中相应格式说明符指定的类型匹配的对象。

> Reads data from the stream and stores them according to the parameter format into the locations pointed by the additional arguments. The additional arguments should point to already allocated objects of the type specified by their corresponding format specifier within the format string.

**参数**　流：指向FILE对象的指针，该对象标识用于从其中读取数据的输入流。 格式：包含控制从流中提取的字符如何处理的一系列字符的C字符串：空白字符：函数将在遇到下一个非空白字符之前读取并忽略任何空白字符（空白字符包括空格、换行和制表符——参见isspace）。格式字符串中的单个空白字符验证从流中提取的任意数量的空白字符（包括没有空白字符）。非空白字符，除格式说明符（%）外：任何不是空白字符（空格、换行或制表符）或格式说明符（以%开头的部分）的字符都会使函数读取流中的下一个字符，并将其与该非空白字符进行比较。如果匹配，则该字符被丢弃并继续处理格式字符串中的下一个字符。如果不匹配，函数会失败，返回并将流中的后续字符留作未读。格式说明符：由初始百分号（%）开头的一系列字符表示一个格式说明符，用于指定从流中检索数据的类型和格式，并存储在附加参数所指向的位置中。fscanf的格式说明符遵循以下原型：%[*][width][length]specifier 其中，末尾的 specifier 字符是最具影响力的，因为它定义了要提取的字符、它们的解释以及对应参数的类型： specifier 描述 提取的字符 i, u 整数 任意数量的数字，可选地由正号（+）或负号（-）开头。默认为十进制数字（0-9），但0前缀引入八进制数字（0-7），0x或0X前缀引入十六进制数字（0-f）。 d 十进制整数 任意数量的十进制数字（0-9），可选地由正号（+）或负号（-）开头。 o 八进制整数 任意数量的八进制数字（0-7），可选地由正号（+）或负号（-）开头。 x 十六进制整数 任意数量的十六进制数字（0-9, a-f, A-F），可选地由0x或0X前缀和正号（+）或负号（-）开头。 f, e, g 浮点数 一系列十进制数字，可选地包含小数点，可选地由正号（+）或负号（-）开头，并可选地跟随e或E字符和一个十进制整数（或strtod支持的其他序列）。符合C99的实现还支持以0x或0X开头的十六进制浮点格式。 a, c 字符 下一个字符。如果指定了除1以外的宽度，函数将读取恰好width个字符，并将它们存储在作为参数传递的数组中的连续位置中。不会附加空字符。 s 字符串 任意数量的非空白字符，直到遇到第一个空白字符为止。提取的字符串末尾会自动添加一个空字符。 p 地址指针 一系列表示指针的字符。具体的格式取决于系统和库实现，但与fprintf中的%p格式相同。 [characters] 扫描集 任意数量指定在方括号内的字符。方括号中不是第一个字符的减号（-）可能会在某些库实现中产生非便携的行为。 [^characters] 否定扫描集 任意数量不在方括号内指定的字符。 n 计数 不消耗输入。从流中读取到目前为止的字符数存储在所指向的位置中。 %% 一个 % 后跟另一个 % 匹配单个 %。除了n以外，任何说明符都必须至少消耗一个字符。否则匹配失败，扫描在此结束。格式说明符还可以包含子说明符：星号（*）、宽度和长度（按此顺序），它们是可选的，并遵循以下规范： sub-specifier 描述 * 可选的星号开头表示从流中读取数据但忽略（即不存储在参数所指向的位置中）。 width 指定当前读取操作要读取的最大字符数（可选）。 length 之一 hh, h, l, ll, j, z, t, L（可选）。这会改变对应参数所指向的存储类型的预期类型（参见下方）。这是显示对应参数预期类型的图表（包括和不包括长度子说明符）： specifier length d i u o x f e g a c s [^] p (none) int* unsigned int* float* char* void** int* hh signed char* unsigned char* signed char* h short int* unsigned short int* short int* l long int* unsigned long int* double* wchar_t* long int* ll long long int* unsigned long long int* long long int* j intmax_t* uintmax_t* intmax_t* z size_t* size_t* size_t* t ptrdiff_t* ptrdiff_t* ptrdiff_t* L long double* 注意：黄色行表示由C99引入的说明符和子说明符。 ...（附加参数）：根据格式字符串，函数可能期望一系列附加参数，每个参数包含一个指向分配存储的指针，用于存储提取字符的解释，并具有适当的类型。这些参数的数量应至少与格式说明符存储的值数量相同。附加参数由函数忽略。这些参数应为指针：要在常规变量上执行fscanf操作时，其名称前面应跟引用运算符（&）（参见示例）。

> stream : Pointer to a FILE object that identifies the input stream to read data from. format : C string that contains a sequence of characters that control how characters extracted from the stream are treated: Whitespace character: the function will read and ignore any whitespace characters encountered before the next non-whitespace character (whitespace characters include spaces, newline and tab characters -- see isspace). A single whitespace in the format string validates any quantity of whitespace characters extracted from the stream (including none). Non-whitespace character, except format specifier (%): Any character that is not either a whitespace character (blank, newline or tab) or part of a format specifier (which begin with a % character) causes the function to read the next character from the stream, compare it to this non-whitespace character and if it matches, it is discarded and the function continues with the next character of format. If the character does not match, the function fails, returning and leaving subsequent characters of the stream unread. Format specifiers: A sequence formed by an initial percentage sign (%) indicates a format specifier, which is used to specify the type and format of the data to be retrieved from the stream and stored into the locations pointed by the additional arguments. A format specifier for fscanf follows this prototype: %[*][width][length]specifier Where the specifier character at the end is the most significant component, since it defines which characters are extracted, their interpretation and the type of its corresponding argument: specifierDescriptionCharacters extracted i, uIntegerAny number of digits, optionally preceded by a sign (+ or -). Decimal digits assumed by default (0-9), but a 0 prefix introduces octal digits (0-7), and 0x hexadecimal digits (0-f). dDecimal integerAny number of decimal digits (0-9), optionally preceded by a sign (+ or -). oOctal integerAny number of octal digits (0-7), optionally preceded by a sign (+ or -). xHexadecimal integerAny number of hexadecimal digits (0-9, a-f, A-F), optionally preceded by 0x or 0X, and all optionally preceded by a sign (+ or -). f, e, gFloating point numberA series of decimal digits, optionally containing a decimal point, optionally preceeded by a sign (+ or -) and optionally followed by the e or E character and a decimal integer (or some of the other sequences supported by strtod). Implementations complying with C99 also support hexadecimal floating-point format when preceded by 0x or 0X. a cCharacterThe next character. If a width other than 1 is specified, the function reads exactly width characters and stores them in the successive locations of the array passed as argument. No null character is appended at the end. sString of charactersAny number of non-whitespace characters, stopping at the first whitespace character found. A terminating null character is automatically added at the end of the stored sequence. pPointer addressA sequence of characters representing a pointer. The particular format used depends on the system and library implementation, but it is the same as the one used to format %p in fprintf. [characters]ScansetAny number of the characters specified between the brackets. A dash (-) that is not the first character may produce non-portable behavior in some library implementations. [^characters]Negated scansetAny number of characters none of them specified as characters between the brackets. nCountNo input is consumed. The number of characters read so far from stream is stored in the pointed location. %%A % followed by another % matches a single %. Except for n, at least one character shall be consumed by any specifier. Otherwise the match fails, and the scan ends there. The format specifier can also contain sub-specifiers: asterisk (*), width and length (in that order), which are optional and follow these specifications: sub-specifierdescription *An optional starting asterisk indicates that the data is to be read from the stream but ignored (i.e. it is not stored in the location pointed by an argument). widthSpecifies the maximum number of characters to be read in the current reading operation (optional). lengthOne of hh, h, l, ll, j, z, t, L (optional). This alters the expected type of the storage pointed by the corresponding argument (see below). This is a chart showing the types expected for the corresponding arguments where input is stored (both with and without a length sub-specifier): specifiers lengthd iu o xf e g ac s [] [^]pn (none)int*unsigned int*float*char*void**int* hhsigned char*unsigned char*signed char* hshort int*unsigned short int*short int* llong int*unsigned long int*double*wchar_t*long int* lllong long int*unsigned long long int*long long int* jintmax_t*uintmax_t*intmax_t* zsize_t*size_t*size_t* tptrdiff_t*ptrdiff_t*ptrdiff_t* Llong double* Note: Yellow rows indicate specifiers and sub-specifiers introduced by C99. ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a pointer to allocated storage where the interpretation of the extracted characters is stored with the appropriate type. There should be at least as many of these arguments as the number of values stored by the format specifiers. Additional arguments are ignored by the function. These arguments are expected to be pointers: to store the result of a fscanf operation on a regular variable, its name should be preceded by the reference operator (&) (see example).

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* fscanf example */
#include <stdio.h>

int main ()
{
  char str [80];
  float f;
  FILE * pFile;

  pFile = fopen ("myfile.txt","w+");
  fprintf (pFile, "%f %s", 3.1416, "PI");
  rewind (pFile);
  fscanf (pFile, "%f", &f);
  fscanf (pFile, "%s", str);
  fclose (pFile);
  printf ("I have read: %f and %s \n",f,str);
  return 0;
}
```

---

### `fseek`

```c
int fseek ( FILE * stream, long int offset, int origin );
```

**功能**　重新定位流位置指示器

> Reposition stream position indicator

**说明**　将流的相关位置指示器设置为新位置。对于以二进制模式打开的流，新位置由将偏移量 offset 加到由 origin 指定的参考位置来定义。对于以文本模式打开的流，offset 应该是零或者之前调用 ftell 返回的值，并且 origin 必须是 SEEK_SET。如果这些参数传入其他值，支持情况取决于特定系统和库的实现（非便携）。在成功调用此函数后，流的结束标志内部指示器被清除，并且所有来自之前对该流调用 ungetc 的影响都被清除。对于以读写模式打开的流，调用 fseek 可以在读取和写入之间切换。

> Sets the position indicator associated with the stream to a new position. For streams open in binary mode, the new position is defined by adding offset to a reference position specified by origin. For streams open in text mode, offset shall either be zero or a value returned by a previous call to ftell, and origin shall necessarily be SEEK_SET. If the function is called with other values for these arguments, support depends on the particular system and library implementation (non-portable). The end-of-file internal indicator of the stream is cleared after a successful call to this function, and all effects from previous calls to ungetc on this stream are dropped. On streams open for update (read+write), a call to fseek allows to switch between reading and writing.

**参数**　流：指向一个FILE对象的指针，用于标识流。 偏移量：二进制文件：从起始位置偏移的字节数。文本文件：要么为零，要么为ftell返回的值。 起始位置：用于参考偏移量的位置。由`<cstdio>`中定义的以下常量之一指定，仅用于此函数的参数：常量引用位置 SEEK_SET 文件开头 SEEK_CUR 文件指针当前位置 SEEK_END 文件末尾 * * 实现库允许不实质性支持SEEK_END（因此，使用它的代码在实际标准可移植性方面没有保障）。

> stream : Pointer to a FILE object that identifies the stream. offset : Binary files: Number of bytes to offset from origin. Text files: Either zero, or a value returned by ftell. origin : Position used as reference for the offset. It is specified by one of the following constants defined in `<cstdio>` exclusively to be used as arguments for this function: ConstantReference position SEEK_SETBeginning of file SEEK_CURCurrent position of the file pointer SEEK_ENDEnd of file * * Library implementations are allowed to not meaningfully support SEEK_END (therefore, code using it has no real standard portability).

**返回**　如果成功，函数返回零。否则，返回非零值。如果发生读取或写入错误，errno会被设置。

> If successful, the function returns zero. Otherwise, it returns non-zero value. If a read or write error occurs, the ( ) is set.

**示例**

```c
/* fseek example */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  pFile = fopen ( "example.txt" , "wb" );
  fputs ( "This is an apple." , pFile );
  fseek ( pFile , 9 , SEEK_SET );
  fputs ( " sam" , pFile );
  fclose ( pFile );
  return 0;
}
```

---

### `fsetpos`

```c
int fsetpos ( FILE * stream, const fpos_t * pos );
```

**功能**　设置流的位置指示器

> Set position indicator of stream

**说明**　将流中的当前位置恢复到 pos。与 stream 关联的内部文件位置指示器设置为由 fgetpos 函数调用预先获得的 pos 所表示的位置。此函数成功调用后，流的结束标志被清除，并且之前对 ungetc 的所有调用效果都被清除。在以更新模式（读+写）打开的流中，fsetpos 调用可以切换到读取和写入。类似地，fseek 函数可以在以二进制模式打开的流中设置任意位置。

> Restores the current position in the stream to pos. The internal file position indicator associated with stream is set to the position represented by pos, which is a pointer to an fpos_t object whose value shall have been previously obtained by a call to fgetpos. The end-of-file internal indicator of the stream is cleared after a successful call to this function, and all effects from previous calls to ungetc on this stream are dropped. On streams open for update (read+write), a call to fsetpos allows to switch between reading and writing. A similar function, fseek, can be used to set arbitrary positions on streams open in binary mode.

**参数**　流：指向一个FILE对象的指针，用于标识流。 位置：指向一个fpos_t对象的指针，该对象包含之前通过fgetpos获得的位置。

> stream : Pointer to a FILE object that identifies the stream. position : Pointer to a fpos_t object containing a position previously obtained with fgetpos.

**返回**　如果成功，函数返回零。如果失败，返回一个非零值，并设置为系统特定的正值。

> If successful, the function returns zero. On failure, a non-zero value is returned and is set to a system-specific positive value.

**示例**

```c
/* fsetpos example */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  fpos_t position;

  pFile = fopen ("myfile.txt","w");
  fgetpos (pFile, &position);
  fputs ("That is a sample",pFile);
  fsetpos (pFile, &position);
  fputs ("This",pFile);
  fclose (pFile);
  return 0;
}
```

---

### `ftell`

```c
long int ftell ( FILE * stream );
```

**功能**　获取流中的当前位置

> Get current position in stream

**说明**　返回流的文件位置指示器的当前值。对于二进制流，这是从文件开头开始的字节数。对于文本流，该数值可能没有实际意义，但仍可以使用fseek将其恢复到相同的位置（如果仍有字符被ungetc放回并等待读取，则行为未定义）。

> Returns the current value of the position indicator of the stream. For binary streams, this is the number of bytes from the beginning of the file. For text streams, the numerical value may not be meaningful but can still be used to restore the position to the same position later using fseek (if there are characters put back using ungetc still pending of being read, the behavior is undefined).

**参数**　流：指向标识流的FILE对象的指针。

> stream : Pointer to a FILE object that identifies the stream.

**返回**　成功时，返回当前的位置指示器值。失败时，返回EOF，并设置errno为一个系统特定的正值。

> On success, the current value of the position indicator is returned. On failure, is returned, and is set to a system-specific positive value.

**示例**

```c
/* ftell example : getting size of a file */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  long size;

  pFile = fopen ("myfile.txt","rb");
  if (pFile==NULL) perror ("Error opening file");
  else
  {
    fseek (pFile, 0, SEEK_END);   // non-portable
    size=ftell (pFile);
    fclose (pFile);
    printf ("Size of myfile.txt: %ld bytes.\n",size);
  }
  return 0;
}
```

---

### `fwrite`

```c
size_t fwrite ( const void * ptr, size_t size, size_t count, FILE * stream );
```

**功能**　将数据块写入流

> Write block of data to stream

**说明**　将由指针ptr指向的内存块中的count个、每个大小为size字节的元素写入流的当前位置。流的位置指示器会向前推进总字节数。内部，该函数将由ptr指向的内存块视为(unsigned char)类型((size*count)个元素)，并依次将其写入流，类似于对每个字节调用fputc。

> Writes an array of count elements, each one with a size of size bytes, from the block of memory pointed by ptr to the current position in the stream. The position indicator of the stream is advanced by the total number of bytes written. Internally, the function interprets the block pointed by ptr as if it was an array of (size*count) elements of type unsigned char, and writes them sequentially to stream as if fputc was called for each byte.

**参数**　ptr : 指向要写入的元素数组，转换为const void*。 size : 每个元素的字节大小。size_t是无符号整数类型。 count : 元素的数量，每个元素的大小为size字节。size_t是无符号整数类型。 stream : 指向指定输出流的FILE对象的指针。

> ptr : Pointer to the array of elements to be written, converted to a const void*. size : Size in bytes of each element to be written. size_t is an unsigned integral type. count : Number of elements, each one with a size of size bytes. size_t is an unsigned integral type. stream : Pointer to a FILE object that specifies an output stream.

**返回**　成功写入的元素总数返回。如果这个数目与参数不同，说明写入错误导致函数未能完成。在这种情况下，将被设置为。如果或为零，函数返回零且保持不变。为无符号整数类型。

> The total number of elements successfully written is returned. If this number differs from the parameter, a writing error prevented the function from completing. In this case, the ( ) will be set for the . If either or is zero, the function returns zero and the remains unchanged. is an unsigned integral type.

**示例**

```c
/* fwrite example : write buffer */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  char buffer[] = { 'x' , 'y' , 'z' };
  pFile = fopen ("myfile.bin", "wb");
  fwrite (buffer , sizeof(char), sizeof(buffer), pFile);
  fclose (pFile);
  return 0;
}
```

---

### `getc`

```c
int getc ( FILE * stream );
```

**功能**　从流中获取字符

> Get character from stream

**说明**　返回指定流的内部文件位置指示器所指向的字符。然后将内部文件位置指示器进移到下一个字符。如果在调用时流已到达文件末尾，函数返回 EOF，并设置该流的文件末尾指示器（feof）。如果发生读取错误，函数返回 EOF，并设置该流的错误指示器（ferror）。getc 和 fgetc 相同，只是 getc 在某些库中可能实现为宏。参见 getchar 了解一个直接从 stdin 读取的类似函数。

> Returns the character currently pointed by the internal file position indicator of the specified stream. The internal file position indicator is then advanced to the next character. If the stream is at the end-of-file when called, the function returns EOF and sets the end-of-file indicator for the stream (feof). If a read error occurs, the function returns EOF and sets the error indicator for the stream (ferror). getc and fgetc are equivalent, except that getc may be implemented as a macro in some libraries. See getchar for a similar function that reads directly from stdin.

**参数**　流：指向一个FILE对象的指针，该对象标识输入流。由于某些库可能将此函数实现为宏，并且这可能会多次评估流表达式，因此应避免使用具有副作用的表达式。

> stream : Pointer to a FILE object that identifies an input stream. Because some libraries may implement this function as a macro, and this may evaluate the stream expression more than once, this should be an expression without side effects.

**返回**　成功时，读取的字符返回（提升为一个值）。返回类型用于容纳特殊值 ，该值表示失败：如果文件位置指示器位于末尾，函数返回并设置 的 错误码。如果发生其他读取错误，函数也会返回 ，但会设置其 错误码。

> On success, the character read is returned (promoted to an value). The return type is to accommodate for the special value , which indicates failure: If the position indicator was at the , the function returns and sets the ( ) of . If some other reading error happens, the function also returns , but sets its ( ) instead.

**示例**

```c
/* getc example: money counter */
#include <stdio.h>
int main ()
{
  FILE * pFile;
  int c;
  int n = 0;
  pFile=fopen ("myfile.txt","r");
  if (pFile==NULL) perror ("Error opening file");
  else
  {
    do {
      c = getc (pFile);
      if (c == '$') n++;
    } while (c != EOF);
    fclose (pFile);
    printf ("File contains %d$.\n",n);
  }
  return 0;
}
```

---

### `getchar`

```c
int getchar ( void );
```

**功能**　从 stdin 获取字符

> Get character from stdin

**说明**　从标准输入（stdin）返回下一个字符。这相当于调用 getc 并将 stdin 作为参数。

> Returns the next character from the standard input (stdin). It is equivalent to calling getc with stdin as argument.

**返回**　成功时，读取的字符返回（提升为一个值）。返回类型用于容纳特殊值 ，该值表示失败：如果标准输入到达文件末尾，函数返回 并设置 的 (errno)。如果发生其他读取错误，函数也返回 ，但设置其 (errno) 而不是 。

> On success, the character read is returned (promoted to an value). The return type is to accommodate for the special value , which indicates failure: If the standard input was at the , the function returns and sets the ( ) of . If some other reading error happens, the function also returns , but sets its ( ) instead.

**示例**

```c
/* getchar example : typewriter */
#include <stdio.h>

int main ()
{
  int c;
  puts ("Enter text. Include a dot ('.') in a sentence to exit:");
  do {
    c=getchar();
    putchar (c);
  } while (c != '.');
  return 0;
}
```

---

### `gets`

```c
char * gets ( char * str );
```

**功能**　从标准输入获取字符串

> Get string from stdin

**说明**　[注意：此函数在C和C++中（自C11和C++14起）已不再可用] 从标准输入（stdin）读取字符，并将这些字符存储到str中，直到遇到换行符或文件结束。如果遇到换行符，它不会被复制到str中。在复制到str的字符之后，会自动追加一个终止的空字符。请注意，gets与fgets有很大的不同：不仅gets使用stdin作为源，而且它不会将结尾的换行符包含在结果字符串中，并且不允许指定str的最大长度（这可能导致缓冲区溢出）。

> [NOTE: This function is no longer available in C or C++ (as of C11 & C++14)] Reads characters from the standard input (stdin) and stores them as a C string into str until a newline character or the end-of-file is reached. The newline character, if found, is not copied into str. A terminating null character is automatically appended after the characters copied to str. Notice that gets is quite different from fgets: not only gets uses stdin as source, but it does not include the ending newline character in the resulting string and does not allow to specify a maximum size for str (which can lead to buffer overflows).

**参数**　str: 指向一个包含字符数组的内存块，读取的字符串会被复制为一个 C 字符串。

> str : Pointer to a block of memory (array of char) where the string read is copied as a C string.

**返回**　函数在成功时返回。如果在尝试读取字符时遇到EOF，errno将被设置（EOF）。如果在读取任何字符之前遇到EOF，返回的指针将是空指针（且的内容保持不变）。如果发生读取错误，errno将被设置，并返回空指针（但被指向的内容可能已改变）。

> On success, the function returns . If the is encountered while attempting to read a character, the is set ( ). If this happens before any characters could be read, the pointer returned is a null pointer (and the contents of remain unchanged). If a read error occurs, the ( ) is set and a null pointer is also returned (but the contents pointed by may have changed).

**示例**

```c
/* gets example */
#include <stdio.h>

int main()
{
  char string [256];
  printf ("Insert your full address: ");
  gets (string);     // warning: unsafe (see fgets instead)
  printf ("Your address is: %s\n",string);
  return 0;
}
```

---

### `perror`

```c
void perror ( const char * str );
```

**功能**　打印错误信息

> Print error message

**说明**　将errno的值解释为错误消息，并将其打印到stderr（标准错误输出流，通常为控制台），可选地在前面加上自定义的消息str。errno是一个整数变量，其值描述了库函数调用（任何C标准库函数都可以设置errno的值，即使未明确指定在此参考中，且即使没有发生错误）产生的错误条件或诊断信息。有关更多信息，请参见errno。由perror生成的错误消息取决于平台。如果参数str不是空指针，则先打印str，后跟一个冒号（:）和一个空格。然后，无论str是否为空指针，都会打印生成的错误描述，并跟一个换行符（\n）。应立即在产生错误后调用perror，否则其他函数的调用可能会覆盖它。

> Interprets the value of errno as an error message, and prints it to stderr (the standard error output stream, usually the console), optionally preceding it with the custom message specified in str. errno is an integral variable whose value describes the error condition or diagnostic information produced by a call to a library function (any function of the C standard library may set a value for errno, even if not explicitly specified in this reference, and even if no error happened), see errno for more info. The error message produced by perror is platform-depend. If the parameter str is not a null pointer, str is printed followed by a colon (:) and a space. Then, whether str was a null pointer or not, the generated error description is printed followed by a newline character ('\n'). perror should be called right after the error was produced, otherwise it can be overwritten by calls to other functions.

**参数**　str: 包含一个自定义消息的 C 字符串，该消息将在错误消息之前打印。如果 str 是空指针，则不会打印任何前置的自定义消息，但错误消息仍然会被打印。按照惯例，通常使用应用程序自身的名称作为参数。

> str : C string containing a custom message to be printed before the error message itself. If it is a null pointer, no preceding custom message is printed, but the error message is still printed. By convention, the name of the application itself is generally used as parameter.

**返回**　无

> none

**示例**

```c
/* perror example */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  pFile=fopen ("unexist.ent","rb");
  if (pFile==NULL)
    perror ("The following error occurred");
  else
    fclose (pFile);
  return 0;
}
```

---

### `printf`

```c
int printf ( const char * format, ... );
```

**功能**　将格式化数据打印到stdout

> Print formatted data to stdout

**说明**　将由format指向的C字符串写入标准输出（stdout）。如果format包含格式说明符（以%开头的子序列），则紧跟在format后的额外参数将被格式化并插入到结果字符串中，替换其相应的说明符。

> Writes the C string pointed by format to the standard output (stdout). If format includes format specifiers (subsequences beginning with %), the additional arguments following format are formatted and inserted in the resulting string replacing their respective specifiers.

**参数**　格式：C字符串，包含要写入stdout的文本。可以包含嵌入的格式说明符，这些说明符将在后续附加参数中指定并按要求替换。格式说明符遵循此原型：[见兼容性注释下方] %[flags][width][.precision][length]specifier 其中，末尾的 specifier 字符是最具意义的部分，因为它定义了相应参数的类型及其解释方式： specifierOutputExample d 或 i十进制有符号整数392 u十进制无符号整数7235 o八进制无符号整数610 x十六进制无符号整数7fa X十六进制无符号整数（大写）7FA f十进制浮点数，小写392.65 F十进制浮点数，大写392.65 e科学记数法（尾数/指数），小写3.9265e+2 E科学记数法（尾数/指数），大写3.9265E+2 g使用最短表示：%e 或 %f392.65 G使用最短表示：%E 或 %F392.65 a十六进制浮点数，小写-0xc.90fep-2 A十六进制浮点数，大写-0XC.90FEP-2 c字符a s字符串中的字符sample p指针地址b8000000 n不打印任何内容。对应的参数必须是一个指向有符号整数的指针。已写入的字符数存储在所指位置。 %A % 后跟另一个 % 字符将仅写入一个 % 到流中.% 格式说明符也可以包含子说明符：flags、width、.precision 和 modifiers（按此顺序），它们是可选的，并遵循以下规范： flags描述 -左对齐在给定字段宽度内；默认为右对齐（参见 width 子说明符）。 +强制在结果前加上正负号 (+ 或 -) 即使对于正数也是如此。默认情况下，仅负数前会加上一个 - 号。 (空格)如果没有要写的符号，则在值前插入一个空格。 #与 o、x 或 X 说明符一起使用时，如果值不为零，则值前会加上 0、0x 或 0X。与 a、A、e、E、f、F、g 或 G 一起使用时，它会强制输出包含小数点，即使没有更多数字跟随也是如此。默认情况下，如果没有更多数字跟随，则不会写入小数点。 0左填充数字为零 (0) 而不是空格（当指定填充时参见 width 子说明符）。 width描述 (数字)要打印的字符数的最小数量。如果要打印的值比这个数字短，结果会用空格填充。即使结果更长，值也不会被截断。 *宽度未在格式字符串中指定，而是作为附加整数值参数出现在需要格式化的参数之前。 .precision描述 .number对于整数说明符 (d、i、o、u、x、X)：精度指定了要写的最小数字数。如果要写入的值比这个数字短，结果会用前导零填充。即使结果更长，值也不会被截断。精度为 0 表示对于值 0 不写任何字符。对于 a、A、e、E、f 和 F 说明符：这是在小数点后要打印的数字数（默认为 6）。对于 g 和 G 说明符：这是要打印的最大有效数字数。对于 s：这是要打印的最大字符数。默认情况下，直到遇到结尾空字符为止会打印所有字符。如果指定了点但没有显式指定精度值，则假设为 0。 .*精度未在格式字符串中指定，而是作为附加整数值参数出现在需要格式化的参数之前。 length子说明符修改数据类型的长度。这是一个图表，显示了使用和不使用长度说明符时解释相应参数的类型（如果使用不同的类型，则会进行适当的类型提升或转换，如果允许的话）： specifiers lengthd iu o x Xf F e E g G a Acspn (none)intunsigned intdoubleintchar*void*int* hhsigned charunsigned charsigned char* hshort intunsigned short intshort int* llong intunsigned long intwint_twchar_t*long int* lllong long intunsigned long long intlong long int* jintmax_tuintmax_tintmax_t* zsize_tsize_tsize_t* tptrdiff_tptrdiff_tptrdiff_t* Llong double 关于 c 说明符的注意事项：它接受一个 int（或 wint_t）作为参数，但在格式化输出之前会将该值正确转换为 char 值（或 wchar_t）。 注意：黄色行表示由 C99 引入的说明符和子说明符。参见 `<cinttypes>` 了解扩展类型中的说明符。 ... (附加参数) ：根据格式字符串，函数可能期望一系列附加参数，每个参数包含一个值以替换格式字符串中的格式说明符（或 n 用于指针到存储位置）。这些参数的数量应不少于格式说明符中指定的值数量。附加参数由函数忽略。

> format : C string that contains the text to be written to stdout. It can optionally contain embedded format specifiers that are replaced by the values specified in subsequent additional arguments and formatted as requested. A format specifier follows this prototype: [see compatibility note below] %[flags][width][.precision][length]specifier Where the specifier character at the end is the most significant component, since it defines the type and the interpretation of its corresponding argument: specifierOutputExample d or iSigned decimal integer392 uUnsigned decimal integer7235 oUnsigned octal610 xUnsigned hexadecimal integer7fa XUnsigned hexadecimal integer (uppercase)7FA fDecimal floating point, lowercase392.65 FDecimal floating point, uppercase392.65 eScientific notation (mantissa/exponent), lowercase3.9265e+2 EScientific notation (mantissa/exponent), uppercase3.9265E+2 gUse the shortest representation: %e or %f392.65 GUse the shortest representation: %E or %F392.65 aHexadecimal floating point, lowercase-0xc.90fep-2 AHexadecimal floating point, uppercase-0XC.90FEP-2 cCharactera sString of characterssample pPointer addressb8000000 nNothing printed. The corresponding argument must be a pointer to a signed int. The number of characters written so far is stored in the pointed location. %A % followed by another % character will write a single % to the stream.% The format specifier can also contain sub-specifiers: flags, width, .precision and modifiers (in that order), which are optional and follow these specifications: flagsdescription -Left-justify within the given field width; Right justification is the default (see width sub-specifier). +Forces to preceed the result with a plus or minus sign (+ or -) even for positive numbers. By default, only negative numbers are preceded with a - sign. (space)If no sign is going to be written, a blank space is inserted before the value. #Used with o, x or X specifiers the value is preceeded with 0, 0x or 0X respectively for values different than zero. Used with a, A, e, E, f, F, g or G it forces the written output to contain a decimal point even if no more digits follow. By default, if no digits follow, no decimal point is written. 0Left-pads the number with zeroes (0) instead of spaces when padding is specified (see width sub-specifier). widthdescription (number)Minimum number of characters to be printed. If the value to be printed is shorter than this number, the result is padded with blank spaces. The value is not truncated even if the result is larger. *The width is not specified in the format string, but as an additional integer value argument preceding the argument that has to be formatted. .precisiondescription .numberFor integer specifiers (d, i, o, u, x, X): precision specifies the minimum number of digits to be written. If the value to be written is shorter than this number, the result is padded with leading zeros. The value is not truncated even if the result is longer. A precision of 0 means that no character is written for the value 0. For a, A, e, E, f and F specifiers: this is the number of digits to be printed after the decimal point (by default, this is 6). For g and G specifiers: This is the maximum number of significant digits to be printed. For s: this is the maximum number of characters to be printed. By default all characters are printed until the ending null character is encountered. If the period is specified without an explicit value for precision, 0 is assumed. .*The precision is not specified in the format string, but as an additional integer value argument preceding the argument that has to be formatted. The length sub-specifier modifies the length of the data type. This is a chart showing the types used to interpret the corresponding arguments with and without length specifier (if a different type is used, the proper type promotion or conversion is performed, if allowed): specifiers lengthd iu o x Xf F e E g G a Acspn (none)intunsigned intdoubleintchar*void*int* hhsigned charunsigned charsigned char* hshort intunsigned short intshort int* llong intunsigned long intwint_twchar_t*long int* lllong long intunsigned long long intlong long int* jintmax_tuintmax_tintmax_t* zsize_tsize_tsize_t* tptrdiff_tptrdiff_tptrdiff_t* Llong double Note regarding the c specifier: it takes an int (or wint_t) as argument, but performs the proper conversion to a char value (or a wchar_t) before formatting it for output. Note: Yellow rows indicate specifiers and sub-specifiers introduced by C99. See `<cinttypes>` for the specifiers for extended types. ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* printf example */
#include <stdio.h>

int main()
{
   printf ("Characters: %c %c \n", 'a', 65);
   printf ("Decimals: %d %ld\n", 1977, 650000L);
   printf ("Preceding with blanks: %10d \n", 1977);
   printf ("Preceding with zeros: %010d \n", 1977);
   printf ("Some different radices: %d %x %o %#x %#o \n", 100, 100, 100, 100, 100);
   printf ("floats: %4.2f %+.0e %E \n", 3.1416, 3.1416, 3.1416);
   printf ("Width trick: %*d \n", 5, 10);
   printf ("%s \n", "A string");
   return 0;
}
```

---

### `putc`

```c
int putc ( int character, FILE * stream );
```

**功能**　向流写入字符

> Write character to stream

**说明**　将一个字符写入流并自动将文件位置指示器向前移动一位。字符会在流的内部位置指示器所指示的位置被写入，然后该指示器会自动向前移动一位。putc和fputc的功能相同，但某些库中putc可能被实现为宏。参见putchar，它是一个类似的功能，直接将字符写入stdout。

> Writes a character to the stream and advances the position indicator. The character is written at the position indicated by the internal position indicator of the stream, which is then automatically advanced by one. putc and fputc are equivalent, except that putc may be implemented as a macro in some libraries. See putchar for a similar function that writes directly to stdout.

**参数**　字符：要写的字符的 int 类型值。写入时，该值会内部转换为 unsigned char。由于某些库可能将此函数实现为宏，并且这可能会多次评估流表达式，因此应避免使用具有副作用的表达式。 流：指向 FILE 对象的指针，该对象标识一个输出流。

> character : The int promotion of the character to be written. The value is internally converted to an unsigned char when written. Because some libraries may implement this function as a macro, and this may evaluate the stream expression more than once, this should be an expression without side effects. stream : Pointer to a FILE object that identifies an output stream.

**返回**　成功时，返回写入的字节数。如果发生写错误，则返回并设置。

> On success, the written is returned. If a writing error occurs, is returned and the ( ) is set.

**示例**

```c
/* putc example: alphabet writer */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  char c;

  pFile=fopen("alphabet.txt","wt");
  for (c = 'A' ; c <= 'Z' ; c++) {
    putc (c , pFile);
    }
  fclose (pFile);
  return 0;
}
```

---

### `putchar`

```c
int putchar ( int character );
```

**功能**　将字符写入stdout

> Write character to stdout

**说明**　将一个字符写入标准输出（stdout）。这相当于调用putc函数并将stdout作为第二个参数。

> Writes a character to the standard output (stdout). It is equivalent to calling putc with stdout as second argument.

**参数**　字符 : 要写的字符的 int 类型值。写入时，该值内部转换为无符号 char 类型。

> character : The int promotion of the character to be written. The value is internally converted to an unsigned char when written.

**返回**　成功时，返回写入的字节数。如果发生写错误，则返回并设置。

> On success, the written is returned. If a writing error occurs, is returned and the ( ) is set.

**示例**

```c
/* putchar example: printing the alphabet */
#include <stdio.h>

int main ()
{
  char c;
  for (c = 'A' ; c <= 'Z' ; c++) putchar (c);

  return 0;
}
```

---

### `puts`

```c
int puts ( const char * str );
```

**功能**　将字符串写入stdout

> Write string to stdout

**说明**　将由指针str指向的C字符串写入标准输出（stdout），并附加一个换行符（'\n'）。该函数从指定地址（str）开始复制，直到遇到终止空字符（'\0'）为止。终止的空字符不会被复制到流中。请注意，puts不仅与fputs不同，因为它使用stdout作为目的地，还因为它会在末尾自动附加一个换行符（fputs不会这样做）。

> Writes the C string pointed by str to the standard output (stdout) and appends a newline character ('\n'). The function begins copying from the address specified (str) until it reaches the terminating null character ('\0'). This terminating null-character is not copied to the stream. Notice that puts not only differs from fputs in that it uses stdout as destination, but it also appends a newline character at the end automatically (which fputs does not).

**参数**　str : 要打印的C字符串。

> str : C string to be printed.

**返回**　成功时返回非负值。出错时，函数返回并设置( )。

> On success, a non-negative value is returned. On error, the function returns and sets the ( ).

**示例**

```c
/* puts example : hello world! */
#include <stdio.h>

int main ()
{
  char string [] = "Hello world!";
  puts (string);
}
```

---

### `remove`

```c
int remove ( const char * filename );
```

**功能**　删除文件

> Remove file

**说明**　删除由filename指定名称的文件。这是一个直接针对文件名标识的文件进行的操作；操作中不涉及流。必须具备适当的文件访问权限。

> Deletes the file whose name is specified in filename. This is an operation performed directly on a file identified by its filename; No streams are involved in the operation. Proper file access shall be available.

**参数**　文件名：包含要删除的文件名称的C字符串。其值应遵循运行环境的文件名规范，并可包括路径（如果系统支持）。

> filename : C string containing the name of the file to be deleted. Its value shall follow the file name specifications of the running environment and can include a path (if supported by the system).

**返回**　如果文件删除成功，返回值为0。如果失败，返回值不为0。在大多数库实现中，失败时还会将变量设置为系统特定的错误代码。

> If the file is successfully deleted, a zero value is returned. On failure, a nonzero value is returned. On most library implementations, the variable is also set to a system-specific error code on failure.

**示例**

```c
/* remove example: remove myfile.txt */
#include <stdio.h>

int main ()
{
  if( remove( "myfile.txt" ) != 0 )
    perror( "Error deleting file" );
  else
    puts( "File successfully deleted" );
  return 0;
}
```

---

### `rename`

```c
int rename ( const char * oldname, const char * newname );
```

**功能**　重命名文件

> Rename file

**说明**　将由 oldname 指定的文件或目录的名称更改为 newname。这是直接对文件的操作；操作中不涉及流。如果 oldname 和 newname 指定不同的路径，并且系统支持此操作，文件将移动到新位置。如果 newname 已经指定了一个存在的文件，该函数可能会失败或覆盖现有文件，具体取决于系统的实现和库的实现。应提供适当的文件访问权限。

> Changes the name of the file or directory specified by oldname to newname. This is an operation performed directly on a file; No streams are involved in the operation. If oldname and newname specify different paths and this is supported by the system, the file is moved to the new location. If newname names an existing file, the function may either fail or override the existing file, depending on the specific system and library implementation. Proper file access shall be available.

**参数**　oldname : 包含要重命名和/或移动的现有文件名称的 C 字符串。其值应遵循运行环境下的文件名规范，并可包含路径（如果系统支持）。 newname : 包含文件的新名称的 C 字符串。其值应遵循运行环境下的文件名规范，并可包含路径（如果系统支持）。

> oldname : C string containing the name of an existing file to be renamed and/or moved. Its value shall follow the file name specifications of the running environment and can include a path (if supported by the system). newname : C string containing the new name for the file. Its value shall follow the file name specifications of the running environment and can include a path (if supported by the system).

**返回**　如果文件重命名成功，返回值为0。如果失败，返回值不为0。在大多数库实现中，失败时还会将变量设置为系统特定的错误代码。

> If the file is successfully renamed, a zero value is returned. On failure, a nonzero value is returned. On most library implementations, the variable is also set to a system-specific error code on failure.

**示例**

```c
/* rename example */
#include <stdio.h>

int main ()
{
  int result;
  char oldname[] ="oldname.txt";
  char newname[] ="newname.txt";
  result= rename( oldname , newname );
  if ( result == 0 )
    puts ( "File successfully renamed" );
  else
    perror( "Error renaming file" );
  return 0;
}
```

---

### `rewind`

```c
void rewind ( FILE * stream );
```

**功能**　将流的位置设置到开头

> Set position of stream to the beginning

**说明**　将流的文件位置指示器设置到文件开头。成功调用此函数后，清除流的结束-of-文件和错误内部指示器，并取消之前对流的 ungetc 调用的所有影响。在可更新（读+写）的流中，调用 rewind 可以在读取和写入之间切换。

> Sets the position indicator associated with stream to the beginning of the file. The end-of-file and error internal indicators associated to the stream are cleared after a successful call to this function, and all effects from previous calls to ungetc on this stream are dropped. On streams open for update (read+write), a call to rewind allows to switch between reading and writing.

**参数**　流：指向标识流的FILE对象的指针。

> stream : Pointer to a FILE object that identifies the stream.

**返回**　无

> none

**示例**

```c
/* rewind example */
#include <stdio.h>

int main ()
{
  int n;
  FILE * pFile;
  char buffer [27];

  pFile = fopen ("myfile.txt","w+");
  for ( n='A' ; n<='Z' ; n++)
    fputc ( n, pFile);
  rewind (pFile);
  fread (buffer,1,26,pFile);
  fclose (pFile);
  buffer[26]='\0';
  puts (buffer);
  return 0;
}
```

---

### `scanf`

```c
int scanf ( const char * format, ... );
```

**功能**　从标准输入读取格式化数据

> Read formatted data from stdin

**说明**　从 stdin 读取数据，并根据参数格式将数据存储到附加参数所指向的位置。附加参数应指向与其对应的格式说明符中指定类型的已分配对象。

> Reads data from stdin and stores them according to the parameter format into the locations pointed by the additional arguments. The additional arguments should point to already allocated objects of the type specified by their corresponding format specifier within the format string.

**参数**　格式：C字符串，用于控制从流中提取的字符如何处理：空白字符：函数将在遇到下一个非空白字符之前读取并忽略任何空白字符（空白字符包括空格、换行和制表符——参见isspace）。格式字符串中的单个空白字符可以验证从流中提取的任意数量的空白字符（包括没有空白字符）。非空白字符，除格式说明符（%）外：任何不是空白字符（空格、换行或制表符）或格式说明符（以%开头的部分）的字符都会使函数从流中读取下一个字符，并将其与该非空白字符进行比较。如果匹配，则该字符被丢弃，函数继续处理格式字符串中的下一个字符。如果不匹配，函数会失败并返回，同时留下的流中的后续字符未读取。格式说明符：以百分号（%）开头的一系列字符表示一个格式说明符，用于指定从流中检索数据的类型和格式，并存储在附加参数所指向的位置。scanf的格式说明符遵循以下原型：%[*][width][length]specifier 其中，末尾的 specifier 字符是最具影响力的，因为它定义了要提取的字符、它们的解释以及对应参数的类型： specifierDescriptionCharacters extracted i整数任意数量的数字，可选地由正号（+）或负号（-）开头。默认为十进制数字（0-9），但0前缀引入八进制数字（0-7），0x引入十六进制数字（0-f）。带符号的参数。 d或u十进制整数任意数量的十进制数字（0-9），可选地由正号（+）或负号（-）开头。d表示带符号的参数，u表示无符号的参数。 o八进制整数任意数量的八进制数字（0-7），可选地由正号（+）或负号（-）开头。无符号参数。 x十六进制整数任意数量的十六进制数字（0-9, a-f, A-F），可选地由0x或0X开头，所有这些都可以由正号（+）或负号（-）开头。无符号参数。 f、e、g浮点数一系列十进制数字，可选地包含小数点，可选地由正号（+）或负号（-）开头，并可选地跟随e或E字符和一个十进制整数（或strtod支持的其他序列）。符合C99的实现还支持以0x或0X开头的十六进制浮点格式。 a c字符下一个字符。如果指定了除1以外的宽度，函数将读取恰好width个字符，并将它们存储在作为参数传递的数组中的连续位置。不会附加空字符。 s字符串任意数量的非空白字符，直到遇到第一个空白字符为止。存储序列后会自动添加终止空字符。 p指针地址表示指针的一系列字符。具体格式取决于系统和库实现，但与fprintf中的%p格式相同。 [characters]扫描集任意数量指定在方括号内的字符。方括号中不是第一个字符的减号（-）可能会在某些库实现中产生非便携的行为。 [^characters]否定扫描集任意数量未在方括号内指定的字符。 n计数不消耗输入。读取到stdin的字符数存储在所指向的位置。 %%一个%后面跟着另一个%匹配单个%。除了n，任何说明符都必须至少消耗一个字符，否则匹配失败，扫描在此结束。格式说明符还可以包含子说明符：星号（*）、宽度和长度（按此顺序），它们是可选的，并遵循以下规范： sub-specifierdescription *一个可选的起始星号表示数据将从流中读取但被忽略（即，它不会存储在参数所指向的位置）。 width指定当前读取操作要读取的最大字符数（可选）。 length hh、h、l、ll、j、z、t、L（可选）。这会改变对应参数所指向的存储类型的预期类型（参见下方）。这是显示对应参数中输入存储类型（包括和不包括长度子说明符）的图表： specifiers lengthd iu o xf e g ac s [] [^] pn (none) int* unsigned int* float* char* void** int* hh signed char* unsigned char* signed char* h short int* unsigned short int* short int* l long int* unsigned long int* double* wchar_t* long int* ll long long int* unsigned long long int* long long int* j intmax_t* uintmax_t* intmax_t* z size_t* size_t* size_t* t ptrdiff_t* ptrdiff_t* ptrdiff_t* L long double* 注意：黄色行表示由C99引入的说明符和子说明符。 ...（附加参数）：根据格式字符串，函数可能期望一系列附加参数，每个参数包含一个指向分配存储区的指针，用于存储提取字符的解释，并具有适当的类型。这些参数的数量应至少与格式说明符存储的值数量相同。附加参数由函数忽略。这些参数应为指针：要将scanf操作的结果存储在普通变量中，其名称前面应跟引用运算符（&）（参见示例）。

> format : C string that contains a sequence of characters that control how characters extracted from the stream are treated: Whitespace character: the function will read and ignore any whitespace characters encountered before the next non-whitespace character (whitespace characters include spaces, newline and tab characters -- see isspace). A single whitespace in the format string validates any quantity of whitespace characters extracted from the stream (including none). Non-whitespace character, except format specifier (%): Any character that is not either a whitespace character (blank, newline or tab) or part of a format specifier (which begin with a % character) causes the function to read the next character from the stream, compare it to this non-whitespace character and if it matches, it is discarded and the function continues with the next character of format. If the character does not match, the function fails, returning and leaving subsequent characters of the stream unread. Format specifiers: A sequence formed by an initial percentage sign (%) indicates a format specifier, which is used to specify the type and format of the data to be retrieved from the stream and stored into the locations pointed by the additional arguments. A format specifier for scanf follows this prototype: %[*][width][length]specifier Where the specifier character at the end is the most significant component, since it defines which characters are extracted, their interpretation and the type of its corresponding argument: specifierDescriptionCharacters extracted iIntegerAny number of digits, optionally preceded by a sign (+ or -). Decimal digits assumed by default (0-9), but a 0 prefix introduces octal digits (0-7), and 0x hexadecimal digits (0-f). Signed argument. d or uDecimal integerAny number of decimal digits (0-9), optionally preceded by a sign (+ or -). d is for a signed argument, and u for an unsigned. oOctal integerAny number of octal digits (0-7), optionally preceded by a sign (+ or -). Unsigned argument. xHexadecimal integerAny number of hexadecimal digits (0-9, a-f, A-F), optionally preceded by 0x or 0X, and all optionally preceded by a sign (+ or -). Unsigned argument. f, e, gFloating point numberA series of decimal digits, optionally containing a decimal point, optionally preceeded by a sign (+ or -) and optionally followed by the e or E character and a decimal integer (or some of the other sequences supported by strtod). Implementations complying with C99 also support hexadecimal floating-point format when preceded by 0x or 0X. a cCharacterThe next character. If a width other than 1 is specified, the function reads exactly width characters and stores them in the successive locations of the array passed as argument. No null character is appended at the end. sString of charactersAny number of non-whitespace characters, stopping at the first whitespace character found. A terminating null character is automatically added at the end of the stored sequence. pPointer addressA sequence of characters representing a pointer. The particular format used depends on the system and library implementation, but it is the same as the one used to format %p in fprintf. [characters]ScansetAny number of the characters specified between the brackets. A dash (-) that is not the first character may produce non-portable behavior in some library implementations. [^characters]Negated scansetAny number of characters none of them specified as characters between the brackets. nCountNo input is consumed. The number of characters read so far from stdin is stored in the pointed location. %%A % followed by another % matches a single %. Except for n, at least one character shall be consumed by any specifier. Otherwise the match fails, and the scan ends there. The format specifier can also contain sub-specifiers: asterisk (*), width and length (in that order), which are optional and follow these specifications: sub-specifierdescription *An optional starting asterisk indicates that the data is to be read from the stream but ignored (i.e. it is not stored in the location pointed by an argument). widthSpecifies the maximum number of characters to be read in the current reading operation (optional). lengthOne of hh, h, l, ll, j, z, t, L (optional). This alters the expected type of the storage pointed by the corresponding argument (see below). This is a chart showing the types expected for the corresponding arguments where input is stored (both with and without a length sub-specifier): specifiers lengthd iu o xf e g ac s [] [^]pn (none)int*unsigned int*float*char*void**int* hhsigned char*unsigned char*signed char* hshort int*unsigned short int*short int* llong int*unsigned long int*double*wchar_t*long int* lllong long int*unsigned long long int*long long int* jintmax_t*uintmax_t*intmax_t* zsize_t*size_t*size_t* tptrdiff_t*ptrdiff_t*ptrdiff_t* Llong double* Note: Yellow rows indicate specifiers and sub-specifiers introduced by C99. ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a pointer to allocated storage where the interpretation of the extracted characters is stored with the appropriate type. There should be at least as many of these arguments as the number of values stored by the format specifiers. Additional arguments are ignored by the function. These arguments are expected to be pointers: to store the result of a scanf operation on a regular variable, its name should be preceded by the reference operator (&) (see example).

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* scanf example */
#include <stdio.h>

int main ()
{
  char str [80];
  int i;

  printf ("Enter your family name: ");
  scanf ("%79s",str);  
  printf ("Enter your age: ");
  scanf ("%d",&i);
  printf ("Mr. %s , %d years old.\n",str,i);
  printf ("Enter a hexadecimal number: ");
  scanf ("%x",&i);
  printf ("You have entered %#x (%d).\n",i,i);
  
  return 0;
}
```

---

### `setbuf`

```c
void setbuf ( FILE * stream, char * buffer );
```

**功能**　设置流缓冲区

> Set stream buffer

**说明**　指定流用于输入输出操作的缓冲区，使其成为完全缓冲的流。或者，如果缓冲区为空指针，则禁用流的缓冲，使其成为未缓冲的流。应在将流与打开的文件关联后但在进行任何输入或输出操作之前调用此函数。假设缓冲区大小至少为 BUFSIZ 字节（参见 setvbuf 以指定缓冲区大小）。流缓冲区充当 i/o 操作与关联到流的物理文件之间的中介：对于输出缓冲区，数据直到缓冲区容量达到上限时才输出，然后刷新（即：一次性将所有数据发送到物理文件并清空缓冲区）。同样，输入缓冲区从物理文件填充数据，直到数据耗尽，此时从文件获取新数据以再次填充缓冲区。可以通过调用 fflush 显式地刷新流缓冲区。它们还会在调用 fclose、freopen 或程序正常终止时自动刷新。完全缓冲的流在有足够的数据可用时会使用整个缓冲区大小作为缓冲区（参见 setvbuf 了解其他缓冲模式）。如果已知文件不引用交互设备，则默认以分配的缓冲区（完全缓冲）打开所有文件。此函数可用于设置特定内存块作为缓冲区或禁用流的缓冲。默认情况下，stdin 和 stdout 如果不引用交互设备，则完全缓冲。否则，默认情况下它们可能是行缓冲或未缓冲，具体取决于系统和库实现。同样，stderr 总是行缓冲或未缓冲。调用此函数等同于以 _IOFBF 作为模式和 BUFSIZ 作为大小调用 setvbuf（当缓冲区不是空指针时），或者等同于以 _IONBF 作为模式调用它（当它是空指针时）。

> Specifies the buffer to be used by the stream for I/O operations, which becomes a fully buffered stream. Or, alternatively, if buffer is a null pointer, buffering is disabled for the stream, which becomes an unbuffered stream. This function should be called once the stream has been associated with an open file, but before any input or output operation is performed with it. The buffer is assumed to be at least BUFSIZ bytes in size (see setvbuf to specify a size of the buffer). A stream buffer is a block of data that acts as intermediary between the i/o operations and the physical file associated to the stream: For output buffers, data is output to the buffer until its maximum capacity is reached, then it is flushed (i.e.: all data is sent to the physical file at once and the buffer cleared). Likewise, input buffers are filled from the physical file, from which data is sent to the operations until exhausted, at which point new data is acquired from the file to fill the buffer again. Stream buffers can be explicitly flushed by calling fflush. They are also automatically flushed by fclose and freopen, or when the program terminates normally. A full buffered stream uses the entire size of the buffer as buffer whenever enough data is available (see setvbuf for other buffer modes). All files are opened with a default allocated buffer (fully buffered) if they are known to not refer to an interactive device. This function can be used to either set a specific memory block to be used as buffer or to disable buffering for the stream. The default streams stdin and stdout are fully buffered by default if they are known to not refer to an interactive device. Otherwise, they may either be line buffered or unbuffered by default, depending on the system and library implementation. The same is true for stderr, which is always either line buffered or unbuffered by default. A call to this function is equivalent to calling setvbuf with _IOFBF as mode and BUFSIZ as size (when buffer is not a null pointer), or equivalent to calling it with _IONBF as mode (when it is a null pointer).

**参数**　流：指向一个FILE对象的指针，该对象标识一个打开的流。 缓冲区：用户分配的缓冲区。长度至少为BUFSIZ字节。或者可以指定空指针以禁用缓冲。

> stream : Pointer to a FILE object that identifies an open stream. buffer : User allocated buffer. Shall be at least BUFSIZ bytes long. Alternatively, a null pointer can be specified to disable buffering.

**返回**　none.

> none.

**示例**

```c
/* setbuf example */
#include <stdio.h>

int main ()
{
  char buffer[BUFSIZ];
  FILE *pFile1, *pFile2;

  pFile1=fopen ("myfile1.txt","w");
  pFile2=fopen ("myfile2.txt","a");

  setbuf ( pFile1 , buffer );
  fputs ("This is sent to a buffered stream",pFile1);
  fflush (pFile1);

  setbuf ( pFile2 , NULL );
  fputs ("This is sent to an unbuffered stream",pFile2);

  fclose (pFile1);
  fclose (pFile2);

  return 0;
}
```

---

### `setvbuf`

```c
int setvbuf ( FILE * stream, char * buffer, int mode, size_t size );
```

**功能**　更改流缓冲区

> Change stream buffering

**说明**　指定流的缓冲区。该函数允许指定缓冲区的模式和大小（以字节为单位）。如果缓冲区是一个空指针，则函数会自动分配一个缓冲区（使用大小作为提示来确定要使用的大小）。否则，由缓冲区所指向的数组可以作为大小字节的缓冲区使用。应在将流与打开的文件关联后但在进行任何输入或输出操作之前调用此函数。流缓冲区充当 I/O 操作与关联到流的物理文件之间的中介：对于输出缓冲区，数据会一直输出到缓冲区直到其最大容量被达到，然后会刷新（即：一次性将所有数据发送到物理文件并清空缓冲区）。同样，输入缓冲区会从物理文件中填充数据，直到数据被耗尽，此时会从文件获取新数据以再次填充缓冲区。可以显式地通过调用 fflush 来刷新流缓冲区。它们还会在调用 fclose、freopen 或程序正常终止时自动刷新。如果已知文件不引用交互设备，则所有文件默认使用分配的缓冲区（完全缓冲）。此函数可用于重新定义缓冲区大小或模式，定义用户分配的缓冲区，或禁用流的缓冲。默认情况下，stdin 和 stdout 如果不引用交互设备，则会完全缓冲。否则，它们可能是行缓冲或未缓冲，默认取决于系统和库的实现。同样，stderr 总是行缓冲或未缓冲，默认取决于系统和库的实现。

> Specifies a buffer for stream. The function allows to specify the mode and size of the buffer (in bytes). If buffer is a null pointer, the function automatically allocates a buffer (using size as a hint on the size to use). Otherwise, the array pointed by buffer may be used as a buffer of size bytes. This function should be called once the stream has been associated with an open file, but before any input or output operation is performed with it. A stream buffer is a block of data that acts as intermediary between the i/o operations and the physical file associated to the stream: For output buffers, data is output to the buffer until its maximum capacity is reached, then it is flushed (i.e.: all data is sent to the physical file at once and the buffer cleared). Likewise, input buffers are filled from the physical file, from which data is sent to the operations until exhausted, at which point new data is acquired from the file to fill the buffer again. Stream buffers can be explicitly flushed by calling fflush. They are also automatically flushed by fclose and freopen, or when the program terminates normally. All files are opened with a default allocated buffer (fully buffered) if they are known to not refer to an interactive device. This function can be used to either redefine the buffer size or mode, to define a user-allocated buffer or to disable buffering for the stream. The default streams stdin and stdout are fully buffered by default if they are known to not refer to an interactive device. Otherwise, they may either be line buffered or unbuffered by default, depending on the system and library implementation. The same is true for stderr, which is always either line buffered or unbuffered by default.

**参数**　流：指向一个FILE对象的指针，该对象标识了一个打开的流。 缓冲区：用户分配的缓冲区。长度至少为size字节。如果设置为空指针，则函数会自动分配缓冲区。 模式：指定文件缓冲方式。在`<cstdio>`中定义了三个特殊宏常量(_IOFBF、_IOLBF和_IONBF)，用于作为此参数的值：_IOFBF全缓冲：在输出时，当缓冲区满（或刷新）时数据被写入；在输入时，当请求输入操作且缓冲区为空时填充缓冲区。_IOLBF行缓冲：在输出时，当插入换行符或缓冲区满（或刷新）时数据被写入，以先发生者为准；在输入时，当请求输入操作且缓冲区为空时，填充到下一个换行符为止。_IONBF无缓冲：不使用缓冲区。每次I/O操作尽可能立即写入。在这种情况下，缓冲区和大小参数会被忽略。 大小：缓冲区大小，以字节为单位。如果缓冲区参数为空指针，则此值可能决定函数自动分配的缓冲区大小。

> stream : Pointer to a FILE object that identifies an open stream. buffer : User allocated buffer. Shall be at least size bytes long. If set to a null pointer, the function automatically allocates a buffer. mode : Specifies a mode for file buffering. Three special macro constants (_IOFBF, _IOLBF and _IONBF) are defined in `<cstdio>` to be used as the value for this parameter: _IOFBFFull buffering: On output, data is written once the buffer is full (or flushed). On Input, the buffer is filled when an input operation is requested and the buffer is empty. _IOLBFLine buffering: On output, data is written when a newline character is inserted into the stream or when the buffer is full (or flushed), whatever happens first. On Input, the buffer is filled up to the next newline character when an input operation is requested and the buffer is empty. _IONBFNo buffering: No buffer is used. Each I/O operation is written as soon as possible. In this case, the buffer and size parameters are ignored. size : Buffer size, in bytes. If the buffer argument is a null pointer, this value may determine the size automatically allocated by the function for the buffer.

**返回**　如果缓冲区正确地分配给了文件，将返回零。否则，将返回非零值；这可能是由于参数无效或在分配或分配缓冲区时发生了其他错误。

> If the buffer is correctly assigned to the file, a zero value is returned. Otherwise, a non-zero value is returned; This may be due to an invalid parameter or to some other error allocating or assigning the buffer.

**示例**

```c
/* setvbuf example */
#include <stdio.h>

int main ()
{
  FILE *pFile;

  pFile=fopen ("myfile.txt","w");

  setvbuf ( pFile , NULL , _IOFBF , 1024 );

  // File operations here

  fclose (pFile);

  return 0;
}
```

---

### `snprintf`

```c
int snprintf ( char * s, size_t n, const char * format, ... );
```

**功能**　将格式化输出写入大小固定的缓冲区

> Write formatted output to sized buffer

**说明**　使用格式字符串 format 组装一个字符串，但不是将其打印出来，而是将内容存储在由 s 指向的缓冲区中（以 n 作为最大缓冲区容量）。如果生成的字符串长度超过 n-1 个字符，多余的字符将被丢弃而不存储，但会计入函数返回值中。内容写入后会自动追加一个空终止符。格式参数之后，函数至少需要与 format 参数所需数量相同的额外参数。

> Composes a string with the same text that would be printed if format was used on printf, but instead of being printed, the content is stored as a C string in the buffer pointed by s (taking n as the maximum buffer capacity to fill). If the resulting string would be longer than n-1 characters, the remaining characters are discarded and not stored, but counted for the value returned by the function. A terminating null character is automatically appended after the content written. After the format parameter, the function expects at least as many additional arguments as needed for format.

**参数**　s : 指向存储结果 C 字符串的缓冲区的指针。该缓冲区的大小至少为 n 个字符。 n : 缓冲区中要使用的最大字节数。生成的字符串长度最多为 n-1，留出空间用于额外的终止空字符。size_t 是无符号整数类型。 format : 包含格式字符串的 C 字符串，该格式字符串遵循与 printf 中的 format 相同的规范（参见 printf 以获取详细信息）。 ... (附加参数) : 根据格式字符串，函数可能期望一系列附加参数，每个参数包含用于替换格式说明符中的值（或指向存储位置的指针，对于 n 而言）。这些参数的数量不应少于格式说明符中指定的值的数量。附加参数将被函数忽略。

> s : Pointer to a buffer where the resulting C-string is stored. The buffer should have a size of at least n characters. n : Maximum number of bytes to be used in the buffer. The generated string has a length of at most n-1, leaving space for the additional terminating null character. size_t is an unsigned integral type. format : C string that contains a format string that follows the same specifications as format in printf (see printf for details). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　如果缓冲区足够大，将会写入的字符数，不包括终止空字符。如果发生编码错误，将返回一个负数。注意，只有当返回值非负且小于时，字符串才被完全写入。

> The number of characters that would have been written if had been sufficiently large, not counting the terminating . If an encoding error occurs, a negative number is returned. Notice that only when this returned value is non-negative and less than , the string has been completely written.

**示例**

```c
/* snprintf example */
#include <stdio.h>

int main ()
{
  char buffer [100];
  int cx;

  cx = snprintf ( buffer, 100, "The half of %d is %d", 60, 60/2 );

  if (cx>=0 && cx<100)      // check returned value

    snprintf ( buffer+cx, 100-cx, ", and the half of that is %d.", 60/2/2 );

  puts (buffer);

  return 0;
}
```

---

### `sprintf`

```c
int sprintf ( char * str, const char * format, ... );
```

**功能**　将格式化数据写入字符串

> Write formatted data to string

**说明**　使用格式 `format` 组装一个字符串，但内容不会直接打印，而是存储在由 `str` 指向的缓冲区中。缓冲区的大小应足够容纳整个生成的字符串（参见 `snprintf` 获取更安全的版本）。内容后会自动追加一个空字符。在格式参数之后，函数至少需要与 `format` 参数所需相同数量的附加参数。

> Composes a string with the same text that would be printed if format was used on printf, but instead of being printed, the content is stored as a C string in the buffer pointed by str. The size of the buffer should be large enough to contain the entire resulting string (see snprintf for a safer version). A terminating null character is automatically appended after the content. After the format parameter, the function expects at least as many additional arguments as needed for format.

**参数**　str : 指向存储结果 C 字符串的缓冲区的指针。该缓冲区应足够大以容纳结果字符串。 format : 包含格式字符串的 C 字符串，该格式字符串遵循 printf 中 format 的相同规范（详情请参见 printf）。 ... (附加参数) : 根据格式字符串，函数可能期望一系列附加参数，每个参数包含用于替换格式说明符中的值（或指向存储位置的指针，对于 n）。这些参数的数量应不少于格式说明符中指定的值的数量。附加参数将被函数忽略。

> str : Pointer to a buffer where the resulting C-string is stored. The buffer should be large enough to contain the resulting string. format : C string that contains a format string that follows the same specifications as format in printf (see printf for details). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　成功时，返回写入的字符总数。此计数不包括自动添加在字符串末尾的额外空字符。失败时，返回一个负数。

> On success, the total number of characters written is returned. This count does not include the additional null-character automatically appended at the end of the string. On failure, a negative number is returned.

**示例**

```c
/* sprintf example */
#include <stdio.h>

int main ()
{
  char buffer [50];
  int n, a=5, b=3;
  n=sprintf (buffer, "%d plus %d is %d", a, b, a+b);
  printf ("[%s] is a string %d chars long\n",buffer,n);
  return 0;
}
```

---

### `sscanf`

```c
int sscanf ( const char * s, const char * format, ...);
```

**功能**　从字符串中读取格式化数据

> Read formatted data from string

**说明**　从 s 读取数据，并根据参数 format 中指定的格式将数据存储到额外参数给出的位置，就像使用 scanf 一样，但读取的是 s 而不是标准输入（stdin）。额外参数应指向已分配且类型与格式字符串中相应格式说明符指定的类型匹配的对象。

> Reads data from s and stores them according to parameter format into the locations given by the additional arguments, as if scanf was used, but reading from s instead of the standard input (stdin). The additional arguments should point to already allocated objects of the type specified by their corresponding format specifier within the format string.

**参数**　s : C字符串，函数将其作为源来获取数据。 format : C字符串，其中包含遵循scanf中格式字符串相同规范的格式字符串（详情请参见scanf）。 ... (附加参数) : 根据格式字符串，函数可能期望一系列附加参数，每个参数包含指向分配存储的指针，提取字符的解释存储在适当类型中。这些参数的数量不应少于格式说明符存储的值的数量。附加参数将被函数忽略。

> s : C string that the function processes as its source to retrieve the data. format : C string that contains a format string that follows the same specifications as format in scanf (see scanf for details). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a pointer to allocated storage where the interpretation of the extracted characters is stored with the appropriate type. There should be at least as many of these arguments as the number of values stored by the format specifiers. Additional arguments are ignored by the function.

**返回**　函数成功时返回填充项列表中的项目数。这个计数可以匹配预期的项目数，也可以少于预期（甚至为零）在匹配失败的情况下。如果在任何数据能够被成功解释之前发生了输入失败，则返回。

> On success, the function returns the number of items in the argument list successfully filled. This count can match the expected number of items or be less (even zero) in the case of a matching failure. In the case of an input failure before any data could be successfully interpreted, is returned.

**示例**

```c
/* sscanf example */
#include <stdio.h>

int main ()
{
  char sentence []="Rudolph is 12 years old";
  char str [20];
  int i;

  sscanf (sentence,"%s %*s %d",str,&i);
  printf ("%s -> %d\n",str,i);
  
  return 0;
}
```

---

### `stderr`

```c
FILE * stderr;
```

**功能**　标准错误流

> Standard error stream

**说明**　标准错误流是错误消息和其他诊断警告的默认目的地。就像 stdout 一样，它通常也默认定向到文本控制台（一般是在屏幕上）。stderr 可以作为任何接受 FILE* 类型参数并期望输出流的函数的参数使用，比如 fputs 或 fprintf。虽然在许多情况下 stdout 和 stderr 都与同一个输出设备相关联（比如控制台），但应用程序可以区分发送到 stdout 和 stderr 的内容，特别是在其中一个被重定向的情况下。例如，经常将控制台程序的标准输出（stdout）重定向到一个文件，同时希望错误消息继续出现在控制台上。还可以在程序内部使用 freopen 函数将 stderr 重定向到其他目的地。启动时，stderr 从不完全缓存。默认情况下，流是否行缓冲或根本不缓冲取决于库（参见 setvbuf）。

> The standard error stream is the default destination for error messages and other diagnostic warnings. Like stdout, it is usually also directed by default to the text console (generally, on the screen). stderr can be used as an argument for any function that takes an argument of type FILE* expecting an output stream, like fputs or fprintf. Although in many cases both stdout and stderr are associated with the same output device (like the console), applications may differentiate between what is sent to stdout and what to stderr for the case that one of them is redirected. For example, it is frequent to redirect the regular output of a console program (stdout) to a file while expecting the error messages to keep appearing in the console. It is also possible to redirect stderr to some other destination from within a program using the freopen function. stderr is is never fully buffered on startup. It is library-dependent whether the stream is line buffered or not buffered by default (see setvbuf).

*（原站未提供示例）*

---

### `stdin`

```c
FILE * stdin;
```

**功能**　标准输入流

> Standard input stream

**说明**　标准输入流是应用程序默认的数据来源，在大多数系统中，它通常默认指向键盘。stdin 可以作为任何期望输入流（FILE*）作为参数的函数的参数，例如 fgets 或 fscanf。尽管通常假设 stdin 的数据源是键盘，但在常规控制台系统中这可能并非总是如此，因为 stdin 在启动应用程序时可以在大多数操作系统上被重定向。例如，在许多系统中，包括 DOS/Windows 和大多数 UNIX 壳中，支持以下命令语法：myapplication < example.txt，以使文件 example.txt 的内容成为 myapplication 的主要数据来源，而不是控制台键盘。此外，程序内部也可以通过使用 freopen 函数将 stdin 重定向到其他数据源。如果已知 stdin 不指向交互式设备，则流完全缓冲。否则，默认情况下是否缓冲取决于库（参见 setvbuf）。

> The standard input stream is the default source of data for applications. In most systems, it is usually directed by default to the keyboard. stdin can be used as an argument for any function that expects an input stream (FILE*) as one of its parameters, like fgets or fscanf. Although it is commonly assumed that the source of data for stdin is going to be a keyboard, this may not be the case even in regular console systems, since stdin can generally be redirected on most operating systems at the time of invoking the application. For example, many systems, among them DOS/Windows and most UNIX shells, support the following command syntax: myapplication < example.txt to use the content of the file example.txt as the primary source of data for myapplication instead of the console keyboard. It is also possible to redirect stdin to some other source of data from within a program by using the freopen function. If stdin is known to not refer to an interactive device, the stream is fully buffered. Otherwise, it is library-dependent whether the stream is line buffered or not buffered by default (see setvbuf).

*（原站未提供示例）*

---

### `stdout`

```c
FILE * stdout;
```

**功能**　标准输出流

> Standard output stream

**说明**　标准输出流是应用程序默认的输出目的地。在大多数系统中，它通常默认指向文本控制台（一般是在屏幕上）。`stdout` 可以作为任何期望输出流参数为 `FILE*` 的函数的参数使用，例如 `fputs` 或 `fprintf`。尽管通常假设 `stdout` 的默认目的地是屏幕，但在常规控制台系统中这可能并非总是如此，因为 `stdout` 通常可以在启动应用程序时被重定向到大多数操作系统上的其他数据源。例如，在许多系统中（包括 DOS/Windows 和大多数 UNIX 壳）支持以下命令语法：`myapplication > example.txt`，用于将 `myapplication` 的输出重定向到文件 `example.txt` 而不是控制台。在程序内部也可以使用 `freopen` 函数将 `stdout` 重定向到其他数据源。如果已知 `stdout` 不指向交互式设备，则流完全缓冲。否则，默认情况下是否缓冲取决于库实现（参见 `setvbuf`）。

> The standard output stream is the default destination of output for applications. In most systems, it is usually directed by default to the text console (generally, on the screen). stdout can be used as an argument for any function that takes an argument of type FILE* expecting an output stream, like fputs or fprintf. Although it is commonly assumed that the default destination for stdout is going to be the screen, this may not be the case even in regular console systems, since stdout can generally be redirected on most operating systems at the time of invoking the application. For example, many systems, among them DOS/Windows and most UNIX shells, support the following command syntax: myapplication > example.txt to redirect the output of myapplication to the file example.txt instead of the console. It is also possible to redirect stdout to some other source of data from within a program using the freopen function. If stdout is known to not refer to an interactive device, the stream is fully buffered. Otherwise, it is library-dependent whether the stream is line buffered or not buffered by default (see setvbuf).

*（原站未提供示例）*

---

### `tmpfile`

```c
FILE * tmpfile ( void );
```

**功能**　打开一个临时文件

> Open a temporary file

**说明**　创建一个临时二进制文件，以更新模式打开（"wb+"模式，参见fopen获取详情），文件名保证与其他任何现有文件不同。当流关闭（fclose）或程序正常终止时，会自动删除该临时文件。如果程序异常终止，文件是否被删除取决于具体系统和库的实现。

> Creates a temporary binary file, open for update ("wb+" mode, see fopen for details) with a filename guaranteed to be different from any other existing file. The temporary file created is automatically deleted when the stream is closed (fclose) or when the program terminates normally. If the program terminates abnormally, whether the file is deleted depends on the specific system and library implementation.

**返回**　如果成功，函数返回指向临时文件的流指针。如果失败，则返回空指针。

> If successful, the function returns a stream pointer to the temporary file created. On failure, is returned.

**示例**

```c
/* tmpfile example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char buffer [256];
  FILE * pFile;
  pFile = tmpfile ();

  do {
    if (!fgets(buffer,256,stdin)) break;
    fputs (buffer,pFile);
  } while (strlen(buffer)>1);

  rewind(pFile);

  while (!feof(pFile)) {
    if (fgets (buffer,256,pFile) == NULL) break;
    fputs (buffer,stdout);
  }

  fclose (pFile);
  return 0;
}
```

---

### `tmpnam`

```c
char * tmpnam ( char * str );
```

**功能**　生成临时文件名

> Generate temporary filename

**说明**　返回一个字符串，其中包含与任何现有文件名不同的文件名，因此可以安全地创建临时文件而不会覆盖现有文件。如果 str 是空指针，则生成的字符串存储在一个内部静态数组中，可以通过返回值访问。此字符串的内容至少在调用同一函数的后续调用之前保持不变，可能会被覆盖。如果 str 不是空指针，则它应指向一个至少包含 L_tmpnam 个字符的数组，该数组将被填充为建议的临时文件名。此函数返回的文件名可以使用 fopen 创建一个常规文件作为临时文件使用。与此函数创建的文件不同，使用 tmpfile 创建的文件在关闭时不会自动删除；程序应在关闭后调用 remove 删除此文件。

> Returns a string containing a file name different from the name of any existing file, and thus suitable to safely create a temporary file without risking to overwrite an existing file. If str is a null pointer, the resulting string is stored in an internal static array that can be accessed by the return value. The content of this string is preserved at least until a subsequent call to this same function, which may overwrite it. If str is not a null pointer, it shall point to an array of at least L_tmpnam characters that will be filled with the proposed temporary file name. The file name returned by this function can be used to create a regular file using fopen to be used as a temporary file. The file created this way, unlike those created with tmpfile is not automatically deleted when closed; A program shall call remove to delete this file once closed.

**参数**　str: 指向一个字符数组的指针，用于存储提议的临时名称作为C字符串。该数组建议大小至少为L_tmpnam个字符。或者，可以指定空指针以使用内部静态数组来存储提议的临时名称，函数将返回该数组的指针。

> str : Pointer to an array of characters where the proposed temporary name will be stored as a C string. The suggested size of this array is at least L_tmpnam characters. Alternativelly, a null pointer can be specified to use an internal static array to store the proposed temporary name, whose pointer is returned by the function.

**返回**　成功时返回一个指向包含临时文件名建议的C字符串的指针：如果函数未能创建合适的文件名，则返回空指针。

> On success, a pointer to the C string containing the proposed name for a temporary file: If the function fails to create a suitable filename, it returns a null pointer.

**示例**

```c
/* tmpnam example */
#include <stdio.h>

int main ()
{
  char buffer [L_tmpnam];
  char * pointer;

  tmpnam (buffer);
  printf ("Tempname #1: %s\n",buffer);

  pointer = tmpnam (NULL);
  printf ("Tempname #2: %s\n",pointer);

  return 0;  
}
```

---

### `ungetc`

```c
int ungetc ( int character, FILE * stream );
```

**功能**　从流中取回字符

> Unget character from stream

**说明**　字符被虚拟地放回输入流中，减少其内部文件位置，仿佛之前的 getc 操作被撤销了。这个字符可能是之前从流中读取的字符，也可能不是。无论如何，从流中检索到的下一个字符是此函数传递的字符，与原始字符无关。不过，这仅影响后续对该流的输入操作，并不会修改与之关联的物理文件的内容，该文件不会因任何对该函数的调用而被修改。某些库实现可能支持多次调用此函数，使字符按相反顺序可用。尽管这种行为没有标准的移植性保证，且后续调用在超出首次调用后的任意次数后可能会失败。如果调用成功，该函数会清除流的文件结束指示器（如果当前已设置），并在二进制模式下减少其内部文件位置指示器；在文本模式下，位置指示器在所有字符通过 ungetc 放回并被读取或丢弃之前没有指定值。对流调用 fseek、fsetpos 或 rewind 会丢弃之前使用此函数放回的任何字符。如果字符参数传递的是 EOF，操作失败且输入流保持不变。

> A character is virtually put back into an input stream, decreasing its internal file position as if a previous getc operation was undone. This character may or may not be the one read from the stream in the preceding input operation. In any case, the next character retrieved from stream is the character passed to this function, independently of the original one. Notice though, that this only affects further input operations on that stream, and not the content of the physical file associated with it, which is not modified by any calls to this function. Some library implementations may support this function to be called multiple times, making the characters available in the reverse order in which they were put back. Although this behavior has no standard portability guarantees, and further calls may simply fail after any number of calls beyond the first. If successful, the function clears the end-of-file indicator of stream (if it was currently set), and decrements its internal file position indicator if it operates in binary mode; In text mode, the position indicator has unspecified value until all characters put back with ungetc have been read or discarded. A call to fseek, fsetpos or rewind on stream will discard any characters previously put back into it with this function. If the argument passed for the character parameter is EOF, the operation fails and the input stream remains unchanged.

**参数**　字符: 要放回的字符的 int 类型值。放回时，该值内部会转换为 unsigned char。 流: 指向一个 FILE 对象的指针，该对象标识输入流。

> character : The int promotion of the character to be put back. The value is internally converted to an unsigned char when put back. stream : Pointer to a FILE object that identifies an input stream.

**返回**　成功时，返回放回的字符。失败时，返回EOF。

> On success, the put back is returned. If the operation fails, is returned.

**示例**

```c
/* ungetc example */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  int c;
  char buffer [256];

  pFile = fopen ("myfile.txt","rt");
  if (pFile==NULL) perror ("Error opening file");
  else while (!feof (pFile)) {
    c=getc (pFile);
    if (c == EOF) break;
    if (c == '#') ungetc ('@',pFile);
    else ungetc (c,pFile);
    if (fgets (buffer,255,pFile) != NULL)
      fputs (buffer,stdout);
    else break;
  }
  return 0;
}
```

---

### `vfprintf`

```c
int vfprintf ( FILE * stream, const char * format, va_list arg );
```

**功能**　将可变参数列表中的格式化数据写入流

> Write formatted data from variable argument list to stream

**说明**　将由 format 指向的 C 字符串写入流中，替换其中的格式说明符，方式与 printf 相同，但使用由 arg 识别的可变参数列表中的元素代替额外的函数参数。内部，该函数会像使用 va_arg 对 arg 列表进行操作一样从该列表中检索参数，因此调用很可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经通过 va_start 进行初始化，并且在调用之后预期通过 va_end 释放 arg。

> Writes the C string pointed by format to the stream, replacing any format specifier in the same way as printf does, but using the elements in the variable argument list identified by arg instead of additional function arguments. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　流：指向一个FILE对象的指针，该对象标识了一个输出流。 格式：包含格式字符串的C字符串，该格式字符串遵循printf中的相同规范（详情请参见printf）。 arg：使用va_start初始化的变量参数列表标识的值。va_list是一种在`<cstdarg>`中定义的特殊类型。

> stream : Pointer to a FILE object that identifies an output stream. format : C string that contains a format string that follows the same specifications as format in printf (see printf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* vfprintf example */
#include <stdio.h>
#include <stdarg.h>

void WriteFormatted (FILE * stream, const char * format, ...)
{
  va_list args;
  va_start (args, format);
  vfprintf (stream, format, args);
  va_end (args);
}

int main ()
{
   FILE * pFile;

   pFile = fopen ("myfile.txt","w");

   WriteFormatted (pFile,"Call with %d variable argument.\n",1);
   WriteFormatted (pFile,"Call with %d variable %s.\n",2,"arguments");

   fclose (pFile);

   return 0;
}
```

---

### `vfscanf`

```c
int vfscanf ( FILE * stream, const char * format, va_list arg );
```

**功能**　从流中按格式读取数据到可变参数列表中

> Read formatted data from stream into variable argument list

**说明**　从流中读取数据，并根据参数格式将它们存储在由可变参数列表标识的参数元素所指向的位置。内部地，函数会像使用 va_arg 对其进行操作一样从由 arg 标识的列表中检索参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期会被 va_end 释放。

> Reads data from the stream and stores them according to parameter format into the locations pointed by the elements in the variable argument list identified by arg. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　流：指向一个FILE对象的指针，该对象标识输入流。 格式：包含格式字符串的C字符串，该格式字符串遵循scanf中的格式规范（详情请参见scanf）。 arg：使用va_start初始化的可变参数列表标识的值。va_list是一种在`<cstdarg>`中定义的特殊类型。

> stream : Pointer to a FILE object that identifies an input stream. format : C string that contains a format string that follows the same specifications as format in scanf (see scanf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* vfscanf example */
#include <stdio.h>
#include <stdarg.h>

void ReadStuff (FILE * stream, const char * format, ...)
{
  va_list args;
  va_start (args, format);
  vfscanf (stream, format, args);
  va_end (args);
}

int main ()
{
  FILE * pFile;
  int val;
  char str[100];

  pFile = fopen ("myfile.txt","r");

  if (pFile!=NULL) {
    ReadStuff ( pFile, " %s %d ", str, &val );
    printf ("I have read %s and %d", str, val);
    fclose (pFile);
  }

  return 0;
}
```

---

### `vprintf`

```c
int vprintf ( const char * format, va_list arg );
```

**功能**　将变长参数列表中的格式化数据打印到stdout

> Print formatted data from variable argument list to stdout

**说明**　将由 format 指向的 C 字符串写入标准输出（stdout），并像 printf 一样处理其中的格式说明符，但使用由 arg 指定的可变参数列表中的元素而不是额外的函数参数。内部，该函数会像使用 va_arg 对 arg 进行操作那样从由 arg 指定的列表中检索参数，因此调用很可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期会被 va_end 释放。

> Writes the C string pointed by format to the standard output (stdout), replacing any format specifier in the same way as printf does, but using the elements in the variable argument list identified by arg instead of additional function arguments. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　格式：C字符串，其中包含遵循与`printf`中相同的格式规范的格式字符串（详见`printf`）。 参数：标识变长参数列表的值，该列表使用`va_start`初始化。`va_list`是一种在`<cstdarg>`中定义的特殊类型。

> format : C string that contains a format string that follows the same specifications as format in printf (see printf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* vprintf example */
#include <stdio.h>
#include <stdarg.h>

void WriteFormatted ( const char * format, ... )
{
  va_list args;
  va_start (args, format);
  vprintf (format, args);
  va_end (args);
}

int main ()
{
   WriteFormatted ("Call with %d variable argument.\n",1);
   WriteFormatted ("Call with %d variable %s.\n",2,"arguments");

   return 0;
}
```

---

### `vscanf`

```c
int vscanf ( const char * format, va_list arg );
```

**功能**　读取格式化数据到可变参数列表中

> Read formatted data into variable argument list

**说明**　从标准输入（stdin）读取数据，并根据参数格式将它们存储在由可变参数列表标识的arg所指向的元素所指的位置。内部，函数会像使用va_arg对arg进行操作一样从arg所标识的列表中获取参数，因此调用可能会改变arg的状态。无论如何，在调用之前arg应该已经被va_start初始化，并且在调用之后预期会被va_end释放。

> Reads data from the standard input (stdin) and stores them according to parameter format into the locations pointed by the elements in the variable argument list identified by arg. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　格式：C字符串，其中包含遵循scanf中格式说明符相同规范的格式字符串（详见scanf）。 参数：标识可变参数列表的值，该列表使用va_start初始化。va_list是`<cstdarg>`中定义的一种特殊类型。

> format : C string that contains a format string that follows the same specifications as format in scanf (see scanf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* vscanf example */
#include <stdio.h>
#include <stdarg.h>

void GetMatches ( const char * format, ... )
{
  va_list args;
  va_start (args, format);
  vscanf (format, args);
  va_end (args);
}

int main ()
{
  int val;
  char str[100];

  printf ("Please enter a number and a word: ");
  fflush (stdout);
  GetMatches (" %d %99s ", &val, str);
  printf ("Number read: %d\nWord read: %s\n", val, str);

  return 0;
}
```

---

### `vsnprintf`

```c
int vsnprintf (char * s, size_t n, const char * format, va_list arg );
```

**功能**　将可变参数列表中的格式化数据写入固定大小的缓冲区

> Write formatted data from variable argument list to sized buffer

**说明**　使用格式字符串 format 中的内容生成一个字符串，但使用由 arg 指定的可变参数列表中的元素代替额外的函数参数，并将结果内容存储在由 s 指向的缓冲区中（以 n 作为最大缓冲区容量）。如果生成的字符串长度超过 n-1 个字符，则多余的字符将被丢弃而不存储，但会被计入函数返回值中。内部，函数会像使用 va_arg 处理 arg 指定的列表一样从该列表中检索参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期由 va_end 释放。

> Composes a string with the same text that would be printed if format was used on printf, but using the elements in the variable argument list identified by arg instead of additional function arguments and storing the resulting content as a C string in the buffer pointed by s (taking n as the maximum buffer capacity to fill). If the resulting string would be longer than n-1 characters, the remaining characters are discarded and not stored, but counted for the value returned by the function. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　s: 指向存储生成的C字符串的缓冲区的指针。该缓冲区的大小至少为n个字符。 n: 缓冲区中要使用的最大字节数。生成的字符串长度最多为n-1，留出空间用于额外的终止空字符。size_t是一种无符号整数类型。 format: 包含格式字符串的C字符串，该格式字符串遵循与printf中的format相同的规范（详情请参见printf）。 arg: 通过va_start初始化的可变参数列表标识值。va_list是`<cstdarg>`中定义的一种特殊类型。

> s : Pointer to a buffer where the resulting C-string is stored. The buffer should have a size of at least n characters. n : Maximum number of bytes to be used in the buffer. The generated string has a length of at most n-1, leaving space for the additional terminating null character. size_t is an unsigned integral type. format : C string that contains a format string that follows the same specifications as format in printf (see printf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　如果缓冲区足够大，将会写入的字符数，不包括终止空字符。如果发生编码错误，将返回一个负数。注意，只有当返回值非负且小于时，字符串才被完全写入。

> The number of characters that would have been written if had been sufficiently large, not counting the terminating . If an encoding error occurs, a negative number is returned. Notice that only when this returned value is non-negative and less than , the string has been completely written.

**示例**

```c
/* vsnprintf example */
#include <stdio.h>
#include <stdarg.h>

void PrintFError ( const char * format, ... )
{
  char buffer[256];
  va_list args;
  va_start (args, format);
  vsnprintf (buffer,256,format, args);
  perror (buffer);
  va_end (args);
}

int main ()
{
   FILE * pFile;
   char szFileName[]="myfile.txt";

   pFile = fopen (szFileName,"r");
   if (pFile == NULL)
     PrintFError ("Error opening '%s'",szFileName);
   else
   {
     // file successfully open
     fclose (pFile);
   }
   return 0;
}
```

---

### `vsprintf`

```c
int vsprintf (char * s, const char * format, va_list arg );
```

**功能**　将可变参数列表中的格式化数据写入字符串

> Write formatted data from variable argument list to string

**说明**　使用变量参数列表中由 arg 指定的元素，生成一个字符串，该字符串与如果在 printf 中使用 format 格式字符串打印时的内容相同。结果内容将存储在由 s 指向的缓冲区中。内部，函数会像使用 va_arg 处理 arg 指定的列表一样从其中检索参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前，arg 应该已经通过 va_start 初始化，并且在调用之后的某个点，预期会通过 va_end 释放 arg。

> Composes a string with the same text that would be printed if format was used on printf, but using the elements in the variable argument list identified by arg instead of additional function arguments and storing the resulting content as a C string in the buffer pointed by s. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　s: 指向存储结果 C 字符串的缓冲区的指针。该缓冲区应足够大以容纳结果字符串。 format: 包含格式字符串的 C 字符串，该格式字符串遵循 printf 中 format 的相同规范（详见 printf）。 arg: 用于初始化可变参数列表的值，与 va_start 一起使用。va_list 是在 `<cstdarg>` 中定义的一种特殊类型。

> s : Pointer to a buffer where the resulting C-string is stored. The buffer should be large enough to contain the resulting string. format : C string that contains a format string that follows the same specifications as format in printf (see printf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　成功时，返回写入的字符总数。失败时，返回负数。

> On success, the total number of characters written is returned. On failure, a negative number is returned.

**示例**

```c
/* vsprintf example */
#include <stdio.h>
#include <stdarg.h>

void PrintFError ( const char * format, ... )
{
  char buffer[256];
  va_list args;
  va_start (args, format);
  vsprintf (buffer,format, args);
  perror (buffer);
  va_end (args);
}

int main ()
{
  FILE * pFile;
  char szFileName[]="myfile.txt";

  pFile = fopen (szFileName,"r");
  if (pFile == NULL)
    PrintFError ("Error opening '%s'",szFileName);
  else
  {
    // file successfully open
    fclose (pFile);
  }
  return 0;
}
```

---

### `vsscanf`

```c
int vsscanf ( const char * s, const char * format, va_list arg );
```

**功能**　从字符串中按格式读取数据到可变参数列表中

> Read formatted data from string into variable argument list

**说明**　从 s 读取数据，并根据 format 参数将它们存储到由可变参数列表 arg 指向的元素所指向的位置。内部地，函数会像使用 va_arg 对 arg 列表中的参数进行处理一样获取参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期会被 va_end 释放。

> Reads data from s and stores them according to parameter format into the locations pointed by the elements in the variable argument list identified by arg. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call.

**参数**　s：C字符串，函数以此作为源来获取数据。 format：C字符串，其中包含遵循scanf中格式字符串相同规范的格式字符串（详情请参见scanf）。 arg：va_start初始化的可变参数列表标识值。va_list是`<cstdarg>`中定义的特殊类型。

> s : C string that the function processes as its source to retrieve the data. format : C string that contains a format string that follows the same specifications as format in scanf (see scanf for details). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　函数成功时返回填充项列表中的项目数。这个计数可以匹配预期的项目数，也可以少于预期，甚至为零，在匹配失败的情况下。如果在任何数据能够被成功解释之前发生了输入失败，则返回 EOF。

> On success, the function returns the number of items in the argument list successfully filled. This count can match the expected number of items or be less -even zero- in the case of a matching failure. In the case of an input failure before any data could be successfully interpreted, is returned.

**示例**

```c
/* vsscanf example */
#include <stdio.h>
#include <stdarg.h>

void GetMatches ( const char * str, const char * format, ... )
{
  va_list args;
  va_start (args, format);
  vsscanf (str, format, args);
  va_end (args);
}

int main ()
{
  int val;
  char buf[100];

  GetMatches ( "99 bottles of beer on the wall", " %d %s ", &val, buf);

  printf ("Product: %s\nQuantity: %d\n", buf, val);

  return 0;
}
```

---

### 类型 / 宏

#### `BUFSIZ`

**说明**　此宏常量展开为一个整数表达式，表示由 setbuf 函数使用的缓冲区大小。

> This macro constant expands to an integral expression with the size of the buffer used by the setbuf function.

#### `EOF`

**说明**　它是一个整数类型的宏定义，展开后是一个负的整数常量表达式（通常为 -1）。在 ``<cstdio>`` 头文件中，多个函数使用它来表示到达文件结束或信号其他失败条件的值。此外，它还用于表示无效字符的值。在 C++ 中，这个宏对应于 `char_traits`<char>`::eof()` 的值。

> It is a macro definition of type int that expands into a negative integral constant expression (generally, -1). It is used as the value returned by several functions in header `<cstdio>` to indicate that the End-of-File has been reached or to signal some other failure conditions. It is also used as the value to represent an invalid character. In C++, this macro corresponds to the value of char_traits`<char>`::eof().

#### `FILE`

**说明**　FILE对象用于标识流并包含控制该流所需的信息，包括指向其缓冲区的指针、位置指示器以及所有状态指示器。通常通过调用fopen或tmpfile来创建FILE对象，这两个函数都会返回一个指向此类对象的指针。FILE对象的内容不应从`<cstdio>`和`<cwchar>`头文件中的函数外部访问；实际上，可移植程序应仅以指针的形式使用它们来标识流，因为对于某些实现而言，指针本身的值也可能用于标识流（即，指向FILE对象副本的指针可能被解释为不同于指向原始对象的指针）。其内存分配由库自动管理：fopen或tmpfile会进行分配，一旦使用fclose关闭流或将程序正常终止，库负责释放资源。在包含`<cstdio>`头文件时，会自动创建三个此类类型的对象，并声明它们的指针：stdin、stdout和stderr，分别关联标准输入流、标准输出流和标准错误流。

> Object type that identifies a stream and contains the information needed to control it, including a pointer to its buffer, its position indicator and all its state indicators. FILE objects are usually created by a call to either fopen or tmpfile, which both return a pointer to one of these objects. The content of a FILE object is not meant to be accessed from outside the functions of the `<cstdio>` and `<cwchar>` headers; In fact, portable programs shall only use them in the form of pointers to identify streams, since for some implementations, even the value of the pointer itself could be significant to identify the stream (i.e., the pointer to a copy of a FILE object could be interpreted differently than a pointer to the original). Its memory allocation is automatically managed: it is allocated by either fopen or tmpfile, and it is the responsibility of the library to free the resources once either the stream has been closed using fclose or the program terminates normally. On inclusion of the `<cstdio>` header file, three objects of this type are automatically created, and pointers to them are declared: stdin, stdout and stderr, associated with the standard input stream, standard output stream and standard error stream, respectively.

```c
/* FEOF example */
#include <stdio.h>

int main()
{
   FILE * pFile;
   char buffer [100];

   pFile = fopen ("myfile.txt" , "r");
   if (pFile == NULL) perror ("Error opening file");
   else
   {
     while ( ! feof (pFile) )
     {
       if ( fgets (buffer , 100 , pFile) == NULL ) break;
       fputs (buffer , stdout);
     }
     fclose (pFile);
   }
   return 0;
}
```

#### `FILENAME_MAX`

**说明**　此宏常量展开为一个整数表达式，对应于用于存储库中允许的最长文件名字符串所需的字符数组大小。或者，如果库没有此类限制，则设置为建议的字符数组大小，用于存储文件名。

> This macro constant expands to an integral expression corresponding to the size needed for an array of char elements to hold the longest file name string allowed by the library. Or, if the library imposes no such restriction, it is set to the recommended size for character arrays intended to hold a file name.

#### `FOPEN_MAX`

**说明**　这个宏常量展开为一个整数表达式，表示可以同时打开的最大文件数。特定的库实现可能会将由 tmpfile 打开的文件计入这一限制内。实现也可能允许超出此限制打开更多的文件。FOPEN_MAX 在所有系统上都应大于 7。

> This macro constant expands to an integral expression that represents the maximum number of files that can be opened simultaneously. Particular library implementations may count files opened by tmpfile towards this limit. Implementations may also allow more files to be opened beyond this limit. FOPEN_MAX shall be greater than 7 on all systems.

#### `fpos_t`

**说明**　这种对象用于指定文件中的位置。该类型的对象能够唯一地指定文件中的任何位置。通常，fpos_t对象中的信息由fgetpos函数填充，该函数将指向此类对象的指针作为参数。fpos_t对象的内容并不打算直接读取，仅用于作为fsetpos函数调用的参数。

> This type of object is used to specify a position within a file. An object of this type is capable of specifying uniquely any position within a file. The information in fpos_t objects is usually filled by a call to fgetpos, which takes a pointer to an object of this type as argument. The content of an fpos_t object is not meant to be read directly, but only to be used as an argument in a call to fsetpos.

#### `L_tmpnam`

**说明**　此宏常量展开为一个整数表达式，对应于用于存储可能由 tmpnam 生成的最长文件名字符串的 char 类型数组所需的大小。

> This macro constant expands to an integral expression corresponding to the size needed for an array of char elements to hold the longest file name string possibly generated by tmpnam.

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

#### `size_t`

**说明**　size_t 是一种基本无符号整数类型的一个别名。它可以表示任何对象的字节大小：size_t 是 sizeof 运算符返回的类型，并且在标准库中广泛用于表示大小和计数。在 `<cstdio>` 中，size_t 用作 fread、fwrite 和 setvbuf 函数中某些参数的类型，在 fread 和 fwrite 中也用作返回类型。

> Alias of one of the fundamental unsigned integer types. It is a type able to represent the size of any object in bytes: size_t is the type returned by the sizeof operator and is widely used in the standard library to represent sizes and counts. In `<cstdio>`, it is used as the type of some parameters in the functions fread, fwrite and setvbuf, and in the case of fread and fwrite also as its returning type.

#### `TMP_MAX`

**说明**　此宏展开为使用tmpnam生成唯一临时文件名时保证能够生成的最小数量。此值不得低于25。特定库实现可能会将tmpfile创建的文件使用的文件名计入此限制内。

> This macro expands to the minimum number of unique temporary file names that are guaranteed to be possible to generate using tmpnam. This value cannot be lower than 25. Particular library implementations may count file names used by files created with tmpfile towards this limit.

---

<a id="cstdlib"></a>

## `<stdlib.h>` / `<cstdlib>`

### `_Exit`

```c
void _Exit (int status);
```

**功能**　终止调用进程

> Terminate calling process

**说明**　通过返回控制权给宿主环境正常终止进程，但不执行任何常规的清理任务（如函数exit所做的）。对象析构函数和由atexit或at_quick_exit注册的函数都不会被调用。C流是否关闭并清空，以及由tmpfile打开的文件是否被删除取决于特定的系统或库实现。如果状态为零或EXIT_SUCCESS，将返回成功的终止状态给宿主环境。如果状态为EXIT_FAILURE，将返回不成功的终止状态给宿主环境。否则，返回的状态取决于系统的实现和库。

> Terminates the process normally by returning control to the host environment, but without performing any of the regular cleanup tasks for terminating processes (as function exit does). No object destructors, nor functions registered by atexit or at_quick_exit are called. Whether C streams are closed and/or flushed, and files open with tmpfile are removed depends on the particular system or library implementation. If status is zero or EXIT_SUCCESS, a successful termination status is returned to the host environment. If status is EXIT_FAILURE, an unsuccessful termination status is returned to the host environment. Otherwise, the status returned depends on the system and library implementation.

**参数**　状态码：Status code。如果为0或EXIT_SUCCESS，则表示成功；如果为EXIT_FAILURE，则表示失败。

> status : Status code. If this is 0 or EXIT_SUCCESS, it indicates success. If it is EXIT_FAILURE, it indicates failure.

**返回**　函数从不返回。

> none (the function never returns).

**示例**

```c
/* _Exit example */
#include <stdio.h>      /* printf, fopen */
#include <stdlib.h>     /* _Exit, EXIT_FAILURE */

int main ()
{
  FILE * pFile;
  pFile = fopen ("myfile.txt","r");
  if (pFile==NULL)
  {
    printf ("Error opening file");
    _Exit (EXIT_FAILURE);
  }
  else
  {
    /* file operations here */
  }
  return 0;
}
```

---

### `abort`

```c
void abort (void);
```

**功能**　终止当前进程

> Abort current process

**说明**　中止当前进程，产生一个非正常程序终止。该函数会发出 SIGABRT 信号（就像调用了 raise(SIGABRT)）。如果未被捕获，会导致程序终止并返回一个平台相关的不成功终止错误代码给宿主环境。在终止过程中不会销毁任何对象，也不会调用 atexit 或 at_quick_exit 中指定的任何函数。

> Aborts the current process, producing an abnormal program termination. The function raises the SIGABRT signal (as if raise(SIGABRT) was called). This, if uncaught, causes the program to terminate returning a platform-dependent unsuccessful termination error code to the host environment. The program is terminated without destroying any object and without calling any of the functions passed to atexit or at_quick_exit.

**返回**　函数从不返回。

> none (the function never returns).

**示例**

```c
/* abort example */
#include <stdio.h>      /* fopen, fputs, fclose, stderr */
#include <stdlib.h>     /* abort, NULL */

int main ()
{
  FILE * pFile;
  pFile= fopen ("myfile.txt","r");
  if (pFile == NULL)
  {
    fputs ("error opening file\n",stderr);
    abort();
  }

  /* regular process here */

  fclose (pFile);
  return 0;
}
```

---

### `abs`

```c
int abs (int n);
```

**功能**　绝对值

> Absolute value

**说明**　返回参数 n 的绝对值（/n/）。在 C++ 中，此函数还在头文件 `<cmath>` 中为浮点类型进行了重载（参见 cmath abs），在头文件 `<complex>` 中为复数进行了重载（参见 complex abs），以及在头文件 `<valarray>` 中为 valarrays 进行了重载（参见 valarray abs）。

> Returns the absolute value of parameter n ( /n/ ). In C++, this function is also overloaded in header `<cmath>` for floating-point types (see cmath abs), in header `<complex>` for complex numbers (see complex abs), and in header `<valarray>` for valarrays (see valarray abs).

**参数**　n：整数值。

> n : Integral value.

**返回**　n 的绝对值。

> The absolute value of n.

**示例**

```c
/* abs example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* abs */

int main ()
{
  int n,m;
  n=abs(23);
  m=abs(-11);
  printf ("n=%d\n",n);
  printf ("m=%d\n",m);
  return 0;
}
```

---

### `at_quick_exit`

```c
int at_quick_exit (void (*func)(void));
```

**功能**　设置在快速退出时执行的函数

> Set function to be executed on quick exit

**说明**　当调用 quick_exit 时，由 func 指向的函数会自动被调用（无需参数）。如果通过不同调用此函数的方式指定了多个 at_quick_exit 函数，它们将按相反顺序执行。如果在调用 quick_exit 时，注册到 at_quick_exit 的某个函数抛出了未处理的异常（C++），则会自动调用 terminate。注意，at_quick_exit 函数堆栈与 atexit 函数堆栈是分开的（各自由不同的情况触发），但同一个函数可以同时传递给这两个函数，使其在两种情况下都被调用。某些库实现可能会对可以注册到 at_quick_exit 的函数数量施加限制，但这个数量不能少于 32 个函数。

> The function pointed by func is automatically called (without arguments) when quick_exit is called. If more than one at_quick_exit function has been specified by different calls to this function, they are all executed in reverse order. If a function registered with at_quick_exit throws an exception for which it does not provide a handler while called by quick_exit, terminate is automatically called (C++). Notice that the at_quick_exit stack of functions is separate from the atexit stack (and each is triggered by different circumstances), but the same function may be passed to both functions so that it is called in both cases. Particular library implementations may impose a limit on the number of functions that can be registered with at_quick_exit, but this cannot be less than 32 functions.

**参数**　函数 : 要调用的函数。该函数不应返回任何值且不接受任何参数。

> function : Function to be called. The function shall return no value and take no arguments.

**返回**　如果函数成功注册，则返回零值。如果失败，则返回非零值。

> A zero value is returned if the function was successfully registered. If it failed, a non-zero value is returned.

**示例**

```c
/* at_quick_exit example */
#include <stdio.h>      /* puts */
#include <stdlib.h>     /* at_quick_exit, quick_exit, EXIT_SUCCESS */

void fnQExit (void)
{
  puts ("Quick exit function.");
}

int main ()
{
  at_quick_exit (fnQExit);
  puts ("Main function: Beginning");
  quick_exit (EXIT_SUCCESS);
  puts ("Main function: End");  // never executed
  return 0;
}
```

---

### `atexit`

```c
int atexit (void (*func)(void));
```

**功能**　设置退出时要执行的函数

> Set function to be executed on exit

**说明**　当程序正常终止时，由 func 指向的函数会自动被调用且不带参数。如果通过多次调用此函数指定了多个 atexit 函数，则这些函数会在退出时按栈的逆序执行（即最后指定的函数最先执行）。一个函数可以注册多次，在退出时被执行。如果在 exit 调用之后再次调用 atexit，调用是否成功取决于特定系统和库的实现（未定义行为）。如果通过 atexit 注册的函数在终止时抛出未处理的异常，则会自动调用 terminate（C++）。特定库的实现可能会对可以注册到 atexit 的函数调用数量施加限制，但这个数量不能少于 32 次函数调用。

> The function pointed by func is automatically called without arguments when the program terminates normally. If more than one atexit function has been specified by different calls to this function, they are all executed in reverse order as a stack (i.e. the last function specified is the first to be executed at exit). A single function can be registered to be executed at exit more than once. If atexit is called after exit, the call may or may not succeed depending on the particular system and library implementation (unspecified behavior). If a function registered with atexit throws an exception for which it does not provide a handler when called on termination, terminate is automatically called (C++). Particular library implementations may impose a limit on the number of functions call that can be registered with atexit, but this cannot be less than 32 function calls.

**参数**　函数 : 要调用的函数。该函数不应返回任何值且不接受任何参数。

> function : Function to be called. The function shall return no value and take no arguments.

**返回**　如果函数成功注册，则返回零值。如果失败，则返回非零值。

> A zero value is returned if the function was successfully registered. If it failed, a non-zero value is returned.

**示例**

```c
/* atexit example */
#include <stdio.h>      /* puts */
#include <stdlib.h>     /* atexit */

void fnExit1 (void)
{
  puts ("Exit function 1.");
}

void fnExit2 (void)
{
  puts ("Exit function 2.");
}

int main ()
{
  atexit (fnExit1);
  atexit (fnExit2);
  puts ("Main function.");
  return 0;
}
```

---

### `atof`

```c
double atof (const char* str);
```

**功能**　将字符串转换为双精度浮点数

> Convert string to double

**说明**　将C字符串str的内容解释为浮点数，并返回其值作为double。函数首先跳过足够的空白字符（如isspace所示），直到找到第一个非空白字符。然后，从该字符开始，尽可能多地取符合类似浮点字面量语法的字符（见下文），并将其解释为数值。字符串中最后一个有效字符之后的部分被忽略，不会影响此函数的行为。使用"C"区域设置调用atof时，一个有效的浮点数由可选的符号字符（+或-）后跟的一系列数字组成，该系列数字可选地包含小数点字符（.），可选地后跟指数部分（e或E字符后跟可选的符号和一系列数字）。使用"C"区域设置调用atof时，一个有效的浮点数由可选的符号字符（+或-）后跟以下之一组成： - 一串数字，可选地包含小数点字符（.），可选地后跟指数部分（e或E字符后跟可选的符号和一系列数字）。 - 0x或0X前缀，然后是一系列十六进制数字（如isxdigit所示），可选地包含一个分隔整数部分和分数部分的小数点。可选地后跟2的幂指数（p或P字符后跟可选的符号和一系列十六进制数字）。 - INF或INFINITY（忽略大小写）。 - NAN或NANsequence（忽略大小写），其中sequence是一系列字符，每个字符都是字母数字字符（如isalnum所示）或下划线字符（_）。如果str中的第一个非空白字符序列不符合上述定义的有效浮点数，则或者因为str为空或仅包含空白字符而不存在这样的序列，则不执行转换，函数返回0.0。

> Parses the C string str, interpreting its content as a floating point number and returns its value as a double. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes as many characters as possible that are valid following a syntax resembling that of floating point literals (see below), and interprets them as a numerical value. The rest of the string after the last valid character is ignored and has no effect on the behavior of this function. A valid floating point number for atof using the "C" locale is formed by an optional sign character (+ or -), followed by a sequence of digits, optionally containing a decimal-point character (.), optionally followed by an exponent part (an e or E character followed by an optional sign and a sequence of digits). A valid floating point number for atof using the "C" locale is formed by an optional sign character (+ or -), followed by one of: - A sequence of digits, optionally containing a decimal-point character (.), optionally followed by an exponent part (an e or E character followed by an optional sign and a sequence of digits). - A 0x or 0X prefix, then a sequence of hexadecimal digits (as in isxdigit) optionally containing a period which separates the whole and fractional number parts. Optionally followed by a power of 2 exponent (a p or P character followed by an optional sign and a sequence of hexadecimal digits). - INF or INFINITY (ignoring case). - NAN or NANsequence (ignoring case), where sequence is a sequence of characters, where each character is either an alphanumeric character (as in isalnum) or the underscore character (_). If the first sequence of non-whitespace characters in str does not form a valid floating-point number as just defined, or if no such sequence exists because either str is empty or contains only whitespace characters, no conversion is performed and the function returns 0.0.

**参数**　str: 以浮点数表示开头的 C 字符串。

> str : C-string beginning with the representation of a floating-point number.

**返回**　函数成功时返回转换后的浮点数。若无法进行有效转换，则返回零（0）。若转换值超出可表示值的范围，则会导致未定义行为。当存在此可能性时，参见以获得更稳健的跨平台替代方案。

> On success, the function returns the converted floating point number as a value. If no valid conversion could be performed, the function returns zero ( ). If the converted value would be out of the range of representable values by a , it causes . See for a more robust cross-platform alternative when this is a possibility.

**示例**

```c
/* atof example: sine calculator */
#include <stdio.h>      /* printf, fgets */
#include <stdlib.h>     /* atof */
#include <math.h>       /* sin */

int main ()
{
  double n,m;
  double pi=3.1415926535;
  char buffer[256];
  printf ("Enter degrees: ");
  fgets (buffer,256,stdin);
  n = atof (buffer);
  m = sin (n*pi/180);
  printf ("The sine of %f degrees is %f\n" , n, m);
  return 0;
}
```

---

### `atoi`

```c
int atoi (const char * str);
```

**功能**　将字符串转换为整数

> Convert string to integer

**说明**　将C字符串str的内容解释为一个整数，并将其作为int类型返回。函数首先跳过足够的空白字符（如isspace所示），直到找到第一个非空白字符。然后，从该字符开始，可选地包含一个初始的正号或负号，随后是尽可能多的十进制数字，并将这些数字解释为数值。字符串可以包含在形成整数后的额外字符，这些字符会被忽略且不会影响此函数的行为。如果str中的第一个非空白字符序列不是一个有效的整数，或者因为str为空或仅包含空白字符而不存在这样的序列，则不进行转换并返回零。

> Parses the C-string str interpreting its content as an integral number, which is returned as a value of type int. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many base-10 digits as possible, and interprets them as a numerical value. The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function. If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed and zero is returned.

**参数**　str : 以整数表示法开头的C字符串。

> str : C-string beginning with the representation of an integral number.

**返回**　函数成功时返回转换后的整数类型值。如果转换值超出了可表示值的范围，则会导致未定义行为。当存在此可能性时，请参见用于更稳健的跨平台替代方案。

> On success, the function returns the converted integral number as an value. If the converted value would be out of the range of representable values by an , it causes . See for a more robust cross-platform alternative when this is a possibility.

**示例**

```c
/* atoi example */
#include <stdio.h>      /* printf, fgets */
#include <stdlib.h>     /* atoi */

int main ()
{
  int i;
  char buffer[256];
  printf ("Enter a number: ");
  fgets (buffer, 256, stdin);
  i = atoi (buffer);
  printf ("The value entered is %d. Its double is %d.\n",i,i*2);
  return 0;
}
```

---

### `atol`

```c
long int atol ( const char * str );
```

**功能**　将字符串转换为长整数

> Convert string to long integer

**说明**　将C字符串str的内容解释为一个整数，并将其作为long int类型返回。函数首先跳过足够的空白字符（如isspace所示），直到找到第一个非空白字符。然后，从该字符开始，可选地包含一个初始的正号或负号，随后是尽可能多的十进制数字，并将这些数字解释为数值。字符串可以包含在形成整数后的额外字符，这些字符会被忽略且不影响此函数的行为。如果str中的第一个非空白字符序列不是一个有效的整数，或者因为str为空或仅包含空白字符而不存在这样的序列，则不进行转换并返回零。

> Parses the C-string str interpreting its content as an integral number, which is returned as a value of type long int. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many base-10 digits as possible, and interprets them as a numerical value. The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function. If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed and zero is returned.

**参数**　str: 包含整数表示的C字符串。

> str : C-string containing the representation of an integral number.

**返回**　函数成功时返回转换后的整数。若无法进行有效转换，则返回零值。若转换后的值超出了 的表示范围，则会导致未定义行为。当存在此可能性时，参见 以获取更稳健的跨平台替代方案。

> On success, the function returns the converted integral number as a value. If no valid conversion could be performed, a zero value is returned. If the converted value would be out of the range of representable values by a , it causes . See for a more robust cross-platform alternative when this is a possibility.

**示例**

```c
/* atol example */
#include <stdio.h>      /* printf, fgets */
#include <stdlib.h>     /* atol */

int main ()
{
  long int li;
  char buffer[256];
  printf ("Enter a long number: ");
  fgets (buffer, 256, stdin);
  li = atol(buffer);
  printf ("The value entered is %ld. Its double is %ld.\n",li,li*2);
  return 0;
}
```

---

### `atoll`

```c
long long int atoll ( const char * str );
```

**功能**　将字符串转换为长整型数字

> Convert string to long long integer

**说明**　将C字符串str的内容解释为一个整数，并以long long int类型返回该值。此函数类似于atol来解释字符串，但生成的是long long int类型的数字（有关解释过程的详细信息，请参见atol）。

> Parses the C-string str interpreting its content as an integral number, which is returned as a value of type long long int. This function operates like atol to interpret the string, but produces numbers of type long long int (see atol for details on the interpretation process).

**参数**　str: 包含整数表示的C字符串。

> str : C-string containing the representation of an integral number.

**返回**　函数成功时返回转换后的整数。若无法进行有效转换，则返回零值。若转换后的值超出了 的表示范围，则会导致未定义行为。当存在此可能性时，参见 以获取更稳健的跨平台替代方案。

> On success, the function returns the converted integral number as a value. If no valid conversion could be performed, a zero value is returned. If the converted value would be out of the range of representable values by a , it causes . See for a more robust cross-platform alternative when this is a possibility.

**示例**

```c
/* atoll example */
#include <stdio.h>      /* printf, fgets */
#include <stdlib.h>     /* atoll */

int main ()
{
  long long int lli;
  char buffer[256];
  printf ("Enter a long number: ");
  fgets (buffer, 256, stdin);
  lli = atoll(buffer);
  printf ("The value entered is %lld. Its double is %lld.\n",lli,lli*2);
  return 0;
}
```

---

### `bsearch`

```c
void* bsearch (const void* key, const void* base, size_t num, size_t size, int (*compar)(const void*,const void*));
```

**功能**　数组中的二分查找

> Binary search in array

**说明**　在由 base 指向的数组（该数组由 num 个 size 字节的元素组成）中搜索给定的 key，并在找到匹配项时返回一个 void* 指针。为了执行搜索，函数会对 base 指向的数组中的元素进行一系列 compar 调用，将 key 作为第一个参数，数组元素作为第二个参数。由于此函数可能被优化为使用非线性搜索算法（可能是二分查找），因此使用 compar 比较小于 key 的元素应先于等于 key 的元素，而等于 key 的元素又应先于大于 key 的元素。这一要求可以通过任何按照与 compar 相同标准排序的数组来满足（如同通过 qsort 对数组进行排序）。

> Searches the given key in the array pointed to by base (which is formed by num elements, each of size bytes), and returns a void* pointer to a matching element, if found. To perform the search, the function performs a series of calls to compar with key as first argument and elements of the array pointed to by base as second argument. Because this function may be optimized to use a non-linear search algorithm (presumably a binary search), the elements that compare less than key using compar should precede those that compare equal, and these should precede those that compare greater. This requirement is fulfilled by any array ordered with the same criteria used by compar (as if sorted with qsort).

**参数**　key : 指向用于搜索的键对象，类型转换为 void*。 base : 指向数组第一个元素的指针，类型转换为 void*。 num : base 所指向数组中的元素个数。size_t 是无符号整数类型。 size : 数组中每个元素的字节大小。size_t 是无符号整数类型。 compar : 指向一个比较两个元素的函数。此函数由 bsearch 反复调用，用于将 key 与 base 中的个别元素进行比较。该函数应遵循以下原型：1 int compar (const void* pkey, const void* pelem); 接受两个指针作为参数：第一个始终是 key，第二个指向数组中的一个元素（都类型转换为 const void*）。函数应返回（以稳定和传递的方式）：返回值含义 <0key 指向的元素在 pelem 指向的元素之前 0key 指向的元素与 pelem 指向的元素等价 >0key 指向的元素在 pelem 指向的元素之后 对于可以使用常规关系运算符进行比较的类型，一个通用的 compar 函数可能如下所示：123456 int compareMyType (const void * a, const void * b) { if ( *(MyType*)a < *(MyType*)b ) return -1; if ( *(MyType*)a == *(MyType*)b ) return 0; if ( *(MyType*)a > *(MyType*)b ) return 1; }

> key : Pointer to the object that serves as key for the search, type-casted to a void*. base : Pointer to the first object of the array where the search is performed, type-casted to a void*. num : Number of elements in the array pointed to by base. size_t is an unsigned integral type. size : Size in bytes of each element in the array. size_t is an unsigned integral type. compar : Pointer to a function that compares two elements. This function is called repeatedly by bsearch to compare key against individual elements in base. It shall follow the following prototype: 1 int compar (const void* pkey, const void* pelem); Taking two pointers as arguments: the first is always key, and the second points to an element of the array (both type-casted to const void*). The function shall return (in a stable and transitive manner): return valuemeaning <0The element pointed to by pkey goes before the element pointed to by pelem 0The element pointed to by pkey is equivalent to the element pointed to by pelem >0The element pointed to by pkey goes after the element pointed to by pelem For types that can be compared using regular relational operators, a general compar function may look like: 123456 int compareMyType (const void * a, const void * b) { if ( *(MyType*)a < *(MyType*)b ) return -1; if ( *(MyType*)a == *(MyType*)b ) return 0; if ( *(MyType*)a > *(MyType*)b ) return 1; }

**返回**　匹配搜索项的数组条目指针。如果有多于一个匹配元素（即，会返回的元素），该指针可能指向其中的任意一个（不一定是最先出现的一个）。如果没有找到，则返回空指针。

> A pointer to an entry in the array that matches the search . If there are more than one matching elements (i.e., elements for which would return ), this may point to any of them (not necessarily the first one). If is not found, a null pointer is returned.

**示例**

```c
/* bsearch example with strings */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* qsort, bsearch, NULL */
#include <string.h>     /* strcmp */

char strvalues[][20] = {"some","example","strings","here"};

int main ()
{
  char * pItem;
  char key[20] = "example";

  /* sort elements in array: */
  qsort (strvalues, 4, 20, (int(*)(const void*,const void*)) strcmp);

  /* search for the key: */
  pItem = (char*) bsearch (key, strvalues, 4, 20, (int(*)(const void*,const void*)) strcmp);

  if (pItem!=NULL)
    printf ("%s is in the array.\n",pItem);
  else
    printf ("%s is not in the array.\n",key);
  return 0;
}
```

---

### `calloc`

```c
void* calloc (size_t num, size_t size);
```

**功能**　分配并初始化为零的数组

> Allocate and zero-initialize array

**说明**　为包含 num 个元素的数组分配内存块，每个元素大小为 size 字节，并将所有位初始化为零。实际结果是分配一个大小为 (num*size) 字节且已初始化为零的内存块。如果 size 为零，返回值取决于特定库的实现（可能是空指针或不是空指针），但返回的指针不应被解引用。

> Allocates a block of memory for an array of num elements, each of them size bytes long, and initializes all its bits to zero. The effective result is the allocation of a zero-initialized memory block of (num*size) bytes. If size is zero, the return value depends on the particular library implementation (it may or may not be a null pointer), but the returned pointer shall not be dereferenced.

**参数**　num : 要分配的元素数量。 size : 每个元素的大小。

> num : Number of elements to allocate. size : Size of each element.

**返回**　函数成功时返回指向由函数分配的内存块的指针。该指针的类型总是 ，可以将其转换为所需的数据指针类型以进行解引用。如果函数未能分配请求的内存块，则返回空指针。

> On success, a pointer to the memory block allocated by the function. The type of this pointer is always , which can be cast to the desired type of data pointer in order to be dereferenceable. If the function failed to allocate the requested block of memory, a is returned.

**示例**

```c
/* calloc example */
#include <stdio.h>      /* printf, scanf, NULL */
#include <stdlib.h>     /* calloc, exit, free */

int main ()
{
  int i,n;
  int * pData;
  printf ("Amount of numbers to be entered: ");
  scanf ("%d",&i);
  pData = (int*) calloc (i,sizeof(int));
  if (pData==NULL) exit (1);
  for (n=0;n<i;n++)
  {
    printf ("Enter number #%d: ",n+1);
    scanf ("%d",&pData[n]);
  }
  printf ("You have entered: ");
  for (n=0;n<i;n++) printf ("%d ",pData[n]);
  free (pData);
  return 0;
}
```

---

### `div`

```c
div_t div (int numer, int denom);
```

**功能**　整数除法

> Integral division

**说明**　返回由 numer 除以 denom 的商和余数构成的结构，该结构类型为 div_t、ldiv_t 或 lldiv_t，包含两个成员：quot 和 rem。

> Returns the integral quotient and remainder of the division of numer by denom ( numer/denom ) as a structure of type div_t, ldiv_t or lldiv_t, which has two members: quot and rem.

**参数**　分子 : 分子 分母 : 分母

> numer : Numerator. denom : Denominator.

**返回**　结果以值的形式返回在一个由定义的结构中，该结构有两个成员。对于，这些成员可以是任意顺序：

> The result is returned by value in a structure defined in , which has two members. For , these are, in either order:

**示例**

```c
/* div example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* div, div_t */

int main ()
{
  div_t divresult;
  divresult = div (38,5);
  printf ("38 div 5 => %d, remainder %d.\n", divresult.quot, divresult.rem);
  return 0;
}
```

---

### `exit`

```c
void exit (int status);
```

**功能**　终止调用进程

> Terminate calling process

**说明**　正常终止进程，执行终止程序的常规清理。正常的程序终止按以下顺序进行（相同顺序）：仅C++11中，当前线程具有线程存储持续时间的对象被销毁；具有静态存储持续时间的对象被销毁（C++），并调用atexit注册的函数；所有使用`<cstdio>`中函数打开的C流（如果缓冲，则刷新后关闭），以及由tmpfile创建的所有文件都被删除。控制权返回给宿主环境。注意，具有自动存储持续时间的对象不会通过调用exit进行销毁（C++）。如果status为零或EXIT_SUCCESS，则返回成功的终止状态到宿主环境；如果status为EXIT_FAILURE，则返回不成功的终止状态到宿主环境。否则，返回的状态取决于系统和库的实现。对于一个类似的函数，它不执行上述描述的清理，请参见quick_exit。

> Terminates the process normally, performing the regular cleanup for terminating programs. Normal program termination performs the following (in the same order): Objects associated with the current thread with thread storage duration are destroyed (C++11 only). Objects with static storage duration are destroyed (C++) and functions registered with atexit are called. All C streams (open with functions in `<cstdio>`) are closed (and flushed, if buffered), and all files created with tmpfile are removed. Control is returned to the host environment. Note that objects with automatic storage are not destroyed by calling exit (C++). If status is zero or EXIT_SUCCESS, a successful termination status is returned to the host environment. If status is EXIT_FAILURE, an unsuccessful termination status is returned to the host environment. Otherwise, the status returned depends on the system and library implementation. For a similar function that does not perform the cleanup described above, see quick_exit.

**参数**　状态码：Status code。如果为0或EXIT_SUCCESS，则表示成功；如果为EXIT_FAILURE，则表示失败。

> status : Status code. If this is 0 or EXIT_SUCCESS, it indicates success. If it is EXIT_FAILURE, it indicates failure.

**返回**　函数从不返回。

> none (the function never returns).

**示例**

```c
/* exit example */
#include <stdio.h>      /* printf, fopen */
#include <stdlib.h>     /* exit, EXIT_FAILURE */

int main ()
{
  FILE * pFile;
  pFile = fopen ("myfile.txt","r");
  if (pFile==NULL)
  {
    printf ("Error opening file");
    exit (EXIT_FAILURE);
  }
  else
  {
    /* file operations here */
  }
  return 0;
}
```

---

### `free`

```c
void free (void* ptr);
```

**功能**　释放内存块

> Deallocate memory block

**说明**　之前通过调用 malloc、calloc 或 realloc 分配的内存块被释放，使其再次可供进一步分配使用。如果 ptr 不指向上述函数分配的内存块，则会导致未定义行为。如果 ptr 是空指针，则该函数不做任何操作。请注意，此函数不会改变 ptr 的值本身，因此它仍然指向同一个（现在无效）位置。

> A block of memory previously allocated by a call to malloc, calloc or realloc is deallocated, making it available again for further allocations. If ptr does not point to a block of memory allocated with the above functions, it causes undefined behavior. If ptr is a null pointer, the function does nothing. Notice that this function does not change the value of ptr itself, hence it still points to the same (now invalid) location.

**参数**　ptr : 指向之前使用 malloc、calloc 或 realloc 分配的内存块。

> ptr : Pointer to a memory block previously allocated with malloc, calloc or realloc.

**返回**　无

> none

**示例**

```c
/* free example */
#include <stdlib.h>     /* malloc, calloc, realloc, free */

int main ()
{
  int * buffer1, * buffer2, * buffer3;
  buffer1 = (int*) malloc (100*sizeof(int));
  buffer2 = (int*) calloc (100,sizeof(int));
  buffer3 = (int*) realloc (buffer2,500*sizeof(int));
  free (buffer1);
  free (buffer3);
  return 0;
}
```

---

### `getenv`

```c
char* getenv (const char* name);
```

**功能**　获取环境字符串

> Get environment string

**说明**　获取一个包含指定环境变量值的C字符串。如果请求的变量不在环境列表中，函数将返回空指针。由该函数返回的指针指向一个内部内存块，其内容或有效性可能在后续调用getenv时改变（但不会在其他库函数中改变）。程序不应修改由该函数返回指针所指向的字符串。某些系统和库实现可能允许使用特定函数（如putenv、setenv等）更改环境变量，但此类功能不具备移植性。

> Retrieves a C-string containing the value of the environment variable whose name is specified as argument. If the requested variable is not part of the environment list, the function returns a null pointer. The pointer returned points to an internal memory block, whose content or validity may be altered by further calls to getenv (but not by other library functions). The string pointed by the pointer returned by this function shall not be modified by the program. Some systems and library implementations may allow to change environmental variables with specific functions (putenv, setenv...), but such functionality is non-portable.

**参数**　名称：包含所需变量名称的C字符串。根据平台不同，这个字符串可能是区分大小写的，也可能是不区分大小写的。

> name : C-string containing the name of the requested variable. Depending on the platform, this may either be case sensitive or not.

**返回**　一个包含请求的环境变量值的C字符串，或者如果不存在这样的环境变量则为NULL。

> A C-string with the value of the requested environment variable, or a if such environment variable does not exist.

**示例**

```c
/* getenv example: getting path */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* getenv */

int main ()
{
  char* pPath;
  pPath = getenv ("PATH");
  if (pPath!=NULL)
    printf ("The current path is: %s",pPath);
  return 0;
}
```

---

### `itoa`

```c
char * itoa ( int value, char * str, int base );
```

**功能**　将整数转换为字符串（非标准函数）

> Convert integer to string (non-standard function)

**说明**　将整数值转换为以空字符结尾的字符串，并使用指定的基数存储结果。如果基数为10且值为负数，则生成的字符串前会有一个减号(-)。对于其他任何基数，值始终被视为无符号数。str 应该是一个足够长的数组，以容纳任何可能的值：对于 radix=2，即在16位平台上为17字节，在32位平台上为33字节。

> Converts an integer value to a null-terminated string using the specified base and stores the result in the array given by str parameter. If base is 10 and value is negative, the resulting string is preceded with a minus sign (-). With any other base, value is always considered unsigned. str should be an array long enough to contain any possible value: (sizeof(int)*8+1) for radix=2, i.e. 17 bytes in 16-bits platforms and 33 in 32-bits platforms.

**参数**　值 : 要转换为字符串的值。 str : 存储结果字符串（以空字符结尾）的内存数组。 base : 用于表示字符串形式的数值基数，范围在2到36之间，其中10表示十进制，16表示十六进制，8表示八进制，2表示二进制。

> value : Value to be converted to a string. str : Array in memory where to store the resulting null-terminated string. base : Numerical base used to represent the value as a string, between 2 and 36, where 10 means decimal base, 16 hexadecimal, 8 octal, and 2 binary.

**返回**　指向结果的以空字符结尾的字符串的指针，与参数相同。

> A pointer to the resulting null-terminated string, same as parameter .

**示例**

```c
/* itoa example */
#include <stdio.h>
#include <stdlib.h>

int main ()
{
  int i;
  char buffer [33];
  printf ("Enter a number: ");
  scanf ("%d",&i);
  itoa (i,buffer,10);
  printf ("decimal: %s\n",buffer);
  itoa (i,buffer,16);
  printf ("hexadecimal: %s\n",buffer);
  itoa (i,buffer,2);
  printf ("binary: %s\n",buffer);
  return 0;
}
```

---

### `labs`

```c
long int labs (long int n);
```

**功能**　绝对值

> Absolute value

**说明**　返回参数 n 的绝对值（abs(n)）。这是 abs 函数的 long int 版本。

> Returns the absolute value of parameter n ( /n/ ). This is the long int version of abs.

**参数**　n：整数值。

> n : Integral value.

**返回**　绝对值。

> The absolute value of .

**示例**

```c
/* labs example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* labs */

int main ()
{
  long int n,m;
  n=labs(65537L);
  m=labs(-100000L);
  printf ("n=%ld\n",n);
  printf ("m=%ld\n",m);
  return 0;
}
```

---

### `ldiv`

```c
ldiv_t ldiv (long int numer, long int denom);
```

**功能**　整数除法

> Integral division

**说明**　返回由 numer 除以 denom 的商和余数构成的结构体 ldiv_t，该结构体包含两个成员：quot 和 rem。

> Returns the integral quotient and remainder of the division of numer by denom ( numer/denom ) as a structure of type ldiv_t, which has two members: quot and rem.

**参数**　分子 : 分子 分母 : 分母

> numer : Numerator. denom : Denominator.

**返回**　结果以值的形式返回在一个结构中，该结构有两个成员（顺序不限）：

> The result is returned by value in a structure, which has two members (in either order):

**示例**

```c
/* ldiv example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* ldiv, ldiv_t */

int main ()
{
  ldiv_t ldivresult;
  ldivresult = ldiv (1000000L,132L);
  printf ("1000000 div 132 => %ld, remainder %ld.\n", ldivresult.quot, ldivresult.rem);
  return 0;
}
```

---

### `llabs`

```c
long long int llabs (long long int n);
```

**功能**　绝对值

> Absolute value

**说明**　返回参数 n 的绝对值（/n/）。这是 abs 函数的 long long int 版本。

> Returns the absolute value of parameter n ( /n/ ). This is the long long int version of abs.

**参数**　n：整数值。

> n : Integral value.

**返回**　绝对值。

> The absolute value of .

**示例**

```c
/* llabs example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* llabs */

int main ()
{
  long long int n,m;
  n=llabs(31558149LL);
  m=llabs(-100000000LL);
  printf ("n=%lld\n",n);
  printf ("m=%lld\n",m);
  return 0;
}
```

---

### `lldiv`

```c
lldiv_t lldiv (long long int numer, long long int denom);
```

**功能**　整数除法

> Integral division

**说明**　返回由 numer 除以 denom 的商和余数构成的结构体 lldiv_t，该结构体有两个成员：quot 和 rem。

> Returns the integral quotient and remainder of the division of numer by denom ( numer/denom ) as a structure of type lldiv_t, which has two members: quot and rem.

**参数**　分子 : 分子 分母 : 分母

> numer : Numerator. denom : Denominator.

**返回**　结果以值的形式返回在一个结构中，该结构有两个成员（顺序不限）：

> The result is returned by value in a structure, which has two members (in either order):

**示例**

```c
/* lldiv example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* lldiv, lldiv_t */

int main ()
{
  lldiv_t res;
  res = lldiv (31558149LL,3600LL);
  printf ("Earth orbit: %lld hours and %lld seconds.\n", res.quot, res.rem);
  return 0;
}
```

---

### `malloc`

```c
void* malloc (size_t size);
```

**功能**　分配内存块

> Allocate memory block

**说明**　分配大小为 size 字节的内存块，并返回指向该块起始位置的指针。新分配的内存块的内容未初始化，保持不确定的值。如果 size 为零，返回值取决于特定库的实现（可能是空指针，也可能是其他值），但不应解引用返回的指针。

> Allocates a block of size bytes of memory, returning a pointer to the beginning of the block. The content of the newly allocated block of memory is not initialized, remaining with indeterminate values. If size is zero, the return value depends on the particular library implementation (it may or may not be a null pointer), but the returned pointer shall not be dereferenced.

**参数**　大小：内存块的大小，以字节为单位。size_t 是一个无符号整数类型。

> size : Size of the memory block, in bytes. size_t is an unsigned integral type.

**返回**　函数成功时返回指向由函数分配的内存块的指针。该指针的类型总是 ，可以将其转换为所需的数据指针类型以进行解引用。如果函数未能分配请求的内存块，则返回空指针。

> On success, a pointer to the memory block allocated by the function. The type of this pointer is always , which can be cast to the desired type of data pointer in order to be dereferenceable. If the function failed to allocate the requested block of memory, a is returned.

**示例**

```c
/* malloc example: random string generator*/
#include <stdio.h>      /* printf, scanf, NULL */
#include <stdlib.h>     /* malloc, free, rand */

int main ()
{
  int i,n;
  char * buffer;

  printf ("How long do you want the string? ");
  scanf ("%d", &i);

  buffer = (char*) malloc (i+1);
  if (buffer==NULL) exit (1);

  for (n=0; n<i; n++)
    buffer[n]=rand()%26+'a';
  buffer[i]='\0';

  printf ("Random string: %s\n",buffer);
  free (buffer);

  return 0;
}
```

---

### `mblen`

```c
int mblen (const char* pmb, size_t max);
```

**功能**　获取多字节字符的长度

> Get length of multibyte character

**说明**　返回由pmb指向的多字节字符的长度，最多检查max个字节。mblen有自己的内部移位状态，仅在调用此函数时才根据需要进行修改。将空指针作为pmb传递给该函数会重置状态（并返回多字节字符是否依赖于状态）。此函数的行为取决于所选C区域设置的LC_CTYPE类别。

> Returns the size of the multibyte character pointed by pmb, examining at most max bytes. mblen has its own internal shift state, which is altered as necessary only by calls to this function. A call to the function with a null pointer as pmb resets the state (and returns whether multibyte characters are state-dependent). The behavior of this function depends on the LC_CTYPE category of the selected C locale.

**参数**　pmb：指向多字节字符的第一个字节的指针。 alternativelly，函数也可以用空指针调用，在这种情况下，函数会将其内部移位状态重置为初始值，并返回多字节字符是否使用状态相关的编码。 max：考虑 pmb 中多字节字符的最大字节数。无论如何，最多检查 MB_CUR_MAX 个字符。size_t 是一个无符号整数类型。

> pmb : Pointer to the first byte of a multibyte character. Alternativelly, the function may be called with a null pointer, in which case the function resets its internal shift state to the initial value and returns whether multibyte characters use a state-dependent encoding. max : Maximum number of bytes of pmb to consider for the multibyte character. No more than MB_CUR_MAX characters are examined in any case. size_t is an unsigned integral type.

**返回**　如果传入的参数不是一个指针，则返回由该指针指向的字符字节长度，当该字符形成有效的多字节字符且不是空字符时。如果是空字符，则函数返回零。如果该字符和后续字符不能形成有效的多字节字符，则返回特定值。如果传入的参数是一个指针，函数在多字节字符编码依赖状态时返回非零值，否则返回零。

> If the argument passed as is not a , the size in bytes of the character pointed by is returned when it forms a valid multibyte character and is not the . If it is the , the function returns zero, and in the case they do not form a valid multibyte character, is returned. If the argument passed as is a , the function returns a nonzero value if multibyte character encodings are state-dependent, and zero otherwise.

**示例**

```c
/* mblen example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* mblen, mbtowc, wchar_t(C) */

void printbuffer (const char* pt, size_t max)
{
  int length;
  wchar_t dest;

  mblen (NULL, 0);         /* reset mblen */
  mbtowc (NULL, NULL, 0);  /* reset mbtowc */

  while (max>0) {
    length = mblen (pt, max);
    if (length<1) break;
    mbtowc(&dest,pt,length);
    printf ("[%lc]",dest);
    pt+=length; max-=length;
  }
}

int main()
{
  const char str [] = "test string";

  printbuffer (str,sizeof(str));

  return 0;
}
```

---

### `mbstowcs`

```c
size_t mbstowcs (wchar_t* dest, const char* src, size_t max);
```

**功能**　将多字节字符串转换为宽字符字符串

> Convert multibyte string to wide-character string

**说明**　将由src指向的多字节序列转换为等效的宽字符序列（存储在由dest指向的数组中），直到翻译了max个宽字符或遇到多字节序列src中的空字符（该空字符也被翻译并存储，但不计入函数返回的长度）。如果成功翻译了max个字符，存储在dest中的字符串不会以空字符结尾。此函数的行为取决于所选C区域设置的LC_CTYPE类别。

> Translates the multibyte sequence pointed by src to the equivalent sequence of wide-characters (which is stored in the array pointed by dest), up until either max wide characters have been translated or until a null character is encountered in the multibyte sequence src (which is also translated and stored, but not counted in the length returned by the function). If max characters are successfully translated, the resulting string stored in dest is not null-terminated. The behavior of this function depends on the LC_CTYPE category of the selected C locale.

**参数**　dest : 指向足够容纳结果序列的 wchar_t 元素数组（最多 max 个宽字符）。 src : 包含要解释的多字节字符的 C 字符串。该多字节序列应以初始转换状态开始。 max : 写入 dest 的 wchar_t 字符的最大数量。size_t 是无符号整数类型。

> dest : Pointer to an array of wchar_t elements long enough to contain the resulting sequence (at most, max wide characters). src : C-string with the multibyte characters to be interpreted. The multibyte sequence shall begin in the initial shift state. max : Maximum number of wchar_t characters to write to dest. size_t is an unsigned integral type.

**返回**　写入的宽字符数量，不包括最终的空字符。如果遇到无效的多字节字符，则返回值为。注意，是一个无符号整数类型，因此所有可能返回的值都不小于零。

> The number of wide characters written to , not including the eventual . If an invalid multibyte character is encountered, a value of is returned. Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

*（原站未提供示例）*

---

### `mbtowc`

```c
int mbtowc (wchar_t* pwc, const char* pmb, size_t max);
```

**功能**　将多字节序列转换为宽字符

> Convert multibyte sequence to wide character

**说明**　指针pmb所指向的多字节字符被转换为wchar_t类型并存储在pwc所指向的位置。该函数返回多字节字符的字节数。mbtowc有自己的内部转换状态，仅在此函数调用时更改。当pmb为null指针时，该函数重置状态（并返回多字节字符是否依赖于状态）。此函数的行为取决于所选C区域设置中的LC_CTYPE类别。

> The multibyte character pointed by pmb is converted to a value of type wchar_t and stored at the location pointed by pwc. The function returns the length in bytes of the multibyte character. mbtowc has its own internal shift state, which is altered as necessary only by calls to this function. A call to the function with a null pointer as pmb resets the state (and returns whether multibyte characters are state-dependent). The behavior of this function depends on the LC_CTYPE category of the selected C locale.

**参数**　pwc: 指向类型为 wchar_t 的对象的指针。 alternativelly，此参数可以是空指针，在这种情况下，函数不会存储 wchar_t 转换，但仍然返回多字节字符的字节数。 pmb: 指向多字节字符第一个字节的指针。 alternativelly，此参数可以是空指针，在这种情况下，函数将其内部移位状态重置为初始值，并返回多字节字符是否具有状态相关的编码。 max: 考虑 pmb 的最大字节数。无论如何，最多检查 MB_CUR_MAX 个字符。 size_t 是无符号整数类型。

> pwc : Pointer to an object of type wchar_t. Alternativelly, this argument can be a null pointer, in which case the function does not store the wchar_t translation, but still returns the length in bytes of the multibyte character. pmb : Pointer to the first byte of a multibyte character. Alternativelly, this argument can be a null pointer, in which case the function resets its internal shift state to the initial value and returns whether multibyte characters have a state-dependent encoding. max : Maximum number of bytes of pmb to consider for the multibyte character. No more than MB_CUR_MAX characters are examined in any case. size_t is an unsigned integral type.

**返回**　如果传入的参数不是一个宽字符，而是由指针指向的多字节字符形成有效多字节字符时返回其字节数，并且该多字节字符不是结束符。如果是结束符，则函数返回零；如果该多字节字符序列不形成有效多字节字符，则返回特定值。如果传入的参数是一个结束符，函数返回非零值表示多字节字符编码依赖状态，否则返回零。

> If the argument passed as is not a , the size in bytes of the multibyte character pointed by is returned when it forms a valid multibyte character and is not the . If it is the , the function returns zero, and in the case they do not form a valid multibyte character, is returned. If the argument passed as is a , the function returns a nonzero value if multibyte character encodings are state-dependent, and zero otherwise.

**示例**

```c
/* mbtowc example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* mbtowc, wchar_t(C) */

void printbuffer (const char* pt, size_t max)
{
  int length;
  wchar_t dest;

  mbtowc (NULL, NULL, 0);  /* reset mbtowc */

  while (max>0) {
    length = mbtowc(&dest,pt,max);
    if (length<1) break;
    printf ("[%lc]",dest);
    pt+=length; max-=length;
  }
}

int main()
{
  const char str [] = "mbtowc example";

  printbuffer (str,sizeof(str));

  return 0;
}
```

---

### `qsort`

```c
void qsort (void* base, size_t num, size_t size, int (*compar)(const void*,const void*));
```

**功能**　对数组元素进行排序

> Sort elements of array

**说明**　此函数按指定的 compar 函数确定的顺序对由 base 指向的数组中的 num 个元素进行排序，每个元素大小为 size 字节。该排序算法通过调用 compar 函数来比较每对元素。此函数不返回任何值，而是修改由 base 指向的数组的内容，重新排列其元素。等价元素的顺序是未定义的。

> Sorts the num elements of the array pointed to by base, each element size bytes long, using the compar function to determine the order. The sorting algorithm used by this function compares pairs of elements by calling the specified compar function with pointers to them as argument. The function does not return any value, but modifies the content of the array pointed to by base reordering its elements as defined by compar. The order of equivalent elements is undefined.

**参数**　base: 指向要排序数组的第一个对象的指针，转换为 void* 类型。 num: 指针 base 所指向数组中的元素个数。size_t 是无符号整数类型。 size: 数组中每个元素的字节大小。size_t 是无符号整数类型。 compar: 指向一个比较两个元素的函数的指针。qsort 会反复调用此函数来比较两个元素。该函数应遵循以下原型：1 int compar (const void* p1, const void* p2); 接受两个指针作为参数（均转换为 const void*）。该函数通过返回（以稳定和传递的方式）定义元素的顺序：返回值意义 <0 指针 p1 所指向的元素在指针 p2 所指向的元素之前 0 指针 p1 所指向的元素与指针 p2 所指向的元素等价 >0 指针 p1 所指向的元素在指针 p2 所指向的元素之后 对于可以使用常规关系运算符进行比较的类型，一个通用的 compar 函数可能如下所示：123456 int compareMyType (const void * a, const void * b) { if ( *(MyType*)a < *(MyType*)b ) return -1; if ( *(MyType*)a == *(MyType*)b ) return 0; if ( *(MyType*)a > *(MyType*)b ) return 1; }

> base : Pointer to the first object of the array to be sorted, converted to a void*. num : Number of elements in the array pointed to by base. size_t is an unsigned integral type. size : Size in bytes of each element in the array. size_t is an unsigned integral type. compar : Pointer to a function that compares two elements. This function is called repeatedly by qsort to compare two elements. It shall follow the following prototype: 1 int compar (const void* p1, const void* p2); Taking two pointers as arguments (both converted to const void*). The function defines the order of the elements by returning (in a stable and transitive manner): return valuemeaning <0The element pointed to by p1 goes before the element pointed to by p2 0The element pointed to by p1 is equivalent to the element pointed to by p2 >0The element pointed to by p1 goes after the element pointed to by p2 For types that can be compared using regular relational operators, a general compar function may look like: 123456 int compareMyType (const void * a, const void * b) { if ( *(MyType*)a < *(MyType*)b ) return -1; if ( *(MyType*)a == *(MyType*)b ) return 0; if ( *(MyType*)a > *(MyType*)b ) return 1; }

**返回**　无

> none

**示例**

```c
/* qsort example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* qsort */

int values[] = { 40, 10, 100, 90, 20, 25 };

int compare (const void * a, const void * b)
{
  return ( *(int*)a - *(int*)b );
}

int main ()
{
  int n;
  qsort (values, 6, sizeof(int), compare);
  for (n=0; n<6; n++)
     printf ("%d ",values[n]);
  return 0;
}
```

---

### `quick_exit`

```c
_Noreturn void quick_exit (int status);
```

**功能**　快速终止调用进程

> Terminate calling process quick

**说明**　通过调用 at_quick_exit 注册的所有函数后，将控制权返回到宿主环境，从而正常终止进程：不执行任何额外的清理任务，不会调用任何对象析构函数。虽然 C 流是否关闭并刷新，以及 tmpfile 打开的文件是否被移除取决于特定的系统或库实现。如果 status 为零或 EXIT_SUCCESS，则将成功终止状态返回给宿主环境；如果 status 为 EXIT_FAILURE，则将失败终止状态返回给宿主环境。否则，返回的状态取决于系统的实现和库。如果程序同时调用 exit 和 quick_exit，或者多次调用 quick_exit，则会导致未定义行为。

> Terminates the process normally by returning control to the host environment after calling all functions registered using at_quick_exit. No additional cleanup tasks are performed: No object destructors are called. Although whether C streams are closed and/or flushed, and files open with tmpfile are removed depends on the particular system or library implementation. If status is zero or EXIT_SUCCESS, a successful termination status is returned to the host environment. If status is EXIT_FAILURE, an unsuccessful termination status is returned to the host environment. Otherwise, the status returned depends on the system and library implementation. If a program calls both exit and quick_exit, or quick_exit more than once, it causes undefined behavior.

**参数**　状态码：Status code。如果为0或EXIT_SUCCESS，则表示成功；如果为EXIT_FAILURE，则表示失败。

> status : Status code. If this is 0 or EXIT_SUCCESS, it indicates success. If it is EXIT_FAILURE, it indicates failure.

**返回**　函数从不返回。

> none (the function never returns).

**示例**

```c
/* quick_exit example */
#include <stdio.h>      /* puts */
#include <stdlib.h>     /* at_quick_exit, quick_exit, EXIT_SUCCESS */

void fnQExit (void)
{
  puts ("Quick exit function.");
}

int main ()
{
  at_quick_exit (fnQExit);
  puts ("Main function: Beginning");
  quick_exit (EXIT_SUCCESS);
  puts ("Main function: End");  // never executed
  return 0;
}
```

---

### `rand`

```c
int rand (void);
```

**功能**　生成随机数

> Generate random number

**说明**　返回一个伪随机整数，范围在0到RAND_MAX之间。每次调用该函数时，它会生成一系列看似不相关的数字。这个序列由种子值初始化，应该使用srand函数将其设置为某个独特的值。RAND_MAX是一个在`<cstdlib>`中定义的常量。生成限定范围内简单的伪随机数的一种典型方法是取rand()返回值的模运算，并加上范围的初始值：例如： ``` v1 = rand() % 100; // v1 在范围 0 到 99 v2 = rand() % 100 + 1; // v2 在范围 1 到 100 v3 = rand() % 30 + 1985; // v3 在范围 1985-2014 ``` 不过需要注意的是，这种模运算不会生成在范围内均匀分布的随机数（因为在大多数情况下，此操作会使较低的数字稍微更有可能出现）。C++ 支持生成随机和伪随机数的强大工具（参见`<random>`以获取更多信息）。

> Returns a pseudo-random integral number in the range between 0 and RAND_MAX. This number is generated by an algorithm that returns a sequence of apparently non-related numbers each time it is called. This algorithm uses a seed to generate the series, which should be initialized to some distinctive value using function srand. RAND_MAX is a constant defined in `<cstdlib>`. A typical way to generate trivial pseudo-random numbers in a determined range using rand is to use the modulo of the returned value by the range span and add the initial value of the range: 123 v1 = rand() % 100; // v1 in the range 0 to 99 v2 = rand() % 100 + 1; // v2 in the range 1 to 100 v3 = rand() % 30 + 1985; // v3 in the range 1985-2014 Notice though that this modulo operation does not generate uniformly distributed random numbers in the span (since in most cases this operation makes lower numbers slightly more likely). C++ supports a wide range of powerful tools to generate random and pseudo-random numbers (see `<random>` for more info).

**返回**　一个介于0和之间的整数值

> An integer value between 0 and .

**示例**

```c
/* rand example: guess the number */
#include <stdio.h>      /* printf, scanf, puts, NULL */
#include <stdlib.h>     /* srand, rand */
#include <time.h>       /* time */

int main ()
{
  int iSecret, iGuess;

  /* initialize random seed: */
  srand (time(NULL));

  /* generate secret number between 1 and 10: */
  iSecret = rand() % 10 + 1;

  do {
    printf ("Guess the number (1 to 10): ");
    scanf ("%d",&iGuess);
    if (iSecret<iGuess) puts ("The secret number is lower");
    else if (iSecret>iGuess) puts ("The secret number is higher");
  } while (iSecret!=iGuess);

  puts ("Congratulations!");
  return 0;
}
```

---

### `realloc`

```c
void* realloc (void* ptr, size_t size);
```

**功能**　重新分配内存块

> Reallocate memory block

**说明**　改变由指针 ptr 指向的内存块的大小。该函数可能会将内存块移动到新的位置（新位置的地址由函数返回）。直到新旧大小的较小值，内存块的内容会被保留，即使它被移动到了新的位置。如果新大小更大，新分配部分的值是不确定的。如果 ptr 是空指针，则该函数的行为类似于 malloc，分配 size 个字节的新块并返回其起始地址。否则，如果 size 为零，则会释放 ptr 指向的内存，返回空指针。如果 size 为零，返回值取决于特定库的实现：它可能是空指针或某些不应被解引用的其他位置。如果函数未能分配请求的内存块，将返回空指针，并且由参数 ptr 指向的内存块不会被释放（仍然有效，内容不变）。

> Changes the size of the memory block pointed to by ptr. The function may move the memory block to a new location (whose address is returned by the function). The content of the memory block is preserved up to the lesser of the new and old sizes, even if the block is moved to a new location. If the new size is larger, the value of the newly allocated portion is indeterminate. In case that ptr is a null pointer, the function behaves like malloc, assigning a new block of size bytes and returning a pointer to its beginning. Otherwise, if size is zero, the memory previously allocated at ptr is deallocated as if a call to free was made, and a null pointer is returned. If size is zero, the return value depends on the particular library implementation: it may either be a null pointer or some other location that shall not be dereferenced. If the function fails to allocate the requested block of memory, a null pointer is returned, and the memory block pointed to by argument ptr is not deallocated (it is still valid, and with its contents unchanged).

**参数**　ptr : 指向之前使用 malloc、calloc 或 realloc 分配的内存块。也可以是空指针，在这种情况下会分配一个新的内存块（相当于调用了 malloc）。 size : 内存块的新大小，以字节为单位。size_t 是无符号整数类型。

> ptr : Pointer to a memory block previously allocated with malloc, calloc or realloc. Alternatively, this can be a null pointer, in which case a new block is allocated (as if malloc was called). size : New size for the memory block, in bytes. size_t is an unsigned integral type.

**返回**　指向重新分配的内存块的指针，该指针可能是原来的地址或新的地址。该指针的类型是 ，可以将其转换为所需的数据指针类型以进行解引用。

> A pointer to the reallocated memory block, which may be either the same as or a new location. The type of this pointer is , which can be cast to the desired type of data pointer in order to be dereferenceable.

**示例**

```c
/* realloc example: rememb-o-matic */
#include <stdio.h>      /* printf, scanf, puts */
#include <stdlib.h>     /* realloc, free, exit, NULL */

int main ()
{
  int input,n;
  int count = 0;
  int* numbers = NULL;
  int* more_numbers = NULL;

  do {
     printf ("Enter an integer value (0 to end): ");
     scanf ("%d", &input);
     count++;

     more_numbers = (int*) realloc (numbers, count * sizeof(int));

     if (more_numbers!=NULL) {
       numbers=more_numbers;
       numbers[count-1]=input;
     }
     else {
       free (numbers);
       puts ("Error (re)allocating memory");
       exit (1);
     }
  } while (input!=0);

  printf ("Numbers entered: ");
  for (n=0;n<count;n++) printf ("%d ",numbers[n]);
  free (numbers);

  return 0;
}
```

---

### `srand`

```c
void srand (unsigned int seed);
```

**功能**　初始化随机数生成器

> Initialize random number generator

**说明**　伪随机数生成器使用传递的种子参数进行初始化。每次调用`srand`时，使用不同的种子值，伪随机数生成器在后续调用`rand`时可以预期生成不同的结果序列。两次使用相同的种子值初始化将生成相同的后续调用`rand`的结果序列。如果将种子设置为1，生成器将重新初始化为其初始值，并产生之前任何调用`rand`或`srand`的相同值。为了生成类似随机数，通常将`srand`初始化为某个运行时特有的值，例如函数`time`（在头文件``<ctime>``中声明）返回的值。这足以满足大多数简单的随机化需求。

> The pseudo-random number generator is initialized using the argument passed as seed. For every different seed value used in a call to srand, the pseudo-random number generator can be expected to generate a different succession of results in the subsequent calls to rand. Two different initializations with the same seed will generate the same succession of results in subsequent calls to rand. If seed is set to 1, the generator is reinitialized to its initial value and produces the same values as before any call to rand or srand. In order to generate random-like numbers, srand is usually initialized to some distinctive runtime value, like the value returned by function time (declared in header `<ctime>`). This is distinctive enough for most trivial randomization needs.

**参数**　seed : 用于伪随机数生成算法的种子整数值。

> seed : An integer value to be used as seed by the pseudo-random number generator algorithm.

**返回**　无

> none

**示例**

```c
/* srand example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* srand, rand */
#include <time.h>       /* time */

int main ()
{
  printf ("First number: %d\n", rand()%100);
  srand (time(NULL));
  printf ("Random number: %d\n", rand()%100);
  srand (1);
  printf ("Again the first number: %d\n", rand()%100);

  return 0;
}
```

---

### `strtod`

```c
double strtod (const char* str, char** endptr);
```

**功能**　将字符串转换为双精度浮点数

> Convert string to double

**说明**　将C字符串str的内容解释为浮点数（根据当前区域设置），并返回其值作为double。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。该函数首先跳过足够的空白字符，直到找到第一个非空白字符。然后，从这个字符开始，尽可能多地取符合浮点字面量语法（见下文）的字符，并将其解释为数值。将剩余字符串中最后一个有效字符之后的部分存储在endptr指向的对象中。使用"C"区域设置的strtod函数的有效浮点数形式由可选的正负号（+或-），后跟一串数字，可选地包含小数点字符（.），可选地后跟指数部分（e或E字符后跟可选的正负号和一串数字）组成。使用"C"区域设置的strtod函数的有效浮点数形式由可选的正负号（+或-），后跟以下之一： - 一串数字，可选地包含小数点字符（.），可选地后跟指数部分（e或E字符后跟可选的正负号和一串数字）。 - 0x或0X前缀，后跟一串十六进制数字（如isxdigit），可选地包含分隔整数和小数部分的小数点。可选地后跟2的幂指数（p或P字符后跟可选的正负号和一串十六进制数字）。 - INF或INFINITY（忽略大小写）。 - NAN或NANsequence（忽略大小写），其中sequence是一系列字符，每个字符都是字母数字字符（如isalnum）或下划线字符（_）。如果str中的第一个非空白字符序列不符合上述描述的有效浮点数格式，或者因为str为空或仅包含空白字符而不存在这样的序列，则不进行转换，函数返回零值。

> Parses the C-string str interpreting its content as a floating point number (according to the current locale) and returns its value as a double. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes as many characters as possible that are valid following a syntax resembling that of floating point literals (see below), and interprets them as a numerical value. A pointer to the rest of the string after the last valid character is stored in the object pointed by endptr. A valid floating point number for strtod using the "C" locale is formed by an optional sign character (+ or -), followed by a sequence of digits, optionally containing a decimal-point character (.), optionally followed by an exponent part (an e or E character followed by an optional sign and a sequence of digits). A valid floating point number for strtod using the "C" locale is formed by an optional sign character (+ or -), followed by one of: - A sequence of digits, optionally containing a decimal-point character (.), optionally followed by an exponent part (an e or E character followed by an optional sign and a sequence of digits). - A 0x or 0X prefix, then a sequence of hexadecimal digits (as in isxdigit) optionally containing a period which separates the whole and fractional number parts. Optionally followed by a power of 2 exponent (a p or P character followed by an optional sign and a sequence of hexadecimal digits). - INF or INFINITY (ignoring case). - NAN or NANsequence (ignoring case), where sequence is a sequence of characters, where each character is either an alphanumeric character (as in isalnum) or the underscore character (_). If the first sequence of non-whitespace characters in str does not form a valid floating-point number as just described, or if no such sequence exists because either str is empty or contains only whitespace characters, no conversion is performed and the function returns a zero value.

**参数**　str : 以浮点数表示开始的 C 字符串。 endptr : 函数将其值设置为 str 中数值部分之后的第一个字符的已分配 char* 类型对象的引用。此参数也可以是空指针，在这种情况下不会使用它。

> str : C-string beginning with the representation of a floating-point number. endptr : Reference to an already allocated object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的浮点数，类型为。若无法进行有效转换，则函数返回零。若正确值超出该类型可表示的范围，则返回正数或负数，并设置errno。

> On success, the function returns the converted floating point number as a value of type . If no valid conversion could be performed, the function returns zero ( ). If the correct value is out of the range of representable values for the type, a positive or negative is returned, and is set to .

**示例**

```c
/* strtod example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* strtod */

int main ()
{
  char szOrbits[] = "365.24 29.53";
  char* pEnd;
  double d1, d2;
  d1 = strtod (szOrbits, &pEnd);
  d2 = strtod (pEnd, NULL);
  printf ("The moon completes %.2f orbits per Earth year.\n", d1/d2);
  return 0;
}
```

---

### `strtof`

```c
float strtof (const char* str, char** endptr);
```

**功能**　将字符串转换为浮点数

> Convert string to float

**说明**　将C字符串str的内容解释为浮点数（根据当前区域设置），并返回其值作为float。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。函数首先跳过足够的空白字符，直到找到第一个非空白字符。然后，从这个字符开始，尽可能多地取符合浮点字面量语法的字符（见下文），并将其解释为数值。将str中最后一个有效字符之后的剩余字符串指针存储在endptr指向的对象中。使用“C”区域设置的strtof的有效浮点数由可选的正负号（+或-）后跟以下之一组成：一串数字，可选地包含小数点字符（.），可选地后跟指数部分（e或E字符后跟可选的正负号和一串数字）。0x或0X前缀，然后是一串十六进制数字（如isxdigit所示），可选地包含一个分隔整数部分和小数部分的小数点。可选地后跟2的幂指数（p或P字符后跟可选的正负号和一串十六进制数字）。INF或INFINITY（忽略大小写）。NAN或NANsequence（忽略大小写），其中sequence是一系列字符，每个字符都是字母数字字符（如isalnum所示）或下划线字符（_）。如果str中的第一个非空白字符序列不符合上述描述的有效浮点数格式，或者因为str为空或仅包含空白字符而不存在这样的序列，则不进行转换，函数返回0.0F。

> Parses the C-string str interpreting its content as a floating point number (according to the current locale) and returns its value as a float. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. The function first discards as many whitespace characters (as in isspace) as necessary until the first non-whitespace character is found. Then, starting from this character, takes as many characters as possible that are valid following a syntax resembling that of floating point literals (see below), and interprets them as a numerical value. A pointer to the rest of the string after the last valid character is stored in the object pointed by endptr. A valid floating point number for strtof using the "C" locale is formed by an optional sign character (+ or -), followed by one of: A sequence of digits, optionally containing a decimal-point character (.), optionally followed by an exponent part (an e or E character followed by an optional sign and a sequence of digits). A 0x or 0X prefix, then a sequence of hexadecimal digits (as in isxdigit) optionally containing a period which separates the whole and fractional number parts. Optionally followed by a power of 2 exponent (a p or P character followed by an optional sign and a sequence of hexadecimal digits). INF or INFINITY (ignoring case). NAN or NANsequence (ignoring case), where sequence is a sequence of characters, where each character is either an alphanumeric character (as in isalnum) or the underscore character (_). If the first sequence of non-whitespace characters in str does not form a valid floating-point number as just described, or if no such sequence exists because either str is empty or contains only whitespace characters, no conversion is performed and the function returns 0.0F.

**参数**　str : 以浮点数表示开始的 C 字符串。 endptr : 函数将其值设置为 str 中数值部分之后的第一个字符的已分配 char* 类型对象的引用。此参数也可以是空指针，在这种情况下不会使用它。

> str : C-string beginning with the representation of a floating-point number. endptr : Reference to an already allocated object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的浮点数，类型为。若无法进行有效转换，则返回零（）。若正确值超出该类型可表示的范围，则返回正数或负数，并设置errno。若正确值会导致下溢，则函数返回一个绝对值不大于最小归一化正数的值（某些库实现可能在此情况下也将errno设为）。

> On success, the function returns the converted floating point number as a value of type . If no valid conversion could be performed, the function returns zero ( ). If the correct value is out of the range of representable values for the type, a positive or negative is returned, and is set to . If the correct value would cause underflow, the function returns a value whose magnitude is no greater than the smallest normalized positive number (some library implementations may also set to in this case).

**示例**

```c
/* strtof example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* strtof */

int main ()
{
  char szOrbits[] = "686.97 365.24";
  char* pEnd;
  float f1, f2;
  f1 = strtof (szOrbits, &pEnd);
  f2 = strtof (pEnd, NULL);
  printf ("One martian year takes %.2f Earth years.\n", f1/f2);
  return 0;
}
```

---

### `strtol`

```c
long int strtol (const char* str, char** endptr, int base);
```

**功能**　将字符串转换为长整数

> Convert string to long integer

**说明**　将C字符串str的内容解释为指定基数的整数，并将其作为long int值返回。如果endptr不是空指针，函数还会将endptr设置为指向数字后的第一个字符。该函数首先跳过尽可能多的空白字符，直到找到第一个非空白字符。然后，从这个字符开始，根据base参数所依赖的语法，尽可能多地取有效字符，并将其解释为数值。最后，将str中整数表示法后第一个字符的指针存储在endptr所指向的对象中。如果base值为0，则预期的语法类似于整数常量，由以下部分组成：可选的符号字符（+或-）可选的前缀指示八进制或十六进制基数（"0"或"0x"/"0X"分别表示）如果未指定基数前缀，则为十进制数字序列；如果指定了特定的前缀，则为八进制或十六进制数字序列。如果base值在2到36之间，整数的预期格式是由指定基数所需的任何有效数字和/或字母组成（从'0'开始，直到'z'/'Z'表示基数36）。该序列可以可选地由符号（+或-）前缀，并且如果base为16，则可以有一个可选的"0x"或"0X"前缀。如果str中的第一个非空白字符序列不符合上述定义的有效整数格式，或者因为str为空或仅包含空白字符而不存在这样的序列，则不进行转换。对于除"C"区域设置外的其他区域设置，可能接受附加的主题序列形式。

> Parses the C-string str interpreting its content as an integral number of the specified base, which is returned as a long int value. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. The function first discards as many whitespace characters as necessary until the first non-whitespace character is found. Then, starting from this character, takes as many characters as possible that are valid following a syntax that depends on the base parameter, and interprets them as a numerical value. Finally, a pointer to the first character following the integer representation in str is stored in the object pointed by endptr. If the value of base is zero, the syntax expected is similar to that of integer constants, which is formed by a succession of: An optional sign character (+ or -) An optional prefix indicating octal or hexadecimal base ("0" or "0x"/"0X" respectively) A sequence of decimal digits (if no base prefix was specified) or either octal or hexadecimal digits if a specific prefix is present If the base value is between 2 and 36, the format expected for the integral number is a succession of any of the valid digits and/or letters needed to represent integers of the specified radix (starting from '0' and up to 'z'/'Z' for radix 36). The sequence may optionally be preceded by a sign (either + or -) and, if base is 16, an optional "0x" or "0X" prefix. If the first sequence of non-whitespace characters in str is not a valid integral number as defined above, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed. For locales other than the "C" locale, additional subject sequence forms may be accepted.

**参数**　str : 以整数表示开始的 C 字符串。 endptr : 指向类型为 char* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。 base : 数制（基数），决定了有效字符及其解释。如果为 0，则根据序列中的格式确定使用的数制（参见上述内容）。

> str : C-string beginning with the representation of an integral number. endptr : Reference to an object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used. base : Numerical base (radix) that determines the valid characters and their interpretation. If this is 0, the base used is determined by the format in the sequence (see above).

**返回**　函数成功时返回转换后的整数。若无法进行有效转换，则返回零值（）。若读取的值超出了可表示值的范围，则函数返回或（定义在中），并设置为。

> On success, the function returns the converted integral number as a value. If no valid conversion could be performed, a zero value is returned ( ). If the value read is out of the range of representable values by a , the function returns or (defined in ), and is set to .

**示例**

```c
/* strtol example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* strtol */

int main ()
{
  char szNumbers[] = "2001 60c0c0 -1101110100110100100000 0x6fffff";
  char * pEnd;
  long int li1, li2, li3, li4;
  li1 = strtol (szNumbers,&pEnd,10);
  li2 = strtol (pEnd,&pEnd,16);
  li3 = strtol (pEnd,&pEnd,2);
  li4 = strtol (pEnd,NULL,0);
  printf ("The decimal equivalents are: %ld, %ld, %ld and %ld.\n", li1, li2, li3, li4);
  return 0;
}
```

---

### `strtold`

```c
long double strtold (const char* str, char** endptr);
```

**功能**　将字符串转换为长双精度浮点数

> Convert string to long double

**说明**　将C字符串str的内容解释为浮点数（根据当前区域设置），并以long double类型返回其值。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。此函数的操作方式类似于strtod来解释字符串，但生成的是long double类型的数值（有关解释过程的详细信息，请参见strtod）。

> Parses the C string str interpreting its content as a floating point number (according to the current locale) and returns its value as a long double. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This function operates like strtod to interpret the string, but produces numbers of type long double (see strtod for details on the interpretation process).

**参数**　str : 以浮点数表示开始的 C 字符串。 endptr : 函数将其值设置为 str 中数值部分后紧跟字符的已分配 char* 类型对象的引用。此参数也可以是空指针，在这种情况下不会使用它。

> str : C string beginning with the representation of a floating-point number. endptr : Reference to an already allocated object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的浮点数，类型为。若无法进行有效转换，则返回零（）。若正确值超出该类型可表示的范围，则返回正数或负数，并设置errno。若正确值会导致下溢，则函数返回一个绝对值不大于最小归一化正数的值（某些库实现可能在此情况下也将errno设为）。

> On success, the function returns the converted floating point number as a value of type . If no valid conversion could be performed, the function returns zero ( ). If the correct value is out of the range of representable values for the type, a positive or negative is returned, and is set to . If the correct value would cause underflow, the function returns a value whose magnitude is no greater than the smallest normalized positive number (some library implementations may also set to in this case).

**示例**

```c
/* strtold example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* strtold */

int main ()
{
  char szOrbits[] = "90613.305 365.24";
  char * pEnd;
  long double f1, f2;
  f1 = strtold (szOrbits, &pEnd);
  f2 = strtold (pEnd, NULL);
  printf ("Pluto takes %.2Lf years to complete an orbit.\n", f1/f2);
  return 0;
}
```

---

### `strtoll`

```c
long long int strtoll (const char* str, char** endptr, int base);
```

**功能**　将字符串转换为长整型数字

> Convert string to long long integer

**说明**　将C字符串str的内容解释为指定基数的整数，并将其作为long long int类型返回。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。此函数类似于strtol来解释字符串，但生成的是long long int类型的数值（有关解释过程的详细信息，请参见strtol）。

> Parses the C-string str interpreting its content as an integral number of the specified base, which is returned as a value of type long long int. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This function operates like strtol to interpret the string, but produces numbers of type long long int (see strtol for details on the interpretation process).

**参数**　str : 以整数表示开始的 C 字符串。 endptr : 指向类型为 char* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。 base : 数制（基数），决定了有效字符及其解释。如果为 0，则根据序列中的格式确定使用的数制（详情参见 strtol）。

> str : C-string beginning with the representation of an integral number. endptr : Reference to an object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used. base : Numerical base (radix) that determines the valid characters and their interpretation. If this is 0, the base used is determined by the format in the sequence (see strtol for details).

**返回**　函数成功时返回转换后的整数。若无法进行有效转换，则返回零值（）。若读取的值超出了可表示值的范围，则函数返回或（定义在中），并设置为。

> On success, the function returns the converted integral number as a value. If no valid conversion could be performed, a zero value is returned ( ). If the value read is out of the range of representable values by a , the function returns or (defined in ), and is set to .

**示例**

```c
/* strtoll example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* strtoll */

int main ()
{
  char szNumbers[] = "1856892505 17b00a12b -01100011010110000010001101100 0x6fffff";
  char* pEnd;
  long long int lli1, lli2, lli3, lli4;
  lli1 = strtoll (szNumbers, &pEnd, 10);
  lli2 = strtoll (pEnd, &pEnd, 16);
  lli3 = strtoll (pEnd, &pEnd, 2);
  lli4 = strtoll (pEnd, NULL, 0);
  printf ("The decimal equivalents are: %lld, %lld, %lld and %lld.\n", lli1, lli2, lli3, lli4);
  return 0;
}
```

---

### `strtoul`

```c
unsigned long int strtoul (const char* str, char** endptr, int base);
```

**功能**　将字符串转换为无符号长整数

> Convert string to unsigned long integer

**说明**　解析C字符串str，将其内容解释为指定基数的整数，并以unsigned long int类型返回该值。此函数类似于strtol来解释字符串，但生成的是unsigned long int类型的数值（有关解释过程的详细信息，请参见strtol）。

> Parses the C-string str, interpreting its content as an integral number of the specified base, which is returned as an value of type unsigned long int. This function operates like strtol to interpret the string, but produces numbers of type unsigned long int (see strtol for details on the interpretation process).

**参数**　str : 包含整数表示的 C 字符串。 endptr : 指向类型为 char* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。 base : 数制（基数），决定了有效字符及其解释。如果为 0，则根据序列中的格式确定使用的数制（详情参见 strtol）。

> str : C-string containing the representation of an integral number. endptr : Reference to an object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used. base : Numerical base (radix) that determines the valid characters and their interpretation. If this is 0, the base used is determined by the format in the sequence (see strtol for details).

**返回**　函数成功时返回转换后的整数值。如果无法进行有效转换，则返回零值。如果读取的值超出了可表示值的范围，则函数返回（在 中定义），并设置 。

> On success, the function returns the converted integral number as an value. If no valid conversion could be performed, a zero value is returned. If the value read is out of the range of representable values by an , the function returns (defined in ), and is set to .

**示例**

```c
/* strtoul example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* strtoul */

int main ()
{
  char buffer [256];
  unsigned long ul;
  printf ("Enter an unsigned number: ");
  fgets (buffer, 256, stdin);
  ul = strtoul (buffer, NULL, 0);
  printf ("Value entered: %lu. Its double: %lu\n",ul,ul*2);
  return 0;
}
```

---

### `strtoull`

```c
unsigned long long int strtoull (const char* str, char** endptr, int base);
```

**功能**　将字符串转换为无符号长整型整数

> Convert string to unsigned long long integer

**说明**　将C字符串str的内容解释为指定基数的整数，并以unsigned long long int类型返回该值。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。此函数类似于strtol来解释字符串，但生成的是unsigned long long int类型的数值（有关解释过程的详细信息，请参见strtol）。

> Parses the C-string str interpreting its content as an integral number of the specified base, which is returned as a value of type unsigned long long int. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This function operates like strtol to interpret the string, but produces numbers of type unsigned long long int (see strtol for details on the interpretation process).

**参数**　str : 以整数表示开始的 C 字符串。 endptr : 指向类型为 char* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。 base : 数制（基数），决定了有效字符及其解释。如果为 0，则根据序列中的格式确定使用的数制（详情参见 strtol）。

> str : C-string beginning with the representation of an integral number. endptr : Reference to an object of type char*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used. base : Numerical base (radix) that determines the valid characters and their interpretation. If this is 0, the base used is determined by the format in the sequence (see strtol for details).

**返回**　函数成功时返回转换后的整数值。如果无法进行有效转换，则返回零值（）。如果读取的值超出了可表示值的范围，则函数返回（定义在 ），并设置为 。

> On success, the function returns the converted integral number as an value. If no valid conversion could be performed, a zero value is returned ( ). If the value read is out of the range of representable values by an , the function returns (defined in ), and is set to .

**示例**

```c
/* strtoull example */
#include <stdio.h>      /* printf, NULL */
#include <stdlib.h>     /* strtoull */

int main ()
{
  char szNumbers[] = "250068492 7b06af00 1100011011110101010001100000 0x6fffff";
  char * pEnd;
  unsigned long long int ulli1, ulli2, ulli3, ulli4;
  ulli1 = strtoull (szNumbers, &pEnd, 10);
  ulli2 = strtoull (pEnd, &pEnd, 16);
  ulli3 = strtoull (pEnd, &pEnd, 2);
  ulli4 = strtoull (pEnd, NULL, 0);
  printf ("The decimal equivalents are: %llu, %llu, %llu and %llu.\n", ulli1, ulli2, ulli3, ulli4);
  return 0;
}
```

---

### `system`

```c
int system (const char* command);
```

**功能**　执行系统命令

> Execute system command

**说明**　调用命令处理器执行一个命令。如果命令是空指针，函数仅检查是否可以通过该函数获取命令处理器，而不执行任何命令。执行命令的效果取决于系统和库的实现，可能会导致程序以非标准方式运行或终止。

> Invokes the command processor to execute a command. If command is a null pointer, the function only checks whether a command processor is available through this function, without invoking any command. The effects of invoking a command depend on the system and library implementation, and may cause a program to behave in a non-standard manner or to terminate.

**参数**　命令：包含要执行的系统命令的 C 字符串。或者，可以是空指针，用于检查是否存在命令处理器。

> command : C-string containing the system command to be executed. Or, alternatively, a null pointer, to check for a command processor.

**返回**　如果a是空指针，函数返回非零值表示可用，返回零值表示不可用。如果a不是空指针，返回值取决于系统和库的实现，但通常期望返回调用命令的状态码（如果支持的话）。

> If is a null pointer, the function returns a non-zero value in case a is available and a zero value if it is not. If is not a null pointer, the value returned depends on the system and library implementations, but it is generally expected to be the status code returned by the called command, if supported.

**示例**

```c
/* system example : DIR */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* system, NULL, EXIT_FAILURE */

int main ()
{
  int i;
  printf ("Checking if processor is available...");
  if (system(NULL)) puts ("Ok");
    else exit (EXIT_FAILURE);
  printf ("Executing command DIR...\n");
  i=system ("dir");
  printf ("The value returned was: %d.\n",i);
  return 0;
}
```

---

### `wcstombs`

```c
size_t wcstombs (char* dest, const wchar_t* src, size_t max);
```

**功能**　将宽字符字符串转换为多字节字符串

> Convert wide-character string to multibyte string

**说明**　将由 src 指向的宽字符序列转换为等效的多字节序列（存储在由 dest 指向的数组中），直到翻译了 max 个字节或遇到一个翻译成空字符的宽字符。如果成功翻译了 max 个字节，dest 中的结果字符串不会以空字符结尾。结果的多字节序列开始于初始转换状态（如果有）。此函数的行为取决于所选 C 本地环境的 LC_CTYPE 分类。

> Translates wide characters from the sequence pointed by src to the multibyte equivalent sequence (which is stored at the array pointed by dest), up until either max bytes have been translated or until a wide characters translates into a null character. If max bytes are successfully translated, the resulting string stored in dest is not null-terminated. The resulting multibyte sequence begins in the initial shift state (if any). The behavior of this function depends on the LC_CTYPE category of the selected C locale.

**参数**　dest : 指向足够容纳转换后序列的 char 类型数组的指针（最多 max 字节）。 src : 要转换的 C 宽字符串。 max : 写入 dest 的最大字节数。size_t 是无符号整数类型。

> dest : Pointer to an array of char elements long enough to contain the resulting sequence (at most, max bytes). src : C wide string to be translated. max : Maximum number of bytes to be written to dest. size_t is an unsigned integral type.

**返回**　写入的字节数，不包括最终的结束空字符。如果遇到一个宽字符，它不对应于有效的多字节字符，则返回一个值。注意，是一个无符号整数类型，因此所有可能返回的值都不小于零。

> The number of bytes written to , not including the eventual ending null-character. If a wide character that does not correspond to a valid multibyte character is encountered, a value is returned. Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

**示例**

```c
/* wcstombs example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* wcstombs, wchar_t(C) */

int main() {
  const wchar_t str[] = L"wcstombs example";
  char buffer[32];
  int ret;

  printf ("wchar_t string: %ls \n",str);

  ret = wcstombs ( buffer, str, sizeof(buffer) );
  if (ret==32) buffer[31]='\0';
  if (ret) printf ("multibyte string: %s \n",buffer);

  return 0;
}
```

---

### `wctomb`

```c
int wctomb (char* pmb, wchar_t wc);
```

**功能**　将宽字符转换为多字节序列

> Convert wide character to multibyte sequence

**说明**　宽字符 wc 被转换为其等效的多字节表示，并存储在由 pmb 指向的数组中。该函数返回调用后由 pmb 指向的等效多字节序列的长度（以字节为单位）。wctomb 有自己的内部移位状态，仅通过调用此函数对其进行必要的修改。将空指针作为 pmb 传递给该函数会重置状态（并返回多字节序列是否依赖于状态）。该函数的行为取决于所选 C 本地环境的 LC_CTYPE 分类。

> The wide character wc is translated to its multibyte equivalent and stored in the array pointed by pmb. The function returns the length in bytes of the equivalent multibyte sequence pointed by pmb after the call. wctomb has its own internal shift state, which is altered as necessary only by calls to this function. A call to the function with a null pointer as pmb resets the state (and returns whether multibyte sequences are state-dependent). The behavior of this function depends on the LC_CTYPE category of the selected C locale.

**参数**　pmb : 指向足够容纳一个多字节序列的数组的指针。当前区域设置中，一个字符的最大多字节序列长度为 MB_CUR_MAX 字节。 alternatively，函数可以传入空指针，此时函数会将其内部状态重置到初始值，并返回是否使用状态相关的编码。 wc : 类型为 wchar_t 的宽字符。

> pmb : Pointer to an array large enough to hold a multibyte sequence. The maximum length of a multibyte sequence for a character in the current locale is MB_CUR_MAX bytes. Alternativelly, the function may be called with a null pointer, in which case the function resets its internal shift state to the initial value and returns whether multibyte sequences use a state-dependent encoding. wc : Wide character of type wchar_t.

**返回**　如果传递的参数不是空指针，返回写入字符的字节数。如果没有对应的字符，则返回特定值。如果传递的参数是空指针，函数在多字节字符编码依赖状态时返回非零值，否则返回零。

> If the argument passed as is not a null pointer, the size in bytes of the character written to is returned. If there is no character correspondence, is returned. If the argument passed as is a null pointer, the function returns a nonzero value if multibyte character encodings are state-dependent, and zero otherwise.

**示例**

```c
/* wctomb example */
#include <stdio.h>      /* printf */
#include <stdlib.h>     /* wctomb, wchar_t(C) */

int main() {
  const wchar_t str[] = L"wctomb example";
  const wchar_t* pt;
  char buffer [MB_CUR_MAX];
  int i,length;

  pt = str;
  while (*pt) {
    length = wctomb(buffer,*pt);
    if (length<1) break;
    for (i=0;i<length;++i) printf ("[%c]",buffer[i]);
    ++pt;
  }

  return 0;
}
```

---

### 类型 / 宏

#### `div_t`

**说明**　结构体用于表示由函数div执行的整数除法的结果值。它包含两个int成员：quot和rem，这两个成员可以以任意顺序定义。一个可能的定义如下： ```c typedef struct { int quot; int rem; } div_t; ```

> Structure to represent the result value of an integral division performed by function div. It has two int members: quot and rem, defined in either order. A possible definition could be: 1234 typedef struct { int quot; int rem; } div_t;

#### `EXIT_FAILURE`

**说明**　此宏展开为一个依赖系统的整数表达式，当作为函数exit的参数使用时，表示应用程序失败。相反的含义可以使用EXIT_SUCCESS指定。

> This macro expands to a system-dependent integral expression that, when used as the argument for function exit, signifies that the application failed. The opposite meaning can be specified with EXIT_SUCCESS.

#### `EXIT_SUCCESS`

**说明**　此宏展开为一个系统相关的整数表达式，当作为函数exit的参数使用时，表示应用程序成功。相反的意义可以通过EXIT_FAILURE指定。

> This macro expands to a system-dependent integral expression that, when used as the argument for function exit, signifies that the application was successful. The opposite meaning can be specified with EXIT_FAILURE.

#### `ldiv_t`

**说明**　结构体用于表示由函数ldiv执行的整数除法的结果值。它有两个数据成员，均为long int类型：quot和rem，定义顺序可任意。一个可能的定义如下： ```c typedef struct { long int quot; long int rem; } ldiv_t; ```

> Structure to represent the result value of an integral division performed by function ldiv (and, in C++, possibly also by div). It has two data members of type long int: quot and rem, defined in either order. A possible definition could be: 1234 typedef struct { long int quot; long int rem; } ldiv_t;

#### `lldiv_t`

**说明**　结构体用于表示由函数lldiv执行的整数除法的结果值。它有两个数据成员，均为long long int类型：quot和rem，定义顺序可任意。一个可能的定义如下： ```c typedef struct { long long quot; long long rem; } lldiv_t; ```

> Structure to represent the result value of an integral division performed by function lldiv (and, in C++, possibly also by div). It has two data members of type long long int: quot and rem, defined in either order. A possible definition could be: 1234 typedef struct { long long quot; long long rem; } lldiv_t;

#### `MB_CUR_MAX`

**说明**　此宏展开为一种类型为 size_t 的正整数表达式，其值为当前区域设置（类别 LC_CTYPE）下多字节字符的最大字节数。其值永远不会大于 MB_LEN_MAX（参见 `<climits>`）。

> This macro expands to a positive integer expression of type size_t, the value of which is the maximum number of bytes in a multibyte character with the current locale (category LC_CTYPE). Its value is never greater than MB_LEN_MAX (see `<climits>`).

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

#### `RAND_MAX`

**说明**　这个宏展开为一个整数常量表达式，其值是 rand 函数返回的最大值。这个值依赖于库的具体实现，但在任何标准库的实现中都至少为 32767。

> This macro expands to an integral constant expression whose value is the maximum value returned by the rand function. This value is library-dependent, but is guaranteed to be at least 32767 on any standard library implementation.

#### `size_t`

**说明**　size_t 是一种基本无符号整数类型的一个别名。它可以表示任何对象的字节大小：size_t 是 sizeof 运算符返回的类型，并且在标准库中广泛用于表示大小和计数。在 `<cstdlib>` 中，它用作 bsearch、qsort、calloc、malloc、realloc、mblen、mbtowc、mbstowcs 和 wcstombs 函数中某些参数的类型，在 mbstowcs 和 wcstombs 中也用作返回类型。在所有这些情况下，它用于表示特定缓冲区或字符串的长度或字节数。

> Alias of one of the fundamental unsigned integer types. It is a type able to represent the size of any object in bytes: size_t is the type returned by the sizeof operator and is widely used in the standard library to represent sizes and counts. In `<cstdlib>`, it is used as the type of some parameters in the functions bsearch, qsort, calloc, malloc, realloc, mblen, mbtowc, mbstowcs and wcstombs, and in the case of mbstowcs and wcstombs also as its returning type. In all cases it is used as a type to represent the length or count in bytes of a specific buffer or string.

---

<a id="cstring"></a>

## `<string.h>` / `<cstring>`

### `memchr`

```c
const void * memchr ( const void * ptr, int value, size_t num ); void * memchr ( void * ptr, int value, size_t num );
```

**功能**　在内存块中查找字符

> Locate character in block of memory

**说明**　在由指针 ptr 指向的内存块的前 num 字节内搜索首次出现值 value（视为无符号字符），并返回指向该位置的指针。比较时，value 以及检查的每个字节都视为无符号字符。

> Searches within the first num bytes of the block of memory pointed by ptr for the first occurrence of value (interpreted as an unsigned char), and returns a pointer to it. Both value and each of the bytes checked on the the ptr array are interpreted as unsigned char for the comparison.

**参数**　ptr : 搜索的内存块的指针。 value : 要定位的值。该值以 int 类型传递，但函数按字节进行搜索，使用无符号字符转换。 num : 要分析的字节数。size_t 是无符号整数类型。

> ptr : Pointer to the block of memory where the search is performed. value : Value to be located. The value is passed as an int, but the function performs a byte per byte search using the unsigned char conversion of this value. num : Number of bytes to be analyzed. size_t is an unsigned integral type.

**返回**　指向内存块中第一个出现的 的指针。如果没有找到 ，则函数返回空指针。

> A pointer to the first occurrence of in the block of memory pointed by . If the is not found, the function returns a null pointer.

**示例**

```c
/* memchr example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char * pch;
  char str[] = "Example string";
  pch = (char*) memchr (str, 'p', strlen(str));
  if (pch!=NULL)
    printf ("'p' found at position %d.\n", pch-str+1);
  else
    printf ("'p' not found.\n");
  return 0;
}
```

---

### `memcmp`

```c
int memcmp ( const void * ptr1, const void * ptr2, size_t num );
```

**功能**　比较两块内存

> Compare two blocks of memory

**说明**　比较由 ptr1 指向的内存块的前 num 字节与由 ptr2 指向的前 num 字节，如果所有字节都匹配则返回零，否则返回一个非零值表示哪个更大。注意，与 strcmp 不同，该函数不会在找到空字符后停止比较。

> Compares the first num bytes of the block of memory pointed by ptr1 to the first num bytes pointed by ptr2, returning zero if they all match or a value different from zero representing which is greater if they do not. Notice that, unlike strcmp, the function does not stop comparing after finding a null character.

**参数**　ptr1: 内存块的指针。 ptr2: 内存块的指针。 num: 要比较的字节数。

> ptr1 : Pointer to block of memory. ptr2 : Pointer to block of memory. num : Number of bytes to compare.

**返回**　返回一个整数值，表示内存块内容之间的关系：

> Returns an integral value indicating the relationship between the content of the memory blocks:

**示例**

```c
/* memcmp example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char buffer1[] = "DWgaOtP12df0";
  char buffer2[] = "DWGAOTP12DF0";

  int n;

  n=memcmp ( buffer1, buffer2, sizeof(buffer1) );

  if (n>0) printf ("'%s' is greater than '%s'.\n",buffer1,buffer2);
  else if (n<0) printf ("'%s' is less than '%s'.\n",buffer1,buffer2);
  else printf ("'%s' is the same as '%s'.\n",buffer1,buffer2);

  return 0;
}
```

---

### `memcpy`

```c
void * memcpy ( void * destination, const void * source, size_t num );
```

**功能**　复制内存块

> Copy block of memory

**说明**　将source所指向内存位置的num个字节直接复制到destination所指向的内存块中。此函数不关心source和destination所指向对象的基本类型；结果是对数据的二进制复制。此函数不会检查source中的终止空字符——它总是复制exactly num个字节。为了避免溢出，destination和source参数所指向的数组大小至少为num字节，并且不应重叠（对于重叠的内存块，应使用memmove）。

> Copies the values of num bytes from the location pointed to by source directly to the memory block pointed to by destination. The underlying type of the objects pointed to by both the source and destination pointers are irrelevant for this function; The result is a binary copy of the data. The function does not check for any terminating null character in source - it always copies exactly num bytes. To avoid overflows, the size of the arrays pointed to by both the destination and source parameters, shall be at least num bytes, and should not overlap (for overlapping memory blocks, memmove is a safer approach).

**参数**　destination : 指向目标数组的指针，类型转换为void*。 source : 指向要复制的数据源的指针，类型转换为const void*。 num : 要复制的字节数。size_t是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied, type-casted to a pointer of type void*. source : Pointer to the source of data to be copied, type-casted to a pointer of type const void*. num : Number of bytes to copy. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* memcpy example */
#include <stdio.h>
#include <string.h>

struct {
  char name[40];
  int age;
} person, person_copy;

int main ()
{
  char myname[] = "Pierre de Fermat";

  /* using memcpy to copy string: */
  memcpy ( person.name, myname, strlen(myname)+1 );
  person.age = 46;

  /* using memcpy to copy structure: */
  memcpy ( &person_copy, &person, sizeof(person) );

  printf ("person_copy: %s, %d \n", person_copy.name, person_copy.age );

  return 0;
}
```

---

### `memmove`

```c
void * memmove ( void * destination, const void * source, size_t num );
```

**功能**　移动内存块

> Move block of memory

**说明**　将由source指针指向的位置的num个字节的值复制到由destination指针指向的内存块中。复制操作会像使用中间缓冲区一样进行，允许目标和源重叠。此函数中，指向source和destination的两个对象的底层类型无关紧要；结果是对数据的二进制复制。该函数不会检查source中的终止空字符，它总是复制exactly num个字节。为了避免溢出，由destination和source参数指向的数组大小至少为num字节。

> Copies the values of num bytes from the location pointed by source to the memory block pointed by destination. Copying takes place as if an intermediate buffer were used, allowing the destination and source to overlap. The underlying type of the objects pointed by both the source and destination pointers are irrelevant for this function; The result is a binary copy of the data. The function does not check for any terminating null character in source - it always copies exactly num bytes. To avoid overflows, the size of the arrays pointed by both the destination and source parameters, shall be at least num bytes.

**参数**　destination : 指向目标数组的指针，类型转换为void*。 source : 指向要复制的数据源的指针，类型转换为const void*。 num : 要复制的字节数。size_t是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied, type-casted to a pointer of type void*. source : Pointer to the source of data to be copied, type-casted to a pointer of type const void*. num : Number of bytes to copy. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* memmove example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "memmove can be very useful......";
  memmove (str+20,str+15,11);
  puts (str);
  return 0;
}
```

---

### `memset`

```c
void * memset ( void * ptr, int value, size_t num );
```

**功能**　填充内存块

> Fill block of memory

**说明**　将指针 ptr 所指向的内存块的前 num 字节设置为指定值（ interpreted 作为无符号字符）。

> Sets the first num bytes of the block of memory pointed by ptr to the specified value (interpreted as an unsigned char).

**参数**　ptr : 指向要填充的内存块。 value : 要设置的值。该值以 int 传递，但函数使用此值的无符号 char 转换来填充内存块。 num : 要设置为该值的字节数。size_t 是无符号整数类型。

> ptr : Pointer to the block of memory to fill. value : Value to be set. The value is passed as an int, but the function fills the block of memory using the unsigned char conversion of this value. num : Number of bytes to be set to the value. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* memset example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "almost every programmer should know memset!";
  memset (str,'-',6);
  puts (str);
  return 0;
}
```

---

### `strcat`

```c
char * strcat ( char * destination, const char * source );
```

**功能**　连接字符串

> Concatenate strings

**说明**　将源字符串复制到目标字符串的末尾。目标字符串中的终止空字符被源字符串的第一个字符覆盖，并在目标字符串中由源字符串和目标字符串连接形成的新字符串末尾包含一个空字符。目标字符串和源字符串不得重叠。

> Appends a copy of the source string to the destination string. The terminating null character in destination is overwritten by the first character of source, and a null-character is included at the end of the new string formed by the concatenation of both in destination. destination and source shall not overlap.

**参数**　destination : 指向目标数组的指针，该数组应包含一个以空字符结尾的字符串，并且足够大以容纳拼接后的结果字符串。 source : 要追加的以空字符结尾的字符串。目标数组不应与其重叠。

> destination : Pointer to the destination array, which should contain a C string, and be large enough to contain the concatenated resulting string. source : C string to be appended. This should not overlap destination.

**返回**　返回。

> is returned.

**示例**

```c
/* strcat example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[80];
  strcpy (str,"these ");
  strcat (str,"strings ");
  strcat (str,"are ");
  strcat (str,"concatenated.");
  puts (str);
  return 0;
}
```

---

### `strchr`

```c
const char * strchr ( const char * str, int character ); char * strchr ( char * str, int character );
```

**功能**　在字符串中查找首个字符出现的位置

> Locate first occurrence of character in string

**说明**　返回指向字符串 str 中首次出现字符的指针。终止的空字符被视为字符串的一部分。因此，也可以用来定位字符串的末尾。

> Returns a pointer to the first occurrence of character in the C string str. The terminating null-character is considered part of the C string. Therefore, it can also be located in order to retrieve a pointer to the end of a string.

**参数**　str : C字符串。 character : 要定位的字符。虽然传递时按其int类型处理，但在内部比较时会转换回char类型。

> str : C string. character : Character to be located. It is passed as its int promotion, but it is internally converted back to char for the comparison.

**返回**　指向的第一个匹配项的指针。如果没有找到匹配项，函数返回空指针。

> A pointer to the first occurrence of in . If the is not found, the function returns a null pointer.

**示例**

```c
/* strchr example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "This is a sample string";
  char * pch;
  printf ("Looking for the 's' character in \"%s\"...\n",str);
  pch=strchr(str,'s');
  while (pch!=NULL)
  {
    printf ("found at %d\n",pch-str+1);
    pch=strchr(pch+1,'s');
  }
  return 0;
}
```

---

### `strcmp`

```c
int strcmp ( const char * str1, const char * str2 );
```

**功能**　比较两个字符串

> Compare two strings

**说明**　比较C字符串str1和str2。该函数从比较每个字符串的第一个字符开始。如果这些字符相等，则继续比较后续的字符对，直到字符不同或遇到终止的空字符为止。该函数执行字符的二进制比较。对于考虑区域设置特定规则的函数，请参见strcoll。

> Compares the C string str1 to the C string str2. This function starts comparing the first character of each string. If they are equal to each other, it continues with the following pairs until the characters differ or until a terminating null-character is reached. This function performs a binary comparison of the characters. For a function that takes into account locale-specific rules, see strcoll.

**参数**　str1 : 要比较的 C 字符串。 str2 : 要比较的 C 字符串。

> str1 : C string to be compared. str2 : C string to be compared.

**返回**　返回一个整数值，表示两个字符串之间的关系：

> Returns an integral value indicating the relationship between the strings:

**示例**

```c
#include <stdio.h>
#include <string.h>

int main ()
{
  char key[] = "apple";
  char buffer[80];
  do {
     printf ("Guess my favorite fruit? ");
     fflush (stdout);
     scanf ("%79s",buffer);
  } while (strcmp (key,buffer) != 0);
  puts ("Correct answer!");
  return 0;
}
```

---

### `strcoll`

```c
int strcoll ( const char * str1, const char * str2 );
```

**功能**　使用区域设置比较两个字符串

> Compare two strings using locale

**说明**　根据当前选定的C区域设置中的LC_COLLATE类别，比较C字符串str1和str2。该函数从比较每个字符串的第一个字符开始。如果这些字符相等，则继续比较下一个字符对，直到字符不同或遇到表示字符串结束的空字符为止。该函数的行为取决于当前选定的C区域设置中的LC_COLLATE类别。

> Compares the C string str1 to the C string str2, both interpreted appropriately according to the LC_COLLATE category of the C locale currently selected. This function starts comparing the first character of each string. If they are equal to each other continues with the following pair until the characters differ or until a null-character signaling the end of a string is reached. The behavior of this function depends on the LC_COLLATE category of the selected C locale.

**参数**　str1 : 要比较的 C 字符串。 str2 : 要比较的 C 字符串。

> str1 : C string to be compared. str2 : C string to be compared.

**返回**　返回一个整数，表示两个字符串之间的关系：返回值为零表示两个字符串相等。返回值大于零表示第一个不匹配字符在第一个字符串中的值大于在第二个字符串中的值。返回值小于零则相反。

> Returns an integral value indicating the relationship between the strings: A zero value indicates that both strings are equal. A value greater than zero indicates that the first character that does not match has a greater value in than in ; And a value less than zero indicates the opposite.

*（原站未提供示例）*

---

### `strcpy`

```c
char * strcpy ( char * destination, const char * source );
```

**功能**　复制字符串

> Copy string

**说明**　将由source指向的C字符串复制到由destination指向的数组中，包括终止空字符（并在该点停止）。为了避免溢出，destination所指向的数组大小应足以容纳与source相同的C字符串（包括终止空字符），且不应与source在内存上重叠。

> Copies the C string pointed by source into the array pointed by destination, including the terminating null character (and stopping at that point). To avoid overflows, the size of the array pointed by destination shall be long enough to contain the same C string as source (including the terminating null character), and should not overlap in memory with source.

**参数**　destination : 指向目标数组，用于存放复制的内容。 source : 要复制的 C 字符串。

> destination : Pointer to the destination array where the content is to be copied. source : C string to be copied.

**返回**　返回。

> is returned.

**示例**

```c
/* strcpy example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str1[]="Sample string";
  char str2[40];
  char str3[40];
  strcpy (str2,str1);
  strcpy (str3,"copy successful");
  printf ("str1: %s\nstr2: %s\nstr3: %s\n",str1,str2,str3);
  return 0;
}
```

---

### `strcspn`

```c
size_t strcspn ( const char * str1, const char * str2 );
```

**功能**　获取字符串中直到某个字符的子串

> Get span until character in string

**说明**　在字符串 str1 中查找 str2 中任意字符首次出现的位置，返回在该位置之前读取的 str1 中字符数。搜索包括终止空字符。因此，如果 str1 中不存在 str2 中的任何字符，则函数将返回 str1 的长度。

> Scans str1 for the first occurrence of any of the characters that are part of str2, returning the number of characters of str1 read before this first occurrence. The search includes the terminating null-characters. Therefore, the function will return the length of str1 if none of the characters of str2 are found in str1.

**参数**　str1 : 要扫描的 C 字符串。 str2 : 包含匹配字符的 C 字符串。

> str1 : C string to be scanned. str2 : C string containing the characters to match.

**返回**　包含任何字符的初始部分的长度，这些字符是 的一部分。如果没有在 中找到任何字符，则 是长度。 是无符号整数类型。

> The length of the initial part of containing any of the characters that are part of . This is the length of if none of the characters in are found in . is an unsigned integral type.

**示例**

```c
/* strcspn example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "fcba73";
  char keys[] = "1234567890";
  int i;
  i = strcspn (str,keys);
  printf ("The first number in str is at position %d.\n",i+1);
  return 0;
}
```

---

### `strerror`

```c
char * strerror ( int errnum );
```

**功能**　获取错误消息字符串的指针

> Get pointer to error message string

**说明**　解释 errnum 的值，生成一个包含描述错误条件的消息的字符串，就像由库函数设置 errno 一样。返回的指针指向一个静态分配的字符串，程序不应修改该字符串。此函数的后续调用可能会覆盖其内容（特定的库实现不一定能避免数据竞争）。由 strerror 产生的错误消息可能因每个系统和库实现而异。

> Interprets the value of errnum, generating a string with a message that describes the error condition as if set to errno by a function of the library. The returned pointer points to a statically allocated string, which shall not be modified by the program. Further calls to this function may overwrite its content (particular library implementations are not required to avoid data races). The error strings produced by strerror may be specific to each system and library implementation.

**参数**　errnum : 错误编号。

> errnum : Error number.

**返回**　描述错误 errnum 的错误字符串指针。可能的输出：

> A pointer to the error string describing error errnum. Possible output:

*（原站未提供示例）*

---

### `strlen`

```c
size_t strlen ( const char * str );
```

**功能**　获取字符串长度

> Get string length

**说明**　返回C字符串str的长度。C字符串的长度由终止空字符决定：C字符串的长度等于从字符串开始到终止空字符之间的字符数（不包括终止空字符本身）。这不应与存储字符串的数组大小混淆。例如：char mystr[100]="test string"; 定义了一个包含100个字符的字符数组，但初始化mystr的C字符串长度仅为11个字符。因此，虽然sizeof(mystr)返回100，但strlen(mystr)返回11。在C++中，char_traits::length实现了相同的行为。

> Returns the length of the C string str. The length of a C string is determined by the terminating null-character: A C string is as long as the number of characters between the beginning of the string and the terminating null character (without including the terminating null character itself). This should not be confused with the size of the array that holds the string. For example: char mystr[100]="test string"; defines an array of characters with a size of 100 chars, but the C string with which mystr has been initialized has a length of only 11 characters. Therefore, while sizeof(mystr) evaluates to 100, strlen(mystr) returns 11. In C++, char_traits::length implements the same behavior.

**参数**　str : C 字符串。

> str : C string.

**返回**　字符串的长度。

> The length of string.

**示例**

```c
/* strlen example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char szInput[256];
  printf ("Enter a sentence: ");
  gets (szInput);
  printf ("The sentence entered is %u characters long.\n",(unsigned)strlen(szInput));
  return 0;
}
```

---

### `strncat`

```c
char * strncat ( char * destination, const char * source, size_t num );
```

**功能**　将字符串中的字符追加到缓冲区

> Append characters from string

**说明**　将source的前num个字符附加到destination，并加上终止的空字符。如果source的C字符串长度小于num，则仅复制至终止空字符的内容。

> Appends the first num characters of source to destination, plus a terminating null-character. If the length of the C string in source is less than num, only the content up to the terminating null-character is copied.

**参数**　destination : 指向目标数组的指针，该数组应包含一个 C 字符串，并且足够大以容纳连接后的结果字符串，包括额外的空字符。 source : 要追加的 C 字符串。 num : 最大追加字符数。size_t 是无符号整数类型。

> destination : Pointer to the destination array, which should contain a C string, and be large enough to contain the concatenated resulting string, including the additional null-character. source : C string to be appended. num : Maximum number of characters to be appended. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* strncat example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str1[20];
  char str2[20];
  strcpy (str1,"To be ");
  strcpy (str2,"or not to be");
  strncat (str1, str2, 6);
  puts (str1);
  return 0;
}
```

---

### `strncmp`

```c
int strncmp ( const char * str1, const char * str2, size_t num );
```

**功能**　比较两个字符串的字符

> Compare characters of two strings

**说明**　比较C字符串str1和str2的最多num个字符。该函数从每个字符串的第一个字符开始比较。如果这两个字符相等，则继续比较下一个字符对，直到字符不同、遇到终止的空字符，或者两个字符串中的字符都匹配了num个为止，以先发生者为准。

> Compares up to num characters of the C string str1 to those of the C string str2. This function starts comparing the first character of each string. If they are equal to each other, it continues with the following pairs until the characters differ, until a terminating null-character is reached, or until num characters match in both strings, whichever happens first.

**参数**　str1 : 要比较的 C 字符串。 str2 : 要比较的 C 字符串。 num : 要比较的最大字符数。size_t 是无符号整数类型。

> str1 : C string to be compared. str2 : C string to be compared. num : Maximum number of characters to compare. size_t is an unsigned integral type.

**返回**　返回一个整数值，表示两个字符串之间的关系：

> Returns an integral value indicating the relationship between the strings:

**示例**

```c
/* strncmp example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[][5] = { "R2D2" , "C3PO" , "R2A6" };
  int n;
  puts ("Looking for R2 astromech droids...");
  for (n=0 ; n<3 ; n++)
    if (strncmp (str[n],"R2xx",2) == 0)
    {
      printf ("found %s\n",str[n]);
    }
  return 0;
}
```

---

### `strncpy`

```c
char * strncpy ( char * destination, const char * source, size_t num );
```

**功能**　从字符串复制字符

> Copy characters from string

**说明**　将source中的前num个字符复制到destination。如果在复制前遇到source字符串结束的空字符，或者复制了num个字符，destination将用零填充直到总共复制了num个字符。如果source长度超过num，不会隐式地在destination末尾添加空字符。因此，在这种情况下，destination不应被视为以空字符结尾的C字符串（读取它会导致溢出）。destination和source不应重叠（参见memmove以获得在重叠情况下的安全替代方案）。

> Copies the first num characters of source to destination. If the end of the source C string (which is signaled by a null-character) is found before num characters have been copied, destination is padded with zeros until a total of num characters have been written to it. No null-character is implicitly appended at the end of destination if source is longer than num. Thus, in this case, destination shall not be considered a null terminated C string (reading it as such would overflow). destination and source shall not overlap (see memmove for a safer alternative when overlapping).

**参数**　destination : 指向用于复制内容的目标数组的指针。 source : 要复制的 C 字符串。 num : 最大字符数，用于从源复制。size_t 是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied. source : C string to be copied. num : Maximum number of characters to be copied from source. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* strncpy example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str1[]= "To be or not to be";
  char str2[40];
  char str3[40];

  /* copy to sized buffer (overflow safe): */
  strncpy ( str2, str1, sizeof(str2) );

  /* partial copy (only 5 chars): */
  strncpy ( str3, str2, 5 );
  str3[5] = '\0';   /* null character manually added */

  puts (str1);
  puts (str2);
  puts (str3);

  return 0;
}
```

---

### `strpbrk`

```c
const char * strpbrk ( const char * str1, const char * str2 ); char * strpbrk ( char * str1, const char * str2 );
```

**功能**　在字符串中查找字符

> Locate characters in string

**说明**　返回指向 str1 中任意一个出现在 str2 中的字符的第一个出现位置的指针，如果没有匹配项则返回空指针。搜索不包括字符串的终止空字符，而是止于这些字符之前。

> Returns a pointer to the first occurrence in str1 of any of the characters that are part of str2, or a null pointer if there are no matches. The search does not include the terminating null-characters of either strings, but ends there.

**参数**　str1 : 要扫描的 C 字符串。 str2 : 包含匹配字符的 C 字符串。

> str1 : C string to be scanned. str2 : C string containing the characters to match.

**返回**　指向字符串 中任意一个字符的首次出现位置的指针，如果没有找到这些字符，则返回空指针。如果字符串 中不包含任何这些字符，则返回空指针。

> A pointer to the first occurrence in of any of the characters that are part of , or a null pointer if none of the characters of is found in before the terminating null-character. If none of the characters of is present in , a null pointer is returned.

**示例**

```c
/* strpbrk example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "This is a sample string";
  char key[] = "aeiou";
  char * pch;
  printf ("Vowels in '%s': ",str);
  pch = strpbrk (str, key);
  while (pch != NULL)
  {
    printf ("%c " , *pch);
    pch = strpbrk (pch+1,key);
  }
  printf ("\n");
  return 0;
}
```

---

### `strrchr`

```c
const char * strrchr ( const char * str, int character ); char * strrchr ( char * str, int character );
```

**功能**　在字符串中查找字符的最后出现位置

> Locate last occurrence of character in string

**说明**　返回指向字符串 str 中最后一个字符的指针。终止的空字符被视为字符串的一部分。因此，也可以定位它来获取指向字符串末尾的指针。

> Returns a pointer to the last occurrence of character in the C string str. The terminating null-character is considered part of the C string. Therefore, it can also be located to retrieve a pointer to the end of a string.

**参数**　str : C 字符串。 character : 要定位的字符。传入时按 int 类型处理，但内部会转换回 char 类型。

> str : C string. character : Character to be located. It is passed as its int promotion, but it is internally converted back to char.

**返回**　指向最后一个出现的. 如果未找到., 函数返回空指针。

> A pointer to the last occurrence of in . If the is not found, the function returns a null pointer.

**示例**

```c
/* strrchr example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] = "This is a sample string";
  char * pch;
  pch=strrchr(str,'s');
  printf ("Last occurence of 's' found at %d \n",pch-str+1);
  return 0;
}
```

---

### `strspn`

```c
size_t strspn ( const char * str1, const char * str2 );
```

**功能**　获取字符串中字符集的跨度

> Get span of character set in string

**说明**　返回 str1 中仅由 str2 组成的初始部分的长度。搜索不包括字符串的终止空字符，而是在此处结束。

> Returns the length of the initial portion of str1 which consists only of characters that are part of str2. The search does not include the terminating null-characters of either strings, but ends there.

**参数**　str1 : 要扫描的 C 字符串。 str2 : 包含匹配字符的 C 字符串。

> str1 : C string to be scanned. str2 : C string containing the characters to match.

**返回**　包含仅出现在 中的字符的初始部分的长度。因此，如果 中的所有字符都出现在 中，则该函数返回整个字符串的长度；如果 中的第一个字符不在 中，则该函数返回零。 是无符号整数类型。

> The length of the initial portion of containing only characters that appear in . Therefore, if all of the characters in are in , the function returns the length of the entire string, and if the first character in is not in , the function returns zero. is an unsigned integral type.

**示例**

```c
/* strspn example */
#include <stdio.h>
#include <string.h>

int main ()
{
  int i;
  char strtext[] = "129th";
  char cset[] = "1234567890";

  i = strspn (strtext,cset);
  printf ("The initial number has %d digits.\n",i);
  return 0;
}
```

---

### `strstr`

```c
const char * strstr ( const char * str1, const char * str2 ); char * strstr ( char * str1, const char * str2 );
```

**功能**　查找子字符串

> Locate substring

**说明**　返回 str1 中首次出现 str2 的指针，如果 str2 不在 str1 中，则返回空指针。匹配过程不包括终止的空字符，但会在那里停止。

> Returns a pointer to the first occurrence of str2 in str1, or a null pointer if str2 is not part of str1. The matching process does not include the terminating null-characters, but it stops there.

**参数**　str1: 要扫描的 C 字符串。 str2: 包含匹配字符序列的 C 字符串。

> str1 : C string to be scanned. str2 : C string containing the sequence of characters to match.

**返回**　指向 中第一个出现的指定字符序列的指针，如果该序列不存在，则返回空指针。

> A pointer to the first occurrence in of the entire sequence of characters specified in , or a null pointer if the sequence is not present in .

**示例**

```c
/* strstr example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] ="This is a simple string";
  char * pch;
  pch = strstr (str,"simple");
  if (pch != NULL)
    strncpy (pch,"sample",6);
  puts (str);
  return 0;
}
```

---

### `strtok`

```c
char * strtok ( char * str, const char * delimiters );
```

**功能**　将字符串分割成词元

> Split string into tokens

**说明**　此函数的一系列调用将字符串 `str` 分割成标记，这些标记是由分隔符中的任意字符分隔的连续字符序列。首次调用时，函数期望将 `str` 作为参数传入一个 C 字符串，并使用其第一个字符作为扫描标记的起始位置。后续调用时，函数期望空指针，并从上次标记结束位置的下一个字符开始继续扫描。确定标记的开始和结束时，函数首先从起始位置扫描第一个不在分隔符中的字符（该字符成为标记的开始）。然后从这个开始位置继续扫描，直到找到第一个在分隔符中的字符，该字符成为标记的结束。如果遇到终止空字符，则扫描停止。标记的结束处会自动用空字符替换，并返回标记的起始位置。一旦在调用 `strtok` 时找到 `str` 的终止空字符，后续所有调用（以空指针作为第一个参数）都将返回空指针。函数内部保存了上次找到标记的位置，以便在下一次调用中使用（特定库实现无需避免数据竞争）。

> A sequence of calls to this function split str into tokens, which are sequences of contiguous characters separated by any of the characters that are part of delimiters. On a first call, the function expects a C string as argument for str, whose first character is used as the starting location to scan for tokens. In subsequent calls, the function expects a null pointer and uses the position right after the end of the last token as the new starting location for scanning. To determine the beginning and the end of a token, the function first scans from the starting location for the first character not contained in delimiters (which becomes the beginning of the token). And then scans starting from this beginning of the token for the first character contained in delimiters, which becomes the end of the token. The scan also stops if the terminating null character is found. This end of the token is automatically replaced by a null-character, and the beginning of the token is returned by the function. Once the terminating null character of str is found in a call to strtok, all subsequent calls to this function (with a null pointer as the first argument) return a null pointer. The point where the last token was found is kept internally by the function to be used on the next call (particular library implementations are not required to avoid data races).

**参数**　str: 要截断的C字符串。注意，该字符串会被修改并分割成更小的字符串（标记）。或者，可以指定空指针，在这种情况下，函数会从上次成功调用结束的位置继续扫描。 delimiters: 包含分隔符字符的C字符串。这些分隔符在每次调用时可能不同。

> str : C string to truncate. Notice that this string is modified by being broken into smaller strings (tokens). Alternativelly, a null pointer may be specified, in which case the function continues scanning where a previous successful call to the function ended. delimiters : C string containing the delimiter characters. These can be different from one call to another.

**返回**　如果找到一个标记，则返回该标记起始位置的指针。否则，总是返回一个空指针。在扫描字符串时，当遇到字符串结尾（即空字符）时总会返回一个空指针。

> If a token is found, a pointer to the beginning of the token. Otherwise, a . A is always returned when the end of the string (i.e., a null character) is reached in the string being scanned.

**示例**

```c
/* strtok example */
#include <stdio.h>
#include <string.h>

int main ()
{
  char str[] ="- This, a sample string.";
  char * pch;
  printf ("Splitting string \"%s\" into tokens:\n",str);
  pch = strtok (str," ,.-");
  while (pch != NULL)
  {
    printf ("%s\n",pch);
    pch = strtok (NULL, " ,.-");
  }
  return 0;
}
```

---

### `strxfrm`

```c
size_t strxfrm ( char * destination, const char * source, size_t num );
```

**功能**　使用区域设置转换字符串

> Transform string using locale

**说明**　将由source指向的C字符串根据当前区域设置进行转换，并将转换字符串中的前num个字符复制到destination，返回其长度。 alternativelly，该函数可以用于仅获取长度，通过将destination指定为null指针且num指定为0。destination和source不应重叠。该函数的行为取决于所选C区域设置的LC_COLLATE类别。

> Transforms the C string pointed by source according to the current locale and copies the first num characters of the transformed string to destination, returning its length. Alternativelly, the function can be used to only retrieve the length, by specifying a null pointer for destination and zero for num. destination and source shall not overlap. The behavior of this function depends on the LC_COLLATE category of the selected C locale.

**参数**　destination : 指向目标数组的指针，用于复制内容。如果 num 参数为零，则可以是空指针。 source : 要转换的 C 字符串。 num : 要复制到目标的最大字符数。size_t 是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied. It can be a null pointer if the argument for num is zero. source : C string to be transformed. num : Maximum number of characters to be copied to destination. size_t is an unsigned integral type.

**返回**　转换后的字符串长度（不包括终止空字符），是一个无符号整数类型。

> The length of the transformed string, not including the terminating null-character. is an unsigned integral type.

*（原站未提供示例）*

---

### 类型 / 宏

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

#### `size_t`

**说明**　size_t 是一种基本无符号整数类型的一个别名。它可以表示任何对象的字节大小：size_t 是 sizeof 运算符返回的类型，并且在标准库中广泛用于表示大小和计数。在 `<cstring>` 中，它作为 memchr、memcmp、memcpy、memmove、memset、strncat、strncmp、strncpy 和 strxfrm 等函数中参数 num 的类型，在所有情况下，它用于指定函数需要影响的最大字节数或字符数。size_t 也用作 strcspn、strlen、strspn 和 strxfrm 的返回类型，以返回大小和长度。

> Alias of one of the fundamental unsigned integer types. It is a type able to represent the size of any object in bytes: size_t is the type returned by the sizeof operator and is widely used in the standard library to represent sizes and counts. In `<cstring>`, it is used as the type of the parameter num in the functions memchr, memcmp, memcpy, memmove, memset, strncat, strncmp, strncpy and strxfrm, which in all cases it is used to specify the maximum number of bytes or characters the function has to affect. It is also used as the return type for strcspn, strlen, strspn and strxfrm to return sizes and lengths.

---

<a id="ctime"></a>

## `<time.h>` / `<ctime>`

### `asctime`

```c
char* asctime (const struct tm * timeptr);
```

**功能**　将tm结构转换为字符串

> Convert tm structure to string

**说明**　将由timeptr指向的tm结构的内容解释为日历时间，并转换为包含相应日期和时间的人类可读版本的C字符串。返回的字符串格式如下：Www Mmm dd hh:mm:ss yyyy，其中Www是星期几，Mmm是月份（字母表示），dd是月份中的天数，hh:mm:ss是时间，yyyy是年份。该字符串后面跟一个换行符（'\n'），并以空字符结尾。其行为定义等同于以下代码： ```c char* asctime(const struct tm *timeptr) { static const char wday_name[][4] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" }; static const char mon_name[][4] = { "Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" }; static char result[26]; sprintf(result, "%.3s %.3s%3d %.2d:%.2d:%.2d %d\n", wday_name[timeptr->tm_wday], mon_name[timeptr->tm_mon], timeptr->tm_mday, timeptr->tm_hour, timeptr->tm_min, timeptr->tm_sec, 1900 + timeptr->tm_year); return result; } ``` 对于自定义日期格式的替代方法，请参见strftime。

> Interprets the contents of the tm structure pointed by timeptr as a calendar time and converts it to a C-string containing a human-readable version of the corresponding date and time. The returned string has the following format: Www Mmm dd hh:mm:ss yyyy Where Www is the weekday, Mmm the month (in letters), dd the day of the month, hh:mm:ss the time, and yyyy the year. The string is followed by a new-line character ('\n') and terminated with a null-character. It is defined with a behavior equivalent to: 123456789101112131415161718 char* asctime(const struct tm *timeptr) { static const char wday_name[][4] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" }; static const char mon_name[][4] = { "Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec" }; static char result[26]; sprintf(result, "%.3s %.3s%3d %.2d:%.2d:%.2d %d\n", wday_name[timeptr->tm_wday], mon_name[timeptr->tm_mon], timeptr->tm_mday, timeptr->tm_hour, timeptr->tm_min, timeptr->tm_sec, 1900 + timeptr->tm_year); return result; } For an alternative with custom date formatting, see strftime.

**参数**　timeptr : 指向一个包含分解后的历元组件的 tm 结构的指针（参见 struct tm）。

> timeptr : Pointer to a tm structure that contains a calendar time broken down into its components (see struct tm).

**返回**　包含日期和时间信息的C字符串，以人类可读的格式表示。返回值指向一个内部数组，该数组的有效性或值可能在后续调用或其他函数时被更改。

> A C-string containing the date and time information in a human-readable format. The returned value points to an internal array whose validity or value may be altered by any subsequent call to or .

**示例**

```c
/* asctime example */
#include <stdio.h>      /* printf */
#include <time.h>       /* time_t, struct tm, time, localtime, asctime */

int main ()
{
  time_t rawtime;
  struct tm * timeinfo;

  time ( &rawtime );
  timeinfo = localtime ( &rawtime );
  printf ( "The current date/time is: %s", asctime (timeinfo) );

  return 0;
}
```

---

### `clock`

```c
clock_t clock (void);
```

**功能**　时钟程序

> Clock program

**说明**　返回由程序消耗的处理器时间。返回值以时钟 tick 表示，时钟 tick 是系统特定的固定长度的时间单位（每秒 CLOCKS_PER_SEC 个时钟 tick）。时钟的起始点在不同系统中可能不同，但通常与程序的执行（一般为启动）相关。要计算程序的实际处理时间，应将 clock 函数返回的值与之前调用同一函数返回的值进行比较。

> Returns the processor time consumed by the program. The value returned is expressed in clock ticks, which are units of time of a constant but system-specific length (with a relation of CLOCKS_PER_SEC clock ticks per second). The epoch used as reference by clock varies between systems, but it is related to the program execution (generally its launch). To calculate the actual processing time of a program, the value returned by clock shall be compared to a value returned by a previous call to the same function.

**返回**　自某个与特定程序执行相关的纪元以来的时钟 tick 数量。失败时，函数返回一个值。是定义在 中的一个类型别名，对应于基本类型。

> The number of clock ticks elapsed since an epoch related to the particular program execution. On failure, the function returns a value of . is a type defined in as an alias of a fundamental .

**示例**

```c
/* clock example: frequency of primes */
#include <stdio.h>      /* printf */
#include <time.h>       /* clock_t, clock, CLOCKS_PER_SEC */
#include <math.h>       /* sqrt */

int frequency_of_primes (int n) {
  int i,j;
  int freq=n-1;
  for (i=2; i<=n; ++i) for (j=sqrt(i);j>1;--j) if (i%j==0) {--freq; break;}
  return freq;
}

int main ()
{
  clock_t t;
  int f;
  t = clock();
  printf ("Calculating...\n");
  f = frequency_of_primes (99999);
  printf ("The number of primes lower than 100,000 is: %d\n",f);
  t = clock() - t;
  printf ("It took me %d clicks (%f seconds).\n",t,((float)t)/CLOCKS_PER_SEC);
  return 0;
}
```

---

### `ctime`

```c
char* ctime (const time_t * timer);
```

**功能**　将 time_t 值转换为字符串

> Convert time_t value to string

**说明**　将由 timer 指向的值解释为历法时间，并转换为包含相应时间日期（以本地时间表示）的人类可读版本的 C 字符串。返回的字符串格式如下：Www Mmm dd hh:mm:ss yyyy 其中，Www 是星期几，Mmm 是月份（字母表示），dd 是月中的日期，hh:mm:ss 是时间，yyyy 是年份。该字符串后跟一个换行符（'\n'），并以空字符结尾。此函数等同于：1 asctime(localtime(timer)) 用于自定义日期格式的替代方法，请参见 strftime。

> Interprets the value pointed by timer as a calendar time and converts it to a C-string containing a human-readable version of the corresponding time and date, in terms of local time. The returned string has the following format: Www Mmm dd hh:mm:ss yyyy Where Www is the weekday, Mmm the month (in letters), dd the day of the month, hh:mm:ss the time, and yyyy the year. The string is followed by a new-line character ('\n') and terminated with a null-character. This function is equivalent to: 1 asctime(localtime(timer)) For an alternative with custom date formatting, see strftime.

**参数**　计时器：指向一个类型为 time_t 的对象的指针，该对象包含一个时间值。time_t 是一种基本算术类型的时间别名，能够表示由 time 函数返回的时间。

> timer : Pointer to an object of type time_t that contains a time value. time_t is an alias of a fundamental arithmetic type capable of representing times as returned by function time.

**返回**　包含日期和时间信息的C字符串，以人类可读的格式表示。返回值指向一个内部数组，该数组的有效性或值可能在后续调用或其他函数时被更改。

> A C-string containing the date and time information in a human-readable format. The returned value points to an internal array whose validity or value may be altered by any subsequent call to or .

**示例**

```c
/* ctime example */
#include <stdio.h>      /* printf */
#include <time.h>       /* time_t, time, ctime */

int main ()
{
  time_t rawtime;

  time (&rawtime);
  printf ("The current local time is: %s", ctime (&rawtime));

  return 0;
}
```

---

### `difftime`

```c
double difftime (time_t end, time_t beginning);
```

**功能**　返回两个时间差值

> Return difference between two times

**说明**　计算开始时间和结束时间之间的差值（以秒为单位）。

> Calculates the difference in seconds between beginning and end.

**参数**　end : 时间间隔长度计算的上限。 beginning : 时间间隔长度计算的下限。如果描述的时间点晚于 end，则结果为负值。

> end : Higher bound of the time interval whose length is calculated. beginning : Lower bound of the time interval whose length is calculated. If this describes a time point later than end, the result is negative.

**返回**　结果以秒为单位，返回类型为浮点数。

> The result of in seconds as a floating-point value of type .

**示例**

```c
/* difftime example */
#include <stdio.h>      /* printf */
#include <time.h>       /* time_t, struct tm, difftime, time, mktime */

int main ()
{
  time_t now;
  struct tm newyear;
  double seconds;

  time(&now);  /* get current time; same as: now = time(NULL)  */

  newyear = *localtime(&now);

  newyear.tm_hour = 0; newyear.tm_min = 0; newyear.tm_sec = 0;
  newyear.tm_mon = 0;  newyear.tm_mday = 1;

  seconds = difftime(now,mktime(&newyear));

  printf ("%.f seconds since new year in the current timezone.\n", seconds);

  return 0;
}
```

---

### `gmtime`

```c
struct tm * gmtime (const time_t * timer);
```

**功能**　将 time_t 转换为 UTC 时间的 tm 结构

> Convert time_t to tm as UTC time

**说明**　使用由timer指向的值填充一个tm结构，使其包含表示相应时间的值，以UTC时间（即GMT时区的时间）表达。对于本地时间的替代方案，请参见localtime。

> Uses the value pointed by timer to fill a tm structure with the values that represent the corresponding time, expressed as a UTC time (i.e., the time at the GMT timezone). For a local time alternative, see localtime.

**参数**　计时器：指向一个类型为 time_t 的对象的指针，该对象包含一个时间值。time_t 是一种基本算术类型的时间别名，能够表示由 time 函数返回的时间。

> timer : Pointer to an object of type time_t that contains a time value. time_t is an alias of a fundamental arithmetic type capable of representing times as returned by function time.

**返回**　指向一个结构的指针，该结构的成员填充了与UTC时间表示对应的价值。返回值指向一个内部对象，该对象的有效性或值可能在后续调用或时被改变。

> A pointer to a structure with its members filled with the values that correspond to the UTC time representation of . The returned value points to an internal object whose validity or value may be altered by any subsequent call to or .

**示例**

```c
/* gmtime example */
#include <stdio.h>      /* puts, printf */
#include <time.h>       /* time_t, struct tm, time, gmtime */

#define MST (-7)
#define UTC (0)
#define CCT (+8)

int main ()
{
  time_t rawtime;
  struct tm * ptm;

  time ( &rawtime );

  ptm = gmtime ( &rawtime );

  puts ("Current time around the World:");
  printf ("Phoenix, AZ (U.S.) :  %2d:%02d\n", (ptm->tm_hour+MST)%24, ptm->tm_min);
  printf ("Reykjavik (Iceland) : %2d:%02d\n", (ptm->tm_hour+UTC)%24, ptm->tm_min);
  printf ("Beijing (China) :     %2d:%02d\n", (ptm->tm_hour+CCT)%24, ptm->tm_min);

  return 0;
}
```

---

### `localtime`

```c
struct tm * localtime (const time_t * timer);
```

**功能**　将 time_t 转换为本地时间的 tm 结构

> Convert time_t to tm as local time

**说明**　使用由timer指向的值填充一个tm结构，使其包含对应时间在本地时区的值。

> Uses the value pointed by timer to fill a tm structure with the values that represent the corresponding time, expressed for the local timezone.

**参数**　计时器：指向一个类型为 time_t 的对象的指针，该对象包含一个时间值。time_t 是一种基本算术类型的时间别名，能够表示由 time 函数返回的时间。

> timer : Pointer to an object of type time_t that contains a time value. time_t is an alias of a fundamental arithmetic type capable of representing times as returned by function time.

**返回**　指向一个结构的指针，该结构的成员填充了与当前本地时间表示对应的价值。返回值指向一个内部对象，该对象的有效性或值可能在后续调用或时被改变。

> A pointer to a structure with its members filled with the values that correspond to the local time representation of . The returned value points to an internal object whose validity or value may be altered by any subsequent call to or .

**示例**

```c
/* localtime example */
#include <stdio.h>      /* puts, printf */
#include <time.h>       /* time_t, struct tm, time, localtime */

int main ()
{
  time_t rawtime;
  struct tm * timeinfo;

  time (&rawtime);
  timeinfo = localtime (&rawtime);
  printf ("Current local time and date: %s", asctime(timeinfo));

  return 0;
}
```

---

### `mktime`

```c
time_t mktime (struct tm * timeptr);
```

**功能**　将tm结构转换为time_t

> Convert tm structure to time_t

**说明**　返回由 timeptr 指向的 tm 结构表示的本地时间的时间值 time_t（timeptr 可能会被修改）。此函数执行与 localtime 相反的转换。timeptr 成员 tm_wday 和 tm_yday 的值被忽略，其他成员的值即使超出有效范围也会被解释（参见 struct tm）。例如，tm_mday 可能包含大于 31 的值，这些值会被相应地解释为所选月份最后一天之后的天数。调用此函数时，如果 timeptr 成员的值超出范围或（对于 tm_wday 和 tm_yday）其值与由其他成员描述的日期不符，则会自动调整 timeptr 成员的值。

> Returns the value of type time_t that represents the local time described by the tm structure pointed by timeptr (which may be modified). This function performs the reverse translation that localtime does. The values of the members tm_wday and tm_yday of timeptr are ignored, and the values of the other members are interpreted even if out of their valid ranges (see struct tm). For example, tm_mday may contain values above 31, which are interpreted accordingly as the days that follow the last day of the selected month. A call to this function automatically adjusts the values of the members of timeptr if they are off-range or -in the case of tm_wday and tm_yday- if they have values that do not match the date described by the other members.

**参数**　timeptr : 指向一个包含分解后的历元组件的 tm 结构的指针（参见 struct tm）。

> timeptr : Pointer to a tm structure that contains a calendar time broken down into its components (see struct tm).

**返回**　对应于传递的历时时钟值。如果历时时钟值无法表示，则返回一个特定值。

> A value corresponding to the calendar time passed as argument. If the calendar time cannot be represented, a value of is returned.

**示例**

```c
/* mktime example: weekday calculator */
#include <stdio.h>      /* printf, scanf */
#include <time.h>       /* time_t, struct tm, time, mktime */

int main ()
{
  time_t rawtime;
  struct tm * timeinfo;
  int year, month ,day;
  const char * weekday[] = { "Sunday", "Monday",
                             "Tuesday", "Wednesday",
                             "Thursday", "Friday", "Saturday"};

  /* prompt user for date */
  printf ("Enter year: "); fflush(stdout); scanf ("%d",&year);
  printf ("Enter month: "); fflush(stdout); scanf ("%d",&month);
  printf ("Enter day: "); fflush(stdout); scanf ("%d",&day);

  /* get current timeinfo and modify it to the user's choice */
  time ( &rawtime );
  timeinfo = localtime ( &rawtime );
  timeinfo->tm_year = year - 1900;
  timeinfo->tm_mon = month - 1;
  timeinfo->tm_mday = day;

  /* call mktime: timeinfo->tm_wday will be set */
  mktime ( timeinfo );

  printf ("That day is a %s.\n", weekday[timeinfo->tm_wday]);

  return 0;
}
```

---

### `strftime`

```c
size_t strftime (char* ptr, size_t maxsize, const char* format, const struct tm* timeptr );
```

**功能**　将时间格式化为字符串

> Format time as string

**说明**　将格式字符串 format 的内容复制到 ptr，并将其格式说明符扩展为表示由 timeptr 描述的时间的相应值，限制字符数为 maxsize。

> Copies into ptr the content of format, expanding its format specifiers into the corresponding values that represent the time described in timeptr, with a limit of maxsize characters.

**参数**　ptr : 指向目标数组，结果C字符串将被复制到这里。 maxsize : 要复制到ptr的最大字符数，包括终止的空字符。 format : 包含任意组合的普通字符和格式说明符的C字符串。这些格式说明符将由函数替换为表示timeptr指定时间的相应值。它们都以百分号（%）开头，如下所示： specifier  替换为  示例 %a      缩写周名称    *Thu %AF     完整周名称    * Thursday %b      缩写月名称    *Aug %B     完整月名称    *August %c     日期和时间表示    *Thu Aug 23 14:55:02 2001 %C     年份除以100并截断为整数（00-99）    20 %d      月份中的天数，带前导零（01-31）    23 %D     简短的MM/DD/YY日期，等同于%m/%d/%y    08/23/01 %e      月份中的天数，带空格填充（ 1-31）    23 %F     简短的YYYY-MM-DD日期，等同于%Y-%m-%d    2001-08-23 %g      基于周年的年份，最后两位数字（00-99）    01 %G     基于周年的年份    2001 %h      缩写月名称    *（与%b相同）    Aug %H     24小时格式的小时数（00-23）    14 %I     12小时格式的小时数（01-12）    02 %j      年中的天数（001-366）    235 %m      月份作为十进制数（01-12）    08 %M     分钟（00-59）    55 %n      换行符（'\n'）    %n %p      AM或PM标识    PM %r     12小时时钟时间    *02:55:02 pm %R     24小时HH:MM时间，等同于%H:%M    14:55 %S     秒（00-61）    02 %t      水平制表符（'\t'）    %t %T     ISO 8601时间格式（HH:MM:SS），等同于%H:%M:%S    14:55:02 %u      ISO 8601周中的天数，星期日为1（1-7）    4 %U     周中的天数，第一个星期日作为第一周的第一天（00-53）    33 %V     ISO 8601周数（01-53）    34 %w      周中的天数，星期日为0（0-6）    4 %W     周中的天数，第一个星期一作为第一周的第一天（00-53）    34 %x      日期表示    *08/23/01 %X      时间表示    *14:55:02 %y      年份的最后两位数字（00-99）    01 %Y     年份    2001 %z      ISO 8601时区相对于UTC的偏移（1分钟=1，1小时=100）。如果无法确定时区，则不输出任何字符    +100 %Z      时区名称或缩写    *（如果无法确定时区，则不输出任何字符）    CDT %%     百分号    % * 标记有星号（*）的说明符和子说明符由C99引入。自C99以来，可以在百分号（%）和说明符本身之间插入两个区域设置特定的修饰符来请求替代格式（如果适用）： Modifier  意义    应用到 E        使用区域设置的替代表示    %c %EC %Ex %EX %Ey %EY O        使用区域设置的替代数字符号    %Od %Oe %OH %OI %Om %OM %OS %Ou %OU %OV %Ow %OW %Oy timeptr : 指向一个tm结构，该结构包含分解的日历时间（参见struct tm）。

> ptr : Pointer to the destination array where the resulting C string is copied. maxsize : Maximum number of characters to be copied to ptr, including the terminating null-character. format : C string containing any combination of regular characters and special format specifiers. These format specifiers are replaced by the function to the corresponding values to represent the time specified in timeptr. They all begin with a percentage (%) sign, and are: specifierReplaced byExample %aAbbreviated weekday name *Thu %AFull weekday name * Thursday %bAbbreviated month name *Aug %BFull month name *August %cDate and time representation *Thu Aug 23 14:55:02 2001 %CYear divided by 100 and truncated to integer (00-99)20 %dDay of the month, zero-padded (01-31)23 %DShort MM/DD/YY date, equivalent to %m/%d/%y08/23/01 %eDay of the month, space-padded ( 1-31)23 %FShort YYYY-MM-DD date, equivalent to %Y-%m-%d2001-08-23 %gWeek-based year, last two digits (00-99)01 %GWeek-based year2001 %hAbbreviated month name * (same as %b)Aug %HHour in 24h format (00-23)14 %IHour in 12h format (01-12)02 %jDay of the year (001-366)235 %mMonth as a decimal number (01-12)08 %MMinute (00-59)55 %nNew-line character ('\n') %pAM or PM designationPM %r12-hour clock time *02:55:02 pm %R24-hour HH:MM time, equivalent to %H:%M14:55 %SSecond (00-61)02 %tHorizontal-tab character ('\t') %TISO 8601 time format (HH:MM:SS), equivalent to %H:%M:%S14:55:02 %uISO 8601 weekday as number with Monday as 1 (1-7)4 %UWeek number with the first Sunday as the first day of week one (00-53)33 %VISO 8601 week number (01-53)34 %wWeekday as a decimal number with Sunday as 0 (0-6)4 %WWeek number with the first Monday as the first day of week one (00-53)34 %xDate representation *08/23/01 %XTime representation *14:55:02 %yYear, last two digits (00-99)01 %YYear2001 %zISO 8601 offset from UTC in timezone (1 minute=1, 1 hour=100) If timezone cannot be determined, no characters+100 %ZTimezone name or abbreviation * If timezone cannot be determined, no charactersCDT %%A % sign% * The specifiers marked with an asterisk (*) are locale-dependent. Note: Yellow rows indicate specifiers and sub-specifiers introduced by C99. Since C99, two locale-specific modifiers can also be inserted between the percentage sign (%) and the specifier proper to request an alternative format, where applicable: ModifierMeaningApplies to EUses the locale's alternative representation%Ec %EC %Ex %EX %Ey %EY OUses the locale's alternative numeric symbols%Od %Oe %OH %OI %Om %OM %OS %Ou %OU %OV %Ow %OW %Oy timeptr : Pointer to a tm structure that contains a calendar time broken down into its components (see struct tm).

**返回**　如果结果的 C 字符串（包括终止的空字符在内）的长度不超过 ，则该函数返回复制到数组中的总字符数（不包括终止的空字符）。否则，该函数返回零，并且由指针 所指向的数组的内容将不确定。

> If the length of the resulting C string, including the terminating null-character, doesn't exceed , the function returns the total number of characters copied to (not including the terminating null-character). Otherwise, it returns zero, and the contents of the array pointed by are indeterminate.

**示例**

```c
/* strftime example */
#include <stdio.h>      /* puts */
#include <time.h>       /* time_t, struct tm, time, localtime, strftime */

int main ()
{
  time_t rawtime;
  struct tm * timeinfo;
  char buffer [80];

  time (&rawtime);
  timeinfo = localtime (&rawtime);

  strftime (buffer,80,"Now it's %I:%M%p.",timeinfo);
  puts (buffer);

  return 0;
}
```

---

### `time`

```c
time_t time (time_t* timer);
```

**功能**　获取当前时间

> Get current time

**说明**　获取当前历法时间，返回值类型为 time_t。如果参数不是空指针，函数还会将此值赋给 timer 所指向的对象。通常返回的值表示自1970年1月1日UTC午夜以来的秒数（即当前的Unix时间戳）。尽管库可能使用不同的时间表示方式，可移植程序不应直接使用此函数返回的值，而应始终依赖标准库中的其他函数将其转换为可移植类型（如 localtime、gmtime 或 difftime）。

> Get the current calendar time as a value of type time_t. The function returns this value, and if the argument is not a null pointer, it also sets this value to the object pointed by timer. The value returned generally represents the number of seconds since 00:00 hours, Jan 1, 1970 UTC (i.e., the current unix timestamp). Although libraries may use a different representation of time: Portable programs should not use the value returned by this function directly, but always rely on calls to other elements of the standard library to translate them to portable types (such as localtime, gmtime or difftime).

**参数**　计时器：指向一个时间值存储对象的指针，类型为time_t。或者，此参数可以是空指针，在这种情况下，该参数不被使用（函数仍然返回一个time_t类型的值作为结果）。

> timer : Pointer to an object of type time_t, where the time value is stored. Alternatively, this parameter can be a null pointer, in which case the parameter is not used (the function still returns a value of type time_t with the result).

**返回**　当前的历时时钟作为对象。如果参数不是有效值，则返回值与参数所指向位置存储的值相同。如果函数无法检索历时时钟，将返回一个空指针值。空指针是一个基本类型别名，能够表示时间。

> The current calendar time as a object. If the argument is not a , the return value is the same as the one stored in the location pointed by argument . If the function could not retrieve the calendar time, it returns a value of . is an alias of a fundamental capable of representing times.

**示例**

```c
/* time example */
#include <stdio.h>      /* printf */
#include <time.h>       /* time_t, struct tm, difftime, time, mktime */

int main ()
{
  time_t timer;
  struct tm y2k = {0};
  double seconds;

  y2k.tm_hour = 0;   y2k.tm_min = 0; y2k.tm_sec = 0;
  y2k.tm_year = 100; y2k.tm_mon = 0; y2k.tm_mday = 1;

  time(&timer);  /* get current time; same as: timer = time(NULL)  */

  seconds = difftime(timer,mktime(&y2k));

  printf ("%.f seconds since January 1, 2000 in the current timezone", seconds);

  return 0;
}
```

---

### 类型 / 宏

#### `clock_t`

**说明**　基本算术类型的一种别名，用于表示时钟跳数。时钟跳数是长度固定但系统特定的单位时间，类似于函数clock返回的时间单位。这是函数clock返回的类型。

> Alias of a fundamental arithmetic type capable of representing clock tick counts. Clock ticks are units of time of a constant but system-specific length, as those returned by function clock. This is the type returned by clock.

#### `CLOCKS_PER_SEC`

**说明**　这个宏展开为表示每秒时钟 tick 数的表达式。时钟 tick 是固定但由系统特定长度的时间单位，类似于函数 clock 返回的值。将时钟 tick 计数除以该表达式可得到秒数。此宏的类型未指定。此宏评估为 clock_t 类型的表达式。CLK_TCK 是这个宏的过时别名。

> This macro expands to an expression representing the number of clock ticks per second. Clock ticks are units of time of a constant but system-specific length, as those returned by function clock. Dividing a count of clock ticks by this expression yields the number of seconds. The type of this macro is unspecified. This macro evaluates to an expression of type clock_t. CLK_TCK is an obsolete alias of this macro.

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

#### `size_t`

**说明**　size_t 的别名之一。它是一种能够表示任何对象字节大小的无符号整数类型：size_t 是 sizeof 运算符返回的类型，并且在标准库中广泛用于表示大小和计数。在 `<ctime>` 中，size_t 用于函数 strftime 的参数 maxsize 和返回值，两者都用于表示字符的数量。

> Alias of one of the fundamental unsigned integer types. It is a type able to represent the size of any object in bytes: size_t is the type returned by the sizeof operator and is widely used in the standard library to represent sizes and counts. In `<ctime>`, it is used in the function strftime as the type of its parameter maxsize and as its return value. In both cases it is used to express counts of characters.

#### `struct tm`

**说明**　包含分解后的历法日期和时间的结构体。该结构体包含九个整数类型（int）的成员（不分顺序），分别是： - tm_sec：秒数，即分钟内的秒数 范围：0-61* - tm_min：分钟数，即小时内的分钟数 范围：0-59 - tm_hour：自午夜以来的小时数 范围：0-23 - tm_mday：月份中的日期数 范围：1-31 - tm_mon：自一月起的月份数 范围：0-11 - tm_year：自1900年起的年数 范围：整数 - tm_wday：自周日以来的天数 范围：0-6 - tm_yday：自一月一日以来的天数 范围：0-365 - tm_isdst：夏令时标志 范围：整数 夏令时标志（tm_isdst）大于零表示夏令时生效，等于零表示夏令时不生效，小于零表示信息不可用。 * tm_sec 通常范围为 0-59。额外的范围是为了某些系统能够容纳闰秒。

> Structure containing a calendar date and time broken down into its components. The structure contains nine members of type int (in any order), which are: MemberTypeMeaningRange tm_secintseconds after the minute0-61* tm_minintminutes after the hour0-59 tm_hourinthours since midnight0-23 tm_mdayintday of the month1-31 tm_monintmonths since January0-11 tm_yearintyears since 1900 tm_wdayintdays since Sunday0-6 tm_ydayintdays since January 10-365 tm_isdstintDaylight Saving Time flag MemberTypeMeaningRange tm_secintseconds after the minute0-60* tm_minintminutes after the hour0-59 tm_hourinthours since midnight0-23 tm_mdayintday of the month1-31 tm_monintmonths since January0-11 tm_yearintyears since 1900 tm_wdayintdays since Sunday0-6 tm_ydayintdays since January 10-365 tm_isdstintDaylight Saving Time flag The Daylight Saving Time flag (tm_isdst) is greater than zero if Daylight Saving Time is in effect, zero if Daylight Saving Time is not in effect, and less than zero if the information is not available. * tm_sec is generally 0-59. The extra range is to accommodate for leap seconds in certain systems.

#### `time_t`

**说明**　作为基本算术类型的一种别名，可以表示由函数time返回的时间。出于历史原因，它通常被实现为一个表示自1970年1月1日UTC午夜以来经过的秒数的整数值（即Unix时间戳）。尽管库可能使用其他时间表示法来实现这种类型，可移植程序不应直接使用该类型的值，而应始终依赖标准库函数将其转换为可移植类型。

> Alias of a fundamental arithmetic type capable of representing times, as those returned by function time. For historical reasons, it is generally implemented as an integral value representing the number of seconds elapsed since 00:00 hours, Jan 1, 1970 UTC (i.e., a unix timestamp). Although libraries may implement this type using alternative time representations. Portable programs should not use values of this type directly, but always rely on calls to elements of the standard library to translate them to portable types.

---

<a id="cuchar"></a>

## `<uchar.h>` / `<cuchar>`

### `c16rtomb`

```c
size_t c16rtomb ( char * pmb, char16_t c16, mbstate_t * ps );
```

**功能**　将16位字符转换为多字节序列

> Convert 16-bit character to multibyte sequence

**说明**　字符c16转换为其等效的多字节表示，并存储在由pmb指向的数组中。函数返回由pmb指向的等效多字节序列的长度（以字节为单位）。如果定义了__STD_UTF_16__，则c16应遵循UTF-16编码。该函数使用并更新由ps描述的移位状态。如果ps是空指针，则函数使用其自己的内部移位状态，该状态仅在调用此函数时根据需要进行更改。如果c16是一个空的16位字符，函数将重置移位状态并存储一个空字节，前面可能有必要的移位序列以恢复初始移位状态。如果pmb是空指针，函数也将重置移位状态（忽略参数c16）。这是wcrtomb的char16_t版本（`<cwchar>`）。

> The 16-bit character c16 is translated to its multibyte equivalent and stored in the array pointed by pmb. The function returns the length in bytes of the equivalent multibyte sequence pointed by pmb. If the __STD_UTF_16__ is defined, c16 shall follow UTF-16 encoding. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If c16 is a null 16-bit character, the function resets the shift state and stores a null byte, preceded by any shift sequence needed to restore the initial shift state. A call to the function with a null pointer as pmb also resets the shift state (and ignores parameter c16). This is the char16_t version of wcrtomb (`<cwchar>`).

**参数**　pmb : 指向足够容纳一个多字节序列的数组的指针。当前区域设置中字符的最大多字节序列长度为 MB_CUR_MAX 字节。或者，可以使用空指针调用该函数，在这种情况下，函数会重置转换状态（即 ps 或其自身的内部状态）到初始状态并返回零。 c16 : 类型为 char16_t 的 16 位字符。 ps : 指向一个 mbstate_t 对象的指针，定义了转换状态。

> pmb : Pointer to an array large enough to hold a multibyte sequence. The maximum length of a multibyte sequence for a character in the current locale is MB_CUR_MAX bytes. Alternativelly, the function may be called with a null pointer, in which case the function resets the shift state (either ps or its own internal state) to the initial state and returns zero. c16 : 16-bit character of type char16_t. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　写入的多字节序列的大小（以字节计），包括任何移位字符。这可能为零。如果没有字符对应，函数返回并设置errno。如果p是一个空指针，函数不会在p处存储任何字节，并且返回零。

> The size of the multibyte sequence written at (in bytes), including any shift characters. This may be zero. If there is no character correspondence, the function returns and sets to . If is a null pointer, the function stores no bytes at , and thus returns zero.

**示例**

```c
/* c16rtomb example */
#include <wchar.h>
#include <uchar.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
  const char16_t* pt = u"Juan Souli\u00e9";
  char buffer [MB_CUR_MAX];
  int i;
  size_t length;
  mbstate_t mbs;

  mbrlen (NULL,0,&mbs);   /* initialize mbs */

  while (*pt) {
    length = c16rtomb(buffer,*pt,&mbs);
    if ((length==0)||(length>MB_CUR_MAX)) break;
    for (i=0;i<length;++i) putchar (buffer[i]);
    ++pt;
  }

  return 0;
}
```

---

### `c32rtomb`

```c
size_t c32rtomb ( char * pmb, char32_t c32, mbstate_t * ps );
```

**功能**　将32位字符转换为多字节序列

> Convert 32-bit character to multibyte sequence

**说明**　字符c32转换为其等效的多字节表示，并存储在由pmb指向的数组中。该函数返回等效多字节序列（由pmb指向）的长度（以字节为单位）。如果定义了__STD_UTF_32__，则c32应遵循UTF-32编码。该函数使用并更新由ps描述的移位状态。如果ps是空指针，则函数使用其自己的内部移位状态，该状态仅在调用此函数时根据需要进行更改。如果c32是一个空的32位字符，函数将重置移位状态并存储一个空字节，前面可能有必要的移位序列以恢复初始移位状态。当pmb为null指针时，函数也会重置移位状态（忽略参数c32）。这是wcrtomb的char32_t版本（`<cwchar>`）。

> The 32-bit character c32 is translated to its multibyte equivalent and stored in the array pointed by pmb. The function returns the length in bytes of the equivalent multibyte sequence pointed by pmb. If the __STD_UTF_32__ is defined, c32 shall follow UTF-32 encoding. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If c32 is a null 32-bit character, the function resets the shift state and stores a null byte, preceded by any shift sequence needed to restore the initial shift state. A call to the function with a null pointer as pmb also resets the shift state (and ignores parameter c32). This is the char32_t version of wcrtomb (`<cwchar>`).

**参数**　pmb : 指向足够容纳一个多字节序列的数组的指针。当前区域设置中字符的最大多字节序列长度为 MB_CUR_MAX 字节。或者，可以使用空指针调用该函数，在这种情况下，函数会重置转换状态（即 ps 或其自身的内部状态）到初始状态并返回零。 c32 : 类型为 char32_t 的 32 位字符。 ps : 指向一个 mbstate_t 对象的指针，定义了转换状态。

> pmb : Pointer to an array large enough to hold a multibyte sequence. The maximum length of a multibyte sequence for a character in the current locale is MB_CUR_MAX bytes. Alternativelly, the function may be called with a null pointer, in which case the function resets the shift state (either ps or its own internal state) to the initial state and returns zero. c32 : 32-bit character of type char32_t. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　写入的多字节序列的大小（以字节计），包括任何移位字符。这可能为零。如果没有字符对应，函数返回并设置errno。如果p是一个空指针，函数不会在p处存储任何字节，并且返回零。

> The size of the multibyte sequence written at (in bytes), including any shift characters. This may be zero. If there is no character correspondence, the function returns and sets to . If is a null pointer, the function stores no bytes at , and thus returns zero.

**示例**

```c
/* c32rtomb example */
#include <wchar.h>
#include <uchar.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
  const char32_t* pt = U"Juan Souli\u00e9";
  char buffer [MB_CUR_MAX];
  int i;
  size_t length;
  mbstate_t mbs;

  mbrlen (NULL,0,&mbs);   /* initialize mbs */

  while (*pt) {
    length = c32rtomb(buffer,*pt,&mbs);
    if ((length==0)||(length>MB_CUR_MAX)) break;
    for (i=0;i<length;++i) putchar (buffer[i]);
    ++pt;
  }

  return 0;
}
```

---

### `mbrtoc16`

```c
size_t mbrtoc16 ( char16_t * pc16, const char * pmb, size_t max, mbstate_t * ps);
```

**功能**　将多字节序列转换为16位字符

> Convert multibyte sequence to 16-bit character

**说明**　由指针 pmb 指向的多字节字符被转换为 16 位字符，并存储在由指针 pc16 指向的位置。该函数返回多字节字符的字节数（最多 max 字节）。如果定义了宏 __STD_UTF_16__，则存储在 pc16 处的字符遵循 UTF-16 编码。该函数使用并更新由指针 ps 描述的移位状态。如果 ps 是空指针，则函数使用其自己的内部移位状态，仅在此函数调用时由该函数改变。如果获得的字符等同于空 16 位字符，则函数重置移位状态并返回零（在 pc16 处存储空 16 位字符）。如果 pmb 为空指针，则也重置移位状态，忽略参数 pc16 和 max（不存储任何字符在 pc16 处）。这是 mbrtowc 函数的 char16_t 版本（`<cwchar>`）。

> The multibyte character pointed by pmb is converted to a 16-bit character and stored at the location pointed by pc16. The function returns the length in bytes of the multibyte character (up to max). If the __STD_UTF_16__ macro is defined, the resulting character stored at pc16 follows UTF-16 encoding. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If the character obtained is equivalent to the null 16-bit character, the function resets the shift state and returns zero (after storing the null 16-bit character at pc16). A call to the function with a null pointer as pmb also resets the shift state, ignoring parameters pc16 and max (no character is stored at pc16). This is the char16_t version of mbrtowc (`<cwchar>`).

**参数**　pc16 : 指向类型为 char16_t 的对象的指针。 alternativelly，此参数可以是空指针，在这种情况下，函数不会存储 char16_t 转换，但仍然返回字符的字节长度。 pmb : 指向多字节字符第一个字节的指针。 alternativelly，可以调用此函数并传入空指针，在这种情况下，函数重置转换状态（ps 或其自身的内部状态）到初始状态并返回零。 max : 从 pmb 读取的最大字节数。 宏常量 MB_CUR_MAX 定义了在当前区域设置下可以组成的多字节字符的最大字节数。 size_t 是无符号整数类型。 ps : 指向一个 mbstate_t 对象的指针，定义了转换状态。

> pc16 : Pointer to an object of type char16_t. Alternativelly, this argument can be a null pointer, in which case the function does not store the char16_t translation, but still returns the length in bytes of the character. pmb : Pointer to the first byte of a multibyte character. Alternativelly, the function may be called with a null pointer, in which case the function resets the shift state (either ps or its own internal state) to the initial state and returns zero. max : Maximum number of bytes to read from pmb. The macro constant MB_CUR_MAX defines the maximum number of bytes that can form a multibyte character under the current locale settings. size_t is an unsigned integral type. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　从使用的字节数生成16位字符。如果这是最后一个字节，或者指针是空指针，则函数返回零（在第一种情况下，该字节存储在）。如果多字节序列需要超过一个字节来表示，并且尚未存储所有字节，则函数返回，并在适当的位置存储移位字符。下次调用此函数时，相同的参数指向相同地址，将生成多字节序列所需字符的下一个字符。如果前几个字符形成一个不完整的（但可能是有效的）多字节字符，则函数返回（没有值存储在）。否则，如果由指针指向的字符不形成有效的多字节字符（或其一部分），则函数返回，并设置（没有值存储在）。注意，是无符号整数类型，因此所有可能返回的值都不小于零。

> The number of bytes from used to produce the 16-bit character. If this was the , or if is a null pointer, the function returns zero (in the first case, the is stored at ). If the multibyte sequence needs more than one to be represented and not all have yet been stored, the function returns after storing the appropriate shift character at . The next call to this function with the same argument pointing to the same address as shall produce the next character in the sequence of characters needed to represent the multibyte sequence. If the first characters of form an incomplete (but potentially valid) multibyte character, the function returns (no value is stored at ). Otherwise, if the characters pointed by do not form a valid multibyte character (or the beginning of one), the function returns and sets to (no value is stored at ). Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

*（原站未提供示例）*

---

### `mbrtoc32`

```c
size_t mbrtoc32 ( char32_t * pc32, const char * pmb, size_t max, mbstate_t * ps);
```

**功能**　将多字节序列转换为32位字符

> Convert multibyte sequence to 32-bit character

**说明**　由指针 pmb 指向的多字节字符被转换为 32 位字符，并存储在由指针 pc32 指向的位置。该函数返回多字节字符的字节数（最多 max 字节）。如果定义了 __STD_UTF_32__ 宏，则存储在 pc32 处的字符遵循 UTF-32 编码。该函数使用并更新由指针 ps 描述的移位状态。如果 ps 是空指针，则函数使用其自己的内部移位状态，仅在此函数调用时由该函数改变。如果获得的字符等同于空 32 位字符，则函数重置移位状态并返回零（在 pc32 处存储空 32 位字符）。当 pmb 为空指针时，函数也会重置移位状态，忽略参数 pc32 和 max（不存储任何字符在 pc32 处）。这是 mbrtowc 函数的 char32_t 版本。

> The multibyte character pointed by pmb is converted to a 32-bit character and stored at the location pointed by pc32. The function returns the length in bytes of the multibyte character (up to max). If the __STD_UTF_32__ macro is defined, the resulting character stored at pc32 follows UTF-32 encoding. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If the character obtained is equivalent to the null 32-bit character, the function resets the shift state and returns zero (after storing the null 32-bit character at pc32). A call to the function with a null pointer as pmb also resets the shift state, ignoring parameters pc32 and max (no character is stored at pc32). This is the char32_t version of mbrtowc (`<cwchar>`).

**参数**　pc32 : 指向类型为 char32_t 的对象的指针。 alternativelly，此参数可以是空指针，在这种情况下，函数不会存储 char32_t 转换，但仍然返回字符的字节长度。 pmb : 指向多字节字符第一个字节的指针。 alternativelly，可以调用此函数并传入空指针，在这种情况下，函数重置转换状态（ps 或其自身的内部状态）到初始状态并返回零。 max : 从 pmb 读取的最大字节数。 宏常量 MB_CUR_MAX 定义了在当前区域设置下可以形成的多字节字符的最大字节数。 size_t 是无符号整数类型。 ps : 指向一个 mbstate_t 对象的指针，定义了转换状态。

> pc32 : Pointer to an object of type char32_t. Alternativelly, this argument can be a null pointer, in which case the function does not store the char32_t translation, but still returns the length in bytes of the character. pmb : Pointer to the first byte of a multibyte character. Alternativelly, the function may be called with a null pointer, in which case the function resets the shift state (either ps or its own internal state) to the initial state and returns zero. max : Maximum number of bytes to read from pmb. The macro constant MB_CUR_MAX defines the maximum number of bytes that can form a multibyte character under the current locale settings. size_t is an unsigned integral type. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　从使用的字节数生成32位字符。如果这是最后一个字节，或者指针是空指针，则函数返回零（在第一种情况下，该字节存储在）。如果多字节序列需要超过一个字节来表示（在UTF-32中不可能），且尚未存储所有字节，则函数返回，并在适当的位置存储移位字符。下次调用此函数时，使用相同参数指向同一地址，将生成多字节序列所需字符的下一个字符。如果前几个字符形成一个不完整的（但可能是有效的）多字节字符，则函数返回（没有值存储在）。否则，如果由指针指向的字符不形成有效的多字节字符（或其一部分），则函数返回，并设置（没有值存储在）。注意，是无符号整数类型，因此所有可能返回的值都不小于零。

> The number of bytes from used to produce the 32-bit character. If this was the , or if is a null pointer, the function returns zero (in the first case, the is stored at ). If the multibyte sequence needs more than one to be represented (which not possible on UTF-32) and not all have yet been stored, the function returns after storing the appropriate shift character at . The next call to this function with the same argument pointing to the same address as shall produce the next character in the sequence of characters needed to represent the multibyte sequence. If the first characters of form an incomplete (but potentially valid) multibyte character, the function returns (no value is stored at ). Otherwise, if the characters pointed by do not form a valid multibyte character (or the beginning of one), the function returns and sets to (no value is stored at ). Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

*（原站未提供示例）*

---

<a id="cwchar"></a>

## `<wchar.h>` / `<cwchar>`

### `btowc`

```c
wint_t btowc (int c);
```

**功能**　将单字节字符转换为宽字符

> Convert single byte character to wide character

**说明**　如果且仅当字节值 c 是初始状态下多字节序列的有效单字节字符时，返回其宽字符表示；否则，返回 WEOF。

> Returns the wide character representation of the byte value c if (and only if) c is a valid multibyte character with a length of a single byte in the initial state of a multibyte sequence. Otherwise, it returns WEOF.

**参数**　C：字节（作为多字节序列的一部分）的 int 促进。该值内部转换为无符号字符以供解释。

> c : The int promotion of a byte (as in a multibyte sequence). The value is internally converted to an unsigned char to be interpreted.

**返回**　如果是一个有效的单字节字符，并且处于多字节序列的初始移位状态，则该函数返回其表示（类型转换为类型的一个值）。如果为 或者不是一个有效的单字节表示，则该函数返回 。

> If is a valid single-byte character in the initial shift state of a multibyte sequence, the function returns its representation as a (type-casted to a value of type ). If is , or if is not a valid single-byte representation, the function returns .

**示例**

```c
/* btowc example */
#include <wchar.h>

int main()
{
  int i,num;
  const char mbs [] = "btowc example";

  num=0;
  for (i=0; i<sizeof(mbs); ++i)
    if (btowc(mbs[i]) != WEOF) ++num;

  wprintf (L"mbs contains %d single-byte characters.\n",num);

  return 0;
}
```

---

### `fgetwc`

```c
wint_t fgetwc (FILE * stream);
```

**功能**　从流中获取宽字符

> Get wide character from stream

**说明**　返回指定流的内部位置指示器所指向的宽字符。然后将内部位置指示器进移到下一个宽字符。由于宽字符在外存文件中由多字节字符表示，该函数可能需要从文件读取多个字节，并将这些字节解释为单个字符，就像调用了 mbrtowc 并传入流的内部 mbstate_t 对象一样。如果读取的字节序列无法解释为有效的多字节字符（或没有足够的字节来组成一个宽字符），该函数返回 WEOF，并将 errno 设置为 EILSEQ。如果在调用时流已到达文件末尾，该函数返回 WEOF 并设置流的文件结束指示器（feof）。如果发生读取错误，该函数返回 WEOF 并设置流的错误指示器（ferror）。fgetwc 和 getwc 相同，只是 getwc 在某些库中可能实现为宏。这是 fgetc 的宽字符等效版本（`<cstdio>`）。

> Returns the wide character currently pointed by the internal position indicator of the specified stream. The internal position indicator is then advanced to the next wide character. Because wide characters are represented by multibyte characters in external files, the function may involve reading several bytes from the file, which are interpreted as a single character as if mbrtowc was called with the stream's internal mbstate_t object. If the sequence of bytes read cannot be interpreted as a valid multibyte character (or there were too few bytes available to compose a wide character), the function returns WEOF and sets EILSEQ as the value of errno. If the stream is at the end-of-file when called, the function returns WEOF and sets the end-of-file indicator for the stream (feof). If a read error occurs, the function returns WEOF and sets the error indicator for the stream (ferror). fgetwc and getwc are equivalent, except that getwc may be implemented as a macro in some libraries. This is the wide character equivalent of fgetc (`<cstdio>`).

**参数**　流：指向一个FILE对象的指针，该对象标识输入流。该流尚未确定方向，也不应是宽字符方向（流的第一个I/O操作将确定它是字节方向还是宽字符方向，参见fwide）。

> stream : Pointer to a FILE object that identifies an input stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　成功时，读取的字符被返回（提升为类型值）。返回类型是为了容纳特殊值，该值表示失败：如果读取的字节序列不能解释为有效的宽字符，函数返回，并设置errno。如果位置指示器位于EOF处，函数返回，并设置ferror( )。如果发生读取错误，函数也返回，但设置其errno值。

> On success, the character read is returned (promoted to a value of type ). The return type is to accommodate for the special value , which indicates failure: If the sequence of bytes read cannot be interpreted as a valid wide character, the function returns and sets to . If the position indicator was at the , the function returns and sets the ( ) of . If a reading error happens, the function also returns , but sets its ( ) instead.

**示例**

```c
/* fgetwc example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  FILE * pFile;
  wint_t wc;
  int n = 0;
  pFile=fopen ("myfile.txt","r");
  if (pFile!=NULL)
  {
    do {
      wc = fgetwc (pFile);
      if (wc == L'$') n++;
    } while (wc != WEOF);
    fclose (pFile);
    wprintf (L"The file contains %d dollar sign characters ($).\n",n);
  }
  return 0;
}
```

---

### `fgetws`

```c
wchar_t* fgetws (wchar_t* ws, int num, FILE* stream);
```

**功能**　从流中获取宽字符串

> Get wide string from stream

**说明**　从流中读取宽字符并将其存储为C宽字符串，直到读取了(num-1)个字符或遇到换行符或文件结束，以先发生者为准。换行符宽字符会使fgetws停止读取，但函数会将其视为有效字符并包含在复制到ws的字符串中。复制到ws的字符后会自动附加一个终止空字符。文件中的宽字符外部表示为多字节字符：这些字符会被翻译成mbrtowc调用的形式（使用流的内部mbstate_t对象）。该函数的行为类似于使用fgetwc从流中读取字符。这是fgets的宽字符版本（`<cstdio>`）。

> Reads wide characters from stream and stores them as a C wide string into ws until (num-1) characters have been read or either a newline or the end-of-file is reached, whichever happens first. A newline wide character makes fgetws stop reading, but it is considered a valid character by the function and included in the string copied to ws. A terminating null character is automatically appended after the characters copied to ws. The external representation of wide characters in files are multibyte characters: These are translated as if mbrtowc was called (using the stream's internal mbstate_t object). The function behaves as if fgetwc was used to read the characters from the stream. This is the wide character equivalent of fgets (`<cstdio>`).

**参数**　ws : 指向一个 wchar_t 数组，读取的宽字符串将被复制到该数组中。 num : 最大字符数，包括终止的空字符。 stream : 指向一个 FILE 对象，标识输入流。可以使用 stdin 从标准输入读取。该流尚未确定方向，或为宽方向（第一个 I/O 操作确定流是字节方向还是宽方向，参见 fwide）。

> ws : Pointer to an array of wchar_t where the wide string read is copied. num : Maximum number of characters to be copied into str (including the terminating null-character). stream : Pointer to a FILE object that identifies an input stream. stdin can be used as argument to read from the standard input. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　函数在成功时返回。如果在尝试读取字符时遇到EOF，errno将被设置（EOF）。如果在读取任何字符之前遇到EOF，返回的指针将是空指针（且的内容保持不变）。如果发生读取错误，errno将被设置，并返回空指针（但被指向的内容可能已改变）。

> On success, the function returns . If the is encountered while attempting to read a character, the is set ( ). If this happens before any characters could be read, the pointer returned is a null pointer (and the contents of remain unchanged). If a read error occurs, the ( ) is set and a null pointer is also returned (but the contents pointed by may have changed).

**示例**

```c
/* fgetws example */
#include <stdio.h>

int main()
{
   FILE * pFile;
   wchar_t mystring [100];

   pFile = fopen ("myfile.txt" , "r");
   if (pFile != NULL)
   {
     if ( fgetws (mystring , 100 , pFile) != NULL )
       fputws ( mystring, stdout );
     fclose (pFile);
   }
   return 0;
}
```

---

### `fputwc`

```c
wint_t fputwc (wchar_t wc, FILE * stream);
```

**功能**　将宽字符写入流

> Write wide character to stream

**说明**　将宽字符 wc 写入流，并使文件位置指示器前进。由于外部文件中的宽字符由多字节字符表示，该函数可能会像调用 wcrtomb 一样，将 wc 转换为流的内部 mbstate_t 对象并写入多个字节到文件中。如果宽字符无法使用多字节编码表示，该函数返回 WEOF 并设置 errno 的值为 EILSEQ。如果发生写入错误，该函数返回 WEOF 并设置流的错误指示器（ferror）。fputwc 和 putwc 相同，只是在某些库中，putwc 可能被实现为宏。这是 fputc 的宽字符等价物（`<cstdio>`）。

> Writes the wide character wc to the stream and advances the position indicator. Because wide characters are represented by multibyte characters in external files, the function may involve writing several bytes to the file, as if wcrtomb was called to translate wc with the stream's internal mbstate_t object. If the wide character cannot be represented using the multibyte encoding, the function returns WEOF and sets EILSEQ as the value of errno. If a writing error occurs, the function returns WEOF and sets the error indicator for the stream (ferror). fputwc and putwc are equivalent, except that putwc may be implemented as a macro in some libraries. This is the wide character equivalent of fputc (`<cstdio>`).

**参数**　wc : 要写的宽字符。 stream : 指向一个 FILE 对象的指针，该对象标识一个输出流。该流尚未确定方向，或已处于宽字符方向（第一个 I/O 操作确定流是字节方向还是宽字符方向，参见 fwide）。

> wc : The wide character to write. stream : Pointer to a FILE object that identifies an output stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　成功时，返回写入的字符（提升为类型值）。返回类型用于容纳特殊值，该值表示失败：如果宽字符无法解释为有效的多字节字符，函数返回，并设置errno。如果发生写入错误，函数也返回，并设置errno。

> On success, the character written is returned ( promoted to a value of type ). The return type is to accommodate for the special value , which indicates failure: If the wide character could not be interpreted as a valid multibyte character, the function returns and sets to . If a writing error occurs, the function also returns and the ( ) is set.

**示例**

```c
/* fputwc example */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  wchar_t wc;

  pFile = fopen ("example.txt","w");
  if (pFile!=NULL) {

    for (wc = L'A' ; wc <= L'Z' ; ++wc)
      fputwc ( wc , pFile );

    fclose (pFile);
  }
  return 0;
}
```

---

### `fputws`

```c
int fputws (const wchar_t* ws, FILE* stream);
```

**功能**　将宽字符串写入流

> Write wide string to stream

**说明**　将由 ws 指向的宽 C 字符串写入流。函数从 ws 指定的地址开始复制，直到遇到终止的空宽字符为止。该终止的空宽字符不会被复制到流中。文件中的宽字符外部表示为多字节字符：这些字符通过调用 wcrtomb 转换获得（使用流的内部 mbstate_t 对象）。这是 fputws 的宽字符等价物（`<cstdio>`）。

> Writes the wide C string pointed by ws to the stream. The function begins copying from the address specified (ws) until it reaches the terminating null wide character. This terminating null wide character is not copied to the stream. The external representation of wide characters in files are multibyte characters: These are obtained as if wcrtomb was called to convert each wide character (using the stream's internal mbstate_t object). This is the wide character equivalent of fputs (`<cstdio>`).

**参数**　ws : C 宽字符串，用于写入流中。 stream : 指向一个 FILE 对象的指针，该对象标识一个输出流。该流尚未确定方向，或为宽方向（首次 I/O 操作确定流是字节方向还是宽方向，参见 fwide）。

> ws : C wide string with the content to write to the stream. stream : Pointer to a FILE object that identifies an output stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　成功时返回非负值。如果发生多字节字符编码错误，将设置并返回。如果发生写入错误，函数将设置，并也返回。

> On success, a non-negative value is returned. If a multibyte character encoding error occurs, is set to and is returned. If a writing error occurs, the function sets the ( ) and also returns .

**示例**

```c
/* fputws example */
#include <stdio.h>

int main ()
{
   FILE * pFile;
   wchar_t sentence [256];

   wprintf (L"Enter sentence to append: ");
   fgetws (sentence,255,stdin);
   pFile = fopen ("mylog.txt","a");
   fputws (sentence,pFile);
   fclose (pFile);
   return 0;
}
```

---

### `fwide`

```c
int fwide (FILE* stream, int mode);
```

**功能**　流方向

> Stream orientation

**说明**　确定流的方向，如果流尚未确定方向，则根据 mode 的值可能设置其方向。当打开时，流没有方向（包括 stdin、stdout 和 stderr）。但首次进行 I/O 操作会自动设置其方向：如果是字节定向函数（定义在 `<cstdio>` 中），则流变为字节定向；如果是宽字符定向函数（定义在 `<cwchar>` 中），则流变为宽字符定向。通过调用此函数，可以在任何 I/O 操作之前显式地确定其方向。对已具有方向的流调用此函数无法更改其方向（仅在调用 freopen 后，具有已确定方向的流才能更改其方向）。通过将 mode 设为零，可以使用此函数获取流的当前方向。

> Determines the orientation of stream, and if it has not yet an established orientation, it may be set, depending on the value of mode. When open, streams have no orientation (including stdin, stdout and stderr). But the first i/o operation performed on one automatically sets its orientation: if it is a byte-oriented function (defined in `<cstdio>`), the stream becomes byte-oriented; if it is a wide-oriented function (defined in `<cwchar>`), the stream becomes wide-oriented. By calling this function, the orientation can be explicitly established before any i/o operation. Calling this function on a stream that already has an orientation cannot change it (only after a call to freopen can a stream with an established orientation change it). The function can be used to obtain the current orientation of a stream by using zero as mode.

**参数**　流：指向一个FILE对象的指针，该对象标识一个流。 模式：可以指定方向：模式为零不会改变流的方向。模式大于零会使流变为宽字符方向。模式小于零会使流变为字节方向。

> stream : Pointer to a FILE object that identifies a stream. mode : May specify an orientation: A mode of zero does not change the orientation of the stream. A mode greater than zero makes the stream wide-oriented. A mode less than zero makes the stream byte-oriented.

**返回**　函数返回值取决于调用后的流方向：

> The function returns a value depending on the stream orientation after the call:

**示例**

```c
/* fwide example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  FILE * pFile;
  int ret;

  pFile = fopen ("myfile.txt","a");
  if (pFile) {
    fwide (pFile,1);
    ret = fwide (pFile,0);
    if (ret>0) puts ("The stream is wide-oriented");
    else if (ret<0) puts ("The stream is byte-oriented");
    else puts ("The stream is not oriented");
    fclose (pFile);
  }
  return 0;
}
```

---

### `fwprintf`

```c
int fwprintf (FILE* stream, const wchar_t* format, ...);
```

**功能**　将格式化数据写入流

> Write formatted data to stream

**说明**　将由 format 指向的 C 宽字符串写入流。如果 format 包含格式说明符（以 % 开头的子序列），则 format 后面的额外参数将被格式化并插入到结果字符串中，替换其相应的说明符。在 format 参数之后，函数期望至少有与 format 中指定的数量相同的额外参数。文件中宽字符的外部表示为多字节字符：这些字符通过调用 wcrtomb（使用流的内部 mbstate_t 对象）来转换每个宽字符获得。这是 fprintf 的宽字符等价物（`<cstdio>`）。

> Writes the C wide string pointed by format to the stream. If format includes format specifiers (subsequences beginning with %), the additional arguments following format are formatted and inserted in the resulting string replacing their respective specifiers. After the format parameter, the function expects at least as many additional arguments as specified by format. The external representation of wide characters in files are multibyte characters: These are obtained as if wcrtomb was called to convert each wide character (using the stream's internal mbstate_t object). This is the wide character equivalent of fprintf (`<cstdio>`).

**参数**　流：指向一个FILE对象的指针，该对象标识一个输出流。该流尚未确定方向，也不应是宽方向（首次I/O操作将确定流的方向，是字节方向还是宽方向，参见fwide）。 格式：C宽字符串，包含遵循printf中format格式相同规范但使用宽字符的格式字符串（参见printf详细了解）。注意，所有格式说明符与printf中的含义相同；因此，应使用%lc来写入宽字符（而非%c），以及使用%ls来写入宽字符串（而非%s）。 ... （附加参数）：根据格式字符串的不同，函数可能期望一系列附加参数，每个参数包含一个值以替换格式字符串中的格式说明符（或指向存储位置的指针，对于n）。这些参数的数量不应少于格式说明符中指定的值的数量。附加参数将被函数忽略。

> stream : Pointer to a FILE object that identifies an output stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide). format : C wide string that contains a format string that follow the same specifications as format in printf but with wide characters (see printf for details). Notice that all format specifiers have the same meaning as in printf; therefore, %lc shall be used to write a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* fwprintf example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
   FILE * pFile;
   int n;
   wchar_t name [100];

   pFile = fopen ("myfile.txt","w");
   for (n=0 ; n<3 ; n++)
   {
     fwprintf (stdout, L"please, enter a name: ");
     fgetws (name, 100, stdin);
     fwprintf (pFile, L"Name %d: %s",n,name);
   }
   fclose (pFile);

   return 0;
}
```

---

### `fwscanf`

```c
int fwscanf (FILE* stream, const wchar_t* format, ...);
```

**功能**　从流中读取格式化数据

> Read formatted data from stream

**说明**　从流中读取数据，并根据 C 宽字符串格式存储到附加参数所指向的位置。附加参数应指向与其对应的格式说明符在格式字符串中指定类型的已分配对象。文件中宽字符的外部表示形式是多字节字符：这些字符会像调用 mbrtowc 一样进行翻译（使用流的内部 mbstate_t 对象）。这是 fscanf 的宽字符等价物（`<cstdio>`）。

> Reads data from the stream and stores them according to the C wide string format into the locations pointed by the additional arguments. The additional arguments should point to already allocated objects of the type specified by their corresponding format specifier within the format string. The external representation of wide characters in files are multibyte characters: These are translated as if mbrtowc was called (using the stream's internal mbstate_t object). This is the wide character equivalent of fscanf (`<cstdio>`).

**参数**　流：指向一个FILE对象的指针，该对象标识用于读取数据的输入流。该流尚未确定方向，也不应是宽方向（首次I/O操作将确定流的方向，是字节方向还是宽方向，参见fwide）。 格式：C宽字符串，包含遵循scanf中format相同规范的格式字符串（参见scanf了解详情）。不过需要注意的是，所有格式说明符的意义与scanf相同；因此，应使用%lc来读取宽字符（而非%c），使用%ls来读取宽字符串（而非%s）。 ...（附加参数）：根据格式字符串的不同，函数可能期望一系列附加参数，每个参数包含指向分配存储区的指针，用于存储提取字符的解释，并带有适当类型。这些参数的数量不应少于格式说明符存储的值数量。附加参数将被函数忽略。

> stream : Pointer to a FILE object that identifies the input stream to read data from. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide). format : C wide string that contains a format string that follows the same specifications as format in scanf (see scanf for details). Notice though, that all format specifiers have the same meaning as in scanf; therefore, %lc shall be used to read a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a pointer to allocated storage where the interpretation of the extracted characters is stored with the appropriate type. There should be at least as many of these arguments as the number of values stored by the format specifiers. Additional arguments are ignored by the function.

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* fwscanf example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  wchar_t str [80];
  float f;
  FILE * pFile;

  pFile = fopen ("myfile.txt","w+");
  fwprintf (pFile, L"%f %ls", 3.1416, L"PI");
  rewind (pFile);
  fwscanf (pFile, L"%f", &f);
  fwscanf (pFile, L"%ls", str);
  fclose (pFile);
  wprintf (L"I have read: %f and %ls \n",f,str);
  return 0;
}
```

---

### `getwc`

```c
wint_t getwc (FILE* stream);
```

**功能**　从流中获取宽字符

> Get wide character from stream

**说明**　返回由指定流的内部位置指示器指向的宽字符。然后将内部位置指示器进移到下一个宽字符。由于宽字符在外存文件中由多字节字符表示，该函数可能需要从文件读取多个字节，并将这些字节解释为单个字符，就像调用了 mbrtowc 并传入流的内部 mbstate_t 对象一样。如果读取的字节序列无法解释为有效的多字节字符（或没有足够的字节来组成一个宽字符），该函数返回 WEOF，并将 errno 设置为 EILSEQ。如果在调用时流已到达文件末尾，该函数返回 WEOF 并设置流的文件结束指示器（feof）。如果发生读取错误，该函数返回 WEOF 并设置流的错误指示器（ferror）。getwc 和 fgetwc 相同，只是 getwc 在某些库中可能实现为宏。参见 getwchar 以了解一个直接从 stdin 读取的类似函数。这是 getc 的宽字符版本（`<cstdio>`）。

> Returns the wide character currently pointed by the internal position indicator of the specified stream. The internal position indicator is then advanced to the next wide character. Because wide characters are represented by multibyte characters in external files, the function may involve reading several bytes from the file, which are interpreted as a single character as if mbrtowc was called with the stream's internal mbstate_t object. If the sequence of bytes read cannot be interpreted as a valid multibyte character (or there were too few bytes available to compose a wide character), the function returns WEOF and sets EILSEQ as the value of errno. If the stream is at the end-of-file when called, the function returns WEOF and sets the end-of-file indicator for the stream (feof). If a read error occurs, the function returns WEOF and sets the error indicator for the stream (ferror). getwc and fgetwc are equivalent, except that getwc may be implemented as a macro in some libraries. See getwchar for a similar function that reads directly from stdin. This is the wide character equivalent of getc (`<cstdio>`).

**参数**　流：指向一个FILE对象的指针，该对象标识输入流。该流尚未确定方向，也不应是宽字符方向（流的第一个I/O操作将确定它是字节方向还是宽字符方向，参见fwide）。

> stream : Pointer to a FILE object that identifies an input stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　成功时，读取的字符被返回（提升为类型值）。返回类型是为了容纳特殊值，该值表示失败：如果读取的字节序列不能解释为有效的宽字符，函数返回，并设置errno。如果位置指示器位于EOF处，函数返回，并设置ferror( )。如果发生读取错误，函数也返回，但设置其errno值。

> On success, the character read is returned (promoted to a value of type ). The return type is to accommodate for the special value , which indicates failure: If the sequence of bytes read cannot be interpreted as a valid wide character, the function returns and sets to . If the position indicator was at the , the function returns and sets the ( ) of . If a reading error happens, the function also returns , but sets its ( ) instead.

**示例**

```c
/* getwc example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  FILE * pFile;
  wint_t wc;
  int n = 0;
  pFile=fopen ("myfile.txt","r");
  if (pFile!=NULL)
  {
    do {
      wc = getwc (pFile);
      if (wc == L'$') n++;
    } while (wc != WEOF);
    fclose (pFile);
    wprintf (L"The file contains %d dollar sign characters ($).\n",n);
  }
  return 0;
}
```

---

### `getwchar`

```c
wint_t getwchar (void);
```

**功能**　从 stdin 获取宽字符

> Get wide character from stdin

**说明**　从标准输入（stdin）返回下一个宽字符。这相当于调用 getwc 并将 stdin 作为参数。这是 getchar 的宽字符版本（`<cstdio>`）。

> Returns the next wide character from the standard input (stdin). It is equivalent to calling getwc with stdin as argument. This is the wide character equivalent of getchar (`<cstdio>`).

**返回**　成功时，读取的字符被返回（提升为类型值）。返回类型是为了容纳特殊值，该值表示失败：如果读取的字节序列不能解释为有效的宽字符，函数返回，并设置errno。如果位置指示器位于EOF处，函数返回，并设置ferror( )。如果发生读取错误，函数也返回，但设置其errno值。

> On success, the character read is returned (promoted to a value of type ). The return type is to accommodate for the special value , which indicates failure: If the sequence of bytes read cannot be interpreted as a valid wide character, the function returns and sets to . If the position indicator was at the , the function returns and sets the ( ) of . If a reading error happens, the function also returns , but sets its ( ) instead.

**示例**

```c
/* getwchar example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  wint_t wc;
  fputws (L"Enter text. Include a dot (.) in a sentence to exit:\n",stdout);
  do {
    wc=getwchar();
    putwchar (wc);
  } while (wc != L'.');
  return 0;
}
```

---

### `mbrlen`

```c
size_t mbrlen (const char* pmb, size_t max, mbstate_t* ps);
```

**功能**　获取多字节字符的长度

> Get length of multibyte character

**说明**　返回由 pmb 指向的多字节字符的大小，最多检查 max 个字节。该函数使用并更新由 ps 描述的移位状态。如果 ps 是空指针，则该函数使用其自己的内部移位状态，仅在调用此函数时更改。将空指针作为 pmb 传递给该函数会重置移位状态（忽略参数 max）。该函数的行为取决于所选 C 本地环境的 LC_CTYPE 分类。这是 mblen 的可重试版本（`<cstdlib>`）。

> Returns the size of the multibyte character pointed by pmb, examining at most max bytes. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. A call to the function with a null pointer as pmb resets the shift state (and ignores parameter max). The behavior of this function depends on the LC_CTYPE category of the selected C locale. This is the restartable version of mblen (`<cstdlib>`).

**参数**　pmb：指向多字节字符的第一个字节的指针。 alternativelly，函数也可以用空指针调用，在这种情况下，函数会重置移位状态（要么是 ps，要么是其自身的内部状态）到初始状态并返回零。 max：要检查的最大字节数。 宏常量 MB_CUR_MAX 定义了在当前区域设置下可以组成一个多字节字符的最大字节数。 size_t 是一个无符号整数类型。 ps：指向一个 mbstate_t 对象的指针，该对象定义了转换状态。

> pmb : Pointer to the first byte of a multibyte character. Alternativelly, the function may be called with a null pointer, in which case the function resets the shift state (either ps or its own internal state) to the initial state and returns zero. max : Maximum number of bytes to check. The macro constant MB_CUR_MAX defines the maximum number of bytes that can form a multibyte character under the current locale settings. size_t is an unsigned integral type. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　如果指向空字符或为空指针，则函数返回零。否则，如果由形式字符串指向的字符最多构成一个有效的多字节字符，则函数返回该多字节字符的字节数。否则，如果由形式字符串指向的字符最多不构成一个有效的多字节字符，则函数返回并设置errno。否则，如果字符构成一个不完整（但可能是有效的）多字节字符，则函数返回。注意，errno是一个无符号整数类型，因此所有可能返回的值都不小于零。

> If points to a null character, or if is a null pointer, the function returns zero. Otherwise, if at most characters pointed by form a valid multibyte character, the function returns the size in bytes of that multibyte character. Otherwise, if at most characters do not contribute to form a valid multibyte character, the function returns and sets to . Otherwise, if the characters contribute to an incomplete (but potentially valid) multibyte character, the function returns . Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

**示例**

```c
/* mbrlen example */
#include <stdio.h>
#include <string.h>
#include <wchar.h>

void splitmb (const char* pt, size_t max)
{
  size_t length;
  wchar_t dest;
  mbstate_t mbs;
  int i;

  mbrlen (NULL,0,&mbs);  /* initialize state */

  while (max>0) {
    length = mbrlen (pt, max, &mbs);
    if ((length==0)||(length>max)) break;
    putchar ('[');
    for (i=0; i<length; ++i) putchar (*pt++);
    putchar (']');
    max-=length;
  }
}

int main()
{
  const char str [] = "test string";

  splitmb (str,sizeof(str));

  return 0;
}
```

---

### `mbrtowc`

```c
size_t mbrtowc (wchar_t* pwc, const char* pmb, size_t max, mbstate_t* ps);
```

**功能**　将多字节序列转换为宽字符

> Convert multibyte sequence to wide character

**说明**　由指针 pmb 指向的多字节字符被转换为 wchar_t 类型并存储在 pwc 指向的位置。该函数返回多字节字符的字节数长度。该函数使用（并更新）由 ps 描述的移位状态。如果 ps 是空指针，则该函数使用其自己的内部移位状态，仅在此函数调用时根据需要更改。如果 pmb 指向空字符，则该函数重置移位状态并在 pwc 处存储宽空字符后返回零。当 pmb 为空指针时对函数的调用也会重置移位状态，忽略参数 pwc 和 max（不存储任何字符在 pwc）。此函数的行为取决于所选 C 本地环境的 LC_CTYPE 分类。这是 mbtowc 的可重新启动版本（`<cstdlib>`）。

> The multibyte character pointed by pmb is converted to a value of type wchar_t and stored at the location pointed by pwc. The function returns the length in bytes of the multibyte character. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If pmb points to a null character, the function resets the shift state and returns zero after storing the wide null character at pwc. A call to the function with a null pointer as pmb also resets the shift state, ignoring parameters pwc and max (no character is stored ad pwc). The behavior of this function depends on the LC_CTYPE category of the selected C locale. This is the restartable version of mbtowc (`<cstdlib>`).

**参数**　pwc: 指向类型为 wchar_t 的对象的指针。 alternativelly，此参数可以是空指针，在这种情况下，函数不会存储 wchar_t 转换，但仍然返回多字节字符的字节数。 pmb: 指向多字节字符第一个字节的指针。 alternativelly，可以调用此函数并传入空指针，在这种情况下，函数重置移位状态（ps 或其自身的内部状态）到初始状态并返回零。 max: 从 pmb 读取的最大字节数。 宏常量 MB_CUR_MAX 定义在当前区域设置下可以形成的多字节字符的最大字节数。 size_t 是无符号整数类型。 ps: 指向一个 mbstate_t 对象的指针，该对象定义了转换状态。

> pwc : Pointer to an object of type wchar_t. Alternativelly, this argument can be a null pointer, in which case the function does not store the wchar_t translation, but still returns the length in bytes of the multibyte character. pmb : Pointer to the first byte of a multibyte character. Alternativelly, the function may be called with a null pointer, in which case the function resets the shift state (either ps or its own internal state) to the initial state and returns zero. max : Maximum number of bytes to read from pmb. The macro constant MB_CUR_MAX defines the maximum number of bytes that can form a multibyte character under the current locale settings. size_t is an unsigned integral type. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　从使用的字节中生成宽字符的数量。如果这是空的宽字符，或者指针为空，则函数返回零（在第一种情况下，值存储在）。如果由第一个字符形成的是一个不完整的（但可能是有效的）多字节字符，则函数返回（没有值存储在）。否则，如果由指向的字符不能形成有效的多字节字符（或其一部分），则函数返回，并设置为（没有值存储在）。注意，是一个无符号整数类型，因此所有可能返回的值都不小于零。

> The number of bytes from used to produce the wide character. If this was the null wide character, or if is a null pointer, the function returns zero (in the first case, the is stored at ). If the first characters of form an incomplete (but potentially valid) multibyte character, the function returns (no value is stored at ). Otherwise, if the characters pointed by do not form a valid multibyte character (or the beginning of one), the function returns and sets to (no value is stored at ). Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

**示例**

```c
/* mbrtowc example */
#include <wchar.h>

void printbuffer (const char* pt, size_t max)
{
  size_t length;
  wchar_t dest;
  mbstate_t mbs;

  mbrlen ( NULL, 0, &mbs );  /* initialize mbs */

  while (max>0) {
    length = mbrtowc(&dest,pt,max,&mbs);
    if ((length==0)||(length>max)) break;
    wprintf (L"[%lc]",dest);
    pt+=length; max-=length;
  }
}

int main()
{
  const char str [] = "mbrtowc example";

  printbuffer (str,sizeof(str));

  return 0;
}
```

---

### `mbsinit`

```c
int mbsinit (const mbstate_t* ps);
```

**功能**　检查初始转换状态

> Check if initial conversion state

**说明**　检查指针 ps 是否指向一个 mbstate_t 对象，该对象描述了初始转换状态。一个值为零的 mbstate_t 对象总是描述初始转换状态，尽管其他值也可能表示此类状态（取决于特定库的实现）。此函数对于任何表示初始状态的 mbstate_t 对象或 ps 为空指针的情况返回非零值。调用此函数不会改变由 ps 指示的状态。可以通过以下方式将 ps 所指向的状态设置为初始状态：1 memset (ps,0,sizeof(*ps)); // ps 现指向一个值为零的对象

> Checks whether ps points to a mbstate_t object that describes an initial conversion state. A zero-valued mbstate_t object always describes an initial conversion state, although other values may also represent such state (depending on the particular library implementation). This function returns non-zero for any mbstate_t object representing an initial state, or if ps is a null pointer. Calling this function never changes the state identified by ps. The state pointed by ps can be set to the initial state by calling: 1 memset (ps,0,sizeof(*ps)); // ps points now to a zero-valued object

**参数**　指向 mbstate_t 对象的指针。

> ps : Pointer to an mbstate_t object.

**返回**　如果指向描述初始转换状态的对象，则返回非零值；否则如果为空指针，则返回零值。

> A non-zero value if points to a object that describes an initial conversion state, or if is a null pointer. Otherwise, a zero value is returned.

**示例**

```c
/* mbsinit example */
#include <wchar.h>
#include <string.h>
#include <stdio.h>

int main()
{
  char buffer[80];
  mbstate_t mbst;
  const wchar_t wcs [] = L"mbsinit example";
  const wchar_t * p;

  p = wcs;

  if ( !mbsinit(&mbst) )
    memset (&mbst,0,sizeof(mbst));  /* set to initial state */

  wcsrtombs ( buffer, &p, 80, &mbst);
  printf (buffer);

  return 0;
}
```

---

### `mbsrtowcs`

```c
size_t mbsrtowcs (wchar_t* dest, const char** src, size_t max, mbstate_t* ps);
```

**功能**　将多字节字符串转换为宽字符字符串

> Convert multibyte string to wide-character string

**说明**　将由src指向的多字节序列转换为等效的宽字符序列（存储在由dest指向的数组中），直到翻译了max个宽字符或遇到多字节序列src中的空字符（该空字符也被翻译并存储，但不计入函数返回的长度）。如果成功翻译了max个字符，存储在dest中的结果字符串不会以空字符结尾。该函数使用并更新由ps描述的移位状态。如果ps是空指针，则该函数使用自己的内部移位状态，仅在调用此函数时根据需要更改。如果函数成功翻译了一个完整的多字节字符串（直到遇到空字符），且dest不是空指针，则函数将src设置为空指针值，并保证结果状态为初始转换状态。该函数的行为取决于所选C区域设置的LC_CTYPE类别。这是mbstowcs的可重试版本（`<cstdlib>`）。

> Translates the multibyte sequence pointed by src to the equivalent sequence of wide-characters (which is stored in the array pointed by dest), up until either max wide characters have been translated or until a null character is encountered in the multibyte sequence src (which is also translated and stored, but not counted in the length returned by the function). If max characters are successfully translated, the resulting string stored in dest is not null-terminated. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If the function translates an entire multibyte string (until it finds a null-character), and dest is not a null pointer, the function sets src to a null pointer value and the resulting state is guaranteed to be the initial conversion state. The behavior of this function depends on the LC_CTYPE category of the selected C locale. This is the restartable version of mbstowcs (`<cstdlib>`).

**参数**　dest : 指向足够存储 max 个宽字符的 wchar_t 元素数组的指针。如果此指针为空指针，则函数不存储结果字符串，但仍计算从 src 形成的有效字符串所需的字节数（在这种情况下忽略参数 max）。 src : 指向要解释的 C 多字节字符字符串的间接指针。该值在转换提前停止时会被函数修改为指向最后一个已转换的多字节字符之后的位置，或者在函数遇到终止空字符时被修改为空指针。 max : 写入 dest 的最大宽字符数。size_t 是无符号整数类型。 ps : 指向定义转换状态的 mbstate_t 对象的指针。

> dest : Pointer to an array of wchar_t elements long enough to store a string of max wide characters. If this is a null pointer, the function does not store the resulting string, but still counts how many bytes from src form a valid string (parameter max is ignored in this case). src : Pointer to a C multibyte character string to be interpreted (an indirect pointer). This value is modified by the function to point to past the last multibyte character converted if conversion stops prematurely, or to a null pointer if the function reached the terminating null character. max : Maximum number of wide characters to write to dest. size_t is an unsigned integral type. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　写入的宽字符数（不包括最终的终止空字符）。如果在转换过程中遇到无法形成有效多字节字符的字节序列，函数将设置并返回（指向第一个无法转换的字节）。注意，是一个无符号整数类型，因此所有可能返回的值都不小于零。

> The number of wide characters written to (not including the eventual terminating null character). If, during the translation, the function encountered a sequence of bytes that does not form a valid multibyte character, the function sets to and returns ( will point to the first byte that could not be translated. Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

*（原站未提供示例）*

---

### `putwc`

```c
wint_t putwc (wchar_t wc, FILE* stream);
```

**功能**　将宽字符写入流

> Write wide character to stream

**说明**　将宽字符 wc 写入流，并使文件位置指示器前进。由于外部文件中的宽字符由多字节字符表示，该函数可能需要写入多个字节到文件中，就像调用了 wcrtomb 函数来使用流的内部 mbstate_t 对象翻译 wc 一样。如果宽字符无法用多字节编码表示，该函数将返回 WEOF，并设置 errno 的值为 EILSEQ。如果写入错误发生，该函数将返回 WEOF，并设置流的错误指示器（ferror）。putwc 和 fputwc 类似，但 putwc 在某些库中可能实现为宏。参见 putwchar，这是一个直接写入 stdout 的类似函数。这是 putc 的宽字符版本（`<cstdio>`）。

> Writes the wide character wc to the stream and advances the position indicator. Because wide characters are represented by multibyte characters in external files, the function may involve writing several bytes to the file, as if wcrtomb was called to translate wc with the stream's internal mbstate_t object. If the wide character cannot be represented using the multibyte encoding, the function returns WEOF and sets EILSEQ as the value of errno. If a writing error occurs, the function returns WEOF and sets the error indicator for the stream (ferror). putwc and fputwc are equivalent, except that putwc may be implemented as a macro in some libraries. See putwchar for a similar function that writes directly to stdout. This is the wide character equivalent of putc (`<cstdio>`).

**参数**　wc : 要写的宽字符。 stream : 指向一个 FILE 对象的指针，该对象标识一个输出流。该流尚未确定方向，或已处于宽字符方向（第一个 I/O 操作确定流是字节方向还是宽字符方向，参见 fwide）。

> wc : The wide character to write. stream : Pointer to a FILE object that identifies an output stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　成功时，返回写入的字符（提升为类型值）。返回类型用于容纳特殊值，该值表示失败：如果宽字符无法解释为有效的多字节字符，函数返回，并设置errno。如果发生写入错误，函数也返回，并设置errno。

> On success, the character written is returned ( promoted to a value of type ). The return type is to accommodate for the special value , which indicates failure: If the wide character could not be interpreted as a valid multibyte character, the function returns and sets to . If a writing error occurs, the function also returns and the ( ) is set.

**示例**

```c
/* fputwc example */
#include <stdio.h>

int main ()
{
  FILE * pFile;
  wchar_t wc;

  pFile = fopen ("example.txt","w");
  if (pFile!=NULL) {

    for (wc = L'A' ; wc <= L'Z' ; ++wc)
      putwc ( wc , pFile );

    fclose (pFile);
  }
  return 0;
}
```

---

### `putwchar`

```c
wint_t putwchar (wchar_t wc);
```

**功能**　将宽字符写入stdout

> Write wide character to stdout

**说明**　将宽字符 wc 写到标准输出（stdout）。这相当于调用 putwc 并将 stdout 作为第二个参数。这是 putchar 的宽字符版本（`<cstdio>`）。

> Writes the wide character wc to the standard output (stdout). It is equivalent to calling putwc with stdout as second argument. This is the wide character equivalent of putchar (`<cstdio>`).

**参数**　wc : 要写的宽字符。

> wc : The wide character to be written.

**返回**　成功时，返回写入的字符（提升为类型值）。返回类型用于容纳特殊值，该值表示失败：如果宽字符无法解释为有效的多字节字符，函数返回，并设置errno。如果发生写入错误，函数也返回，并设置errno。

> On success, the character written is returned ( promoted to a value of type ). The return type is to accommodate for the special value , which indicates failure: If the wide character could not be interpreted as a valid multibyte character, the function returns and sets to . If a writing error occurs, the function also returns and the ( ) is set.

**示例**

```c
/* putwchar example */
#include <wchar.h>

int main ()
{
  wchar_t wc;
  for (wc = 'A' ; wc <= 'Z' ; ++wc) putwchar (wc);

  return 0;
}
```

---

### `swprintf`

```c
int swprintf (wchar_t* ws, size_t len, const wchar_t* format, ...);
```

**功能**　将格式化数据写入宽字符串

> Write formatted data to wide string

**说明**　使用格式字符串 format 中的格式，在 wprintf 中打印相同文本的同时，将内容存储在由 ws 指向的缓冲区中的 C 宽字符串中。如果生成的宽字符串长度超过 len-1 个字符，则多余的字符将被丢弃而不存储。内容后会自动追加一个空字符。在 format 参数之后，函数至少需要与 format 所需的参数数量相同数量的附加参数。这是 snprintf 的宽字符版本（`<cstdio>`）。

> Composes a wide string with the same text that would be printed if format was used on wprintf, but instead of being printed, the content is stored as a C wide string in the buffer pointed by ws. If the resulting wide string would be longer than len-1 characters, the remaining characters are discarded and not stored. A terminating null character is automatically appended after the content. After the format parameter, the function expects at least as many additional arguments as needed for format. This is the wide character equivalent of snprintf (`<cstdio>`).

**参数**　ws : 指向存储结果 C 宽字符串的缓冲区的指针。该缓冲区至少应有 n 个宽字符大小。 len : 填充到 ws 缓冲区的最大宽字符数。生成的字符串长度最多为 n-1，留出空间用于额外的终止空宽字符。size_t 是无符号整数类型。 format : 包含格式字符串的 C 宽字符串，该格式字符串遵循与 printf 中的 format 相同的规范（参见 printf 以获取详细信息）。注意，所有格式说明符的意义与 printf 中相同；因此，应使用 %lc 而不是 %c 来写宽字符，以及使用 %ls 而不是 %s 来写宽字符串。 ... (附加参数) : 根据格式字符串，函数可能期望一系列附加参数，每个参数包含用于替换格式说明符中的值（或指向存储位置的指针，对于 n）。这些参数的数量应不少于格式说明符中指定的值的数量。附加参数将被函数忽略。

> ws : Pointer to a buffer where the resulting C wide string is stored. The buffer should have a size of at least n wide characters. len : Maximum number of wide characters to fill in the ws buffer. The generated string has a length of at most n-1, leaving space for the additional terminating null wide character. size_t is an unsigned integral type. format : C wide string that contains a format string that follows the same specifications as format in printf (see printf for details). Notice that all format specifiers have the same meaning as in printf; therefore, %lc shall be used to write a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　成功时，返回写入的字符总数。此计数不包括自动添加在字符串末尾的额外空字符。失败时返回负数，包括要写入的字符串长度超过可容纳字符数的情况。

> On success, the total number of characters written is returned. This count does not include the additional null-character automatically appended at the end of the string. A negative number is returned on failure, including when the resulting string to be written to would be longer than characters.

**示例**

```c
/* swprintf example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  wchar_t buffer [100];
  int cx;

  cx = swprintf ( buffer, 100, L"The half of %d is %d", 80, 80/2 );

  swprintf ( buffer+cx, 100-cx-1, L", and the half of that is %d.", 80/2/2 );

  fputws ( buffer, stdout );

  return 0;
}
```

---

### `swscanf`

```c
int swscanf (const wchar_t* ws, const wchar_t* format, ...);
```

**功能**　从字符串中读取格式化数据

> Read formatted data from string

**说明**　从宽字符串 ws 读取数据，并根据参数格式将其存储在附加参数指定的位置，就像使用 wscanf 一样，但从中读取 ws 而不是标准输入（stdin）。附加参数应指向格式字符串中相应格式说明符指定类型的已分配对象。这是 sscanf 的宽字符等价物（`<cstdio>`）。

> Reads data from the wide string ws and stores them according to parameter format into the locations given by the additional arguments, as if wscanf was used, but reading from ws instead of the standard input (stdin). The additional arguments should point to already allocated objects of the type specified by their corresponding format specifier within the format string. This is the wide character equivalent of sscanf (`<cstdio>`).

**参数**　ws : C宽字符串，函数将其作为源来获取数据。 format : C宽字符串，其中包含一个格式字符串，遵循与scanf中的格式相同的规范（参见scanf以获取详细信息）。不过需要注意的是，所有格式说明符的意义与scanf相同；因此，应使用%lc来读取宽字符（而不是%c），以及使用%ls来读取宽字符串（而不是%s）。 ... (附加参数) : 根据格式字符串，函数可能期望一系列附加参数，每个参数包含指向分配存储的指针，提取的字符将在此存储位置以适当类型进行解释。这些参数的数量应至少与格式说明符存储的值数量相同。附加参数将被函数忽略。

> ws : C wide string that the function processes as its source to retrieve the data. format : C wide string that contains a format string that follows the same specifications as format in scanf (see scanf for details). Notice though, that all format specifiers have the same meaning as in scanf; therefore, %lc shall be used to read a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a pointer to allocated storage where the interpretation of the extracted characters is stored with the appropriate type. There should be at least as many of these arguments as the number of values stored by the format specifiers. Additional arguments are ignored by the function.

**返回**　函数成功时返回填充项列表中的项目数。这个计数可以匹配预期的项目数，也可以少于预期，甚至为零，在匹配失败的情况下。如果在任何数据能够被成功解释之前发生了输入失败，则返回 EOF。

> On success, the function returns the number of items in the argument list successfully filled. This count can match the expected number of items or be less -even zero- in the case of a matching failure. In the case of an input failure before any data could be successfully interpreted, is returned.

**示例**

```c
/* swscanf example */
#include <wchar.h>

int main ()
{
  wchar_t sentence [] = L"Michael is 10 years old";
  wchar_t str [20];
  int i;

  swscanf (sentence,L"%ls %*s %d",str,&i);
  wprintf (L"%ls -> %d\n",str,i);

  return 0;
}
```

---

### `ungetwc`

```c
wint_t ungetwc (wint_t wc, FILE* stream);
```

**功能**　从流中取回宽字符

> Unget wide character from stream

**说明**　宽字符 wc 虚拟地重新放入输入流中，减少其内部文件位置，仿佛之前的 getwc 操作被撤销了。这个宽字符可能是前一次输入操作从流中读取的字符，也可能不是。无论如何，从流中再次检索到的下一个宽字符是 wc，与原来的字符无关。不过需要注意的是，这仅影响后续对该流的输入操作，并不会修改与之关联的物理文件的内容，该文件不会因调用此函数而被修改。某些库实现可能支持多次调用此函数，使字符按相反顺序可用。尽管这种行为没有标准的移植性保证，且后续调用在超出首次调用后的任意次数后可能会失败。如果调用成功，该函数会清除流的文件结束指示器（如果当前已设置）。直到所有使用 ungetwc 重新放入的字符再次被读取或丢弃之前，文件位置指示器的值是未指定的。对流进行 fseek、fsetpos 或 rewind 操作会丢弃通过此函数重新放入的所有字符。如果传递给 wc 的参数是 WEOF，则操作失败且输入流保持不变。这是 ungetc（`<cstdio>`）的宽字符等效版本。

> The wide character wc is virtually put back into an input stream, decreasing its internal file position as if a previous getwc operation was undone. This wide character may or may not be the one read from the stream in the preceding input operation. In any case, the next wide character retrieved from stream is wc, independently of the original one. Notice though, that this only affects further input operations on that stream, and not the content of the physical file associated with it, which is not modified by any calls to this function. Some library implementations may support this function to be called multiple times, making the characters available in the reverse order in which they were put back. Although this behavior has no standard portability guarantees, and further calls may simply fail after any number of calls beyond the first. If successful, the function clears the end-of-file indicator of stream (if it was currently set). The position indicator has unspecified value until all characters put back with ungetwc have been read again or discarded. A call to fseek, fsetpos or rewind on stream will discard any characters previously put back into it with this function. If the argument passed as wc is WEOF, the operation fails and the input stream remains unchanged. This is the wide character equivalent of ungetc (`<cstdio>`).

**参数**　wc：宽字符在被放回时会进行 wint_t 类型的提升。放回时，其值会内部转换为 wchar_t 类型。 stream：指向一个 FILE 对象的指针，该对象标识了一个输入流。该流尚未确定方向，或未以宽字符方向定向（首次 I/O 操作会确定流是字节定向还是宽字符定向，参见 fwide）。

> wc : The wint_t promotion of the wide character to be put back. The value is internally converted to a wchar_t when put back. stream : Pointer to a FILE object that identifies an input stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide).

**返回**　成功时，返回放回的字符。失败时，返回EOF。

> On success, the put back is returned. If the operation fails, is returned.

**示例**

```c
/* ungetwc example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  FILE * pFile;
  wint_t wc;
  wchar_t buffer [256];

  pFile = fopen ("myfile.txt","rt");
  if (pFile!=NULL) while (!feof (pFile)) {
    wc=getwc (pFile);
    if (wc != WEOF) {
      if (wc == L'#') ungetwc (L'@',pFile);
      else ungetwc (wc,pFile);
      fgetws (buffer,255,pFile);
      fputws (buffer,stdout);
    }
  }
  return 0;
}
```

---

### `vfwprintf`

```c
int vfwprintf (FILE* stream, const wchar_t* format, va_list arg);
```

**功能**　将可变参数列表中的格式化数据写入流

> Write formatted data from variable argument list to stream

**说明**　将由 format 指向的 C 宽字符串写入流中，并以与 printf 类似的方式替换其中的格式说明符，但使用由 arg 识别的可变参数列表中的元素代替额外的函数参数。内部，该函数像 va_arg 一样从由 arg 识别的列表中检索参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经通过 va_start 初始化，并且在调用之后预期通过 va_end 释放。文件中宽字符的外部表示形式是多字节字符：这些字符通过调用 wcrtomb（使用流的内部 mbstate_t 对象）来转换每个宽字符获得。这是 vfprintf 的宽字符等价物（`<cstdio>`）。

> Writes the C wide string pointed by format to the stream, replacing any format specifier in the same way as printf does, but using the elements in the variable argument list identified by arg instead of additional function arguments. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call. The external representation of wide characters in files are multibyte characters: These are obtained as if wcrtomb was called to convert each wide character (using the stream's internal mbstate_t object). This is the wide character equivalent of vfprintf (`<cstdio>`).

**参数**　流：指向一个FILE对象的指针，该对象标识一个输出流。该流尚未确定方向，也不应是宽方向（第一个I/O操作将确定流是字节方向还是宽方向，参见fwide）。 格式：C宽字符串，包含遵循printf中format相同规范的格式字符串（参见printf详细了解）。注意，所有格式说明符的意义与printf相同；因此，%lc用于写入宽字符（而不是%c），而%ls用于宽字符串（而不是%s）。 参数：一个值，标识由va_start初始化的可变参数列表。va_list是一种在`<cstdarg>`中定义的特殊类型。

> stream : Pointer to a FILE object that identifies an output stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide). format : C wide string that contains a format string that follows the same specifications as format in printf (see printf for details). Notice that all format specifiers have the same meaning as in printf; therefore, %lc shall be used to write a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* vfprintf example */
#include <stdio.h>
#include <stdarg.h>
#include <wchar.h>

void WriteWideFormatted (FILE * stream, const wchar_t * format, ...)
{
  va_list args;
  va_start (args, format);
  vfwprintf (stream, format, args);
  va_end (args);
}

int main ()
{
   FILE * pFile;

   pFile = fopen ("myfile.txt","w");

   WriteWideFormatted (pFile,L"Call with %d variable argument.\n",1);
   WriteWideFormatted (pFile,L"Call with %d variable %ls.\n",2,L"arguments");

   fclose (pFile);

   return 0;
}
```

---

### `vfwscanf`

```c
int vfwscanf (FILE* stream, const wchar_t* format, va_list arg);
```

**功能**　从流中按格式读取数据到可变参数列表中

> Read formatted data from stream into variable argument list

**说明**　从流中读取数据，并根据 C 宽字符串格式将它们存储在由可变参数列表标识的 arg 所指向的元素所指的位置。内部地，函数会像使用 va_arg 对 arg 列表中的参数进行检索一样从 arg 中获取参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期会被 va_end 释放。文件中宽字符的外部表示形式是多字节字符：这些字符会像调用 mbrtowc 一样进行翻译（使用流内部的 mbstate_t 对象）。这是 vfscanf 的宽字符等价物（`<cstdio>`）。

> Reads data from the stream and stores them according to the C wide string format into the locations pointed by the elements in the variable argument list identified by arg. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call. The external representation of wide characters in files are multibyte characters: These are translated as if mbrtowc was called (using the stream's internal mbstate_t object). This is the wide character equivalent of vfscanf (`<cstdio>`).

**参数**　流：指向一个FILE对象的指针，该对象标识输入流。该流尚未确定方向，也不应是宽方向（首次I/O操作将确定流的方向，是字节方向还是宽方向，参见fwide）。 格式：C宽字符串，包含遵循scanf中format相同规范的格式字符串（详情参见scanf）。不过需要注意的是，所有格式说明符的意义与scanf相同；因此，应使用%lc来读取宽字符（而非%c），使用%ls来读取宽字符串（而非%s）。 arg：一个值，标识由va_start初始化的可变参数列表。va_list是`<cstdarg>`中定义的一种特殊类型。

> stream : Pointer to a FILE object that identifies an input stream. The stream shall not have an orientation yet, or be wide-oriented (the first i/o operation on a stream determines whether it is byte- or wide- oriented, see fwide). format : C wide string that contains a format string that follows the same specifications as format in scanf (see scanf for details). Notice though, that all format specifiers have the same meaning as in scanf; therefore, %lc shall be used to read a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* vfwscanf example */
#include <stdio.h>
#include <stdarg.h>
#include <wchar.h>

void ReadWideStuff (FILE * stream, const wchar_t * format, ...)
{
  va_list args;
  va_start (args, format);
  vfwscanf (stream, format, args);
  va_end (args);
}

int main ()
{
  FILE * pFile;
  int val;
  wchar_t str[100];

  pFile = fopen ("myfile.txt","r");

  if (pFile!=NULL) {
    ReadWideStuff ( pFile, L" %ls %d ", str, &val );
    wprintf (L"I have read %ls and %d", str, val);
    fclose (pFile);
  }

  return 0;
}
```

---

### `vswprintf`

```c
int vswprintf (wchar_t * ws, size_t len, const wchar_t * format, va_list arg );
```

**功能**　将可变参数列表中的格式化数据写入固定大小的缓冲区

> Write formatted data from variable argument list to sized buffer

**说明**　使用格式字符串 format 中的内容生成一个宽字符字符串，但使用由 arg 指定的可变参数列表中的元素代替额外的功能参数，并将结果内容存储在由 ws 指向的缓冲区中（以 len 作为最大缓冲区容量，单位为宽字符）。如果生成的字符串长度超过 n-1 个宽字符，则剩余字符将被丢弃而不存储。内部，函数会像使用 va_arg 对 arg 指定的列表取参数一样从该列表中获取参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期会被 va_end 释放。这是 vsnprintf 的宽字符版本（`<cstdio>`）。

> Composes a string with the same text that would be printed if format was used on wprintf, but using the elements in the variable argument list identified by arg instead of additional function arguments and storing the resulting content as a C wide string in the buffer pointed by ws (taking len as the maximum buffer capacity to fill, expressed in wide characters). If the resulting string would be longer than n-1 wide characters, the remaining characters are discarded and not stored. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call. This is the wide character equivalent of vsnprintf (`<cstdio>`).

**参数**　ws : 指向存储生成的C宽字符串的缓冲区的指针。该缓冲区的大小至少应为 len 个宽字符。 len : 写入缓冲区的最大宽字符数。生成的字符串长度最多为 n-1，留出空间用于附加终止的空宽字符。size_t 是无符号整数类型。 format : 包含格式字符串的C宽字符串，该格式字符串遵循与 printf 中的 format 相同的规范（详情请参见 printf）。请注意，所有格式说明符的意义与 printf 中相同；因此，应使用 %lc 而不是 %c 来写入宽字符，以及使用 %ls 而不是 %s 来写入宽字符串。 arg : 用于初始化可变参数列表的值，通过 va_start 定义。va_list 是在 `<cstdarg>` 中定义的一种特殊类型。

> ws : Pointer to a buffer where the resulting C wide string is stored. The buffer should have a size of at least len wide characters. len : Maximum number of wide characters to be written to the buffer. The generated string has a length of at most n-1, leaving space for the additional terminating null wide character. size_t is an unsigned integral type. format : C wide string that contains a format string that follows the same specifications as format in printf (see printf for details). Notice that all format specifiers have the same meaning as in printf; therefore, %lc shall be used to write a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　成功时，返回写入的字符总数。此计数不包括自动添加在字符串末尾的额外空字符。失败时返回负数，包括要写入的字符串长度超过可容纳字符数的情况。

> On success, the total number of characters written is returned. This count does not include the additional null-character automatically appended at the end of the string. A negative number is returned on failure, including when the resulting string to be written to would be longer than characters.

**示例**

```c
/* vswprintf example */
#include <stdio.h>
#include <stdarg.h>
#include <wchar.h>

void PrintWide ( const wchar_t * format, ... )
{
  wchar_t buffer[256];
  va_list args;
  va_start ( args, format );
  vswprintf ( buffer, 256, format, args );
  fputws ( buffer, stdout );
  va_end ( args );
}

int main ()
{
   wchar_t str[] = L"test string has %d wide characters.\n";

   PrintWide ( str, wcslen(str) );

   return 0;
}
```

---

### `vswscanf`

```c
int vswscanf (const wchar_t* ws, const wchar_t* format, va_list arg);
```

**功能**　从宽字符串中读取格式化数据到可变参数列表中

> Read formatted data from wide string into variable argument list

**说明**　从 ws 读取数据，并根据参数 format 将其存储在由可变参数列表 arg 指向的元素所指向的位置。内部，函数会像使用 va_arg 对 arg 列表进行操作一样从中检索参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后某个时刻应该由 va_end 释放。这是 vsscanf 的宽字符版本。

> Reads data from ws and stores them according to parameter format into the locations pointed by the elements in the variable argument list identified by arg. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call. This is the wide character equivalent of vsscanf (`<cstdio>`).

**参数**　ws : C宽字符串，函数将其作为源来获取数据。 format : C宽字符串，其中包含遵循scanf中格式字符串相同规范的格式字符串（详情请参见scanf）。不过需要注意的是，所有格式说明符的意义与scanf相同；因此，应使用%lc来读取宽字符（而非%c），使用%ls来读取宽字符串（而非%s）。 arg : 一个值，标识由va_start初始化的可变参数列表。va_list是`<cstdarg>`中定义的一种特殊类型。

> ws : C wide string that the function processes as its source to retrieve the data. format : C wide string that contains a format string that follows the same specifications as format in scanf (see scanf for details). Notice though, that all format specifiers have the same meaning as in scanf; therefore, %lc shall be used to read a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　函数成功时返回填充项列表中的项目数。这个计数可以匹配预期的项目数，也可以少于预期，甚至为零，在匹配失败的情况下。如果在任何数据能够被成功解释之前发生了输入失败，则返回 EOF。

> On success, the function returns the number of items in the argument list successfully filled. This count can match the expected number of items or be less -even zero- in the case of a matching failure. In the case of an input failure before any data could be successfully interpreted, is returned.

**示例**

```c
/* vswscanf example */
#include <stdarg.h>
#include <wchar.h>

void GetWideMatches ( const wchar_t * str, const wchar_t * format, ... )
{
  va_list args;
  va_start (args, format);
  vswscanf (str, format, args);
  va_end (args);
}

int main ()
{
  int val;
  wchar_t buf[100];

  GetWideMatches ( L"99 bottles of beer on the wall", L" %d %ls ", &val, buf);

  wprintf (L"Product: %ls\nQuantity: %d\n", buf, val);

  return 0;
}
```

---

### `vwprintf`

```c
int vwprintf (const wchar_t* format, va_list arg);
```

**功能**　将变长参数列表中的格式化数据打印到stdout

> Print formatted data from variable argument list to stdout

**说明**　将由 format 指向的 C 宽字符串写入标准输出（stdout），并像 printf 那样处理其中的格式说明符，但使用由 arg 识别的可变参数列表中的元素而不是额外的函数参数。内部，该函数会像 va_arg 一样从由 arg 识别的列表中检索参数，因此调用可能会改变 arg 的状态。无论如何，在调用之前 arg 应该已经被 va_start 初始化，并且在调用之后预期会被 va_end 释放。stdout 中宽字符的外部表示形式是多字节字符：这些字符通过类似 wcrtomb 转换每个宽字符获得（使用流内部的 mbstate_t 对象）。这是 vprintf 的宽字符等价物（`<cstdio>`）。

> Writes the C wide string pointed by format to the standard output (stdout), replacing any format specifier in the same way as printf does, but using the elements in the variable argument list identified by arg instead of additional function arguments. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call. The external representation of wide characters in stdout are multibyte characters: These are obtained as if wcrtomb was called to convert each wide character (using the stream's internal mbstate_t object). This is the wide character equivalent of vprintf (`<cstdio>`).

**参数**　格式：C宽字符串，其中包含遵循与`printf`中相同的格式字符串规范的格式字符串（详情请参见`printf`）。请注意，所有格式说明符的意义与`printf`中的相同；因此，应使用`%lc`来写宽字符（而不是`%c`），并且应使用`%ls`来写宽字符串（而不是`%s`）。 参数：标识一个由`va_start`初始化的可变参数列表的值。`va_list`是一种在``<cstdarg>``中定义的特殊类型。

> format : C wide string that contains a format string that follows the same specifications as format in printf (see printf for details). Notice that all format specifiers have the same meaning as in printf; therefore, %lc shall be used to write a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* vwprintf example */
#include <stdarg.h>
#include <wchar.h>

void WriteWideFormatted ( const wchar_t * format, ... )
{
  va_list args;
  va_start (args, format);
  vwprintf (format, args);
  va_end (args);
}

int main ()
{
   WriteWideFormatted (L"Call with %d variable argument.\n",1);
   WriteWideFormatted (L"Call with %d variable %ls.\n",2,L"arguments");

   return 0;
}
```

---

### `vwscanf`

```c
int vwscanf ( const wchar_t * format, va_list arg );
```

**功能**　读取格式化数据到可变参数列表中

> Read formatted data into variable argument list

**说明**　从标准输入（stdin）读取数据，并根据C宽字符串格式将它们存储在由可变参数列表标识的arg元素所指向的位置。内部地，函数会像使用va_arg处理arg列表一样从中提取参数，因此调用可能会改变arg的状态。无论如何，在调用之前，arg应该已经被va_start初始化，并且在调用之后的某个点期望通过va_end释放它。stdin中宽字符的外部表示形式是多字节字符：这些字符会被翻译成类似于mbrtowc调用的形式（使用流内部的mbstate_t对象）。这是vscanf（`<cstdio>`）的宽字符等价物。

> Reads data from the standard input (stdin) and stores them according to the C wide string format into the locations pointed by the elements in the variable argument list identified by arg. Internally, the function retrieves arguments from the list identified by arg as if va_arg was used on it, and thus the state of arg is likely to be altered by the call. In any case, arg should have been initialized by va_start at some point before the call, and it is expected to be released by va_end at some point after the call. The external representation of wide characters in stdin are multibyte characters: These are translated as if mbrtowc was called (using the stream's internal mbstate_t object). This is the wide character equivalent of vscanf (`<cstdio>`).

**参数**　格式：C宽字符串，其中包含遵循scanf中格式字符串相同规范的格式字符串（详见scanf）。不过需要注意的是，所有格式说明符的意义与scanf中的相同；因此，应使用%lc来读取宽字符（而非%c），使用%ls来读取宽字符串（而非%s）。 参数：标识变量参数列表的值，该列表由va_start初始化。va_list是一种在`<cstdarg>`中定义的特殊类型。

> format : C wide string that contains a format string that follows the same specifications as format in scanf (see scanf for details). Notice though, that all format specifiers have the same meaning as in scanf; therefore, %lc shall be used to read a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). arg : A value identifying a variable arguments list initialized with va_start. va_list is a special type defined in `<cstdarg>`.

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* vwscanf example */
#include <stdio.h>
#include <stdarg.h>
#include <wchar.h>

void GetWideMatches ( const wchar_t * format, ... )
{
  va_list args;
  va_start (args, format);
  vwscanf (format, args);
  va_end (args);
}

int main ()
{
  int val;
  wchar_t str[100];

  wprintf (L"Please enter a number and a word: ");
  GetWideMatches (L"%d %l[aeiou]", &val, str);
  wprintf (L"Number read: %d\nFirst vowels read: %ls\n", val, str);

  return 0;
}
```

---

### `wcrtomb`

```c
size_t wcrtomb (char* pmb, wchar_t wc, mbstate_t* ps);
```

**功能**　将宽字符转换为多字节序列

> Convert wide character to multibyte sequence

**说明**　宽字符wc被转换为其等效的多字节表示，并存储在由pmb指向的数组中。该函数返回由pmb指向的等效多字节序列的长度（以字节为单位）。该函数使用并更新由ps描述的移位状态。如果ps是空指针，该函数将使用自己的内部移位状态，仅在此函数调用时才对其进行必要的更改。如果wc是空宽字符，该函数将重置移位状态并存储一个空字节，前面可能有需要恢复初始移位状态的移位序列。当pmb为null指针时，该函数也会重置移位状态（忽略参数wc）。此函数的行为取决于所选C区域设置中的LC_CTYPE类别。这是wctomb的可重试版本（`<cstdlib>`）。

> The wide character wc is translated to its multibyte equivalent and stored in the array pointed by pmb. The function returns the length in bytes of the equivalent multibyte sequence pointed by pmb. The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If wc is a null wide character, the function resets the shift state and stores a null byte, preceded by any shift sequence needed to restore the initial shift state. A call to the function with a null pointer as pmb also resets the shift state (and ignores parameter wc). The behavior of this function depends on the LC_CTYPE category of the selected C locale. This is the restartable version of wctomb (`<cstdlib>`).

**参数**　pmb : 指向足够容纳一个多字节序列的数组的指针。当前区域设置中字符的最大多字节序列长度为 MB_CUR_MAX 字节。或者，可以使用空指针调用该函数，在这种情况下，函数会将转换状态重置为其初始状态，就像 wc 是 L'\0' 一样（忽略实际传递的 wc 值）。 wc : 类型为 wchar_t 的宽字符。 ps : 指向一个 mbstate_t 对象的指针，定义了转换状态。如果该指针为空指针，则函数使用其自己的内部转换状态，该状态在程序启动时初始化，并仅由对该函数的调用更改。

> pmb : Pointer to an array large enough to hold a multibyte sequence. The maximum length of a multibyte sequence for a character in the current locale is MB_CUR_MAX bytes. Alternativelly, the function may be called with a null pointer, in which case the function always resets the shift state to the initial state, as if wc was L'\0' (ignoring the actual value passed as wc). wc : Wide character of type wchar_t. ps : Pointer to a mbstate_t object that defines a conversion state. If this is a null pointer, the function uses its own internal shift state, which is initialized on program startup and is only altered by calls to this function.

**返回**　写的多字节序列的大小（以字节计），包括任何移位字符。如果没有字符对应，函数返回并设置 。如果 是空指针，函数返回一个加上恢复初始移位状态所需的字节数（假设函数操作的是一个内部缓冲区并处于 状态）。

> The size of the multibyte sequence written at (in bytes), including any shift characters. If there is no character correspondence, the function returns and sets to . If is a null pointer, the function returns one plus the number of bytes needed to restore the initial shift state (as if the function operated on an internal buffer and was ).

**示例**

```c
/* wcrtomb example */
#include <wchar.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
  const wchar_t* pt = L"wcrtomb example";
  char buffer [MB_CUR_MAX];
  size_t length, i;
  mbstate_t mbs;

  mbrlen (NULL,0,&mbs);   /* initialize mbs */

  while (*pt) {
    length = wcrtomb(buffer,*pt,&mbs);
    if ((length==0)||(length>MB_CUR_MAX)) break;
    putchar ('[');
    for (i=0;i<length;++i) putchar (buffer[i]);
    putchar (']');
    ++pt;
  }

  return 0;
}
```

---

### `wcscat`

```c
wchar_t* wcscat (wchar_t* destination, const wchar_t* source);
```

**功能**　连接宽字符串

> Concatenate wide strings

**说明**　将源宽字符串复制到目标宽字符串的末尾。目标宽字符串中的终止空字符将被源字符串的第一个字符覆盖，并在目标字符串中由源字符串和目标字符串连接形成的新字符串末尾包含一个空字符。目标字符串和源字符串不得重叠。这是 strcat 在宽字符中的等价函数（`<cstring>`）。

> Appends a copy of the source wide string to the destination wide string. The terminating null wide character in destination is overwritten by the first character of source, and a null wide character is included at the end of the new string formed by the concatenation of both in destination. destination and source shall not overlap. This is the wide character equivalent of strcat (`<cstring>`).

**参数**　destination : 指向目标数组的指针，该数组应包含一个以空字符结尾的宽字符串，并且足够大以容纳拼接后的结果字符串。 source : 要追加的以空字符结尾的宽字符串。目标数组不应与其重叠。

> destination : Pointer to the destination array, which should contain a C wide string, and be large enough to contain the concatenated resulting string. source : C wide string to be appended. This should not overlap destination.

**返回**　返回。

> is returned.

**示例**

```c
/* wcscat example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[80];
  wcscpy (wcs,L"these ");
  wcscat (wcs,L"wide strings ");
  wcscat (wcs,L"are ");
  wcscat (wcs,L"concatenated.");
  wprintf (L"%ls\n",wcs);
  return 0;
}
```

---

### `wcschr`

```c
const wchar_t* wcschr (const wchar_t* ws, wchar_t wc); wchar_t* wcschr ( wchar_t* ws, wchar_t wc);
```

**功能**　在宽字符串中查找首个字符出现的位置

> Locate first occurrence of character in wide string

**说明**　返回宽字符字符串 ws 中首次出现宽字符 wc 的指针。终止的空宽字符被视为字符串的一部分。因此，也可以用来定位字符串的末尾。这是对 strchr（`<cstring>`）的宽字符版本。

> Returns a pointer to the first occurrence of the wide character wc in the C wide string ws. The terminating null wide character is considered part of the string. Therefore, it can also be located in order to retrieve a pointer to the end of a wide string. This is the wide character equivalent of strchr (`<cstring>`).

**参数**　ws : C 宽字符串。 wc : 要定位的宽字符。

> ws : C wide string. wc : Wide character to be located.

**返回**　指向 中第一个出现的位置的指针。如果没有找到 ，则函数返回空指针。

> A pointer to the first occurrence of in . If is not found, the function returns a null pointer.

**示例**

```c
/* wcschr example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"This is a sample wide string";
  wchar_t * pwc;
  wprintf (L"Looking for the 's' character in \"%ls\"...\n",wcs);
  pwc=wcschr(wcs,L's');
  while (pwc!=NULL)
  {
    wprintf (L"found at %d\n",pwc-wcs+1);
    pwc=wcschr(pwc+1,L's');
  }
  return 0;
}
```

---

### `wcscmp`

```c
int wcscmp (const wchar_t* wcs1, const wchar_t* wcs2);
```

**功能**　比较两个字符串

> Compare two strings

**说明**　比较C宽字符串wcs1和wcs2。该函数从每个字符串的第一个字符开始比较。如果这两个字符相等，则继续比较后续的字符对，直到字符不同或遇到终止的空宽字符为止。该函数不考虑区域设置特定规则（参见wcscoll了解类似功能）。这是strcmp的宽字符版本（`<cstring>`）。

> Compares the C wide string wcs1 to the C wide string wcs2. This function starts comparing the first character of each string. If they are equal to each other, it continues with the following pairs until the characters differ or until a terminating null wide character is reached. This function performs a simple comparison of the wchar_t values, without taking into account locale-specific rules (see wcscoll for a similar function that does). This is the wide character equivalent of strcmp (`<cstring>`).

**参数**　wcs1：要比较的C宽字符串。 wcs2：要比较的C宽字符串。

> wcs1 : C wide string to be compared. wcs2 : C wide string to be compared.

**返回**　返回一个整数值，表示两个宽字符串之间的关系：返回值为零表示两者被认为是相等的。返回值大于零表示第一个不匹配的宽字符在第一个字符串中的值大于在第二个字符串中的值。返回值小于零表示相反的情况。

> Returns an integral value indicating the relationship between the wide strings: A zero value indicates that both are considered equal. A value greater than zero indicates that the first wide character that does not match has a greater value in than in ; And a value less than zero indicates the opposite.

**示例**

```c
/* wcscmp example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  wchar_t wsKey[] = L"apple\n";
  wchar_t wsInput[80];
  do {
     wprintf (L"Guess my favourite fruit? ");
     fgetws (wsInput,80,stdin);
  } while (wcscmp (wsKey,wsInput) != 0);
  fputws (L"Correct answer!",stdout);
  return 0;
}
```

---

### `wcscoll`

```c
int wcscoll (const wchar_t* wcs1, const wchar_t* wcs2);
```

**功能**　使用区域设置比较两个宽字符串。

> Compare two wide strings using locale

**说明**　比较C宽字符串wcs1和wcs2，根据当前选定的C区域设置中LC_COLLATE类别进行适当解释。该函数从每个字符串的第一个字符开始比较。如果这两个字符被认为相等，则继续比较下一个字符对，直到字符不同或遇到表示字符串结束的空宽字符为止。此函数的行为取决于当前选定的C区域设置中的LC_COLLATE类别。这是strcoll的宽字符等价物（`<cstring>`）。

> Compares the C wide string wcs1 to the C wide string wcs2, both interpreted appropriately according to the LC_COLLATE category of the C locale currently selected. This function starts comparing the first character of each string. If they are considered equal to each other continues with the following pair until the characters differ or until a null wide character signaling the end of a string is reached. The behavior of this function depends on the LC_COLLATE category of the selected C locale. This is the wide character equivalent of strcoll (`<cstring>`).

**参数**　wcs1：要比较的C宽字符串。 wcs2：要比较的C宽字符串。

> wcs1 : C wide string to be compared. wcs2 : C wide string to be compared.

**返回**　返回一个整数，表示两个字符串之间的关系：返回值为零表示两个字符串相等。返回值大于零表示第一个不匹配字符在第一个字符串中的值大于在第二个字符串中的值。返回值小于零则相反。

> Returns an integral value indicating the relationship between the strings: A zero value indicates that both strings are equal. A value greater than zero indicates that the first character that does not match has a greater value in than in ; And a value less than zero indicates the opposite.

*（原站未提供示例）*

---

### `wcscpy`

```c
wchar_t* wcscpy (wchar_t* destination, const wchar_t* source);
```

**功能**　复制宽字符串

> Copy wide string

**说明**　将由source指向的C宽字符串复制到由destination指向的数组中，包括终止空字符（并在该点停止）。为了避免溢出，destination所指向的数组大小应足以容纳与source相同的C宽字符串（包括终止空字符），且不应与source在内存上重叠。这是strcpy的宽字符等价物（`<cstring>`）。

> Copies the C wide string pointed by source into the array pointed by destination, including the terminating null character (and stopping at that point). To avoid overflows, the size of the array pointed by destination shall be long enough to contain the same C wide string as source (including the terminating null character), and should not overlap in memory with source. This is the wide character equivalent of strcpy (`<cstring>`).

**参数**　destination : 指向目标数组的指针，用于存放复制的内容。 source : 要复制的 C 宽字符串。

> destination : Pointer to the destination array where the content is to be copied. source : C wide string to be copied.

**返回**　返回。

> is returned.

**示例**

```c
/* wcscpy example */
#include <wchar.h>

int main ()
{
  wchar_t wcs1[]=L"Sample string";
  wchar_t wcs2[40];
  wchar_t wcs3[40];
  wcscpy (wcs2,wcs1);
  wcscpy (wcs3,L"copy successful");
  wprintf (L"str1: %ls\nstr2: %ls\nstr3: %ls\n",wcs1,wcs2,wcs3);
  return 0;
}
```

---

### `wcscspn`

```c
size_t wcscspn (const wchar_t* wcs1, const wchar_t* wcs2);
```

**功能**　获取宽字符串直到某个字符的长度

> Get span until character in wide string

**说明**　在wcs1中查找第一个出现在wcs2中的宽字符，返回读取的wcs1宽字符数，直到找到第一个匹配项。搜索包括终止的空宽字符。因此，如果wcs1中不存在wcs2中的任何字符，则该函数将返回wcs1的长度。这是strcspn在宽字符中的等价物。

> Scans wcs1 for the first occurrence of any of the wide characters that are part of wcs2, returning the number of wide characters of wcs1 read before this first occurrence. The search includes the terminating null wide characters. Therefore, the function will return the length of wcs1 if none of the characters of wcs2 are found in wcs1. This is the wide character equivalent of strcspn (`<cstring>`).

**参数**　wcs1：要扫描的C宽字符串。 wcs2：包含匹配字符的C宽字符串。

> wcs1 : C wide string to be scanned. wcs2 : C wide string containing the characters to match.

**返回**　该内存块初始部分的宽字符数量不包含中的任何字符。如果 中没有找到中的任何宽字符，则这是 的长度。 是无符号整数类型。

> The number of wide characters in the initial part of that does not contain any of the characters that are part of . This is the length of if none of the wide characters in are found in . is an unsigned integral type.

**示例**

```c
/* wcscspn example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"fcba73";
  wchar_t keys[] = L"1234567890";
  int i;
  i = wcscspn (wcs,keys);
  wprintf (L"The first number in wcs is at position %d.\n",i+1);
  return 0;
}
```

---

### `wcsftime`

```c
size_t wcsftime (wchar_t* ptr, size_t maxsize, const wchar_t* format, const struct tm* timeptr);
```

**功能**　格式化时间作为宽字符串

> Format time as wide string

**说明**　将格式的内容复制到 ptr，并根据 timeptr 中指定的格式标签扩展相应的值，限制字符数为 maxsize。这是 strftime（`<ctime>`）的宽字符等价物。

> Copies into ptr the content of format, expanding its format tags into the corresponding values as specified by timeptr, with a limit of maxsize characters. This is the wide character equivalent of strftime (`<ctime>`).

**参数**　ptr : 指向目标宽字符数组，结果C宽字符串将被复制到这里。 maxsize : 要复制到ptr的最大宽字符数。 format : 包含格式字符串的C宽字符串，该格式字符串遵循strftime中的相同规范（详情请参见strftime）。 timeptr : 指向包含分解的日历时间组件的tm结构的指针（详情请参见struct tm）。

> ptr : Pointer to the destination array where the resulting C wide string is copied. maxsize : Maximum number of wide characters to be copied to ptr. format : C wide string that contains a format string that follows the same specifications as format in strftime (see strftime for details). timeptr : Pointer to a tm structure that contains a calendar time broken down into its components (see struct tm).

**返回**　如果生成的C宽字符串包括终止空字符在内少于宽字符，则返回实际复制到缓冲区中的字符数（不包括终止空字符）。否则，返回零，并使数组内容不确定。

> If the resulting C wide string fits in less than wide characters including the terminating , the total number of characters copied to (not including the terminating null wide character) is returned. Otherwise, zero is returned and the contents of the array are indeterminate.

**示例**

```c
/* wcsftime example */
#include <wchar.h>
#include <time.h>

int main ()
{
  time_t rawtime;
  struct tm * timeinfo;
  wchar_t buffer [80];

  time ( &rawtime );
  timeinfo = localtime ( &rawtime );

  wcsftime (buffer,80,L"Now it's %I:%M%p.",timeinfo);
  wprintf (L"%ls\n",buffer);

  return 0;
}
```

---

### `wcslen`

```c
size_t wcslen (const wchar_t* wcs);
```

**功能**　获取宽字符串长度

> Get wide string length

**说明**　返回宽字符串 wcs 的长度。这是从 wcs 到第一个空宽字符（不包括该空字符）之间的宽字符数。这相当于 `<cstring>` 中的 strlen 函数。

> Returns the length of the C wide string wcs. This is the number of wide characters between wcs and the first null wide character (without including it). This is the wide character equivalent of strlen (`<cstring>`).

**参数**　C 宽字符串。

> wcs : C wide string.

**返回**　C宽字符串的长度。

> The length of C wide string.

**示例**

```c
/* wcslen example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  wchar_t wsInput[256];
  wprintf (L"Enter a sentence: ");
  fgetws ( wsInput, 256, stdin );  /* includes newline characters */
  wprintf (L"You entered %u characters.\n",wcslen(wsInput));
  return 0;
}
```

---

### `wcsncat`

```c
wchar_t* wcsncat (wchar_t* destination, const wchar_t* source, size_t num);
```

**功能**　追加宽字符串中的字符

> Append characters from wide string

**说明**　将 source 中前 num 个宽字符附加到 destination，并加上一个终止的空宽字符。如果 source 中的 C 宽字符串长度小于 num，则仅复制至终止的空宽字符。这相当于宽字符版本的 strncat（`<cstring>`）。

> Appends the first num wide characters of source to destination, plus a terminating null wide character. If the length of the C wide string in source is less than num, only the content up to the terminating null wide character is copied. This is the wide character equivalent of strncat (`<cstring>`).

**参数**　destination : 指向目标数组的指针，该数组应包含一个以空宽字符结尾的C宽字符串，并且足够大以容纳拼接后的结果字符串，包括额外的空宽字符。 source : 要追加的C宽字符串。 num : 最大追加字符数。size_t是无符号整数类型。

> destination : Pointer to the destination array, which should contain a C wide string, and be large enough to contain the concatenated resulting string, including the additional null wide character. source : C wide string to be appended. num : Maximum number of characters to be appended. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* wcsncat example */
#include <wchar.h>

int main ()
{
  wchar_t wcs1[20];
  wchar_t wcs2[20];
  wcscpy ( wcs1, L"To be " );
  wcscpy ( wcs2, L"or not to be" );
  wcsncat ( wcs1, wcs2, 6 );
  wprintf ( L"%ls\n", wcs1);
  return 0;
}
```

---

### `wcsncmp`

```c
int wcsncmp (const wchar_t* wcs1, const wchar_t* wcs2, size_t num);
```

**功能**　比较两个宽字符串的字符

> Compare characters of two wide strings

**说明**　比较最多 num 个宽字符组成的 C 宽字符串 wcs1 和 wcs2。该函数从每个宽字符串的第一个字符开始比较。如果这两个字符相等，则继续比较后续的字符对，直到字符不同、遇到终止的空宽字符或比较了 num 个字符为止，以先发生者为准。这是 wide character 版本的 strncmp（`<cstring>`）。

> Compares up to num characters of the C wide string wcs1 to those of the C wide string wcs2. This function starts comparing the first character of each wide string. If they are equal to each other, it continues with the following pairs until the characters differ, until a terminating null wide character is reached, or until num characters match in both strings, whichever happens first. This is the wide character equivalent of strncmp (`<cstring>`).

**参数**　wcs1：要比较的C宽字符串。 wcs2：要比较的C宽字符串。 num：要比较的最大字符数。size_t是无符号整数类型。

> wcs1 : C wide string to be compared. wcs2 : C wide string to be compared. num : Maximum number of characters to compare. size_t is an unsigned integral type.

**返回**　返回一个整数值，表示两个宽字符串之间的关系：返回值为零表示两个字符串中的字符相同。返回值大于零表示第一个不匹配的字符在第一个字符串中的值大于在第二个字符串中的值。返回值小于零则相反。

> Returns an integral value indicating the relationship between the wide strings: A zero value indicates that the characters compared in both strings form the same string. A value greater than zero indicates that the first character that does not match has a greater value in than in ; And a value less than zero indicates the opposite.

**示例**

```c
/* wcsncmp example */
#include <stdio.h>
#include <string.h>

int main ()
{
  wchar_t wcs[][5] = { L"R2D2" , L"C3PO" , L"R2A6" };
  int n;
  wprintf (L"Looking for R2 astromech droids...\n");
  for (n=0 ; n<3 ; n++)
    if (wcsncmp (wcs[n],L"R2xx",2) == 0)
    {
      wprintf (L"found %ls\n",wcs[n]);
    }
  return 0;
}
```

---

### `wcsncpy`

```c
wchar_t* wcsncpy (wchar_t* destination, const wchar_t* source, size_t num);
```

**功能**　从宽字符串复制字符

> Copy characters from wide string

**说明**　将source中的前num个宽字符复制到destination。如果在复制num个字符之前遇到了source中的空宽字符（即字符串结束标志），则在destination中用额外的空宽字符填充，直到总共复制了num个字符。如果source比num长且不以空宽字符结尾，则不会在destination末尾显式添加空宽字符（因此在这种情况下，destination可能不是一个以空宽字符结尾的宽字符串）。destination和source不应重叠（参见wmemmove以获得在重叠情况下的更安全替代方案）。这是strncpy的宽字符版本。

> Copies the first num characters of source to destination. If the end of the source C wide string (which is signaled by a null wide character) is found before num characters have been copied, destination is padded with additional null wide characters until a total of num characters have been written to it. No null wide character is implicitly appended at the end of destination if source is longer than num (thus, in this case, destination may not be a null terminated C wide string). destination and source shall not overlap (see wmemmove for a safer alternative when overlapping). This is the wide character equivalent of strncpy (`<cstring>`).

**参数**　destination : 指向用于复制内容的目的地数组的指针。 source : 要复制的 C 宽字符串。 num : 最大宽度字符数，用于从 source 复制。size_t 是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied. source : C wide string to be copied. num : Maximum number of wide characters to be copied from source. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* wcsncpy example */
#include <wchar.h>

int main ()
{
  wchar_t wcs1[] = L"To be or not to be";
  wchar_t wcs2[40];
  wchar_t wcs3[40];

  /* copy to sized buffer (overflow safe): */
  wcsncpy ( wcs2, wcs1, 40 );

  /* partial copy (only 5 characters): */
  wcsncpy ( wcs3, wcs2, 5 );
  wcs3[5] = L'\0';   /* null character manually added */

  wprintf (L"%ls\n%ls\n%ls\n",wcs1,wcs2,wcs3);

  return 0;
}
```

---

### `wcspbrk`

```c
const wchar_t* wcspbrk (const wchar_t* wcs1, const wchar_t* wcs2); wchar_t* wcspbrk ( wchar_t* wcs1, const wchar_t* wcs2);
```

**功能**　在宽字符串中查找字符

> Locate characters in wide string

**说明**　返回指向wcs1中任何一个出现在wcs2中的宽字符的指针，如果没有匹配项则返回空指针。搜索不包括宽字符串的终止空字符，而是在这些位置结束。这是strpbrk在宽字符中的等价函数（`<cwchar>`）。

> Returns a pointer to the first occurrence in wcs1 of any of the wide characters that are part of wcs2, or a null pointer if there are no matches. The search does not include the terminating null wide characters of either wide strings, but ends there. This is the wide character equivalent of strpbrk (`<cstring>`).

**参数**　wcs1：要扫描的C宽字符串。 wcs2：包含匹配字符的C宽字符串。

> wcs1 : C wide string to be scanned. wcs2 : C wide string containing the characters to match.

**返回**　指向字符串 中任何宽字符的第一个出现位置的指针，如果没有找到，则返回空指针。如果 中没有任何字符出现在 中，则返回空指针。

> A pointer to the first occurrence in of any of the wide characters that are part of , or a null pointer if none of the characters of is found in before the terminating . If none of the characters of is present in , a null pointer is returned.

**示例**

```c
/* wcspbrk example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"This is a sample wide string";
  wchar_t key[] = L"aeiou";
  wchar_t * pwc;
  wprintf (L"Vowels in '%ls': ",wcs);
  pwc = wcspbrk (wcs, key);
  while (pwc != NULL)
  {
    wprintf (L"%c " , *pwc);
    pwc = wcspbrk (pwc+1,key);
  }
  wprintf (L"\n");
  return 0;
}
```

---

### `wcsrchr`

```c
const wchar_t* wcsrchr (const wchar_t* ws, wchar_t wc); wchar_t* wcsrchr ( wchar_t* ws, wchar_t wc);
```

**功能**　在宽字符串中查找字符的最后出现位置

> Locate last occurrence of character in wide string

**说明**　返回宽字符串 ws 中最后一个出现 wc 的指针。终止的空字符宽结束符被视为字符串的一部分。因此，也可以定位它以获取宽字符串末尾的指针。这是对 strrchr（`<cstring>`）的宽字符等价物。

> Returns a pointer to the last occurrence of wc in the C wide string ws. The terminating null wide character is considered part of the string. Therefore, it can also be located to retrieve a pointer to the end of a wide string. This is the wide character equivalent of strrchr (`<cstring>`).

**参数**　ws : C 宽字符串。 wc : 要定位的宽字符。

> ws : C wide string. wc : Wide character to be located.

**返回**　指向中最后一个出现的位置的指针。如果没有找到，则返回空指针。

> A pointer to the last occurrence of in . If is not found, the function returns a null pointer.

**示例**

```c
/* wcsrchr example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"This is a sample wide string";
  wchar_t * pwc;
  pwc = wcsrchr (wcs,L's');
  wprintf (L"Last occurence of L's' found at %d \n",pwc-wcs+1);
  return 0;
}
```

---

### `wcsrtombs`

```c
size_t wcsrtombs (char* dest, const wchar_t** src, size_t max, mbstate_t* ps);
```

**功能**　将宽字符字符串转换为多字节字符串

> Convert wide-character string to multibyte string

**说明**　将通过间接指向src的C宽字符串最多max个字符翻译为其多字节序列等效项，并存储在由dest指向的缓冲区中，如果遇到终止的空宽字符，则停止（该空宽字符也被翻译并存储，但不计入函数返回的长度）。该函数使用并更新由ps描述的移位状态。如果ps是空指针，则该函数使用自己的内部移位状态，仅在调用此函数时根据需要更改。如果该函数成功翻译整个C宽字符串（直到遇到空宽字符），且dest不是空指针，则该函数将src设置为空指针值，并保证结果状态为初始转换状态。该函数的行为取决于所选C区域设置的LC_CTYPE类别。这是wcstombs的可重试版本（`<cstdlib>`）。

> Translates up to max characters of the C wide string indirectly pointed by src to their multibyte sequence equivalents and stores them in the buffer pointed by dest, stopping if a terminating null wide character is encountered (which is also translated and stored, but not counted in the length returned by the function). The function uses (and updates) the shift state described by ps. If ps is a null pointer, the function uses its own internal shift state, which is altered as necessary only by calls to this function. If the function translates an entire C wide string (until it finds a null wide character), and dest is not a null pointer, the function sets src to a null pointer value and the resulting state is guaranteed to be the initial conversion state. The behavior of this function depends on the LC_CTYPE category of the selected C locale. This is the restartable version of wcstombs (`<cstdlib>`).

**参数**　dest : 指向足够存储 max 字节的 C 字符串的 char 类型数组指针。如果此指针为空指针，则函数不存储结果序列，但仍计算需要多少字节来存储 src（参数 max 在这种情况下会被忽略）。 src : 指向要翻译的 C 宽字符串（间接指针）。此值在转换提前停止时会被修改为指向最后一个已转换的宽字符之后的位置，或者在函数遇到终止空字符时被修改为空指针。 max : 写入 dest 的最大字节数。size_t 是无符号整数类型。 ps : 指向定义转换状态的 mbstate_t 对象的指针。

> dest : Pointer to an array of char elements long enough to store a C string of max bytes. If this is a null pointer, the function does not store the resulting sequence, but still counts how many bytes are needed to store the translation of src (parameter max is ignored in this case). src : Pointer to a C wide string to be translated (an indirect pointer). This value is modified by the function to point to past the last wide character converted if conversion stops prematurely, or to a null pointer if the function reached the terminating null character. max : Maximum number of bytes characters to write to dest. size_t is an unsigned integral type. ps : Pointer to a mbstate_t object that defines a conversion state.

**返回**　写入的字节数（不包括最终的终止空字符）。如果在转换过程中遇到没有有效多字节序列对应的宽字符，函数将设置并返回（指向第一个无法转换的字符）。注意，是一个无符号整数类型，因此所有可能返回的值都不小于零。

> The number of bytes written to (not including the eventual terminating null character). If, during the translation, the function encountered a wide character that has no valid multibyte sequence equivalent, the function sets to and returns ( will point to the first character that could not be translated. Notice that is an unsigned integral type, and thus none of the values possibly returned is less than zero.

**示例**

```c
/* wcsrtombs example */
#include <stdio.h>
#include <wchar.h>

int main() {
  const wchar_t str[] = L"wcstombs example";
  const wchar_t * p;
  mbstate_t mbs;
  char buffer[32];
  int ret;

  mbrlen (NULL,0,&mbs);    /* initialize mbs */

  printf ("wchar_t string: %ls \n",str);

  p = str;
  ret = wcsrtombs ( buffer, &p, sizeof(buffer), &mbs );
  if (ret==32) buffer[31]='\0';
  if (ret) printf ("multibyte string: %s \n",buffer);

  return 0;
}
```

---

### `wcsspn`

```c
size_t wcsspn (const wchar_t* wcs1, const wchar_t* wcs2);
```

**功能**　获取宽字符串中字符集的跨度

> Get span of character set in wide string

**说明**　返回 wcs1 中初始部分的长度，该部分仅包含属于 wcs2 的宽字符。搜索不包括任一字符串的终止空宽字符，而是在那里结束。这是 strspn 在 `<cstring>` 中的宽字符等价物。

> Returns the length of the initial portion of wcs1 which consists only of wide characters that are part of wcs2. The search does not include the terminating null wide characters of either strings, but ends there. This is the wide character equivalent of strspn (`<cstring>`).

**参数**　wcs1：要扫描的C宽字符串。 wcs2：包含匹配字符的C宽字符串。

> wcs1 : C wide string to be scanned. wcs2 : C wide string containing the characters to match.

**返回**　包含在 中的初始部分仅由宽字符组成。因此，如果 中的所有宽字符都在 中出现，则该函数返回整个宽字符串的长度；如果 中的第一个宽字符不在 中出现，则该函数返回零。 是无符号整数类型。

> The length of the initial portion of containing only wide characters that appear in . Therefore, if all of the wide characters in are in , the function returns the length of the entire wide string, and if the first wide character in is not in , the function returns zero. is an unsigned integral type.

**示例**

```c
/* wcsspn example */
#include <wchar.h>

int main ()
{
  int i;
  wchar_t wcsText[] = L"129th";
  wchar_t wcsSet[] = L"1234567890";

  i = wcsspn (wcsText,wcsSet);
  wprintf (L"The initial number has %d digits.\n",i);
  return 0;
}
```

---

### `wcsstr`

```c
const wchar_t* wcsstr (const wchar_t* wcs1, const wchar_t* wcs2); wchar_t* wcsstr ( wchar_t* wcs1, const wchar_t* wcs2);
```

**功能**　查找宽字符串中的子字符串

> Locate substring of wide string

**说明**　返回指向wcs1中首次出现的wcs2的指针，如果wcs2不在wcs1中，则返回空指针。匹配过程不包括终止的空宽字符，但会在那里停止。这是strstr函数的宽字符等价物（`<cstring>`）。

> Returns a pointer to the first occurrence of wcs2 in wcs1, or a null pointer if wcs2 is not part of wcs1. The matching process does not include the terminating null wide characters, but it stops there. This is the wide character equivalent of strstr (`<cstring>`).

**参数**　wcs1：C宽字符串，用于扫描。 wcs2：C宽字符串，包含要匹配的字符序列。

> wcs1 : C wide string to be scanned. wcs2 : C wide string containing the sequence of characters to match.

**返回**　指向 中第一个出现的指定字符序列的指针，如果该序列不存在，则返回空指针。

> A pointer to the first occurrence in of the entire sequence of characters specified in , or a null pointer if the sequence is not present in .

**示例**

```c
/* wcsstr example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"This is a simple string";
  wchar_t * pwc;
  pwc = wcsstr (wcs,L"simple");
  wcsncpy (pwc,L"sample",6);
  wprintf (L"%ls\n",wcs);
  return 0;
}
```

---

### `wcstod`

```c
double wcstod (const wchar_t* str, wchar_t** endptr);
```

**功能**　将宽字符串转换为双精度浮点数

> Convert wide string to double

**说明**　解析C宽字符串str，将其内容解释为浮点数，并以double类型返回其值。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。这是strtod（`<cstdlib>`）的宽字符等价物，以相同的方式解释str。

> Parses the C wide string str interpreting its content as a floating point number and returns its value as a double. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This is the wide character equivalent of strtod (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C宽字符串，以浮点数的表示形式开始。 endptr : 函数将其值设置为str中数值部分之后的第一个字符的wchar_t*已分配对象的引用。此参数也可以是空指针，在这种情况下，函数不会使用它。

> str : C wide string beginning with the representation of a floating-point number. endptr : Reference to an already allocated object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used by the function.

**返回**　函数成功时返回转换后的浮点数，类型为。若无法进行有效转换，则返回零（）。若正确值超出该类型可表示的范围，则返回正数或负数，并设置errno。若正确值会导致下溢，则函数返回一个绝对值不大于最小归一化正数的值（某些库实现可能在此情况下也将errno设为）。

> On success, the function returns the converted floating point number as a value of type . If no valid conversion could be performed, the function returns zero ( ). If the correct value is out of the range of representable values for the type, a positive or negative is returned, and is set to . If the correct value would cause underflow, the function returns a value whose magnitude is no greater than the smallest normalized positive number (some library implementations may also set to in this case).

**示例**

```c
/* wcstod example */
#include <wchar.h>

int main ()
{
  wchar_t szOrbits[] = L"365.24 29.53";
  wchar_t * pEnd;
  double d1, d2;
  d1 = wcstod (szOrbits,&pEnd);
  d2 = wcstod (pEnd,NULL);
  wprintf (L"The moon completes %.2f orbits per Earth year.\n", d1/d2);
  return 0;
}
```

---

### `wcstof`

```c
float wcstof (const wchar_t* str, wchar_t** endptr);
```

**功能**　将宽字符串转换为浮点数

> Convert wide string to float

**说明**　将宽字符串str解释为浮点数，并返回其值作为float。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。这是strtof（`<cstdlib>`）的宽字符等价物，以相同的方式解释str。

> Parses the C wide string str interpreting its content as a floating point number and returns its value as a float. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This is the wide character equivalent of strtof (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C宽字符串，以浮点数的表示形式开始。 endptr : 函数将其值设置为str中数值部分之后的第一个字符的wchar_t*已分配对象的引用。此参数也可以是空指针，在这种情况下，函数不会使用它。

> str : C wide string beginning with the representation of a floating-point number. endptr : Reference to an already allocated object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used by the function.

**返回**　函数成功时返回转换后的浮点数，类型为。若无法进行有效转换，则返回零（）。若正确值超出该类型可表示的范围，则返回正数或负数，并设置errno。若正确值会导致下溢，则函数返回一个绝对值不大于最小归一化正数的值（某些库实现可能在此情况下也将errno设为）。

> On success, the function returns the converted floating point number as a value of type . If no valid conversion could be performed, the function returns zero ( ). If the correct value is out of the range of representable values for the type, a positive or negative is returned, and is set to . If the correct value would cause underflow, the function returns a value whose magnitude is no greater than the smallest normalized positive number (some library implementations may also set to in this case).

**示例**

```c
/* wcstof example */
#include <wchar.h>

int main ()
{
  wchar_t szOrbits[] = L"686.97 365.24";
  wchar_t * pEnd;
  double d1, d2;
  d1 = wcstof (szOrbits,&pEnd);
  d2 = wcstof (pEnd,NULL);
  wprintf (L"One martian year takes %.2f Earth years.\n", d1/d2);
  return 0;
}
```

---

### `wcstok`

```c
wchar_t* wcstok (wchar_t* wcs, const wchar_t* delimiters, wchar_t** p);
```

**功能**　将宽字符串分割成令牌

> Split wide string into tokens

**说明**　此函数的一系列调用将宽字符字符串 wcs 分割成标记，这些标记是由分隔符中的连续宽字符组成的序列。首次调用时，函数期望一个 C 宽字符串作为参数，并使用该字符串的第一个字符作为扫描标记的起始位置。后续调用时，函数期望空指针，并从上次标记结束位置的下一个字符开始进行扫描。这是对 strtok（`<cstdlib>`）的宽字符版本，且工作方式类似（参见 strtok 获取更多细节），但请注意，与 strtok 不同，此函数多了一个参数来存储标记化过程的状态。

> A sequence of calls to this function split wcs into tokens, which are sequences of contiguous wide characters separated by any of the wide characters that are part of delimiters. On a first call, the function expects a C wide string as argument for wcs, whose first character is used as the starting location to scan for tokens. In subsequent calls, the function expects a null pointer and uses the position right after the end of last token as the new starting location for scanning. This is the wide character equivalent of strtok (`<cstdlib>`), and operates in a similar way (see strtok for more details), but note that unlike strtok, this function takes an additional argument in which the state of the tokenization process is stored.

**参数**　wcs：C宽字符串，用于截断。注意，该字符串的内容会被修改并分割成更小的字符串（标记）。或者可以指定空指针，在这种情况下，函数会从上次成功调用结束的位置继续扫描。这要求第三个参数（p）与上次调用时相同。 delimiters：包含分隔符宽字符的C宽字符串。这些分隔符在每次调用时可能不同。 p：指向wchar_t指针的指针。函数使用该指针存储当前标记化序列的状态值。在后续调用中，应传递相同的指针以继续标记化宽字符串的剩余部分。

> wcs : C wide string to truncate. Notice that the contents of this string are modified and broken into smaller strings (tokens). Alternativelly, a null pointer may be specified, in which case the function continues scanning where a previous successful call to the function ended. This requires the third argument (p) to be the same as in that previous call. delimiters : C wide string containing the delimiter wide characters. These may vary from one call to another. p : Pointer to a wchar_t pointer. The function uses this to store a value of type wchar_t* with the state of the current tokenization sequence. This same pointer shall be passed to the subsequent calls to this function to tokenize the rest of the wide string.

**返回**　指向宽字符串中最后一个找到的标记的指针。如果没有剩余的标记可获取，则返回空指针。

> A pointer to the last token found in the wide string. A null pointer is returned if there are no tokens left to retrieve.

**示例**

```c
/* wcstok example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"- This, a sample string.";
  wchar_t * pwc;
  wchar_t * pt;
  wprintf (L"Splitting wide string \"%ls\" into tokens:\n",wcs);
  pwc = wcstok (wcs, L" ,.-", &pt);
  while (pwc != NULL)
  {
    wprintf (L"%ls\n",pwc);
    pwc = wcstok (NULL, L" ,.-", &pt);
  }
  return 0;
}
```

---

### `wcstol`

```c
long int wcstol (const wchar_t* str, wchar_t** endptr, int base);
```

**功能**　将宽字符串转换为长整数

> Convert wide string to long integer

**说明**　解析C宽字符串str，将其内容解释为指定基数的整数，并以long int值返回。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。这是对strtol（`<cstdlib>`）的宽字符等价物，以相同的方式解析str。

> Parses the C wide string str interpreting its content as an integral number of the specified base, which is returned as a long int value. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This is the wide character equivalent of strtol (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C 宽字符串，以整数表示开始。 endptr : 指向类型为 wchar_t* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。

> str : C wide string beginning with the representation of an integral number. endptr : Reference to an object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的整数。若无法进行有效转换，则返回零值（）。若读取的值超出了可表示值的范围，则函数返回或（定义在中），并设置为。

> On success, the function returns the converted integral number as a value. If no valid conversion could be performed, a zero value is returned ( ). If the value read is out of the range of representable values by a , the function returns or (defined in ), and is set to .

**示例**

```c
/* wcstol example */
#include <wchar.h>

int main ()
{
  wchar_t wsNumbers[] = L"2001 60c0c0 -1101110100110100100000 0x6fffff";
  wchar_t * pEnd;
  long int li1, li2, li3, li4;
  li1 = wcstol (wsNumbers,&pEnd,10);
  li2 = wcstol (pEnd,&pEnd,16);
  li3 = wcstol (pEnd,&pEnd,2);
  li4 = wcstol (pEnd,NULL,0);
  wprintf (L"The decimal equivalents are: %ld, %ld, %ld and %ld.\n", li1, li2, li3, li4);
  return 0;
}
```

---

### `wcstold`

```c
long double wcstold (const wchar_t* str, wchar_t** endptr);
```

**功能**　将宽字符串转换为长双精度浮点数

> Convert wide string to long double

**说明**　解析C宽字符串str，将其内容解释为浮点数，并以long double形式返回其值。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。这是strtold（`<cstdlib>`）的宽字符等价物，以相同的方式解释str。

> Parses the C wide string str interpreting its content as a floating point number and returns its value as a long double. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This is the wide character equivalent of strtold (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C宽字符串，以浮点数的表示形式开始。 endptr : 函数将其值设置为str中数值部分之后的第一个字符的wchar_t*已分配对象的引用。此参数也可以是空指针，在这种情况下不会使用它。

> str : C wide string beginning with the representation of a floating-point number. endptr : Reference to an already allocated object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的浮点数，类型为。若无法进行有效转换，则返回零（）。若正确值超出该类型可表示的范围，则返回正数或负数，并设置errno。若正确值会导致下溢，则函数返回一个绝对值不大于最小归一化正数的值（某些库实现可能在此情况下也将errno设为）。

> On success, the function returns the converted floating point number as a value of type . If no valid conversion could be performed, the function returns zero ( ). If the correct value is out of the range of representable values for the type, a positive or negative is returned, and is set to . If the correct value would cause underflow, the function returns a value whose magnitude is no greater than the smallest normalized positive number (some library implementations may also set to in this case).

**示例**

```c
/* wcstold example */
#include <wchar.h>

int main ()
{
  wchar_t szOrbits[] = L"90613.305 365.24";
  wchar_t * pEnd;
  long double f1, f2;
  f1 = wcstold (szOrbits,&pEnd);
  f2 = wcstold (pEnd,NULL);
  wprintf (L"Pluto takes %.2Lf years to complete an orbit.\n", f1/f2);
  return 0;
}
```

---

### `wcstoll`

```c
long long int strtoll (const wchar_t* str, wchar_t** endptr, int base);
```

**功能**　将宽字符串转换为长整型数字

> Convert wide string to long long integer

**说明**　解析C宽字符串str，将其内容解释为指定基数的整数，并以long long int值返回。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。这是strtoll（`<cstdlib>`）的宽字符等价物，解析方式相同。

> Parses the C wide string str interpreting its content as an integral number of the specified base, which is returned as a long long int value. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This is the wide character equivalent of strtoll (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C 宽字符串，以整数表示开始。 endptr : 指向类型为 wchar_t* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。

> str : C wide string beginning with the representation of an integral number. endptr : Reference to an object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的整数。若无法进行有效转换，则返回零值（）。若读取的值超出了可表示值的范围，则函数返回或（定义在中），并设置为。

> On success, the function returns the converted integral number as a value. If no valid conversion could be performed, a zero value is returned ( ). If the value read is out of the range of representable values by a , the function returns or (defined in ), and is set to .

**示例**

```c
/* wcstoll example */
#include <wchar.h>

int main ()
{
  wchar_t wsNumbers[] = L"1856892505 17b00a12b -01100011010110000010001101100 0x6fffff";
  wchar_t * pEnd;
  long long int lli1, lli2, lli3, lli4;
  lli1 = wcstoll (wsNumbers,&pEnd,10);
  lli2 = wcstoll (pEnd,&pEnd,16);
  lli3 = wcstoll (pEnd,&pEnd,2);
  lli4 = wcstoll (pEnd,NULL,0);
  wprintf (L"The decimal equivalents are: %lld, %lld, %lld and %lld.\n", lli1, lli2, lli3, lli4);
  return 0;
}
```

---

### `wcstoul`

```c
unsigned long int wcstoul (const wchar_t* str, wchar_t** endptr, int base);
```

**功能**　将宽字符串转换为无符号长整数

> Convert wide string to unsigned long integer

**说明**　解析C宽字符串str，将其内容解释为指定基数的整数，并以无符号长整型值返回。这相当于strtoul（`<cstdlib>`）的宽字符版本，同样解释str。

> Parses the C wide string str interpreting its content as an integral number of the specified base, which is returned as an unsigned long int value. This is the wide character equivalent of strtoul (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C宽字符串，包含一个整数的表示。 endptr : 指向类型为wchar_t*的对象的引用，函数会将其值设置为str中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。

> str : C wide string containing the representation of an integral number. endptr : Reference to an object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的整数值。如果无法进行有效转换，则返回零值。如果读取的值超出了可表示值的范围，则函数返回（在 中定义），并设置 。

> On success, the function returns the converted integral number as an value. If no valid conversion could be performed, a zero value is returned. If the value read is out of the range of representable values by an , the function returns (defined in ), and is set to .

**示例**

```c
/* wcstoul example */
#include <stdio.h>
#include <wchar.h>

int main ()
{
  wchar_t wsInput [256];
  unsigned long ul;
  wprintf (L"Enter an unsigned number: ");
  fgetws (wsInput,256,stdin);
  ul = wcstoul (wsInput,NULL,0);
  wprintf (L"Value entered: %lu. Its double: %lu\n",ul,ul*2);
  return 0;
}
```

---

### `wcstoull`

```c
unsigned long long int wcstoull (const wchar_t* str, wchar_t** endptr, int base);
```

**功能**　将宽字符串转换为无符号长整型数字

> Convert wide string to unsigned long long integer

**说明**　解析C宽字符串str，将其内容解释为指定基数的整数，并以无符号长整型值返回。如果endptr不是空指针，函数还会将endptr的值设置为指向数字后的第一个字符。这是strtoull（`<cstdlib>`）的宽字符等价物，同样解释str。

> Parses the C wide string str interpreting its content as an integral number of the specified base, which is returned as an unsigned long long int value. If endptr is not a null pointer, the function also sets the value of endptr to point to the first character after the number. This is the wide character equivalent of strtoull (`<cstdlib>`), interpreting str in the same way.

**参数**　str : C 宽字符串，以整数表示开始。 endptr : 指向类型为 wchar_t* 的对象的引用，函数会将其值设置为 str 中数值部分之后的第一个字符。此参数也可以是空指针，在这种情况下不会使用它。

> str : C wide string beginning with the representation of an integral number. endptr : Reference to an object of type wchar_t*, whose value is set by the function to the next character in str after the numerical value. This parameter can also be a null pointer, in which case it is not used.

**返回**　函数成功时返回转换后的整数值。如果无法进行有效转换，则返回零值（）。如果读取的值超出了可表示值的范围，则函数返回（定义在 ），并设置为 。

> On success, the function returns the converted integral number as an value. If no valid conversion could be performed, a zero value is returned ( ). If the value read is out of the range of representable values by an , the function returns (defined in ), and is set to .

**示例**

```c
/* wcstoull example */
#include <wchar.h>

int main ()
{
  wchar_t wsNumbers[] = L"250068492 7b06af00 1100011011110101010001100000 0x6fffff";
  wchar_t * pEnd;
  unsigned long long int ulli1, ulli2, ulli3, ulli4;
  ulli1 = wcstoull (wsNumbers,&pEnd,10);
  ulli2 = wcstoull (pEnd,&pEnd,16);
  ulli3 = wcstoull (pEnd,&pEnd,2);
  ulli4 = wcstoull (pEnd,NULL,0);
  wprintf (L"The decimal equivalents are: %llu, %llu, %llu and %llu.\n", ulli1, ulli2, ulli3, ulli4);
  return 0;
}
```

---

### `wcsxfrm`

```c
size_t wcsxfrm (wchar_t* destination, const wchar_t* source, size_t num);
```

**功能**　使用区域设置转换宽字符串

> Transform wide string using locale

**说明**　将由source指向的C宽字符串根据当前区域设置进行转换，并将转换字符串中的前num个字符复制到destination，返回其长度。 alternativelly，该函数可以用于仅获取长度，通过将destination指定为null指针且num指定为0。destination和source不应重叠。此函数的行为取决于所选C区域设置的LC_COLLATE类别。这是strncmp的宽字符等价物。

> Transforms the C wide string pointed by source according to the current locale and copies the first num characters of the transformed string to destination, returning its length. Alternativelly, the function can be used to only retrieve the length, by specifying a null pointer for destination and zero for num. destination and source shall not overlap. The behavior of this function depends on the LC_COLLATE category of the selected C locale. This is the wide character equivalent of strncmp (`<cstring>`).

**参数**　destination : 指向目标数组的指针，用于复制内容。如果 num 参数为零，则 destination 可以是空指针。 source : 要转换的 C 宽字符串。 num : 要复制到目标的最大字符数。size_t 是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied. It can be a null pointer if the argument for num is zero. source : C wide string to be transformed. num : Maximum number of characters to be copied to destination. size_t is an unsigned integral type.

**返回**　转换后的宽字符串的长度（不包括终止空字符）是一个无符号整数类型。

> The length of the transformed wide string, not including the terminating . is an unsigned integral type.

*（原站未提供示例）*

---

### `wctob`

```c
int wctob (wint_t wc);
```

**功能**　将宽字符转换为单字节

> Convert wide character to single byte

**说明**　如果宽字符 wc 对应于初始状态下多字节序列长度为单个字节的多字节字符，则返回其单字节表示；否则，返回 EOF。

> Returns the single-byte representation of the wide character wc if (and only if) wc corresponds to a multibyte character with a length of a single byte in the initial state of a multibyte sequence. Otherwise, it returns EOF.

**参数**　wc：宽字符的 wint_t 促进。该值内部转换为 wchar_t 以进行解释。

> wc : The wint_t promotion of a wide character. The value is internally converted to a wchar_t to be interpreted.

**返回**　如果转换为多字节序列初始移位状态下的单字节字符，函数返回其表示（提升为类型值）。否则，它返回 。

> If translates to a single-byte character in the initial shift state of a multibyte sequence, the function returns its representation as an (promoted to a value of type ). Otherwise, it returns .

**示例**

```c
/* wctob example */
#include <wchar.h>
#include <stdio.h>

int main()
{
  int i,num;
  const wchar_t wcs [] = L"wctob example";

  num=0;
  for (i=0; i<wcslen(wcs); ++i)
    if (wctob(wcs[i]) != EOF) ++num;

  wprintf (L"wcs contains %d characters that translate to single-byte characters.",num);

  return 0;
}
```

---

### `wmemchr`

```c
const wchar_t* wmemchr (const wchar_t* ptr, wchar_t wc, size_t num); wchar_t* wmemchr ( wchar_t* ptr, wchar_t wc, size_t num);
```

**功能**　在宽字符内存块中查找字符

> Locate character in block of wide characters

**说明**　在由指针ptr指向的内存块的前num个宽字符中搜索第一个出现的wc，并返回指向它的指针（如果没有找到，则返回空指针）。注意，与wcschr不同，该函数不会在找到空宽字符后停止比较。这是memchr的宽字符版本（`<cstring>`）。

> Searches within the first num wide characters of the block pointed by ptr for the first occurrence of wc, and returns a pointer to it (or a null pointer if not found). Notice that, unlike wcschr, the function does not stop comparing after finding a null wide character. This is the wide character equivalent of memchr (`<cstring>`).

**参数**　ptr : 指向要搜索的wchar_t元素数组的指针。 wc : 要定位的宽字符。 num : 要比较的wchar_t元素个数。size_t是无符号整数类型。

> ptr : Pointer to the array of wchar_t elements to be searched. wc : Wide character to be located. num : Number of elements of type wchar_t to compare. size_t is an unsigned integral type.

**返回**　指向数组中第一个出现的 的指针。如果没有找到 ，则函数返回空指针。

> A pointer to the first occurrence of in the array pointed by . If the is not found, the function returns a null pointer.

**示例**

```c
/* wmemchr example */
#include <wchar.h>

int main ()
{
  wchar_t * pwc;
  wchar_t wcs[] = L"Example wide string";
  pwc = wmemchr (wcs, L'p', wcslen(wcs));
  if (pwc!=NULL)
    wprintf (L"'p' found at position %d.\n", pwc-wcs+1);
  else
    wprintf (L"'p' not found.\n");
  return 0;
}
```

---

### `wmemcmp`

```c
int wmemcmp (const wchar_t* ptr1, const wchar_t* ptr2, size_t num);
```

**功能**　比较两个宽字符内存块

> Compare two blocks of wide characters

**说明**　比较由 ptr1 指向的内存块和 ptr2 指向的内存块中的前 num 个宽字符，如果所有字符都匹配则返回零，否则返回一个非零值表示哪个更大。注意，与 wcscmp 不同，该函数不会在找到空宽字符后停止比较。这是对 memcmp（`<cstring>`）的宽字符等价物。

> Compares the first num wide characters of the block of memory pointed by ptr1 to the first num wide characters pointed by ptr2, returning zero if they all match or a value different from zero representing which is greater if they do not. Notice that, unlike wcscmp, the function does not stop comparing after finding a null wide character. This is the wide character equivalent of memcmp (`<cstring>`).

**参数**　ptr1 : 指向类型为 wchar_t 的内存块。 ptr2 : 指向类型为 wchar_t 的内存块。 num : 要比较的类型为 wchar_t 的元素个数。

> ptr1 : Pointer to block of elements of type wchar_t. ptr2 : Pointer to block of elements of type wchar_t. num : Number of elemtns of type wchar_t to compare.

**返回**　返回一个整数值，表示两个内存块内容之间的关系：返回值为零表示两个内存块的内容相等。返回值大于零表示在两个内存块中首次不匹配的宽字符，在第一个内存块中的值大于在第二个内存块中的值。返回值小于零表示相反的情况。

> Returns an integral value indicating the relationship between the content of the blocks: A zero value indicates that the contents of both memory blocks are equal. A value greater than zero indicates that the first wide character that does not match in both memory blocks has a greater value in than in ; And a value less than zero indicates the opposite.

**示例**

```c
/* wmemcmp example */
#include <wchar.h>

int main ()
{
  int a,b;
  wchar_t wcs1[20] = L"content by default.";
  wchar_t wcs2[20] = L"-------------------";

  wcscpy ( wcs1, L"test string" );
  wcscpy ( wcs2, L"test string" );

  a = wcsncmp ( wcs1, wcs2, 20 );  /* compares 12 characters (until L'\0') */
  b = wmemcmp ( wcs1, wcs2, 20 );  /* compares 20 characters */

  wprintf (L"wcsncmp comparison: %ls\n",a?L"not equal":L"equal");
  wprintf (L"wmemcmp comparison: %ls\n",b?L"not equal":L"equal");

  return 0;
}
```

---

### `wmemcpy`

```c
wchar_t* wmemcpy (wchar_t* destination, const wchar_t* source, size_t num);
```

**功能**　复制宽字符内存块

> Copy block of wide characters

**说明**　将类型为 wchar_t 的 num 个元素从 source 指向的位置复制到 destination 指向的位置。该函数不会检查 source 中是否有终止的空宽字符——它总是复制 exactly num 个 wchar_t 类型的元素。为了避免溢出，destination 和 source 参数所指向的数组大小至少应为 num 个 wchar_t 元素，并且不应重叠（对于重叠的内存块，wmemmove 是更安全的选择）。这是 memcpy 的宽字符等价物（`<cstring>`）。

> Copies the values of num elements of type wchar_t from the location pointed by source to the location pointed by destination. The function does not check for any terminating null wide character in source - it always copies exactly num elements of type wchar_t. To avoid overflows, the size of the arrays pointed by both the destination and source parameters, shall at least be num elements of type wchar_t, and should not overlap (for overlapping memory blocks, wmemmove is a safer approach). This is the wide character equivalent of memcpy (`<cstring>`).

**参数**　destination : 指向用于存放复制内容的目标数组的指针。 source : 指向要复制数据源的指针。 num : 要复制的字节数。size_t 是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied. source : Pointer to the source of data to be copied. num : Number of bytes to copy. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* wmemcpy example */
#include <wchar.h>

int main ()
{
  wchar_t wcs1[] = L"To be or not to be";
  wchar_t wcs2[40];
  wchar_t wcs3[40];

  wcsncpy ( wcs2, wcs1, 40 );  /* copies 19 characters, then fills with L'\0' */
  wmemcpy ( wcs3, wcs1, 40 );  /* copies 40 characters */

  wprintf (L"%ls\n%ls\n%ls\n",wcs1,wcs2,wcs3);

  return 0;
}
```

---

### `wmemmove`

```c
wchar_t* wmemmove (wchar_t* destination, const wchar_t* source, size_t num);
```

**功能**　移动宽字符内存块

> Move block of wide characters

**说明**　将类型为 wchar_t 的 num 个元素从 source 指向的位置复制到 destination 指向的位置。复制操作会像使用中间缓冲区一样进行，允许目标和源重叠。该函数不会检查 source 中是否有终止的空宽字符——它总是复制 exactly num 个 wchar_t 类型的元素。为了避免溢出，destination 和 source 参数所指向的数组大小至少应为 num 个 wchar_t 元素。这是 memmove 的宽字符等价物（`<cstring>`）。

> Copies the values of num elements of type wchar_t from the location pointed by source to the location pointed by destination. Copying takes place as if an intermediate buffer were used, allowing the destination and source to overlap. The function does not check for any terminating null wide character in source - it always copies exactly num elements of type wchar_t. To avoid overflows, the size of the arrays pointed by both the destination and source parameters, shall be at least num elements of type wchar_t. This is the wide character equivalent of memmove (`<cstring>`).

**参数**　destination : 指向用于存放复制内容的目标数组的指针。 source : 指向要复制数据源的指针。 num : 要复制的 wchar_t 类型元素的数量。size_t 是无符号整数类型。

> destination : Pointer to the destination array where the content is to be copied. source : Pointer to the source of data to be copied. num : Number of elements of type wchar_t to copy. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* wmemmove example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"wmemmove can be very useful......";
  wmemmove ( wcs+21, wcs+16, 11 );
  wprintf ( L"%ls\n", wcs );
  return 0;
}
```

---

### `wmemset`

```c
wchar_t* wmemset (wchar_t* ptr, wchar_t wc, size_t num);
```

**功能**　填充宽字符数组

> Fill array of wide characters

**说明**　将指针 ptr 所指向的宽字符数组的前 num 个元素设置为指定的值 wc。这是对 memset（`<cstring>`）的宽字符等价函数。

> Sets the first num elements of the array of wide characters pointed by ptr to the value specified as wc. This is the wide character equivalent of memset (`<cstring>`).

**参数**　ptr : 指向要填充的数组。 wc : 要设置的值。 num : 要设置为该值的字节数。size_t 是无符号整数类型。

> ptr : Pointer to the array to fill. wc : Value to be set. num : Number of bytes to be set to the value. size_t is an unsigned integral type.

**返回**　返回。

> is returned.

**示例**

```c
/* wmemset example */
#include <wchar.h>

int main ()
{
  wchar_t wcs[] = L"almost every programmer should know wmemset!";
  wmemset (wcs,L'-',6);
  wprintf (L"%ls\n",wcs);
  return 0;
}
```

---

### `wprintf`

```c
int wprintf (const wchar_t* format, ...);
```

**功能**　将格式化数据打印到stdout

> Print formatted data to stdout

**说明**　将由 format 指向的 C 宽字符串写入标准输出（stdout），并像 printf 一样处理其中的格式说明符。stdout 中宽字符的外部表示形式为多字节字符：这些字符通过调用 wcrtomb 将每个宽字符转换获得，使用流内部的 mbstate_t 对象。这是 printf 的宽字符等价物（`<cstdio>`）。

> Writes the C wide string pointed by format to the standard output (stdout), replacing any format specifier in the same way as printf does. The external representation of wide characters in stdout are multibyte characters: These are obtained as if wcrtomb was called to convert each wide character (using the stream's internal mbstate_t object). This is the wide character equivalent of printf (`<cstdio>`).

**参数**　格式：C宽字符串，其中包含遵循与printf中的format相同的规范的格式字符串（详见printf）。注意，所有格式说明符的意义与printf相同；因此，应使用%lc来写宽字符（而不是%c），以及使用%ls来写宽字符串（而不是%s）。 ...（附加参数）：根据格式字符串的不同，函数可能期望一系列附加参数，每个参数包含一个值，用于替换格式字符串中的格式说明符（或指向存储位置的指针，对于n）。这些参数的数量不应少于格式说明符中指定的值的数量。多余的参数将被函数忽略。

> format : C wide string that contains a format string that follows the same specifications as format in printf (see printf for details). Notice that all format specifiers have the same meaning as in printf; therefore, %lc shall be used to write a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a value to be used to replace a format specifier in the format string (or a pointer to a storage location, for n). There should be at least as many of these arguments as the number of values specified in the format specifiers. Additional arguments are ignored by the function.

**返回**　成功时，返回写入的字符总数。如果发生写入错误，设置错误标志并返回一个负数。如果在写宽字符时发生多字节字符编码错误，则设置错误标志并返回一个负数。

> On success, the total number of characters written is returned. If a writing error occurs, the ( ) is set and a negative number is returned. If a multibyte character encoding error occurs while writing wide characters, is set to and a negative number is returned.

**示例**

```c
/* wprintf example */
#include <wchar.h>

int main()
{
   wprintf (L"Characters: %lc %lc \n", L'a', 65);
   wprintf (L"Decimals: %d %ld\n", 1977, 650000L);
   wprintf (L"Preceding with blanks: %10d \n", 1977);
   wprintf (L"Preceding with zeros: %010d \n", 1977);
   wprintf (L"Some different radixes: %d %x %o %#x %#o \n", 100, 100, 100, 100, 100);
   wprintf (L"floats: %4.2f %+.0e %E \n", 3.1416, 3.1416, 3.1416);
   wprintf (L"Width trick: %*d \n", 5, 10);
   wprintf (L"%ls \n", L"A wide string");
   return 0;
}
```

---

### `wscanf`

```c
int wscanf (const wchar_t* format, ...);
```

**功能**　从标准输入读取格式化数据

> Read formatted data from stdin

**说明**　从 stdin 读取数据，并根据 C 宽字符串格式将数据存储到由额外参数所指向的位置。额外参数应指向格式字符串中相应格式说明符指定类型的已分配对象。stdin 中宽字符的外部表示形式为多字节字符：这些字符会像调用 mbrtowc 函数一样进行翻译（使用流的内部 mbstate_t 对象）。这是 scanf 在宽字符环境中的等价函数（`<cstdio>`）。

> Reads data from stdin and stores them according to the C wide string format into the locations pointed by the additional arguments. The additional arguments should point to already allocated objects of the type specified by their corresponding format specifier within the format string. The external representation of wide characters in stdin are multibyte characters: These are translated as if mbrtowc was called (using the stream's internal mbstate_t object). This is the wide character equivalent of scanf (`<cstdio>`).

**参数**　格式：C宽字符串，包含遵循scanf中格式字符串相同规范的格式字符串（详见scanf）。不过需要注意的是，所有格式说明符的意义与scanf相同；因此，应使用%lc来读取宽字符（而非%c），使用%ls来读取宽字符串（而非%s）。 ...（附加参数）：根据格式字符串的不同，函数可能期望一系列附加参数，每个参数包含指向分配存储的指针，提取的字符将按适当类型存储于此。这些参数的数量应至少与格式说明符存储值的数量相同。函数会忽略附加参数。

> format : C wide string that contains a format string that follows the same specifications as format in scanf (see scanf for details). Notice though, that all format specifiers have the same meaning as in scanf; therefore, %lc shall be used to read a wide character (and not %c), as well as %ls shall be used for wide strings (and not %s). ... (additional arguments) : Depending on the format string, the function may expect a sequence of additional arguments, each containing a pointer to allocated storage where the interpretation of the extracted characters is stored with the appropriate type. There should be at least as many of these arguments as the number of values stored by the format specifiers. Additional arguments are ignored by the function.

**返回**　函数成功时返回实际填充项列表中项目的数量。这个数量可以等于预期的项目数，也可能少于预期（甚至为零），原因可能是匹配失败、读取错误或到达文件末尾。如果在读取过程中发生读取错误或到达文件末尾，相应的指示器会被设置（`errno` 或 `EOF`）。如果在任何数据成功读取之前发生了这些情况之一，函数会返回 `EOF`。如果解释宽字符时发生编码错误，函数会将 `errno` 设置为相应的值。

> On success, the function returns the number of items of the argument list successfully filled. This count can match the expected number of items or be less (even zero) due to a matching failure, a reading error, or the reach of the . If a reading error happens or the is reached while reading, the proper indicator is set ( or ). And, if either happens before any data could be successfully read, is returned. If an encoding error happens interpreting wide characters, the function sets to .

**示例**

```c
/* wscanf example */
#include <wchar.h>

int main ()
{
  wchar_t str [80];
  int i;

  wprintf (L"Enter your family name: ");
  wscanf (L"%ls",str);
  wprintf (L"Enter your age: ");
  wscanf (L"%d",&i);
  wprintf (L"Mr. %ls, %d years old.\n",str,i);
  wprintf (L"Enter a hexadecimal number: ");
  wscanf (L"%x",&i);
  wprintf (L"You have entered %#x (%d).\n",i,i);

  return 0;
}
```

---

### 类型 / 宏

#### `mbstate_t`

**说明**　类型 mbstate_t 用于在多字节字符序列和宽字符之间进行转换时保持状态信息。多字节序列编码可能有不同的移位状态，这会影响下一个字节字符的解释方式。类型 mbstate_t 的值可以在函数调用之间保留这些状态，从而确保一次调用无法安全地完成序列的翻译。所有有效的多字节序列都应从（并结束于）同一状态开始（称为其初始状态）。一个值为零的 mbstate_t 对象总是表示初始转换状态，尽管其他值也可能代表这种状态（取决于特定库的实现）。可以通过调用函数 mbsinit 检查 mbstate_t 对象的初始状态。两个 mbstate_t 值不应用于比较以检查特定状态；可以使用函数 mbsinit 检查 mbstate_t 对象的初始状态。

> Type that holds the information necessary to maintain the state when converting between sequences of multibyte characters and wide characters (either way). Multibyte sequence encodings may have different shift states that change how the next byte character is interpreted. Values of type mbstate_t are able to keep these states between function calls so that the translation of a sequence can be performed safely across more than one call. All valid multibyte sequences shall begin (and end) in the same state (called its initial state). A zero-valued mbstate_t object always describes an initial conversion state, although other values may also represent such state (depending on the particular library implementation). An mbstate_t object (mbs) can be set to the initial state by calling: 1 memset (&mbs,0,sizeof(mbs)); // mbs is now a zero-valued object Two mbstate_t values shall not be compared to each other to check for a particular state; The initial state status of a mbstate_t object can be checked with function mbsinit.

#### `NULL`

**说明**　这个宏展开为一个空指针常量。空指针常量是一个整数常量表达式，其值为零（如 0 或 0L），或者该值的 void* 类型的转换（如 (void*)0）。空指针常量要么是整数常量表达式，其值为零（如 0 或 0L），要么是 nullptr_t 类型的值（如 nullptr）。空指针常量可以转换为任何指针类型（或成员指针类型），并获得空指针值。这是一个特殊值，表示该指针不指向任何对象。

> This macro expands to a null pointer constant. A null-pointer constant is an integral constant expression that evaluates to zero (like 0 or 0L), or the cast of such value to type void* (like (void*)0). A null-pointer constant is an integral constant expression that evaluates to zero (such as 0 or 0L). A null-pointer constant is either an integral constant expression that evaluates to zero (such as 0 or 0L), or a value of type nullptr_t (such as nullptr). A null pointer constant can be converted to any pointer type (or pointer-to-member type), which acquires a null pointer value. This is a special value that indicates that the pointer is not pointing to any object.

#### `size_t`

**说明**　一个基本无符号整数类型的别名。它可以表示任何对象的字节大小：size_t 是 sizeof 运算符返回的类型，在标准库中广泛用于表示大小和计数。

> Alias of one of the fundamental unsigned integer types. It is a type able to represent the size of any object in bytes: size_t is the type returned by the sizeof operator and is widely used in the standard library to represent sizes and counts.

#### `struct tm`

**说明**　包含分解后的历时时钟日期的结构体。该结构体包含九个整数类型（int）的成员（不分顺序），分别是： - tm_sec：秒数，即分钟内的秒数 范围：0-61* - tm_min：分钟数，即小时内的分钟数 范围：0-59 - tm_hour：自午夜以来的小时数 范围：0-23 - tm_mday：月份中的日期数 范围：1-31 - tm_mon：自一月起的月份数 范围：0-11 - tm_year：自1900年起的年数 范围：整数 - tm_wday：自周日以来的天数 范围：0-6 - tm_yday：自一月一日以来的天数 范围：0-365 - tm_isdst：夏令时标志 范围：整数 夏令时标志（tm_isdst）大于零表示夏令时生效，等于零表示夏令时不生效，小于零表示信息不可用。 * tm_sec 通常范围为 0-59。额外的范围是为了某些系统能够容纳闰秒。

> Structure containing a calendar date and time broken down into its components. The structure contains nine members of type int (in any order), which are: MemberTypeMeaningRange tm_secintseconds after the minute0-61* tm_minintminutes after the hour0-59 tm_hourinthours since midnight0-23 tm_mdayintday of the month1-31 tm_monintmonths since January0-11 tm_yearintyears since 1900 tm_wdayintdays since Sunday0-6 tm_ydayintdays since January 10-365 tm_isdstintDaylight Saving Time flag MemberTypeMeaningRange tm_secintseconds after the minute0-60* tm_minintminutes after the hour0-59 tm_hourinthours since midnight0-23 tm_mdayintday of the month1-31 tm_monintmonths since January0-11 tm_yearintyears since 1900 tm_wdayintdays since Sunday0-6 tm_ydayintdays since January 10-365 tm_isdstintDaylight Saving Time flag The Daylight Saving Time flag (tm_isdst) is greater than zero if Daylight Saving Time is in effect, zero if Daylight Saving Time is not in effect, and less than zero if the information is not available. * tm_sec is generally 0-59. The extra range is to accommodate for leap seconds in certain systems.

#### `WCHAR_MAX`

**说明**　wchar_t 类型的宏定义，展开后为 wchar_t 最大可能的值。此宏也在 `<cstdint>` 中定义。

> Macro definition of type wchar_t, which expands into the largest possible value of wchar_t. This macro is also defined in `<cstdint>`.

#### `WCHAR_MIN`

**说明**　wchar_t 类型的宏定义，展开后为 wchar_t 最小可能值。此宏也在 `<cstdint>` 中定义。

> Macro definition of type wchar_t, which expands into the smallest possible value of wchar_t. This macro is also defined in `<cstdint>`.

#### `wchar_t`

**说明**　能够表示所支持区域设置中最大扩展字符集的所有成员的 distinct 代码的整数类型。在 C++ 中，wchar_t 是一个独立的基本类型（因此它未定义在 `<cwchar>` 或任何其他头文件中）。在 C 中，这相当于一个整数类型的 typedef。

> Type whose range of values can represent distinct codes for all members of the largest extended character set specified among the supported locales. In C++, wchar_t is a distinct fundamental type (and thus it is not defined in `<cwchar>` nor any other header). In C, this is a typedef of an integral type.

#### `WEOF`

**说明**　宏定义类型 wint_t，展开后是一个常量表达式，但不匹配扩展字符集中的任何成员。与窄字符版本（EOF）不同，这个值不一定为负值。它用于表示宽字符操作的结束或某些其他失败条件。在 C++ 中，此宏对应于 char_traits`<wchar_t>`::eof() 的值。

> Macro definition of type wint_t that expands into a constant expression that does not match any member of the extended character set. Unlike its narrow character counterpart (EOF), this value is not necessarily a negative value. It is used to indicate end-of-file or some other failure conditions on wide oriented operations. In C++, this macro corresponds to the value of char_traits`<wchar_t>`::eof().

#### `wint_t`

**说明**　typedef一种能够表示扩展字符集中的任何wchar_t值的类型，以及一个额外值（不属于该集合）：WEOF。这种类型可能是wchar_t的别名，也可能是整数类型的别名，具体取决于库的实现。但默认情况下，它不应由wchar_t类型的值引起的变化所改变。

> Typedef of a type able to represent any value of type wchar_t that is a member of the extended character set, as well as an additional value (not part of that set): WEOF. This type may either be an alias of wchar_t or an alias of an integer type, depending on the particular library implementation. But it shall remain unchanged by default argument promotions from values of type wchar_t.

---

<a id="cwctype"></a>

## `<wctype.h>` / `<cwctype>`

### `iswalnum`

```c
int iswalnum (wint_t c);
```

**功能**　检查宽字符是否为字母数字字符

> Check if wide character is alphanumeric

**说明**　检查字符 c 是否为字母（大写或小写）或十进制数字。如果 iswalpha 或 iswdigit 也会返回 true，则结果为真。此函数是 isalnum 的宽字符等价物（`<cctype>`）。如果 c 转换为 wctob 后对应的是 isalnum 返回 true 的字符，则此函数也认为它是字母数字的。在 C++ 中，头文件 `<locale>` 提供了 locale 特定的模板版本 isalnum 用于所有字符类型。

> Checks whether c is either an alphabetic letter (either uppercase or lowercase) or a decimal digit. The result is true if either iswalpha or iswdigit would also return true for c. This function is the wide-character equivalent of isalnum (`<cctype>`): If c translates with wctob to a character for which isalnum is true, it is always considered alphanumeric by this function too. In C++, a locale-specific template version of this function (isalnum) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是一个数字或字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is either a digit or a letter. Zero (i.e., ) otherwise.

**示例**

```c
/* iswalnum example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i;
  wchar_t str[] = L"c3po...";
  i=0;
  while (iswalnum(str[i])) i++;
  wprintf (L"The first %d characters are alphanumeric.\n",i);
  return 0;
}
```

---

### `iswalpha`

```c
int iswalpha (wint_t c);
```

**功能**　检查宽字符是否为字母

> Check if wide character is alphabetic

**说明**　检查字符 c 是否为字母宽字符。字母是指 iswupper 或 iswlower 返回 true 的字符，或者由区域设置显式考虑为字母的其他字符（在这种情况下，该字符不能是 iswcntrl、iswdigit、iswpunct 或 iswspace）。此函数是 isalpha 函数的宽字符等价物（`<cctype>`）：如果 c 通过 wctob 转换后对应的字符使 isalpha 返回 true，则此函数也总是将其视为字母。在 C++ 中，区域设置特定的模板版本 of isalpha 存在于 `<locale>` 头文件中，适用于所有字符类型。

> Checks whether c is an alphabetic letter wide character. An alphabetic letter is a character for which iswupper or iswlower would return true, or another character explicitly considered alphabetic by the locale (in this case, the character cannot be iswcntrl, iswdigit, iswpunct or iswspace). This function is the wide-character equivalent of isalpha (`<cctype>`): If c translates with wctob to a character for which isalpha is true, it is always considered alphabetic by this function too. In C++, a locale-specific template version of this function (isalpha) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是一个字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is an alphabetic letter. Zero (i.e., ) otherwise.

**示例**

```c
/* iswalpha example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"C++";
  while (str[i])
  {
    if (iswalpha(str[i])) wprintf (L"character %lc is alphabetic\n",str[i]);
    else wprintf (L"character %lc is not alphabetic\n",str[i]);
    i++;
  }
  return 0;
}
```

---

### `iswblank`

```c
int iswblank (wint_t c);
```

**功能**　检查宽字符是否为空白

> Check if wide character is blank

**说明**　检查字符 c 是否为空格字符。空格字符用于文本行内单词之间的分隔。标准“C”区域设置将空格字符视为制表符（L'\t'）和空格字符（L' '）。其他区域设置可能认为空格是不同的字符集，但所有这些字符都必须为空格字符才能通过 isspace 判断。此函数是 isblank 的宽字符等价物（`<cctype>` 中的 isblank）：如果字符 c 通过 wctob 转换后对应的字符使 isblank 返回真，则此函数也将其视为空格字符。在 C++ 中，区域设置特定模板版本的 isblank 函数存在于 `<locale>` 头文件中，适用于所有字符类型。

> Checks whether c is a blank character. A blank character is a space character used to separate words within a line of text. The standard "C" locale considers blank characters the tab character (L'\t') and the space character (L' '). Other locales may consider blank a different selection of characters, but they must all also be space characters by isspace. This function is the wide-character equivalent of isblank (`<cctype>`): If c translates with wctob to a character for which isblank is true, it is always considered a blank character by this function too. In C++, a locale-specific template version of this function (isblank) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是空白字符，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a blank character. Zero (i.e., ) otherwise.

**示例**

```c
/* iswblank example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  wchar_t c;
  int i=0;
  wchar_t str[] = L"Example sentence to test iswblank\n";
  while (str[i])
  {
    c = str[i];
    if (iswblank(c)) c = L'\n';
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `iswcntrl`

```c
int iswcntrl (wint_t c);
```

**功能**　检查宽字符是否为控制字符

> Check if wide character is a control character

**说明**　检查字符 c 是否为控制字符。控制字符是指不占用显示设备上至少一个打印位置的字符（这与可打印字符相反，可打印字符使用 iswprint 检查）。此函数是 iscntrl 的宽字符等价物（`<cctype>`）：如果字符 c 转换为 wctob 后对应的字符使 iscntrl 返回真，则此函数始终认为该字符是控制字符。在 C++ 中，头文件 `<locale>` 为所有字符类型提供了 locale 特化的模板版本 iscntrl。

> Checks whether c is a control character. A control character is a character that does not occupy at least one printing position on a display (this is the opposite of a printable character, checked with iswprint). This function is the wide-character equivalent of iscntrl (`<cctype>`): If c translates with wctob to a character for which iscntrl is true, it is always considered a control character by this function too. In C++, a locale-specific template version of this function (iscntrl) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是一个控制字符，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a control character. Zero (i.e., ) otherwise.

**示例**

```c
/* iswcntrl example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"first line \n second line \n";
  while (!iswcntrl(str[i]))
  {
    putwchar (str[i]);
    i++;
  }
  return 0;
}
```

---

### `iswctype`

```c
int iswctype(wint_t c, wctype_t desc);
```

**功能**　检查宽字符是否具有某属性

> Check if wide character has property

**说明**　检查字符c是否具有由desc指定的属性。特定区域设置可以接受用于分类其字符的多个类别。所有区域设置至少都识别以下类别： - "alnum"：字母数字字符，iswalnum - "alpha"：字母字符，iswalpha - "blank"：空白字符，iswblank - "cntrl"：控制字符，iswcntrl - "digit"：十进制数字字符，iswdigit - "graph"：具有图形表示的字符，iswgraph - "lower"：小写字母字符，iswlower - "print"：可打印字符，iswprint - "punct"：标点符号字符，iswpunct - "space"：空白字符，iswspace - "upper"：大写字母字符，iswupper - "xdigit"：十六进制数字字符，iswxdigit 调用该函数时的LC_CTYPE区域设置类别应与调用wctype获取desc时的设置相同。

> Checks whether c has the property specified by desc. A specific locale can accept multiple categories in which to classify its characters. At least the following categories are recognized by all locales: string passed to wctypedescriptionequivalent function "alnum"alphanumerical characteriswalnum "alpha"letter characteriswalpha "blank"blank characteriswblank "cntrl"control characteriswcntrl "digit"decimal digit characteriswdigit "graph"character with graphical representationiswgraph "lower"lowercase letter characteriswlower "print"printable characteriswprint "punct"punctuation characteriswpunct "space"white-space characteriswspace "upper"uppercase letter characteriswupper "xdigit"hexadecimal digit characteriswxdigit The setting of the LC_CTYPE locale category at the time of calling the function shall be the same as when wctype was called to obtain desc.

**参数**　c: 宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。 desc: 调用 wctype 时返回的值（与本次调用中选择的 LC_CTYPE 区域设置类别相同）。wctype_t 是 wctype 的标量返回类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type. desc : A value returned by a call to wctype (with the same LC_CTYPE locale category selected as in this call). wctype_t is the scalar type used as return type for wctype.

**返回**　非零值（即，如果 的确具有由 标识的属性）；否则为零（即， ）。

> A value different from zero (i.e., ) if indeed is has the property identified by . Zero (i.e., ) otherwise.

**示例**

```c
/* iswctype example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  wctype_t check = wctype("lower");
  wctrans_t trans = wctrans("toupper");
  while (str[i])
  {
    c = str[i];
    if (iswctype(c,check)) c = towctrans(c,trans);
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `iswdigit`

```c
int iswdigit (wint_t c);
```

**功能**　检查宽字符是否为十进制数字

> Check if wide character is decimal digit

**说明**　检查字符 c 是否为十进制数字字符。十进制数字字符包括：0 1 2 3 4 5 6 7 8 9 此函数是 isdigit（`<cctype>`）的宽字符等价物：如果字符 c 转换为 wctob 后对应的是 isdigit 返回为真的字符，则此函数也会将其视为十进制数字字符。在 C++ 中，头文件 `<locale>` 提供了 locale 特定的模板版本 isdigit 函数，适用于所有字符类型。

> Checks whether c is a decimal digit character. A decimal digit is any of: 0 1 2 3 4 5 6 7 8 9 This function is the wide-character equivalent of isdigit (`<cctype>`): If c translates with wctob to a character for which isdigit is true, it is always considered a decimal digit character by this function too. In C++, a locale-specific template version of this function (isdigit) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果确实是一个十进制数字，则返回非零值（即，）。否则返回零（即，）。

> A value different from zero (i.e., ) if indeed is a decimal digit. Zero (i.e., ) otherwise.

**示例**

```c
/* iswdigit example */
#include <stdio.h>
#include <wchar.h>
#include <wctype.h>
int main ()
{
  wchar_t str[] = L"1776ad";
  long int year;
  if (iswdigit(str[0]))
  {
    year = wcstol (str,NULL,10);
    wprintf (L"The year that followed %ld was %ld.\n",year,year+1);
  }
  return 0;
}
```

---

### `iswgraph`

```c
int iswgraph (wint_t c);
```

**功能**　检查宽字符是否有图形表示

> Check if wide character has graphical representation

**说明**　检查字符 c 是否为具有图形表示的宽字符。具有图形表示的字符是指可以打印的字符（由 iswprint 确定），除了空格字符（L' '）。此函数是 isgraph 的宽字符等价物（`<cctype>`）：如果字符 c 通过 wctob 转换为一个 isgraph 返回 true 的字符，则该函数认为它是具有图形表示的字符（除某些特定区域设置的可打印空白字符外，这些字符不包括 L' '）。在 C++ 中，区域设置特定的模板版本 of isgraph 存在于 `<locale>` 头文件中，适用于所有字符类型。

> Checks whether c is a wide character with graphical representation. The characters with graphical representation are all those characters than can be printed (as determined by iswprint) except the espace character (L' '). This function is the wide-character equivalent of isgraph (`<cctype>`): If c translates with wctob to a character for which isgraph is true, it is considered a character with graphical representation by this function (except possibly for certain locale-specific printable white-space characters other than L' '). In C++, a locale-specific template version of this function (isgraph) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果确实是一个具有图形表示的字符，则返回非零值（即，）。否则返回零（即，）。

> A value different from zero (i.e., ) if indeed is a character with graphical representation. Zero (i.e., ) otherwise.

**示例**

```c
/* iswgraph example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  FILE * pFile;
  wint_t c;
  pFile = fopen ("myfile.txt","r");
  if (pFile)
  {
    do {
      c = fgetwc (pFile);
      if (iswgraph(c)) putwchar (c);
    } while (c != WEOF);
    fclose (pFile);
  }
}
```

---

### `iswlower`

```c
int iswlower (wint_t c);
```

**功能**　检查宽字符是否为小写字母

> Check if wide character is lowercase letter

**说明**　检查字符 c 是否为小写字母。注意，哪些字符被认为是字母可能取决于使用的区域设置。此函数是 islower 的宽字符等价物（`<cctype>`）：如果字符 c 通过 wctob 转换后由 islower 判定为小写字母，则此函数也总是将其视为小写字母字符。在 C++ 中，头文件 `<locale>` 提供了针对所有字符类型的区域设置特定模板版本的 islower 函数。

> Checks whether c is a lowercase letter. Notice that what is considered a letter may depend on the locale being used. This function is the wide-character equivalent of islower (`<cctype>`): If c translates with wctob to a character for which islower is true, it is always considered a lowercase letter character by this function too. In C++, a locale-specific template version of this function (islower) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是一个小写字母，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a lowercase letter. Zero (i.e., ) otherwise.

**示例**

```c
/* iswlower example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  while (str[i])
  {
    c = str[i];
    if (iswlower(c)) c=towupper(c);
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `iswprint`

```c
int iswprint (wint_t c);
```

**功能**　检查宽字符是否可打印

> Check if wide character is printable

**说明**　检查字符 c 是否为可打印字符。可打印字符是指至少占据显示屏一个打印位置的字符（这与控制字符相反，控制字符使用 iswcntrl 检查）。此函数是 isprint 的宽字符等价物（`<cctype>`）：如果字符 c 通过 wctob 转换后对应的字符使 isprint 返回真，则此函数也始终认为它是可打印字符。在 C++ 中，头文件 `<locale>` 提供了针对所有字符类型的本地化模板版本的 isprint 函数。

> Checks whether c is a printable character. A printable character is a character that occupies at least one printing position on a display (this is the opposite of a control character, checked with iswcntrl). This function is the wide-character equivalent of isprint (`<cctype>`): If c translates with wctob to a character for which isprint is true, it is always considered a printable character by this function too. In C++, a locale-specific template version of this function (isprint) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是可打印字符，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is a printable character. Zero (i.e., ) otherwise.

**示例**

```c
/* iswprint example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"first line \n second line \n";
  while (iswprint(str[i]))
  {
    putwchar (str[i]);
    i++;
  }
  return 0;
}
```

---

### `iswpunct`

```c
int iswpunct (wint_t c);
```

**功能**　检查宽字符是否为标点符号

> Check if wide character is punctuation character

**说明**　检查字符 c 是否为标点符号。标点符号是指特定区域设置认为是标点符号的字符。这些字符具有图形表示（如同 iswgraph 所示），且必定是非字母数字字符（如同 iswalnum 所示）。此函数是 ispunct 的宽字符等价物（`<cctype>`）：如果 c 转换为 wctob 后对应的是 ispunct 为真的字符，则此函数始终认为它是标点符号（除非某些特定区域设置的可打印空白字符除外，如 L' '）。在 C++ 中，区域设置特定模板版本的此函数（ispunct）存在于 `<locale>` 头文件中，适用于所有字符类型。

> Checks whether c is a punctuation character. A puctuation character is a character considered by a specific locale as a punctuation mark. These are characters with a graphical representation (as in iswgraph) that are necessarily non-alphanumerical (as in iswalnum). This function is the wide-character equivalent of ispunct (`<cctype>`): If c translates with wctob to a character for which ispunct is true, it is always considered a punctuation character by this function (except possibly for certain locale-specific printable white-space characters other than L' '). In C++, a locale-specific template version of this function (ispunct) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是标点字符，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a punctuation character. Zero (i.e., ) otherwise.

**示例**

```c
/* iswpunct example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  int cx=0;
  wchar_t str[] = L"Hello, welcome!";
  while (str[i])
  {
    if (iswpunct(str[i])) cx++;
    i++;
  }
  wprintf (L"The sentence contains %d punctuation characters.\n", cx);
  return 0;
}
```

---

### `iswspace`

```c
int iswspace (wint_t c);
```

**功能**　检查宽字符是否为空白字符

> Check if wide character is a white-space

**说明**　检查字符 c 是否为空格字符。空格字符是指特定区域设置中认为可以分隔单词、行和/或段落的字符。此函数是 isspace（`<cctype>`）的宽字符等价物：如果字符 c 通过 wctob 转换后，isspace 认为其为真，则此函数也始终将其视为空格字符。在 C++ 中，区域设置特定模板版本的 isspace 函数存在于 `<locale>` 头文件中，适用于所有字符类型。

> Checks whether c is a white-space character. A white-space is a character considered by a specific locale as a space separating words, lines and/or paragraphs. This function is the wide-character equivalent of isspace (`<cctype>`): If c translates with wctob to a character for which isspace is true, it is always considered a white-space character by this function too. In C++, a locale-specific template version of this function (isspace) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果确实是一个空白字符，则返回一个非零值（即，1）。否则返回零（即，0）。

> A value different from zero (i.e., ) if indeed is a white-space character. Zero (i.e., ) otherwise.

**示例**

```c
/* iswspace example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  wchar_t c;
  int i=0;
  wchar_t str[] = L"Example sentence to test iswspace\n";
  while (str[i])
  {
    c=str[i];
    if (iswspace(c)) c = L'\n';
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `iswupper`

```c
int iswupper (wint_t c);
```

**功能**　检查宽字符是否为大写字母

> Check if wide character is uppercase letter

**说明**　检查字符 c 是否为大写字母。注意，哪些字符被认为是字母可能取决于使用的区域设置。此函数是 isupper（`<cctype>`）的宽字符等价物：如果字符 c 通过 wctob 转换后由 isupper 认为是大写字母，则此函数也总是将其视为大写字母字符。在 C++ 中，头文件 `<locale>` 为所有字符类型提供了特定于区域设置的模板版本的 isupper 函数。

> Checks whether c is an uppercase letter. Notice that what is considered a letter may depend on the locale being used. This function is the wide-character equivalent of isupper (`<cctype>`): If c translates with wctob to a character for which isupper is true, it is always considered an uppercase letter character by this function too. In C++, a locale-specific template version of this function (isupper) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是大写字母，则返回非零值（即 ）。否则返回零（即 ）。

> A value different from zero (i.e., ) if indeed is an uppercase letter. Zero (i.e., ) otherwise.

**示例**

```c
/* iswlower example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  while (str[i])
  {
    c = str[i];
    if (iswupper(c)) c=towlower(c);
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `iswxdigit`

```c
int iswxdigit (wint_t c);
```

**功能**　检查宽字符是否为十六进制数字

> Check if wide character is hexadecimal digit

**说明**　检查字符 c 是否为十六进制数字字符。十六进制数字字符包括：0 1 2 3 4 5 6 7 8 9 a b c d e f A B C D E F 此函数是 isxdigit（`<cctype>`）的宽字符等价物：如果字符 c 转换为 wctob 后对应的是 isxdigit 返回 true 的字符，那么此函数也会将其视为十六进制数字字符。在 C++ 中，头文件 `<locale>` 提供了适用于所有字符类型的局部化模板版本 isxdigit 函数。

> Checks whether c is a hexadecimal digit character. A hexadecimal digit is any of: 0 1 2 3 4 5 6 7 8 9 a b c d e f A B C D E F This function is the wide-character equivalent of isxdigit (`<cctype>`): If c translates with wctob to a character for which isxdigit is true, it is always considered a hexadecimal digit character by this function too. In C++, a locale-specific template version of this function (isxdigit) exists in header `<locale>` for all character types.

**参数**　宽字符要检查的值，转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be checked, casted to a wint_t, or WEOF. wint_t is an integral type.

**返回**　如果 是一个十六进制数字，则返回非零值（即， ）。否则返回零（即， ）。

> A value different from zero (i.e., ) if indeed is a hexadecimal digit. Zero (i.e., ) otherwise.

**示例**

```c
/* isxdigit example */
#include <stdio.h>
#include <wchar.h>
#include <wctype.h>
int main ()
{
  wchar_t str[] = L"ffff";
  long int number;
  if (iswxdigit(str[0]))
  {
    number = wcstol (str,NULL,16);
    wprintf (L"The hexadecimal number %lx is %ld.\n",number,number);
  }
  return 0;
}
```

---

### `towctrans`

```c
wint_t towctrans(wint_t c, wctrans_t desc);
```

**功能**　使用转换进行转换

> Convert using transformation

**说明**　将由desc指定的变换应用于宽字符c。特定区域设置可以为字符接受多个变换。至少以下变换在所有区域设置中都被识别："tolower"转换为小写towlower("toupper"转换为大写towupper)调用函数时，LC_CTYPE区域设置类别应与调用wctrans获取desc时的设置相同。

> Applies a the transformation specified by desc to the wide character c. A specific locale can accept multiple transformations for characters. At least the following transformations are recognized by all locales: string passed to wctransdescriptionequivalent function "tolower"to lowercasetowlower "toupper"to uppercasetowupper The setting of the LC_CTYPE locale category at the time of calling the function shall be the same as when wctrans was called to obtain desc.

**参数**　宽字符，转换为 wint_t 类型的值，或 WEOF。wint_t 是一种整数类型。 描述：调用 wctrans 时返回的值（与本次调用中选择的 LC_CTYPE 区域设置类别相同）。wctrans_t 是 wctrans 的返回类型所使用的标量类型。

> c : Wide character to be transformed, casted to a wint_t value, or WEOF. wint_t is an integral type. desc : A value returned by a call to wctrans (with the same LC_CTYPE locale category selected as in this call). wctrans_t is the scalar type used as return type for wctrans.

**返回**　如果存在该值，则进行字符转换，否则保持不变。返回值可以隐式转换为 。

> The character transformation of , if such value exists, or (unchanged) otherwise. The value is returned as a value that can be implicitly casted to .

**示例**

```c
/* towctrans example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  wctype_t check = wctype("lower");
  wctrans_t trans = wctrans("toupper");
  while (str[i])
  {
    c = str[i];
    if (iswctype(c,check)) c = towctrans(c,trans);
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `towlower`

```c
wint_t towlower ( wint_t c );
```

**功能**　将大写宽字符转换为小写

> Convert uppercase wide character to lowercase

**说明**　将c转换为其小写等价项，如果c是大写字母且有小写等价项。如果无法进行此类转换，则返回c不变。注意，被认为是字母的字符可能取决于使用的区域设置。如果一个大写字母有多个对应的小写字母，此函数总是为相同的c值返回同一个字符。此函数是tolower的宽字符等价物（`<cctype>`）。在C++中，头文件`<locale>`为所有字符类型提供了基于区域设置的模板版本的tolower函数。

> Converts c to its lowercase equivalent if c is an uppercase letter and has a lowercase equivalent. If no such conversion is possible, the value returned is c unchanged. Notice that what is considered a letter may depend on the locale being used. If an uppercase character has more than one correspondent lowercase character, this function always returns the same character for the same value of c. This function is the wide-character equivalent of tolower (`<cctype>`). In C++, a locale-specific template version of this function (tolower) exists in header `<locale>` for all character types.

**参数**　宽字符要转换的值，可以进行类型转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be converted, casted to a wint_t value, or WEOF. wint_t is an integral type.

**返回**　如果存在对应的小写值，则返回该值；否则，返回原值不变。返回值可以隐式转换为。

> The lowercase equivalent to , if such value exists, or (unchanged) otherwise. The value is returned as a value that can be implicitly casted to .

**示例**

```c
/* towlower example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  while (str[i])
  {
    c = str[i];
    putwchar (towlower(c));
    i++;
  }
  return 0;
}
```

---

### `towupper`

```c
wint_t towupper (wint_t c);
```

**功能**　将小写宽字符转换为大写

> Convert lowercase wide character to uppercase

**说明**　如果字符 c 是小写字母且有对应的大写形式，则将其转换为大写形式。如果无法进行这种转换，返回的值是 c 本身不变。注意，哪些字符被认为是字母可能取决于使用的区域设置。如果一个小写字母有多个对应的大写字母，此函数总是对相同的 c 值返回同一个字符。此函数是宽字符版本的 toupper（`<cctype>`）。在 C++ 中，头文件 `<locale>` 为所有字符类型提供了基于区域设置的模板版本的 toupper 函数。

> Converts c to its uppercase equivalent if c is a lowercase letter and has an uppercase equivalent. If no such conversion is possible, the value returned is c unchanged. Notice that what is considered a letter may depend on the locale being used. If a lowercase character has more than one correspondent uppercase character, this function always returns the same character for the same value of c. This function is the wide-character equivalent of toupper (`<cctype>`). In C++, a locale-specific template version of this function (toupper) exists in header `<locale>` for all character types.

**参数**　宽字符要转换的值，可以进行类型转换为 wint_t 类型，或 WEOF。wint_t 是一种整数类型。

> c : Wide character to be converted, casted to a wint_t value, or WEOF. wint_t is an integral type.

**返回**　如果存在这样的值，则返回其大写等价值，否则返回原值。该值以可以隐式转换为 的形式返回。

> The uppercase equivalent to , if such value exists, or (unchanged) otherwise. The value is returned as a value that can be implicitly casted to .

**示例**

```c
/* towupper example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  while (str[i])
  {
    c = str[i];
    putwchar (towupper(c));
    i++;
  }
  return 0;
}
```

---

### `wctrans`

```c
wctrans_t wctrans (const char* property);
```

**功能**　返回字符转换

> Return character transformation

**说明**　返回一个类型为 wctrans_t 的值，该值对应于由属性指定的字符转换。特定区域设置可以为字符接受多种转换。所有区域设置至少识别以下转换："tolower" 转换为小写 towlower "toupper" 转换为大写 towupper 该函数返回的值取决于所选的 LC_CTYPE 区域设置类别。

> Returns a value of type wctrans_t that corresponds to the character transformation by property. A specific locale can accept multiple transformations for characters. At least the following transformations are recognized by all locales: string passed as propertydescriptionequivalent function "tolower"to lowercasetowlower "toupper"to uppercasetowupper The value returned by this function depends on the LC_CTYPE locale category selected.

**参数**　属性：一个字符串，标识字符转换（详见上述内容）。

> property : A string identifying a character transformation (see above).

**返回**　表示特定字符类别的一种值。此值依赖于区域设置。

> A value of type identifying a specific character category. This value is locale-dependent.

**示例**

```c
/* wctrans example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  wctype_t check = wctype("lower");
  wctrans_t trans = wctrans("toupper");
  while (str[i])
  {
    c = str[i];
    if (iswctype(c,check)) c = towctrans(c,trans);
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### `wctype`

```c
wctype_t wctype (const char* property);
```

**功能**　返回字符属性

> Return character property

**说明**　返回一个类型为 wctype_t 的值，该值对应于由 property 指定的字符类别。特定区域设置可以接受用于分类其字符的多个类别。所有区域设置至少都识别以下类别： - "alnum"：字母数字字符，iswalnum - "alpha"：字母字符，iswalpha - "blank"：空白字符，iswblank - "cntrl"：控制字符，iswcntrl - "digit"：十进制数字字符，iswdigit - "graph"：具有图形表示的字符，iswgraph - "lower"：小写字母字符，iswlower - "print"：可打印字符，iswprint - "punct"：标点符号字符，iswpunct - "space"：空白字符，iswspace - "upper"：大写字母字符，iswupper - "xdigit"：十六进制数字字符，iswxdigit 此函数返回的值取决于所选的 LC_CTYPE 区域设置类别。

> Returns a value of type wctype_t that corresponds to the character category specified by property. A specific locale can accept multiple categories in which to classify its characters. At least the following categories are recognized by all locales: string passed as propertydescriptionequivalent function "alnum"alphanumerical characteriswalnum "alpha"letter characteriswalpha "blank"blank characteriswblank "cntrl"control characteriswcntrl "digit"decimal digit characteriswdigit "graph"character with graphical representationiswgraph "lower"lowercase letter characteriswlower "print"printable characteriswprint "punct"punctuation characteriswpunct "space"white-space characteriswspace "upper"uppercase letter characteriswupper "xdigit"hexadecimal digit characteriswxdigit The value returned by this function depends on the LC_CTYPE locale category selected.

**参数**　属性：一个字符串，标识字符类别（详见上方）。

> property : A string identifying a character category (see above).

**返回**　表示特定字符类别的一种值。此值依赖于区域设置。

> A value of type identifying a specific character category. This value is locale-dependent.

**示例**

```c
/* wctype example */
#include <stdio.h>
#include <wctype.h>
int main ()
{
  int i=0;
  wchar_t str[] = L"Test String.\n";
  wchar_t c;
  wctype_t check = wctype("lower");
  wctrans_t trans = wctrans("toupper");
  while (str[i])
  {
    c = str[i];
    if (iswctype(c,check)) c = towctrans(c,trans);
    putwchar (c);
    i++;
  }
  return 0;
}
```

---

### 类型 / 宏

#### `wctrans_t`

#### `wctype_t`

#### `WEOF`

#### `wint_t`

---

## 附录 A · C11 / C17 新增接口

以下接口 cplusplus.com 未收录，按 ISO 标准列出。

```text
【<stdalign.h>】  alignas / alignof
【<stdnoreturn.h>】  noreturn
【<stdatomic.h>】  atomic_* 类型与操作：atomic_init, atomic_load, atomic_store,
                  atomic_fetch_add/sub/or/xor/and, atomic_exchange,
                  atomic_compare_exchange_strong/weak, atomic_thread_fence,
                  atomic_flag_test_and_set/clear, atomic_is_lock_free
【<threads.h>】   thrd_create/join/detach/exit/current/equal/sleep/yield,
                  mtx_init/lock/trylock/timedlock/unlock/destroy,
                  cnd_init/signal/broadcast/wait/timedwait/destroy,
                  tss_create/get/set/delete, once_flag, call_once
【<stdlib.h>】    void *aligned_alloc(size_t alignment, size_t size);
                  void quick_exit(int status);
                  int at_quick_exit(void (*func)(void));
【<time.h>】      int timespec_get(struct timespec *ts, int base);
                  #define TIME_UTC 1
【<uchar.h>】     char16_t, char32_t, mbrtoc16, c16rtomb, mbrtoc32, c32rtomb
【<stdio.h>】     snprintf, vsnprintf（C99）
【<inttypes.h>】  imaxabs, imaxdiv, strtoimax, strtoumax, wcstoimax, wcstoumax,
                  PRIdMAX/PRIuMAX/PRIxMAX/SCNdMAX 等格式宏
【<fenv.h>】      feclearexcept, fegetexceptflag, feraiseexcept, fesetexceptflag,
                  fetestexcept, fegetround, fesetround, fegetenv,
                  feholdexcept, fesetenv, feupdateenv
```

## 附录 B · 纯宏头文件常用宏速查

```text
<limits.h>   CHAR_BIT  SCHAR_MIN/MAX  UCHAR_MAX  CHAR_MIN/MAX  SHRT_MIN/MAX
             USHRT_MAX  INT_MIN/MAX  UINT_MAX  LONG_MIN/MAX  ULONG_MAX
             LLONG_MIN/MAX  ULLONG_MAX  MB_LEN_MAX

<float.h>    FLT_RADIX  FLT_MANT_DIG  DBL_MANT_DIG  LDBL_MANT_DIG
             FLT_DIG 6  DBL_DIG 15  LDBL_DIG  FLT_MIN_EXP  FLT_MAX_EXP
             FLT_MIN 1.175494351e-38F  FLT_MAX 3.402823466e+38F
             DBL_MIN  DBL_MAX  LDBL_MIN  LDBL_MAX
             FLT_EPSILON 1.192092896e-07F  DBL_EPSILON 2.2204460492503131e-16
             FLT_ROUNDS  FLT_EVAL_METHOD  DECIMAL_DIG

<stdint.h>   int8_t … int64_t  uint8_t … uint64_t  int_least8_t …  int_fast8_t …
             intptr_t  uintptr_t  intmax_t  uintmax_t
             INT8_MIN/MAX … INT64_MAX  UINT64_MAX  INTPTR_MIN/MAX
             SIZE_MAX  PTRDIFF_MIN/MAX  SIG_ATOMIC_MIN/MAX  WCHAR_MIN/MAX
             INT8_C() … INTMAX_C()  UINTMAX_C()

<inttypes.h> imaxabs  imaxdiv  strtoimax  strtoumax  wcstoimax  wcstoumax
             PRId8 … PRId64  PRIu8 … PRIu64  PRIx8 … PRIX64  PRIo8 … PRIo64
             PRIdMAX PRIuMAX PRIxMAX PRIoMAX  SCNd8 … SCNdMAX
             用法：printf("%" PRId64 "\n", (int64_t)x);

<iso646.h>   and→&&  or→||  not→!  bitand→&  bitor→|  xor→^
             compl→~  and_eq→&=  or_eq→|=  xor_eq→^=  not_eq→!=

<stdbool.h>  bool→_Bool  true→1  false→0  __bool_true_false_are_defined→1

<tgmath.h>   类型泛型宏：acos asin atan atan2 cos sin tan acosh asinh atanh
             cosh sinh tanh exp log log10 pow sqrt fabs ceil floor

<errno.h>    errno  EDOM  EILSEQ  ERANGE（扩展：EACCES ENOENT EINTR EINVAL ENOMEM）

<signal.h>   SIGABRT SIGFPE SIGILL SIGINT SIGSEGV SIGTERM
             SIG_DFL SIG_IGN SIG_ERR  raise()  signal()

<locale.h>   LC_ALL LC_COLLATE LC_CTYPE LC_MONETARY LC_NUMERIC LC_TIME
             struct lconv

<stdarg.h>   va_list  va_start  va_arg  va_end  va_copy
<stddef.h>   NULL  offsetof  ptrdiff_t  size_t  wchar_t  max_align_t
<setjmp.h>   jmp_buf  setjmp  longjmp
```

## 附录 C · MSVC 安全函数与标准函数对照

### C.1 先澄清：scanf 并没有被“取代”

`scanf`、`strcpy`、`sprintf` 依旧是 ISO C 标准函数，没有任何一版标准删除它们（唯一被删除的是 `gets`）。
VS 报的是 **C4996 警告**，属于微软 CRT 的安全策略，不是标准变化。

`scanf_s`、`strcpy_s` 这一族是微软扩展（思想来自 C11 可选附录 K，但两者不兼容）。glibc 和 PTA 的 gcc 都没有实现它们。

### C.2 标准函数 → MSVC 安全版

| 标准 C 函数 | MSVC 安全版 | 关键差异 |
|---|---|---|
| scanf | scanf_s | MSVC 必须为 `%s`/`%c`/`%[` 额外传缓冲区大小 |
| sscanf / fscanf | sscanf_s / fscanf_s | 同上 |
| gets | gets_s | `gets` 已在 C11 删除 |
| sprintf | sprintf_s | 增加目标缓冲区大小参数 |
| strcpy / strncpy | strcpy_s / strncpy_s | 增加目标缓冲区大小，越界返回错误 |
| strcat / strncat | strcat_s / strncat_s | 同上 |
| strtok | strtok_s | 增加上下文指针，可重入 |
| memcpy / memmove | memcpy_s / memmove_s | 增加目标大小参数 |
| localtime | localtime_s | **参数顺序相反**：MSVC `(struct tm*, const time_t*)`，C11 `(const time_t*, struct tm*)` |
| gmtime | gmtime_s | 同上 |
| ctime / asctime | ctime_s / asctime_s | 增加缓冲区与大小参数 |
| fopen / freopen | fopen_s / freopen_s | 二级指针返回 `FILE*` |
| qsort / bsearch | qsort_s / bsearch_s | 增加上下文指针 |
| getenv | getenv_s | 增加缓冲区与长度参数 |
| strerror | strerror_s | 增加缓冲区大小参数 |

### C.3 `scanf_s` 的写法差异

```c
/* 标准 C：PTA、gcc、VS（关警告后）都能用 */
char name[32];
int age;
scanf("%31s %d", name, &age);

/* MSVC 的 scanf_s：%s 之后必须补缓冲区大小 */
scanf_s("%31s %d", name, (unsigned)sizeof(name), &age);
```

> 注意：C11 附录 K 的 `scanf_s` **不接收**大小参数，所以上面这行在标准实现上会编译失败。

### C.4 在 VS 里继续写标准 C

1. 文件顶部加宏（只影响当前文件）：
   ```c
   #define _CRT_SECURE_NO_WARNINGS
   #include <stdio.h>
   ```
2. 项目 → 属性 → C/C++ → 预处理器 → 预处理器定义，添加 `_CRT_SECURE_NO_WARNINGS`
3. 项目 → 属性 → C/C++ → 常规 → SDL 检查 → 选“否”

以上只是让编译器不再报 C4996，`scanf` 本身仍不做边界检查。真正安全的写法是 `scanf("%31s", buf)`——这是标准 C，两边都认。

### C.5 为什么 PTA 上不能用 `_s` 函数

glibc 未实现 C11 附录 K，`scanf_s`、`strcpy_s`、`localtime_s` 在 PTA 上会报
`implicit declaration of function` 或链接错误。同一份代码要么全标准、要么全 MSVC 扩展，混用必有一端编不过。

**建议**：统一写标准 C，VS 顶部加 `_CRT_SECURE_NO_WARNINGS`，一份代码两边跑。

---

*本文件由 cplusplus.com 抓取 + 本地模型翻译生成，可自由修改与分发。*