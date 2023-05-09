Work in progress

# Highly specific types

Computers processor requires knowledge about datatypes, it must know every detail. Processors require floating-point numbers to be defined as either `single` (32-bit) or `double` (64-bit), while for positive integers, you can use unsigned integers: `uint8`, `uint16`, `uint32`, `uint64`. For integers with a sign, meaning it allows a negative number, are defined with `int8`, `int16`, `int32`, `int64`. This is relevant for memory usage and how efficiently the processor can solve the instruction; smaller is not always better. These names may vary from language to language, for example, they can be called `BYTE`, `WORD`, `DWORD`, and `QWORD` for unsigned integers in another language, or have multiple names for the same type in another language, simply to cater to everyone. 


# Bits and Bytes

It may be helpful to understand the terms "bit" and "byte" for those who are unfamiliar with them.

A "bit" is the smallest unit in an electronic circuit. In the memory (a general term) of a computer, data is stored in "cells" where the cell is either on or off (1 or 0), which is a bit. For RAM and CPU cache, the computer stores data as a pattern of electric signals that represent either on or off (data is only stored while the computer is on). For a storage device like an HDD or SSD, the charge of 0 or 1 is permanently stored in the cell.

A "byte" is the smallest unit the processor can work with, defined as 8 bits. When the processor retrieves a number from memory, it cannot retrieve just one bit; it must retrieve at least 8 at a time, 8, 16, 32, etc., following the formula 2ⁿ where n > 3, this is an oversimplification and depends on CPU architecture, the actual smallest amount modern CPUs can extract is actually a "cache line". When data is retrieved from RAM, it is stored in the processor's L-cache, which is a much faster memory but has way less space. L3 cache can be 64 MB, L2 can be 512 KB, while L1 can be 128 KB; L1 is the fastest. Considering cache is more relevant if you work in a truly native language (think like C, C++).

Size of numbers (can be useful reference in the future):

| Size (bytes) | Size (bits) | Size unsigned integer          | Range           |
|--------------|-------------|--------------------------------|-----------------|
| 1 byte       | 8 bits      | 0 .. 255                       | [0, 2⁸ - 1]     |
| 2 bytes      | 16 bits     | 0 .. 65,535                    | [0, 2¹⁶ - 1]    |
| 4 bytes      | 32 bits     | 0 .. 4,294,967,295             | [0, 2³² - 1]    |
| 8 bytes      | 64 bits     | 0 .. 18,446,744,073,709,551,615| [0, 2⁶⁴ – 1]    |


For integers with signs you can consider that half that range is sub-zero, other half is greater than or equal to zero, so 1 byte would allow a range from -128 to +127. While for advanced datatypes like floats, they simply loose accuracy, but can store way larger numbers at lower accuracy.

&nbsp;

# Keywords
A "keyword" is a word that is linked to an instruction in the language - keywords are thus a part of the language - integrated into the language definition itself. A keyword can in some cases have multiple meanings depending on the context.

Don't be intimidated by the vague description, we will go into more detail on several of these in later parts.

**Basic keywords:**
* **program**: Used to start the main program. `program SomeName`
* **begin**: Marks the beginning of a block of code.
* **end**: Marks the end of a block of code.
* **if, then**: Used to define conditional statements. `if` is followed by the condition to evaluate, and `then` marks the beginning of the code to be executed if the condition is true.
* **else**: Marks the beginning of the code to be executed if the condition in the preceding `if`-statement is false.
**repeat, until**: Used to create a loop that will run repeatedly until a condition is met.
* **for, to, do**: Used to create a loop that will iterate over a range of values. `for` is followed by the variable that will be used to iterate, `to` defines the range of values, and `do` marks the beginning of the code to be executed in each iteration.
* **while, do**: Used to create a loop that will run repeatedly as long as a condition is true. `while` is followed by the condition to evaluate, and `do` marks the beginning of the code to be executed in each iteration.
* **writeln**: Used to print text to the debug box in Simba.
* **break, continue**: `break` is used to exit a loop prematurely, while `continue` is used to skip to the next iteration of a loop.
* **case**: Used to define a conditional statement with multiple possible outcomes based on the value of a variable.

**Declarative keywords:** 
* **function**: Used to define a function that can be called from other parts of the program, a function returns something to the caller.
* **procedure**: Used to define a procedure that performs a specific task, can be considered a subprogram in your main program.
* **var**: Used to declare variables.
* **const**: Used to declare a constant variable, whose value cannot be changed.
* **type**: Used to define custom data types.
* **array**: Used to define an array variable that can store multiple values of the same data type. Like a list of things.
* **record**: Used to define a custom data type that can store multiple values of different data types.

&nbsp;

# Operators

A large number of the same symbols are used across different programming languages. Most of these symbols are operators, and they have an "order of precedence", which determines the order in which operations are performed. This is similar to mathematical expressions where + and - are performed after * and /, which in turn are performed after ** (exponentiation). 

_Important: Note the order in which they are listed, with the ones that are performed last being mentioned first._

These operators are evaluated before logical operators, allowing the logical operators to work with the resulting True or False values. The following comparison operators are available:
&nbsp;

### Comparison Operators

| Operator                     | Symbol | Example    |
|------------------------------|--------|------------|
| **Equal to**                 |  `=`   | `10 = 2`   |
| **Not equal to**             | `<>`   | `10 <> 2`  |
| **Less than**                | `<`    | `10 < 2`   |
| **Greater than**             | `>`    | `10 > 2`   |
| **Less than or equal to**    | `<=`   | `10 <= 2`  |
| **Greater than or equal to** | `>=`   | `10 >= 2`  |
&nbsp;

### bitwise operations

Bitwise operators modify the bit structure of a number and are less commonly used in practice. They are often used for "bit manipulation" to optimize complex mathematical expressions for a machine. The following bitwise operators are available:

| Operator         | Symbol | Example      |
|------------------|--------|--------------|
| **Bitwise AND**  | `and`  | `10 and 2`   |
| **Bitwise OR**   | `or`   | `10 or 2`    |
| **Bitwise XOR**  | `xor`  | `10 xor 2`   |
| **Shift Left**   | `shl`  | `10 shl 2`   |
| **Shift Right**  | `shr`  | `10 shr 2`   |
| **NOT/Invert**   | `not`  | `not 2`      |
&nbsp;

### logical operations

Logical operators combine two expressions to produce a logical result of either `True` or `False`. The three examples below result in `True`. We use the same operator as their binary equivalent, which may be a little confusing, but that's Pascal, not common in other languages. 
| Operator         | Symbol | Example                          |
|------------------|--------|----------------------------------|
| **Logical AND**  | `and`  | `(10 + 2 = 12) and (5 + 1 = 6)`) |
| **Logical OR**   | `or`   | `(10 + 2 = 1) or (5 + 1 = 6)`)   |
|* **Logical NOT** | `not`  | `not (10 + 2 = 1))               |

In simplified terms:

* `True and True` results in `True` (both expressions must be True)
* `True or False` results in `True` (at least one expression must be True)
* `not False` results in `True` (the expression is reversed)
&nbsp;

### Arithmetic Operators
These operators must be evaluated before comparison of the resulting values. Some operators have a higher precedence than others, so they have the highest order of precedence:

These are solved last:
| Operator         | Symbol | Example      |
|------------------|--------|--------------|
| **Addition**     | +      | `10 + 2`     |
| **Subtraction**  | -      | `10 - 2`     |

These are solved second to last:
| Operator           | Symbol       | Example                                              |
|--------------------|--------------|------------------------------------------------------|
| **Division**       | `/` or `div` | `10 / 2`, where `div` is floor division for integers |
| **Multiplication** | `*`          | `10 * 2`                                             |
| **Remainder**      | `mod`        | `10 mod 2` - Do not confuse this with modulus.       |

This has to be solved before the ones over
| Operator         | Symbol | Example  |
|------------------|--------|----------|
| **Unary Minus**  | `-`    | `-999`   |

This is solved first
| Operator           | Symbol | Example      |
|--------------------|--------|--------------|
| **Exponentiation** | `**`   | `10 ** 2`    |


To override the default order of operations, you can use parentheses `(` and `)` just like in mathematics. It may be helpful to use extra parentheses at first if you're unsure, but it may quickly clutter up the code.
&nbsp;

### Assign operators
Operators are used to assign a value to a variable. In the last example, a is already defined earlier, so we are just updating it.

| Operator         | Symbol | Example      |
|------------------|--------|--------------|
| Assign           | `:=`   | `a := 100`   |
| Add & assign     | `+=`   | `a += 100`   |
| Subtract & assign| `-=`   | `a -= 100`   |
| Multiply & assign| `*=`   | `a *= 2`     |
| Divide & assign  | `/=`   | `a /= 2`     |
| Power & assign   | `**=`  | `a **= 2`    |

These operations are combinations to shorten the code. Let's say we have a variable named `a` with an unknown value, but you want to add `100` to the variable. The obvious solution would be to write:
```pascal
a := a + 100
```

This can be shortened to:
```pascal
a += 100
```

All the "combo assign operators" or "c-operators" work in a similar fashion. For example, `-=` subtracts the sum given on the right-hand side from the variable on the left-hand side and stores the result in the variable on the left-hand side. `/=` divides the variable on the left-hand side by the sum given on the right-hand side and stores the result in the variable on the left-hand side.
