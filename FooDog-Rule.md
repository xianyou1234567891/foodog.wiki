<h1>Welcome to the FooDog Language rule!</h1>
---

<details open>
<summary><b>English Edition</b></summary>

<big>**FooDog Language v26.13 Documentation**</big>

<big>**Type System**</big>

```
object    - Root type; all data inherits from this
boolean   - Boolean value
integer   - Long integer
float     - Double-precision floating point
complex   - 128-bit complex number
unicode   - UTF-8 encoded string
nill      - Universal subtype; belongs to all types; any operation with nill returns nill
stream    - I/O stream object; built-in: out, in
operation - Single-use operation; destroyed after execution
set<T>    - Ordered homogeneous collection; terminated by nill
type      - Type metadata object; defined via declaration + initialization block
error     - Error value
time      - Millisecond-precision timestamp
path      - Filesystem path
socket    - Network socket
mem       - Raw memory buffer
window    - GUI window
event     - UI event
library   - External library reference
```

<big>**Keywords**</big>

```
if     condition:operation_block;else:operation_block
while  condition:operation_block
goto   label
break
macro  label_name = value
import(library)
from(library)import(content)
return value
```

<big>**Operators**</big>

```
A + B    Addition
A - B    Subtraction
A * B    Multiplication
A / B    Division
A % B    Modulo
- A      Unary negation
A == B   Equality
A != B   Inequality
A < B    Less than
A > B    Greater than
A <= B   Less than or equal
A >= B   Greater than or equal
A && B   Logical AND
A || B   Logical OR
!A       Logical NOT
A & B    Bitwise AND
A | B    Bitwise OR
~A       Bitwise NOT
A ^ B    Bitwise XOR
A << B   Left shift
A >> B   Right shift
A = B    Assignment
A.B      Member access
A(B)     Call
A[B]     Element access
&A       Address-of
*A       Dereference
%A       Register access
```

<big>**Type Conversion**</big>

```
target_type(value)
Example: integer("123") -> 123
```

<big>**Built-in Functions**</big>

**Stream I/O**

```
open(path, unicode mode)        stream    Open stream ("r"/"w"/"a")
close(stream)                   nill      Close stream
read(stream, integer bytes)     unicode   Read data
write(stream, unicode data)     integer   Write data; returns bytes written
seek(stream, integer offset)    nill      Move pointer
tell(stream)                    integer   Return pointer position
eof(stream)                     boolean   Check end-of-file
```

**Type System**

```
type_of(object value)           type      Return type of value
is_nill(object value)           boolean   Check if value is nill
is_uninit(object value)         boolean   Check if value is uninitialized
```

**Collections / Memory**

```
len(set/unicode/mem)            integer   Return length/size
new_set()                       set       Create empty set
append(set, object value)       nill      Append element
remove(set, integer index)      object    Remove and return element
new_mem(integer size)           mem       Allocate memory buffer
resize_mem(mem, integer new_size) mem     Resize buffer
```

**Time**

```
now()                           time      Current timestamp
sleep(time ms)                  nill      Pause execution
time(unicode time_string)       time      Parse timestamp
```

**Error Handling**

```
error(unicode message)          error     Create error object
throw(error)                    -         Throw error
try(set<operation> blocks)      set       Catch errors; returns result set
```

**Networking**

```
socket(unicode protocol, unicode address_family) socket  Create socket
connect(socket, unicode address, integer port)   nill    Connect
bind(socket, unicode address, integer port)      nill    Bind
listen(socket, integer backlog)                  nill    Listen
accept(socket)                                   socket  Accept connection
```

**Control**

```
exit(integer code)              -         Exit program
```

**UI**

```
open_window(unicode title, integer width, integer height, unicode mode) window  Create window
draw(window, unicode command, object params)   nill    Drawing instruction
poll(window)                    event     Read UI event
run_loop(set<operation> blocks) nill      Main event loop
```

**Process**

```
exec(stream)                    nill    Launch subprocess
kill(stream)                    nill      Force terminate process
```

**Special**

```
func(set<operation> blocks)     operation Compress operation block
```

<big>**Syntax**</big>

1. Declaration & Definition

```
type identifier
type identifier = value
label:
```

2. Dynamic Object

```
object identifier
This identifier can hold any value
set<T> can contain object or nested set<T>
```

Comments

```
gas comment
gas "
multiline
comment
"
```

<big>**Specifications**</big>

```
1. Strongly typed, statically typed language. File extension: .foodog. Compiler written in Python.
2. Blocks enclosed in {}, elements separated by commas.
3. Operations return nill by default if no return statement.
4. Parameter order matches declaration order; errors halt execution.
5. Only three scopes: global scope, operation-local scope and type-locam scopes.
6. Automatic GC when scope exits; all variables destroyed.
7. No main/entry function; execution starts from the first statement.
8. Failed operations return error; type conversion is also an operation.
9. break exits the immediate enclosing loop.
10. Operation parameters use internal uninitialized variables; class members use internal variables (uninitialized must be provided).
11. CLI prefix: foodog.
12. Concurrency via exec, write, read, kill.
```

<big>CLI Commands</big>

```
Command          Description
foodog build <file.foodog>     Compile to .fbc bytecode
foodog run <file.foodog>       Compile + execute
foodog exec <file.fbc>         Execute bytecode
foodog debug <file.foodog>     Debug mode
foodog version                 Show version
foodog help                    Show help
foodog init <project_name>     Initialize project
foodog install <library>       Install library
foodog doc <file.foodog>       Generate documentation
```

<big>Standard Library Roadmap</big>

```
1. collections
   HashMap, Queue, Stack, Ring Buffer, Ordered Tree Set

2. sci
   Matrix, Linear Algebra, Numerical Integration, Statistics

3. ai
   Tensor, Basic ML Inference, Dataset Utilities

4. crypto
   Hashing, Symmetric Encryption, Checksums

5. codec
   Regex, Base64, Zlib Compression, Encoding Conversion

6. image
   Image Loading, Pixel Manipulation (paired with built-in window/GUI)
```

2026.8.1

---

Discussions:[Click here to join FooDoooooooooooooooooooooooooooooooooooooooog！设计群](https://github.com/xianyou1234567891/foodog/discussions)

---

the Mascot of FooDog Language (DuoMi):
<img width="400" style="max-width: 100%; height: auto;" src="https://github.com/user-attachments/assets/24454b7c-93dc-49f2-b8d2-e474b1c0dc75" />

---