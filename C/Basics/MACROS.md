# C Macros Interview Guide

# 1. Fundamentals

## 1.1 What is a macro, and when is it expanded?

A macro is a name defined for the C preprocessor. When the preprocessor
encounters that name in a context where it is eligible for replacement,
it substitutes the replacement-token sequence. This happens before the
compiler performs normal C parsing, type checking, and code generation.

``` c
#define MAX_PORTS 64

int port_count = MAX_PORTS;
```

The compiler effectively receives:

``` c
int port_count = 64;
```

A macro itself has no C type, object storage, address, or block scope.
Its visibility is controlled by preprocessing order: from its `#define`
until an applicable `#undef` or the end of the translation unit.

**Important nuance:** Macro expansion is not simply one global
text-replacement pass. The preprocessor tokenizes input, expands
eligible macro invocations, and rescans replacement lists according to
the macro-replacement rules. A macro is not recursively expanded while
it is disabled during its own expansion.

### Interview answer

"A macro is a preprocessor definition. It is expanded before the
compiler parses the C translation unit. Since expansion is token
substitution rather than a function call, macros do not provide normal
type checking, argument evaluation guarantees, or function scope."

------------------------------------------------------------------------

## 1.2 Object-like and function-like macros

An object-like macro has no parameter list:

``` c
#define DEFAULT_MTU 1500
#define RX_RING_SIZE 1024
```

A function-like macro has a parameter list. The opening parenthesis must
immediately follow the macro name in the definition:

``` c
#define MTU_VALID(len) ((len) <= DEFAULT_MTU)
```

Whitespace between the name and `(` changes the meaning:

``` c
#define NOT_A_FUNCTION (x) ((x) + 1)
```

This defines an object-like macro named `NOT_A_FUNCTION`, whose
replacement list starts with `(x)`. It does **not** define a
function-like macro.

At a use site:

``` c
int a = MTU_VALID(1400); /* expands */
int (*p)(int) = MTU_VALID; /* the token MTU_VALID is not invoked */
```

A function-like macro is invoked only when its name is followed by `(`
as required by the preprocessing syntax.

------------------------------------------------------------------------

## 1.3 Macro vs `const` vs `enum` vs `static inline`

  ----------------------------------------------------------------------------------------------
  Property                  `#define`      `const` object `enum`         `static inline`
                                                          constant       function
  ------------------------- -------------- -------------- -------------- -----------------------
  C type checking           No             Yes            Integer        Yes
                                                          constant       

  Has an object address     No             Yes, if an     No             Function has an address
                                           object is                     
                                           defined                       

  Usable in `#if`           Yes, if        No             No             No
                            integer-like                                 
                            replacement                                  

  Usable in an integer      Often, if      Generally no   Yes            No
  constant expression       replacement is in C                          
                            suitable                                     

  Function-like argument    Can happen     Not applicable Not applicable Once per parameter
  evaluation                multiple times                               evaluation

  Can perform token         Yes            No             No             No
  pasting/stringification                                                

  Can accept a type token   Yes            No             No             Type is part of
                                                                         declaration/signature
  ----------------------------------------------------------------------------------------------

Example:

``` c
enum {
    MAX_VLAN_ID = 4094,
    MAX_LAG_MEMBERS = 16
};

static inline unsigned int min_u(unsigned int a, unsigned int b)
{
    return (a < b) ? a : b;
}

#define STRINGIFY_RAW(x) #x
#define STRINGIFY(x) STRINGIFY_RAW(x)
```

**Practical rule:**

-   Use `enum` for related integer constants when an integer constant
    expression is needed.
-   Use `static inline` for ordinary logic that should be type-checked
    and evaluate arguments once.
-   Use `const` for typed read-only objects.
-   Use macros when preprocessing itself is needed: conditional
    compilation, stringification, token pasting, call-site metadata such
    as `__LINE__`, or type-generic construction.

Do not claim that macros are inherently faster. Modern compilers inline
small functions when profitable.

------------------------------------------------------------------------

## 1.4 Stringification (`#`) and token pasting (`##`)

### Stringification

`#parameter` converts the argument's preprocessing-token spelling into a
string literal. The argument is **not macro-expanded first**.

``` c
#define STR_RAW(x) #x
#define STR(x) STR_RAW(x)

#define VERSION 7

const char *a = STR_RAW(VERSION); /* "VERSION" */
const char *b = STR(VERSION);     /* "7" */
```

Why two levels? The outer `STR` expands `VERSION` while substituting its
argument into `STR_RAW`. The inner macro then stringifies the
already-expanded token.

### Token pasting

`##` combines the tokens on its left and right into one preprocessing
token:

``` c
#define CAT_RAW(a, b) a##b
#define CAT(a, b) CAT_RAW(a, b)

#define PROTO_HANDLER(name) proto_##name##_rx

int CAT(port_, 3);             /* int port_3; */
void PROTO_HANDLER(ospf)(void); /* void proto_ospf_rx(void); */
```

The two-level `CAT` is useful when an argument must expand before being
pasted:

``` c
#define INDEX 12
int CAT(port_, INDEX); /* int port_12; */
```

A paste must form a valid preprocessing token. Otherwise the program is
ill-formed and a diagnostic is required.

**Interview trap:** Parameters adjacent to `#` or `##` are not
macro-expanded before that operation. This explains why one-level
stringification or concatenation can preserve the argument spelling
rather than its macro value.

------------------------------------------------------------------------

## 1.5 Why does `STR(VERSION)` sometimes produce `"VERSION"`?

Because direct stringification suppresses the normal argument expansion
for that parameter.

``` c
#define STR1(x) #x
#define STR2(x) STR1(x)
#define VERSION 7

STR1(VERSION) /* "VERSION" */
STR2(VERSION) /* "7" */
```

This is a common interview test of whether you understand preprocessing
order rather than memorizing syntax.

------------------------------------------------------------------------

## 1.6 Can a macro call itself recursively?

A macro is not recursively expanded in the ordinary way. During its own
replacement, the macro is disabled for expansion; a self-reference that
remains in the replacement list is not repeatedly expanded as an
infinite loop.

``` c
#define VALUE VALUE + 1

int x = VALUE;
```

The result is effectively:

``` c
int x = VALUE + 1;
```

Unless a C identifier named `VALUE` exists, compilation fails. The
preprocessor does not keep expanding it forever.

Advanced macro libraries can use deferred-expansion techniques to
simulate recursion, but that is specialized and difficult to maintain.

------------------------------------------------------------------------

## 1.7 Predefined identifiers and macros

Common standard predefined macros include:

  Name                 Meaning
  -------------------- ----------------------------------------------
  `__FILE__`           Current source file name as a string literal
  `__LINE__`           Current source line number
  `__DATE__`           Translation date string
  `__TIME__`           Translation time string
  `__STDC__`           Indicates an ISO C implementation
  `__STDC_VERSION__`   C language-version macro when defined

`__func__` is **not a macro**. It is a predefined identifier available
inside a function (standardized in C99), behaving like a function-local
static character array.

``` c
#include <stdio.h>

#define TRACE_POINT() \
    fprintf(stderr, "%s:%d: %s()\n", __FILE__, __LINE__, __func__)

static void rx_packet_handler(void)
{
    TRACE_POINT();
}
```

Compiler extensions include `__COUNTER__`, `__GNUC__`, `__attribute__`,
and many `__builtin_*` functions. Do not describe extensions as ISO C
features.

------------------------------------------------------------------------

## 1.8 Can `#if` use `sizeof` or enum constants?

No. `#if` is evaluated by the preprocessor, before C types and objects
are understood. It cannot evaluate `sizeof`, casts, or enum constants as
C expressions.

``` c
#if sizeof(void *) == 8 /* invalid: sizeof is not available here */
#endif

enum { HEADER_LEN = 20 };
#if HEADER_LEN == 20   /* HEADER_LEN is not a macro; treated as 0 */
#endif
```

Use `_Static_assert` for a compile-time C-language check:

``` c
#include <stdint.h>

struct ipv4_header_example {
    uint8_t bytes[20];
};

_Static_assert(sizeof(struct ipv4_header_example) == 20,
               "unexpected IPv4 header representation");
```

Use `#if` for configuration macros:

``` c
#define ENABLE_IPV6 1

#if ENABLE_IPV6
/* IPv6 implementation */
#endif
```

------------------------------------------------------------------------

## 1.9 What happens if a macro is redefined?

A macro may be redefined without `#undef` only when the new definition
is equivalent to the existing definition under the standard's
macro-redefinition rules. A materially different redefinition requires a
diagnostic.

``` c
#define RX_BURST 32
#define RX_BURST 32 /* equivalent redefinition */

#undef RX_BURST
#define RX_BURST 64 /* deliberate replacement */
```

In shared headers, avoid casually redefining configuration macros. Use
clear ownership and naming conventions.

------------------------------------------------------------------------

# 2. Pitfalls and safe macro writing

## 2.1 Why parenthesize every parameter and the whole expansion?

Macro substitution does not preserve the caller's intended operator
precedence. Parentheses make the replacement behave like one expression.

Bad:

``` c
#define SQUARE_BAD(x) x * x

int a = SQUARE_BAD(2 + 3);
/* expands to: 2 + 3 * 2 + 3 */
/* result: 11, not 25 */
```

Correct:

``` c
#define SQUARE(x) ((x) * (x))

int a = SQUARE(2 + 3); /* 25 */
```

Parenthesize the full replacement too:

``` c
#define DOUBLE_BAD(x) (x) * 2
int a = 10 / DOUBLE_BAD(5); /* expands to 10 / (5) * 2 = 4 */

#define DOUBLE(x) ((x) * 2)
int b = 10 / DOUBLE(5); /* expands to 10 / ((5) * 2) = 1 */
```

**Important:** Parentheses solve precedence problems, not repeated
evaluation.

------------------------------------------------------------------------

## 2.2 What is the double-evaluation problem?

A macro parameter may appear more than once in the replacement list. The
corresponding argument expression can therefore be evaluated more than
once.

``` c
#define MAX(a, b) (((a) > (b)) ? (a) : (b))

int i = 1;
int j = 2;
int m = MAX(i++, j++);
```

Expansion:

``` c
int m = (((i++) > (j++)) ? (i++) : (j++));
```

The condition increments both variables. Since `1 > 2` is false, the
final `j++` is evaluated too. The result is `m == 3`, `i == 2`,
`j == 4`.

The expression is sequenced by the conditional operator, but the
repeated side effect is still surprising and undesirable.

### Preferred solution: inline function

``` c
static inline int max_int(int a, int b)
{
    return (a > b) ? a : b;
}

/* Each argument expression is evaluated once when passed. */
int m = max_int(i++, j++);
```

### GNU C alternative: statement expression

``` c
#define GNU_MAX(a, b) ({                 \
    __typeof__(a) _a = (a);              \
    __typeof__(b) _b = (b);              \
    _a > _b ? _a : _b;                   \
})
```

This evaluates each argument once, but it is a **GNU C extension**, not
ISO C. It also needs careful temporary naming and type compatibility
consideration. For portable application code, prefer an inline function.

------------------------------------------------------------------------

## 2.3 Why use `do { ... } while (0)` for multi-statement macros?

A multi-statement macro should behave syntactically like one statement
and should be used with a trailing semicolon.

Bad:

``` c
#define RESET_STATS_BAD(s) \
    memset((s), 0, sizeof(*(s))); \
    (s)->timestamp = get_time()

if (flush)
    RESET_STATS_BAD(&stats);
else
    recover();
```

Only the first statement is controlled by the `if`; the second statement
is unconditional, and the `else` association can become invalid.

Correct:

``` c
#define RESET_STATS(s) do {                         \
    memset((s), 0, sizeof(*(s)));                   \
    (s)->timestamp = get_time();                    \
} while (0)

if (flush)
    RESET_STATS(&stats);
else
    recover();
```

The `do` body executes once. The `while (0)` makes the construct
syntactically a single statement. The caller writes the semicolon.

------------------------------------------------------------------------

## 2.4 What is the dangling-`else` problem?

A macro containing an unbraced `if` can capture an `else` belonging to
the caller.

``` c
#define LOG_BAD(msg) if (debug_enabled) puts(msg)

if (packet_error)
    LOG_BAD("bad packet");
else
    recover();
```

After expansion, the `else` can bind to the inner `if (debug_enabled)`,
not the caller's `if (packet_error)`.

Use a `do { ... } while (0)` wrapper:

``` c
#define LOG_IF_DEBUG(msg) do {                    \
    if (debug_enabled)                             \
        puts(msg);                                 \
} while (0)
```

------------------------------------------------------------------------

## 2.5 Should a macro definition end with a semicolon?

Normally, no. The call site should supply the semicolon.

Bad:

``` c
#define HANDLE_PACKET() process_packet();

if (ready)
    HANDLE_PACKET()
else
    wait_for_packet();
```

The semicolon inside the macro terminates the `if` body before `else`.

Good:

``` c
#define HANDLE_PACKET() do { process_packet(); } while (0)

if (ready)
    HANDLE_PACKET();
else
    wait_for_packet();
```

For an expression-like macro, do not append a statement semicolon:

``` c
#define IS_VALID_PORT(p) ((p) < 64)
if (IS_VALID_PORT(port))
    ...
```

------------------------------------------------------------------------

## 2.6 How can a disabled debug macro still type-check its arguments?

Sometimes a project wants debug statements compiled out while still
detecting invalid format strings and argument types.

``` c
#include <stdio.h>

#ifdef DEBUG
#define DBG(...) fprintf(stderr, __VA_ARGS__)
#else
#define DBG(...) do { if (0) fprintf(stderr, __VA_ARGS__); } while (0)
#endif
```

The `if (0)` branch is not executed, but the compiler still parses and
type-checks it. The compiler generally removes the dead code.

Trade-off: arguments are still subject to compile-time checking, but
they are not evaluated at runtime. Do not rely on this technique to
validate arbitrary expressions with unusual compile-time constraints.

A simpler fully erased macro is:

``` c
#define DBG_DISABLED(...) ((void)0)
```

That form does not type-check the arguments because they disappear from
the translation unit.

------------------------------------------------------------------------

## 2.7 What happens to commas in macro arguments?

The preprocessor separates macro arguments at commas that are not
protected by parentheses. Braces do **not** protect commas.

``` c
#define ONE_ARG(x) consume(x)

ONE_ARG((struct pair){1, 2}); /* the outer parentheses protect the comma */
```

This is problematic:

``` c
ONE_ARG((struct pair){1, 2}) /* compound literal's braces alone do not group arguments */
```

The macro invocation's argument parser sees the comma between `1` and
`2` unless the entire expression is enclosed in an additional
parenthesized group.

For a variadic macro:

``` c
#define LOG_VALUES(fmt, ...) \
    fprintf(stderr, (fmt), __VA_ARGS__)
```

The variadic part can accept multiple comma-separated arguments. Empty
variadic arguments need separate consideration; see the variadic
section.

------------------------------------------------------------------------

## 2.8 Why is hidden control flow in macros discouraged?

A macro containing `return`, `goto`, or `break` can unexpectedly change
control flow at the call site.

``` c
#define CHECK_OR_RETURN(cond) do { \
    if (!(cond))                  \
        return -1;                \
} while (0)
```

This can be an accepted project convention, but the caller must know
that the macro exits the current function. A `break` inside a macro may
break the caller's loop, not an imagined loop belonging to the macro.

For packet-processing code, explicit error paths are often easier to
review:

``` c
if (packet_len < minimum_len)
    return PARSE_TRUNCATED;
```

Use control-flow macros only when their behavior is obvious, documented,
and consistent with project conventions.

------------------------------------------------------------------------

## 2.9 What is macro hygiene?

Macro hygiene means avoiding accidental interference with identifiers
and expressions at the call site.

Problems include:

-   A temporary variable name colliding with a caller variable.
-   Evaluating a parameter multiple times.
-   Requiring undocumented caller variables.
-   Introducing surprising declarations or control flow.
-   Changing the meaning of an expression because of missing
    parentheses.

Bad:

``` c
#define UPDATE(x) do { int tmp = (x); use(tmp); } while (0)
```

If the caller has a conflicting declaration context or the macro is
nested in an unexpected way, `tmp` can be troublesome. A unique
generated name can reduce collisions, but does not make every macro
hygienic.

Prefer inline functions for normal logic.

------------------------------------------------------------------------

# 3. Utility macros you should be able to write

## 3.1 `ARRAY_SIZE`: how do you get the number of elements?

``` c
#define ARRAY_SIZE(a) (sizeof(a) / sizeof((a)[0]))

int ports[] = {1, 2, 3, 4};
size_t count = ARRAY_SIZE(ports); /* 4 */
```

`sizeof(array)` gives the size in bytes of the whole array.
`sizeof(array[0])` gives the size of one element. Their quotient is the
number of elements.

### The trap: array parameters decay to pointers

``` c
void process_ports(int ports[10])
{
    size_t n = ARRAY_SIZE(ports); /* WRONG: ports is a pointer here */
}
```

In a function parameter declaration, `int ports[10]` is adjusted to
`int *ports`. `sizeof(ports)` is therefore the size of a pointer, not
the original array.

Pass the count explicitly:

``` c
void process_ports(const int *ports, size_t count)
{
    for (size_t i = 0; i < count; ++i)
        process_one_port(ports[i]);
}
```

Some compilers and projects provide compile-time diagnostics for passing
a pointer to `ARRAY_SIZE`; these are compiler-specific techniques, not a
portable property of the simple macro.

------------------------------------------------------------------------

## 3.2 What is `offsetof`?

`offsetof(type, member)` returns the byte offset of a structure member
from the beginning of the structure. It is provided by `<stddef.h>`.

``` c
#include <stddef.h>
#include <stdint.h>

struct ethernet_header {
    uint8_t  dst[6];
    uint8_t  src[6];
    uint16_t ether_type;
};

size_t type_offset = offsetof(struct ethernet_header, ether_type); /* commonly 12 */
```

It is useful for layout inspection, serialization code, and checking
whether a packet buffer contains enough bytes to reach a field.

Do **not** hand-write the traditional null-pointer-member-address
expression as though it were portable ISO C:

``` c
#define MY_OFFSETOF(type, member) \
    ((size_t)&(((type *)0)->member))
```

That expression has portability and language-lawyer concerns. Use the
standard `offsetof` macro.

------------------------------------------------------------------------

## 3.3 What is `container_of`, and where is it used?

`container_of` recovers a pointer to an enclosing structure when given a
pointer to one of its members. It is widely used by intrusive linked
lists and kernel-style data structures.

``` c
#include <stddef.h>
#include <stdint.h>

struct list_node {
    struct list_node *next;
    struct list_node *prev;
};

struct route_entry {
    uint32_t prefix;
    uint8_t  prefix_len;
    struct list_node link;
};

#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))

void handle_route_node(struct list_node *node)
{
    struct route_entry *route =
        container_of(node, struct route_entry, link);

    /* route->prefix and route->prefix_len are now accessible */
}
```

### Intuition

1.  The member is embedded inside the larger object.
2.  `offsetof(type, member)` tells us how far that member is from the
    object's start.
3.  Subtracting that offset from the member address gives the enclosing
    object's address.

### Networking use cases

-   Route entries embedding list links.
-   Neighbor entries embedded in hash buckets.
-   Session or flow entries embedded in timer-wheel nodes.
-   Interface objects embedded in management lists.

### Caveats

-   `ptr` must really point to the specified member of a live object.
-   The type and member must match.
-   The simple macro does not provide strong compile-time type checking.
-   Linux's implementation uses GNU C features such as `typeof` and
    compile-time type checks; do not present that implementation as
    portable ISO C.

------------------------------------------------------------------------

## 3.4 `MIN`, `MAX`, and `CLAMP`

A basic expression macro is:

``` c
#define MIN(a, b) ((a) < (b) ? (a) : (b))
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define CLAMP(v, lo, hi) MIN(MAX((v), (lo)), (hi))
```

These parenthesize arguments and results, but may evaluate an argument
more than once.

``` c
int result = MAX(i++, j); /* unsafe if i++ is evaluated more than once */
```

For ordinary C code, use type-specific inline functions:

``` c
static inline unsigned int
max_u32(unsigned int a, unsigned int b)
{
    return a > b ? a : b;
}

static inline unsigned int
clamp_u32(unsigned int value, unsigned int low, unsigned int high)
{
    return value < low ? low : (value > high ? high : value);
}
```

Define and document the behavior when `low > high`; do not leave that
contract ambiguous.

------------------------------------------------------------------------

## 3.5 Alignment macros: `ALIGN_UP`, `ALIGN_DOWN`, `IS_ALIGNED`

For a positive power-of-two alignment `a`, the common bit-mask formulas
are:

``` c
#define ALIGN_DOWN(x, a) ((x) & ~((a) - 1))
#define ALIGN_UP(x, a)   (((x) + ((a) - 1)) & ~((a) - 1))
#define IS_ALIGNED(x, a) (((x) & ((a) - 1)) == 0)
```

Example with 64-byte cache-line alignment:

``` c
size_t bytes = 70;

size_t down = ALIGN_DOWN(bytes, 64); /* 64 */
size_t up   = ALIGN_UP(bytes, 64);   /* 128 */
```

### Why does the formula work?

A power-of-two alignment has a binary representation with one set bit.
Subtracting one produces low-order one bits. Clearing those low bits
rounds down; adding `a - 1` before clearing rounds up.

### Preconditions and hazards

-   `a` must be nonzero and a power of two.
-   `ALIGN_UP` can overflow when `x + a - 1` exceeds the type's maximum.
-   The types of `x` and `a` matter. Integer promotions and complement
    operations can create an unexpectedly narrow mask.
-   Evaluate side-effecting arguments only once; these simple macros do
    not guarantee that.

A reusable power-of-two test:

``` c
#define IS_POWER_OF_2(n) \
    ((n) != 0 && (((n) & ((n) - 1)) == 0))
```

This also evaluates `n` more than once. Use a function if `n` can have
side effects.

------------------------------------------------------------------------

## 3.6 `DIV_ROUND_UP`, `SWAP`, and `UNUSED`

### Division rounded up

``` c
#define DIV_ROUND_UP(n, d) (((n) + (d) - 1) / (d))
```

For positive integers and nonzero divisor:

``` c
size_t bytes = 1501;
size_t words = DIV_ROUND_UP(bytes, 4); /* 376 */
```

This formula can overflow in `n + d - 1`, and it assumes a nonzero
divisor. A safer unsigned formulation is often:

``` c
static inline size_t div_round_up_size(size_t n, size_t d)
{
    return n / d + (n % d != 0);
}
```

The function still needs a defined policy for `d == 0`.

### Swap

GNU C version:

``` c
#define GNU_SWAP(a, b) do {          \
    __typeof__(a) tmp_ = (a);        \
    (a) = (b);                       \
    (b) = tmp_;                      \
} while (0)
```

This is not ISO C because `__typeof__` is an extension. It also requires
assignable, compatible operands.

Portable type-specific function:

``` c
static inline void swap_u32(uint32_t *a, uint32_t *b)
{
    uint32_t tmp = *a;
    *a = *b;
    *b = tmp;
}
```

### Marking a parameter as intentionally unused

``` c
#define UNUSED(x) ((void)(x))

static void callback(int event, void *context)
{
    UNUSED(context);
    handle_event(event);
}
```

This is a conventional expression that tells the compiler the parameter
is intentionally referenced. Some compilers also provide unused
attributes.

------------------------------------------------------------------------

## 3.7 Why is XOR swap usually a bad idea?

``` c
a ^= b;
b ^= a;
a ^= b;
```

It fails if `a` and `b` alias the same object: the value becomes zero.
It is also less readable and offers no reliable performance advantage
over a temporary variable. Use a temporary variable or a typed helper
function.

------------------------------------------------------------------------

# 4. Bit manipulation and byte-order macros

## 4.1 Set, clear, toggle, and test a bit

For an unsigned register or bit field:

``` c
#define BIT_U32(n)       (UINT32_C(1) << (n))
#define SET_BIT(x, n)    ((x) |= BIT_U32(n))
#define CLEAR_BIT(x, n)  ((x) &= ~BIT_U32(n))
#define TOGGLE_BIT(x, n) ((x) ^= BIT_U32(n))
#define TEST_BIT(x, n)   (((x) & BIT_U32(n)) != 0)
```

Example:

``` c
uint32_t flags = 0;

SET_BIT(flags, 3);       /* set bit 3 */
if (TEST_BIT(flags, 3))  /* true */
    puts("enabled");

CLEAR_BIT(flags, 3);     /* clear bit 3 */
TOGGLE_BIT(flags, 1);    /* invert bit 1 */
```

### Why unsigned constants matter

A signed `1 << 31` can invoke undefined behavior on a 32-bit `int`
because the result is not representable as a positive signed `int`. Use
an unsigned constant of a sufficient width.

### Preconditions

-   `n` must be less than the width of the left operand.
-   `x` should be an unsigned integer type for register masks.
-   The update macros evaluate `x` as an lvalue and may evaluate it more
    than once. Do not pass an expression such as `array[i++]`.

For a 64-bit mask:

``` c
#define BIT_U64(n) (UINT64_C(1) << (n))
```

------------------------------------------------------------------------

## 4.2 Generate a mask for bits `h` down to `l`

A bit-range mask has ones in the inclusive range `[h:l]`.

For example, bits `[7:4]`:

``` text
1111 0000 = 0xF0
```

A common Linux-style `GENMASK` implementation depends on machine-word
width and compiler conventions. A simple 32-bit helper can be clearer:

``` c
#include <stdint.h>

static inline uint32_t genmask32(unsigned int high, unsigned int low)
{
    if (high >= 32 || low > high)
        return 0; /* chosen error policy; another API may assert */

    unsigned int width = high - low + 1;

    if (width == 32)
        return UINT32_MAX;

    return ((UINT32_C(1) << width) - 1) << low;
}
```

The special case for width 32 avoids shifting a 32-bit value by 32.

Example:

``` c
uint32_t mask = genmask32(7, 4); /* 0x000000F0 */
```

------------------------------------------------------------------------

## 4.3 Extract and prepare a field

Suppose a 32-bit hardware register contains:

``` text
bits 7:4 = queue ID
bits 3:0 = traffic class
```

For a contiguous, nonzero mask:

``` c
#define FIELD_GET(mask, reg) \
    (((reg) & (mask)) >> __builtin_ctz(mask))

#define FIELD_PREP(mask, value) \
    (((value) << __builtin_ctz(mask)) & (mask))
```

These use the GCC/Clang builtin `__builtin_ctz`, which is undefined for
a zero argument. They also assume a suitable integer type and a
contiguous mask.

A portable, explicit example for a known field is often easier to audit:

``` c
#define QUEUE_ID_MASK  UINT32_C(0x000000F0)
#define QUEUE_ID_SHIFT 4

uint32_t queue_id = (reg & QUEUE_ID_MASK) >> QUEUE_ID_SHIFT;
uint32_t new_reg = (reg & ~QUEUE_ID_MASK) |
                   ((new_queue_id << QUEUE_ID_SHIFT) & QUEUE_ID_MASK);
```

For hardware register programming, verify the register width, reserved
bits, access semantics, and required ordering from the device
documentation.

------------------------------------------------------------------------

## 4.4 Build and apply an IPv4 prefix mask

For an IPv4 prefix length `plen` in the range 0 through 32:

``` c
#include <stdint.h>

static inline uint32_t ipv4_prefix_mask(unsigned int plen)
{
    if (plen == 0)
        return 0;

    if (plen >= 32)
        return UINT32_MAX;

    return UINT32_MAX << (32 - plen);
}
```

Example:

``` c
uint32_t mask = ipv4_prefix_mask(24); /* 0xFFFFFF00 */
```

A `/0` route matches every IPv4 address, so its mask is zero. The
explicit `/0` case avoids shifting by 32.

Prefix comparison:

``` c
static inline int ipv4_in_prefix(uint32_t ip,
                                 uint32_t network,
                                 unsigned int plen)
{
    uint32_t mask = ipv4_prefix_mask(plen);
    return (ip & mask) == (network & mask);
}
```

**Byte-order contract:** This example expects `ip` and `network` to be
represented as host-order 32-bit values. If values are loaded from
packet headers, convert them with `ntohl()` before applying this
arithmetic, or define a consistent network-order-aware implementation.

------------------------------------------------------------------------

## 4.5 `htons`, `htonl`, `ntohs`, and `ntohl`

Network byte order is big-endian. These functions convert between host
byte order and network byte order:

  Function   Meaning
  ---------- -------------------------
  `htons`    Host to network, 16-bit
  `htonl`    Host to network, 32-bit
  `ntohs`    Network to host, 16-bit
  `ntohl`    Network to host, 32-bit

They are declared by the platform networking headers, commonly
`<arpa/inet.h>` on POSIX systems.

Example:

``` c
#include <arpa/inet.h>
#include <stdint.h>

uint16_t host_port = 4789;
uint16_t wire_port = htons(host_port);

/* Later, after reading the field from a packet: */
uint16_t parsed_port = ntohs(wire_port);
```

On a little-endian host, conversion changes the byte representation. On
a big-endian host, it is normally a no-op.

For example, the 16-bit numeric value `0x1234` is represented in memory
as:

-   Big-endian: `12 34`
-   Little-endian: `34 12`

The conversion functions are important because packet fields are defined
in network byte order, while normal host arithmetic expects host-order
values.

------------------------------------------------------------------------

## 4.6 Byte-swap macros and endianness checks

A 16-bit byte swap:

``` c
#define BSWAP16(x) ((uint16_t)( \
    ((((uint16_t)(x)) & UINT16_C(0x00FF)) << 8) | \
    ((((uint16_t)(x)) & UINT16_C(0xFF00)) >> 8)))
```

For production code, prefer compiler built-ins when available:

``` c
uint16_t swapped = __builtin_bswap16(value); /* GCC/Clang extension */
```

A macro may evaluate its argument more than once unless carefully
written. Do not call `BSWAP16(i++)`.

Compiler-specific compile-time endianness macros can be used when
supported:

``` c
#if defined(__BYTE_ORDER__) && \
    (__BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__)
    /* compiler reports little-endian target */
#elif defined(__BYTE_ORDER__) && \
      (__BYTE_ORDER__ == __ORDER_BIG_ENDIAN__)
    /* compiler reports big-endian target */
#else
    /* unknown or unsupported compiler configuration */
#endif
```

Do not silently assume that every compiler defines these macros.

### Runtime endianness inspection

``` c
#include <stdint.h>

uint16_t value = 1;
int is_little_endian = (*(const uint8_t *)&value == 1);
```

This inspects the first byte of the object's representation. It is a
runtime test, not a replacement for protocol byte-order conversion.

------------------------------------------------------------------------

## 4.7 What do `__be16` and `__be32` mean?

Linux code uses annotations such as `__be16` and `__be32` to communicate
that a value is stored in big-endian (network) byte order. In Linux,
Sparse can use these annotations to identify incorrect mixing of
host-order and network-order values.

Conceptual example:

``` c
/* Conceptual Linux-style types; exact definitions come from kernel headers. */
__be16 wire_port;
u16 host_port = ntohs(wire_port);
```

The key idea is to make byte-order boundaries visible in code review and
static analysis.

**Interview follow-up:** To compare a packet port against a configured
host-order port, either convert the packet field to host order and
compare host-order values, or convert the configured value to network
order and compare in network order. Be consistent.

------------------------------------------------------------------------

## 4.8 Extract TCP flags and check for SYN-only

TCP flags are bit fields. A check for SYN set and FIN/RST/ACK clear can
be written:

``` c
#define TCP_FIN 0x01
#define TCP_SYN 0x02
#define TCP_RST 0x04
#define TCP_ACK 0x10

#define TCP_SYN_ONLY(flags) \
    (((flags) & (TCP_FIN | TCP_SYN | TCP_RST | TCP_ACK)) == TCP_SYN)
```

This checks only the four named flags. It does **not** reject other TCP
flag bits such as PSH, URG, ECE, or CWR. If the requirement is truly
"SYN is the only flag bit set," compare against the complete flag mask
for the header format being parsed:

``` c
#define TCP_FLAGS_MASK 0x3F /* classic six low-order flags only */
#define TCP_SYN_IS_ONLY_CLASSIC(flags) \
    (((flags) & TCP_FLAGS_MASK) == TCP_SYN)
```

For modern TCP headers, account for NS and the data-offset/reserved
layout as specified by the relevant protocol definition. State exactly
which flag set your check covers.

------------------------------------------------------------------------

## 4.9 Count set bits and find the first set bit

GCC and Clang provide built-ins:

``` c
unsigned int count = __builtin_popcount(value);
unsigned int first = __builtin_ctz(value);
unsigned int leading = __builtin_clz(value);
```

-   `popcount`: number of one bits.
-   `ctz`: number of trailing zero bits.
-   `clz`: number of leading zero bits.

**Critical:** `__builtin_ctz(0)` and `__builtin_clz(0)` have undefined
behavior. Guard zero:

``` c
if (value != 0) {
    unsigned int first_set_bit = (unsigned int)__builtin_ctz(value);
    /* use first_set_bit */
}
```

Use the builtin whose argument width matches the intended operation
(`popcount`, `popcountl`, `popcountll`, etc., as supported by the
compiler).

------------------------------------------------------------------------

# 5. Protocol and data-plane macros

## 5.1 Can you safely overlay a C structure on packet bytes?

A common pattern is to define a structure corresponding to a wire
header. However, simply casting an arbitrary byte pointer to a structure
pointer is not automatically safe.

Potential problems:

-   The buffer may be shorter than the header.
-   The pointer may not satisfy the structure's alignment.
-   The compiler may insert padding.
-   The structure's integer fields are in network byte order.
-   Accessing an object through an incompatible lvalue can raise
    effective-type/aliasing concerns.
-   Packed structures and attributes are compiler-specific.

Example layout declaration:

``` c
#include <stdint.h>

#if defined(__GNUC__) || defined(__clang__)
#define PACKED __attribute__((packed))
#else
#define PACKED /* no portable packed-structure equivalent */
#endif

struct ipv4_wire_header {
    uint8_t  version_ihl;
    uint8_t  tos;
    uint16_t total_length; /* network byte order */
    uint16_t identification;
    uint16_t fragment_offset;
    uint8_t  ttl;
    uint8_t  protocol;
    uint16_t checksum;
    uint32_t source_address;
    uint32_t destination_address;
} PACKED;

_Static_assert(sizeof(struct ipv4_wire_header) == 20,
               "IPv4 base header must be 20 bytes");
```

The `PACKED` attribute is a compiler extension. A packed structure can
result in unaligned member accesses. Some CPUs tolerate them; others may
trap or require slower generated code.

### Safer parsing pattern

For portable parsing, validate the available length and copy fields into
aligned local objects:

``` c
#include <arpa/inet.h>
#include <stdint.h>
#include <string.h>

enum parse_status {
    PARSE_OK = 0,
    PARSE_TRUNCATED,
    PARSE_BAD_IHL
};

static enum parse_status
parse_ipv4_base(const uint8_t *buf, size_t len,
                uint16_t *total_len_host,
                uint8_t *protocol)
{
    if (buf == NULL || total_len_host == NULL || protocol == NULL)
        return PARSE_TRUNCATED;

    if (len < 20)
        return PARSE_TRUNCATED;

    uint8_t version = buf[0] >> 4;
    uint8_t ihl_words = buf[0] & 0x0F;

    if (version != 4 || ihl_words < 5)
        return PARSE_BAD_IHL;

    size_t header_len = (size_t)ihl_words * 4;
    if (len < header_len)
        return PARSE_TRUNCATED;

    uint16_t wire_total_len;
    memcpy(&wire_total_len, buf + 2, sizeof(wire_total_len));

    *total_len_host = ntohs(wire_total_len);
    *protocol = buf[9];

    return PARSE_OK;
}
```

This example parses only selected fields. A complete parser must also
validate that the IPv4 total length is consistent with the available
packet length and apply the application's fragmentation and checksum
policies.

### Bit-fields for wire protocols?

Avoid relying on C bit-field ordering for portable wire formats.
Bit-field allocation order, storage unit, and alignment are
implementation-defined. Use masks and shifts when the wire
representation must be portable.

------------------------------------------------------------------------

## 5.2 What are `likely` and `unlikely`?

GCC/Clang provide `__builtin_expect` as a branch-prediction hint:

``` c
#define likely(x)   __builtin_expect(!!(x), 1)
#define unlikely(x) __builtin_expect(!!(x), 0)
```

Example in a packet receive path:

``` c
if (unlikely(packet_len < IPV4_MIN_HEADER_LEN)) {
    drop_packet(pkt);
    continue;
}

/* common packet path */
process_ipv4_packet(pkt);
```

`!!(x)` converts any nonzero expression to exactly `1`, matching the
expected-value argument.

These are hints, not correctness mechanisms. Incorrect hints can hurt
code layout or performance. Measure before adding them. C itself does
not standardize `__builtin_expect`; C++20 has `[[likely]]` and
`[[unlikely]]` attributes, but those are C++ features.

------------------------------------------------------------------------

## 5.3 Why align data to a cache line?

A cache line is the unit in which a CPU cache commonly transfers and
tracks data. If two threads frequently update different variables that
happen to occupy the same cache line, cache-coherence traffic can occur.
This is called **false sharing**.

Example (compiler-specific alignment):

``` c
#include <stdint.h>

#define CACHE_LINE_SIZE 64
#define CACHE_ALIGNED __attribute__((aligned(CACHE_LINE_SIZE)))

struct per_core_stats {
    uint64_t rx_packets;
    uint64_t tx_packets;
    uint64_t drops;
} CACHE_ALIGNED;
```

This aligns the structure's start, but does not automatically prove that
every member or every array element has the intended separation. For
per-core counters, design the containing array and object stride
deliberately, and verify the target's cache-line size.

Do not assume every architecture uses a 64-byte cache line.

------------------------------------------------------------------------

## 5.4 What does a prefetch macro do?

A prefetch asks the processor to bring memory into cache before the
program needs it. GCC/Clang provide `__builtin_prefetch`.

``` c
#define PREFETCH_READ(p) __builtin_prefetch((p), 0, 3)
```

-   `0`: read access.
-   `3`: high temporal-locality hint in GCC's builtin convention.

Conceptual burst-processing example:

``` c
for (size_t i = 0; i < count; ++i) {
    if (i + 1 < count)
        PREFETCH_READ(packet_data[i + 1]);

    process_packet(packet_data[i]);
}
```

Prefetching can help hide memory latency when access patterns are
predictable. It can also waste bandwidth or pollute caches. It is
target- and workload-dependent; benchmark the actual packet path.

------------------------------------------------------------------------

## 5.5 Print a MAC address and an IPv4 address

A format macro and a corresponding argument macro can keep call sites
readable:

``` c
#include <stdint.h>
#include <stdio.h>
#include <arpa/inet.h>

#define MAC_FMT "%02x:%02x:%02x:%02x:%02x:%02x"
#define MAC_ARGS(m) \
    (unsigned int)(m)[0], (unsigned int)(m)[1], \
    (unsigned int)(m)[2], (unsigned int)(m)[3], \
    (unsigned int)(m)[4], (unsigned int)(m)[5]

#define IPV4_FMT "%u.%u.%u.%u"
#define IPV4_ARGS_HOST(ip) \
    (unsigned int)(((ip) >> 24) & 0xFFu), \
    (unsigned int)(((ip) >> 16) & 0xFFu), \
    (unsigned int)(((ip) >> 8) & 0xFFu), \
    (unsigned int)((ip) & 0xFFu)

void print_packet(const uint8_t src_mac[6], uint32_t src_ip_network)
{
    uint32_t src_ip_host = ntohl(src_ip_network);

    printf("src MAC " MAC_FMT " src IP " IPV4_FMT "\n",
           MAC_ARGS(src_mac), IPV4_ARGS_HOST(src_ip_host));
}
```

Adjacent string literals are concatenated by the compiler, so
`"src MAC " MAC_FMT` becomes one format string.

The IPv4 argument macro above expects a host-order numeric IPv4 value.
Do not pass a network-order field without converting it first. The MAC
argument macro assumes a valid pointer to at least six bytes.

For fixed-width integer formatting, use `<inttypes.h>` format macros
such as `PRIu64` rather than assuming `uint64_t` is always
`unsigned long`.

------------------------------------------------------------------------

## 5.6 Intrusive lists and queue macros

An intrusive data structure stores its linkage node inside the object
being linked.

``` c
struct route {
    uint32_t prefix;
    uint8_t prefix_len;
    struct list_node link;
};
```

Benefits:

-   No separate list-node allocation is needed.
-   Given the link node, `container_of` can recover the route.
-   Insertion and removal are O(1) when the relevant node/position is
    known.

Costs and risks:

-   An object can be linked into a given list only according to the
    linkage members it contains.
-   Lifetime management is the caller's responsibility.
-   Concurrent access requires synchronization or a documented lock-free
    algorithm.
-   Removing an object while iterating requires saving the next pointer
    before unlinking.

BSD systems commonly provide `<sys/queue.h>` macros such as `TAILQ_*`.
Linux kernel code commonly uses `struct list_head` and
`list_for_each_entry` families. These APIs are not interchangeable.

Illustrative BSD-style example (requires the platform's
`<sys/queue.h>`):

``` c
#include <sys/queue.h>
#include <stdint.h>

struct route {
    uint32_t prefix;
    TAILQ_ENTRY(route) link;
};

TAILQ_HEAD(route_queue, route);

struct route_queue routes;
TAILQ_INIT(&routes);

/* TAILQ_INSERT_TAIL(&routes, route_ptr, link); */
/* TAILQ_FOREACH(route_ptr, &routes, link) { ... } */
```

For safe deletion during iteration, use the API's safe iteration form
where available, or explicitly cache the next element before removing
the current one.

------------------------------------------------------------------------

## 5.7 Why use power-of-two ring sizes?

For a ring whose size is a power of two, wraparound can be computed
using a mask:

``` c
#define RING_SIZE 1024u
#define RING_MASK (RING_SIZE - 1u)

_Static_assert((RING_SIZE != 0u) &&
               ((RING_SIZE & (RING_SIZE - 1u)) == 0u),
               "RING_SIZE must be a power of two");

size_t next = (head + 1u) & RING_MASK;
```

For a power-of-two size, the low bits represent the index, so masking
performs modulo `RING_SIZE`.

This is valid only when the ring's indexing design and capacity
convention match the formula. Some rings reserve one slot to distinguish
full from empty; others use monotonically increasing producer/consumer
counters. A mask does not by itself make a ring thread-safe.

------------------------------------------------------------------------

## 5.8 Per-core and burst constants (DPDK-style systems)

High-performance packet frameworks often process packets in bursts
rather than one at a time. A compile-time burst constant can size arrays
and guide loop optimization.

``` c
#define RX_BURST_SIZE 32u

struct packet *pkts[RX_BURST_SIZE];

unsigned int received = receive_burst(port, queue,
                                      pkts, RX_BURST_SIZE);

for (unsigned int i = 0; i < received; ++i)
    process_packet(pkts[i]);
```

The returned count may be smaller than the requested burst size,
including zero. Always process only the number actually received.

A value such as 32 is an example, not a universal DPDK requirement.
Choose burst size based on the framework, device, cache behavior,
latency target, and benchmark results.

------------------------------------------------------------------------

## 5.9 `offsetof` and `sizeof` in packet parsing

Before accessing a field, verify that the packet contains enough bytes
to reach and fully contain it.

For a fixed-size header:

``` c
#define HAS_FULL_HEADER(len, type) ((len) >= sizeof(type))
```

For an individual field, the required length is:

``` c
#define FIELD_END(type, member) \
    (offsetof(type, member) + sizeof(((type *)0)->member))
```

Example:

``` c
if (packet_len < FIELD_END(struct ipv4_wire_header, source_address))
    return PARSE_TRUNCATED;
```

This is only a layout calculation. It does not prove that the pointer is
aligned, that the packet's version/IHL is valid, or that the full
variable-length header is present.

A robust parser should use explicit length checks before every access,
account for variable-length fields, and avoid integer overflow when
calculating offsets.

------------------------------------------------------------------------

# 6. Conditional compilation, include guards, and variadic macros

## 6.1 How do include guards work?

An include guard prevents the body of a header from being processed more
than once in a translation unit.

``` c
#ifndef PROJECT_NET_IPV4_H
#define PROJECT_NET_IPV4_H

#include <stdint.h>

struct ipv4_metadata {
    uint32_t source;
    uint32_t destination;
};

#endif /* PROJECT_NET_IPV4_H */
```

On the first inclusion, the macro is not defined, so the body is
processed and the guard is defined. On later inclusions, the body is
skipped.

Guard names should be unique across the project.

`#pragma once` is supported by major compilers but is not part of ISO C.
Include guards are the portable conventional approach.

------------------------------------------------------------------------

## 6.2 `#ifdef X` vs `#if X` vs `#if defined(X)`

`#ifdef X` asks whether `X` is defined. It does not care whether its
replacement value is zero.

``` c
#define FEATURE_IPV6 0

#ifdef FEATURE_IPV6
    /* this block IS included */
#endif
```

`#if FEATURE_IPV6` tests the macro's integer value:

``` c
#if FEATURE_IPV6
    /* this block is not included when FEATURE_IPV6 is 0 */
#endif
```

`defined` can be combined with other preprocessor conditions:

``` c
#if defined(BCM_DNX_SUPPORT) && defined(ENABLE_L3)
    /* both macros must be defined */
#endif
```

A clear feature-configuration pattern is:

``` c
#ifndef ENABLE_IPV6
#define ENABLE_IPV6 1
#endif

#if ENABLE_IPV6
/* IPv6 implementation */
#endif
```

Be explicit about whether a feature macro means "defined" or "defined
and nonzero."

------------------------------------------------------------------------

## 6.3 Why does `assert` disappear in release builds?

The standard `assert` macro is controlled by `NDEBUG`. When `NDEBUG` is
defined before including `<assert.h>`, `assert(expression)` does not
evaluate the expression.

``` c
#include <assert.h>

assert(packet != NULL);
```

This is a correctness trap:

``` c
assert(send_packet(pkt) == 0); /* WRONG: send_packet may not run in release */
```

Never put required side effects inside `assert`. Call the function
separately, then assert or handle the result:

``` c
int rc = send_packet(pkt);
assert(rc == 0);

if (rc != 0)
    return rc;
```

Assertions are for detecting programmer assumptions/invariants, not for
validating untrusted packet input.

------------------------------------------------------------------------

## 6.4 Leveled logging using `__FILE__`, `__LINE__`, and `__func__`

A logging macro can attach source context at the call site:

``` c
#include <stdio.h>

enum {
    LOG_LEVEL_ERROR = 0,
    LOG_LEVEL_WARN  = 1,
    LOG_LEVEL_INFO  = 2,
    LOG_LEVEL_DEBUG = 3
};

extern int g_log_level;

#define LOG(level, ...) do {                                      \
    if ((level) <= g_log_level) {                                 \
        fprintf(stderr, "%s:%d %s(): ",                            \
                __FILE__, __LINE__, __func__);                    \
        fprintf(stderr, __VA_ARGS__);                             \
        fputc('\n', stderr);                                      \
    }                                                             \
} while (0)
```

Usage:

``` c
LOG(LOG_LEVEL_WARN, "invalid packet on port %u", port);
LOG(LOG_LEVEL_INFO, "neighbor adjacency is up");
```

Putting the format and its arguments together in `__VA_ARGS__` avoids
the common empty-tail comma problem.

Logging from a high-rate packet path can be expensive. Rate-limit or
sample logs where appropriate, and avoid logging every packet in a
production fast path.

------------------------------------------------------------------------

## 6.5 What if a variadic macro receives no extra arguments?

This form can leave a trailing comma:

``` c
#define LOG_BAD(fmt, ...) fprintf(stderr, fmt, __VA_ARGS__)

LOG_BAD("adjacency up");
```

The expansion may contain:

``` c
fprintf(stderr, "adjacency up", );
```

which is invalid.

### Portable C99/C11 pattern

Make the entire argument list variadic:

``` c
#define LOG_MSG(...) do { \
    fprintf(stderr, __VA_ARGS__); \
} while (0)

LOG_MSG("adjacency up\n");
LOG_MSG("port %u down\n", port);
```

### GNU extension

``` c
#define LOG_GNU(fmt, ...) \
    fprintf(stderr, fmt, ##__VA_ARGS__)
```

GNU CPP supports the comma-swallowing `, ##__VA_ARGS__` extension.

### C23

C23 standardizes `__VA_OPT__`, which conditionally emits tokens when the
variadic argument contains tokens:

``` c
/* C23 example */
#define LOG_C23(fmt, ...) \
    fprintf(stderr, fmt __VA_OPT__(,) __VA_ARGS__)
```

Do not claim `__VA_OPT__` is available in every C11 compiler mode.

------------------------------------------------------------------------

## 6.6 Count arguments in a variadic macro

A common fixed-maximum technique appends a sequence of candidate counts
and selects the slot corresponding to the number of supplied arguments.

``` c
#define NARGS_IMPL(_1, _2, _3, _4, _5, N, ...) N

#define NARGS(...) \
    NARGS_IMPL(__VA_ARGS__, 5, 4, 3, 2, 1, 0)
```

Example:

``` c
int n = NARGS(alpha, beta, gamma); /* 3 */
```

This is a limited preprocessor trick, not a general reflection facility.
Empty argument lists have portability and interpretation complications,
and this simple form should not be advertised as a robust, fully
portable `NARGS()` implementation for every compiler and language mode.

------------------------------------------------------------------------

## 6.7 Compile out logging by build level

``` c
#define LOG_BUILD_LEVEL 2
#define LOG_LEVEL_DEBUG 3

#if LOG_BUILD_LEVEL >= LOG_LEVEL_DEBUG
#define DLOG(...) LOG(LOG_LEVEL_DEBUG, __VA_ARGS__)
#else
#define DLOG(...) ((void)0)
#endif
```

When debug logging is disabled, the invocation is removed during
preprocessing. Therefore its arguments are not evaluated and generally
are not type-checked.

If compile-time validation of disabled log arguments is required, use a
deliberate type-checking strategy such as an unreachable branch, and
verify the behavior with the project's compiler.

------------------------------------------------------------------------

## 6.8 `#error`, `#warning`, `#pragma`, and `_Pragma`

### `#error`

Stops translation with a diagnostic:

``` c
#if !defined(PLATFORM_DNX) && !defined(PLATFORM_XGS)
#error "Unsupported ASIC platform"
#endif
```

### `#warning`

A widely supported compiler directive that emits a warning, but
historically not part of older ISO C standards. C23 standardizes
`#warning`.

### `#pragma`

A directive whose meaning is implementation-defined:

``` c
#pragma pack(push, 1)
/* implementation-specific layout controls */
#pragma pack(pop)
```

### `_Pragma`

The `_Pragma` operator is useful inside macro expansions, unlike a
`#pragma` directive:

``` c
#define DO_PRAGMA(x) _Pragma(#x)

/* Compiler-specific example:
 * DO_PRAGMA(GCC diagnostic push)
 */
```

Use compiler-specific pragmas only with clear guards and documentation.

------------------------------------------------------------------------

## 6.9 How do you inspect macro expansion?

Useful GCC commands:

``` sh
# Preprocess a source file and print the expanded translation unit.
gcc -E file.c

# Keep intermediate files, including the preprocessed .i file.
gcc -save-temps -c file.c

# List predefined macros for the selected compiler configuration.
gcc -dM -E - < /dev/null
```

For macro debugging in GDB, compile with macro debug information where
supported:

``` sh
gcc -g3 -O0 file.c -o app
```

Then use GDB's macro inspection commands, such as `macro expand`, where
supported by the debug information and compiler.

When a macro behaves unexpectedly, inspect the preprocessed output
instead of guessing.

------------------------------------------------------------------------

# 7. Advanced macro techniques

## 7.1 What is an X-macro?

An X-macro keeps a list of related items in one place and expands that
list in different contexts. This prevents an enum, string table, and
dispatch table from drifting out of sync.

Example: BGP-like state names for illustration.

``` c
#define BGP_STATE_LIST(X) \
    X(IDLE)                \
    X(CONNECT)             \
    X(ACTIVE)              \
    X(OPENSENT)            \
    X(OPENCONFIRM)         \
    X(ESTABLISHED)

enum bgp_state {
#define X(name) BGP_##name,
    BGP_STATE_LIST(X)
#undef X
    BGP_STATE_COUNT
};

static const char *const bgp_state_names[BGP_STATE_COUNT] = {
#define X(name) [BGP_##name] = #name,
    BGP_STATE_LIST(X)
#undef X
};
```

Usage:

``` c
printf("%s\n", bgp_state_names[BGP_ESTABLISHED]);
```

### Why is this useful?

-   The list is the single source of truth.
-   Adding a state updates both the enum and name table.
-   It is useful for protocol message types, counters, CLI commands, and
    state-machine metadata.

For real BGP implementation, use the protocol's actual state definitions
and transitions; the example only demonstrates the X-macro technique.

------------------------------------------------------------------------

## 7.2 What is `_Generic`?

`_Generic` is a C11 selection expression. It chooses an expression based
on the type of a controlling expression. It can help build type-generic
interfaces.

``` c
#include <stdint.h>

#define bswap_value(x) _Generic((x), \
    uint16_t: __builtin_bswap16,     \
    uint32_t: __builtin_bswap32,     \
    uint64_t: __builtin_bswap64      \
)(x)
```

Example:

``` c
uint16_t a = bswap_value((uint16_t)0x1234);
uint32_t b = bswap_value((uint32_t)0x12345678);
```

The selected functions are compiler built-ins in this example, so the
complete example is not strictly ISO C even though `_Generic` itself is
C11.

Important considerations:

-   The controlling expression is not evaluated.
-   The selected expression is evaluated.
-   Integer promotions and qualifiers can affect matching.
-   All generic association expressions must be valid in the translation
    unit; `_Generic` is not a way to hide arbitrary invalid C syntax in
    unselected branches.
-   Add a `default` association if the API should support or diagnose
    other types deliberately.

------------------------------------------------------------------------

## 7.3 Compile-time assertions

C11 provides `_Static_assert`:

``` c
#include <stdint.h>

#define RX_RING_SIZE 1024u

_Static_assert(RX_RING_SIZE != 0u,
               "ring size must not be zero");

_Static_assert((RX_RING_SIZE & (RX_RING_SIZE - 1u)) == 0u,
               "ring size must be a power of two");
```

This is preferable to old negative-array-size tricks.

A historical macro technique is:

``` c
#define BUILD_BUG_ON(condition) \
    ((void)sizeof(char[1 - 2 * !!(condition)]))
```

If `condition` is true, the array size becomes negative. This technique
has limitations and should not replace `_Static_assert` in modern C.

------------------------------------------------------------------------

## 7.4 Generate unique identifiers

Token pasting can combine a prefix with `__LINE__` or a
compiler-provided `__COUNTER__`.

``` c
#define CAT_RAW(a, b) a##b
#define CAT(a, b) CAT_RAW(a, b)

#define UNIQUE_NAME(prefix) CAT(prefix, __LINE__)
```

`__LINE__` is standard, but two expansions on the same source line can
collide.

`__COUNTER__` is supported by GCC, Clang, and several other compilers,
but is not an ISO C predefined macro:

``` c
#define UNIQUE_COUNTER_NAME(prefix) CAT(prefix, __COUNTER__)
```

Unique-name generation is useful in carefully designed helper macros,
but it does not automatically solve macro hygiene or lifetime problems.

------------------------------------------------------------------------

## 7.5 Auto-register protocol handlers

A compiler/linker-specific design can place registration objects in a
custom linker section:

``` c
struct protocol_ops {
    const char *name;
    int (*receive)(const void *packet, size_t length);
};

#if defined(__GNUC__) || defined(__clang__)
#define REGISTER_PROTOCOL(name_token, rx_function)                 \
    static const struct protocol_ops protocol_##name_token          \
    __attribute__((section("protocol_table"), used)) = {            \
        #name_token, (rx_function)                                  \
    }
#else
#error "This registration example requires GCC/Clang section attributes"
#endif
```

Usage:

``` c
static int ospf_receive(const void *packet, size_t length)
{
    (void)packet;
    (void)length;
    return 0;
}

REGISTER_PROTOCOL(ospf, ospf_receive);
```

The linker script and startup code must define and traverse the section
boundaries. The `section` and `used` attributes are compiler extensions.
This is not automatic registration guaranteed by ISO C.

A constructor attribute is another compiler-specific mechanism, but it
introduces initialization-order and lifecycle concerns. For portable
systems, an explicit registration table may be simpler.

------------------------------------------------------------------------

## 7.6 Generate similar functions with token pasting

``` c
#define DEFINE_COUNTER(name)                                      \
    static uint64_t counter_##name;                               \
    static inline void counter_##name##_increment(void)           \
    {                                                             \
        ++counter_##name;                                         \
    }                                                             \
    static inline uint64_t counter_##name##_read(void)            \
    {                                                             \
        return counter_##name;                                    \
    }

DEFINE_COUNTER(rx_packets)
DEFINE_COUNTER(rx_drops)
```

This generates separate counters and helper functions.

Trade-off:

-   Reduces repetitive boilerplate.
-   Generated identifiers may be harder to search for and debug.
-   Macro errors can produce confusing diagnostics.
-   This example is not thread-safe: concurrent increments/reads create
    data races unless synchronization or suitable atomics are used.

Do not use macro generation merely to avoid a few readable lines of
ordinary C.

------------------------------------------------------------------------

## 7.7 A scoped-lock macro using a `for` loop: what is the catch?

A pattern such as:

``` c
#define WITH_LOCK(lock_object) \
    for (int once = (lock_acquire(lock_object), 1); \
         once; \
         once = 0, lock_release(lock_object))
```

runs the body once and releases the lock at the loop increment.

However, `break`, `return`, or `goto` out of the body can skip the
increment expression, leaving the lock held. Nested use can also cause
identifier collisions.

A compiler-specific cleanup attribute can arrange cleanup on scope exit
in some GNU C environments, but it is not portable ISO C and must be
designed carefully.

For production concurrency code, explicit lock/unlock paths or a
well-tested project abstraction are usually easier to audit.

------------------------------------------------------------------------

## 7.8 Macro vs inline function in a hot path

A macro is not automatically faster than a function. Modern optimizing
compilers can inline small `static inline` functions.

Prefer an inline function when:

-   Arguments should be evaluated exactly once.
-   Type checking matters.
-   The logic is ordinary C computation.
-   Debugging and readability matter.

Prefer a macro when:

-   Token pasting or stringification is required.
-   A compile-time preprocessor condition is required.
-   Call-site metadata such as `__FILE__` and `__LINE__` is needed.
-   The construct must operate on type tokens or generate declarations.

`always_inline` is a compiler-specific attribute and should not be used
as a default performance strategy. Measure the generated code and
workload.

------------------------------------------------------------------------

# 8. Output-prediction interview puzzles

Try to predict the result before reading the explanation. These are
intentionally small snippets that test the actual expansion rules.

## Puzzle 1: Missing parentheses

``` c
#define SQ(x) x * x
printf("%d\n", SQ(2 + 3));
```

**Answer:** `11`.

Expansion:

``` c
printf("%d\n", 2 + 3 * 2 + 3);
```

Multiplication has higher precedence than addition.

Correct definition:

``` c
#define SQ(x) ((x) * (x))
```

------------------------------------------------------------------------

## Puzzle 2: Side effects in `MAX`

``` c
#define MAX(a, b) (((a) > (b)) ? (a) : (b))

int i = 1, j = 2;
int m = MAX(i++, j++);
```

**Answer:** `m == 3`, `i == 2`, `j == 4`.

The condition evaluates `i++` and `j++`. It compares 1 and 2, so the
false branch evaluates `j++` again and yields 3. The conditional
operator sequences evaluation of its condition before the selected
branch.

The lesson is not that this macro is safe. The lesson is that arguments
can be evaluated more than once.

------------------------------------------------------------------------

## Puzzle 3: Stringification

``` c
#define STR(x) #x
#define XSTR(x) STR(x)
#define N 10

printf("%s %s\n", STR(N), XSTR(N));
```

**Answer:** `N 10`.

Direct stringification suppresses expansion. The outer macro in `XSTR`
allows `N` to expand before it reaches `STR`.

------------------------------------------------------------------------

## Puzzle 4: Nested token pasting

``` c
#define CAT(a, b) a##b
int x = CAT(CAT(1, 2), 3);
```

**Answer:** This form does not work as intended and can produce an
invalid token-paste diagnostic. The inner invocation is adjacent to `##`
in the outer expansion context, so it is not expanded in the ordinary
way before pasting.

Use a two-level helper for ordinary argument expansion, and design
nested token-pasting macros carefully. Do not assume arbitrary nested
`CAT` calls work.

------------------------------------------------------------------------

## Puzzle 5: Multi-statement macro and `else`

``` c
#define SWAP_BAD(a, b) { int t = (a); (a) = (b); (b) = t; }

if (x > y)
    SWAP_BAD(x, y);
else
    puts("ordered");
```

**Answer:** The expansion leaves a compound statement followed by a null
statement. The `else` has no matching `if`, so the program is invalid.

Use `do { ... } while (0)`.

------------------------------------------------------------------------

## Puzzle 6: `ARRAY_SIZE` on an array parameter

``` c
#define ARRAY_SIZE(a) (sizeof(a) / sizeof((a)[0]))

void f(int a[10])
{
    printf("%zu\n", ARRAY_SIZE(a));
}
```

**Answer:** `a` is adjusted to `int *` in the function parameter list.
The expression computes pointer size divided by `sizeof(int)`, not 10.
On a common 64-bit platform with 8-byte pointers and 4-byte `int`, it
prints 2, but the exact result is implementation-dependent.

Pass the count as a separate parameter.

------------------------------------------------------------------------

## Puzzle 7: Macro expansion and precedence

``` c
#define X 3
#define Y X + 1

printf("%d\n", Y * Y);
```

**Answer:** `7`.

Expansion:

``` c
printf("%d\n", 3 + 1 * 3 + 1);
```

Define:

``` c
#define Y (X + 1)
```

when it is intended to be a single expression.

------------------------------------------------------------------------

## Puzzle 8: Negative odd number

``` c
#define IS_ODD(n) (((n) % 2) == 1)

printf("%d\n", IS_ODD(-3));
```

**Answer:** `0` on conforming modern C implementations, because the
remainder has the sign of the dividend and `-3 % 2` is `-1`.

Use:

``` c
#define IS_ODD(n) (((n) % 2) != 0)
```

For signed integers, this tests oddness without assuming the remainder
is positive. As always, avoid passing side-effecting expressions to a
macro that uses its parameter multiple times.

------------------------------------------------------------------------

## Puzzle 9: Signed left shift

``` c
#define BIT(n) (1 << (n))
unsigned long mask = BIT(31);
```

**Answer:** Undefined behavior can occur when `int` is 32-bit, because
the signed result is not representable. The fact that the destination is
`unsigned long` does not make the earlier signed shift safe.

Use a correctly sized unsigned constant:

``` c
#define BIT_UL(n) (1UL << (n))
```

and ensure `n` is less than the width of `unsigned long`.

------------------------------------------------------------------------

## Puzzle 10: Self-reference

``` c
#define foo foo + 1
int v = foo;
```

**Answer:** The preprocessor leaves the self-reference unexpanded during
this expansion. The effective code is:

``` c
int v = foo + 1;
```

Compilation succeeds only if `foo` is a declared C identifier in scope.

------------------------------------------------------------------------

## Puzzle 11: `sizeof` in `#if`

``` c
#if sizeof(int) == 4
/* ... */
#endif
```

**Answer:** Invalid. The preprocessor cannot evaluate `sizeof` or C type
expressions. Use `_Static_assert` for a C compile-time assertion, or use
suitable implementation/platform macros for conditional compilation.

------------------------------------------------------------------------

## Puzzle 12: `htons` on little-endian hardware

``` c
uint16_t x = htons(0x1234);
```

**Answer:** On a little-endian host, the converted numeric value is
commonly observed as `0x3412`; on a big-endian host it is `0x1234`. The
API's purpose is to produce the correct network-order representation,
not to promise a particular host-order integer value across
architectures.

------------------------------------------------------------------------

## Puzzle 13: Type macro and pointer declarators

``` c
#define IP int *

IP a, b;
```

Expansion:

``` c
int * a, b;
```

**Answer:** `a` is an `int *`, but `b` is an `int`. The `*` belongs to
each declarator, not to the base type token sequence.

Use a typedef:

``` c
typedef int *int_ptr;

int_ptr a, b; /* both are int pointers */
```

------------------------------------------------------------------------

# 9. Networking and ASIC-oriented interview scenarios

These questions connect macro fundamentals to real control-plane and
data-plane engineering.

## 9.1 A packet parser reads a field beyond the end of the buffer. What should you do?

Do not rely on a macro that checks only the fixed structure size if the
header has variable-length fields.

A robust parsing sequence is:

1.  Validate the minimum bytes needed to read the initial fixed fields.
2.  Read the version and header-length indicators.
3.  Validate that the encoded header length is legal.
4.  Validate that the complete encoded header is present in the buffer.
5.  Validate internal length fields against the packet/buffer length.
6.  Only then access optional fields or payload.

Use `offsetof`, `sizeof`, and checked arithmetic to express bounds. Do
not allow `offset + length` to overflow; a safer check is
`length <= buffer_len - offset` after first proving
`offset <= buffer_len`.

## 9.2 A register-field macro gives the wrong value on a 64-bit register. Why?

Possible causes:

-   The mask was formed using a 32-bit type.
-   Integer promotions changed the operation's width or signedness.
-   `~mask` was computed at a narrower width.
-   The shift count is outside the operand width.
-   The field mask or shift is wrong for that ASIC register revision.

Use fixed-width unsigned types such as `uint32_t` and `uint64_t`,
explicit masks, and the hardware register specification. Verify the
generated value with known test vectors.

## 9.3 A `BIT(31)` macro behaves differently between builds. Why?

Check the type of the literal `1`, the width of `int`, the shift count,
and whether signed overflow or an invalid shift is occurring. The
destination variable's type does not repair undefined behavior that
happened during expression evaluation.

Use `UINT32_C(1)` or `UINT64_C(1)` as appropriate and validate the shift
count.

## 9.4 A packet fast path uses `likely()` and `PREFETCH()`. Are these always improvements?

No. They are performance hints. Their usefulness depends on the traffic
distribution, CPU microarchitecture, memory access pattern, compiler,
and workload. Measure throughput, latency, cache misses, and CPU
utilization with representative traffic. A hint that helps one ASIC host
platform may hurt another.

## 9.5 Why might `container_of` be useful in a control-plane daemon?

A route, neighbor, LAG member, or protocol adjacency can embed a generic
list/hash/timer node. A generic data-structure traversal returns the
embedded node; `container_of` recovers the enclosing protocol object
without allocating a separate wrapper node.

The caller must guarantee that the node belongs to a live object and
that the member/type pair is correct.

## 9.6 Why should a packet header not be represented using C bit-fields?

C bit-field allocation order and layout are implementation-defined. A
wire protocol defines exact bit positions, independent of compiler
choices. Use masks and shifts for portable parsing and serialization.

## 9.7 Should every macro in a packet-processing loop be kept for speed?

No. First establish the performance requirement and measure the
bottleneck. Prefer inline functions for normal logic. Use macros for
compile-time constants, type/token generation, call-site metadata, or
other operations that genuinely require preprocessing.

------------------------------------------------------------------------

# 10. Rapid-fire interview answers

  -----------------------------------------------------------------------
  Question                            Concise answer
  ----------------------------------- -----------------------------------
  When are macros expanded?           During preprocessing, before normal
                                      C compilation.

  Does a macro have a C type or       No. It is a preprocessor
  address?                            definition, not a C object or
                                      function.

  Does a function-like macro evaluate No. Each parameter occurrence can
  arguments once?                     cause another evaluation.

  Why parenthesize macro parameters?  To preserve intended operator
                                      precedence after textual
                                      substitution.

  Why parenthesize the whole          So the expansion behaves as one
  expression?                         expression in its caller's context.

  Why use `do { } while (0)`?         To make a multi-statement macro
                                      behave as one statement.

  Should a macro definition include a Usually no; the call site supplies
  trailing semicolon?                 it.

  What does `#` do?                   Stringifies a macro argument
                                      without expanding it first.

  What does `##` do?                  Pastes preprocessing tokens into
                                      one token.

  Why use two-level stringification?  To expand the argument before the
                                      inner macro stringifies it.

  What is an X-macro?                 One list reused to generate
                                      multiple related declarations or
                                      tables.

  Can `#if` evaluate `sizeof`?        No; it is a preprocessor
                                      expression, not a C expression.

  Can `#if` see enum constants?       No; enum identifiers are not
                                      preprocessor macros.

  `#ifdef F` vs `#if F`?              The former checks definition; the
                                      latter checks the macro's integer
                                      value.

  What is the `ARRAY_SIZE` trap?      Array parameters are adjusted to
                                      pointers.

  What does `offsetof` return?        The byte offset of a member within
                                      a structure.

  What does `container_of` do?        Recovers the enclosing object from
                                      a pointer to an embedded member.

  Why use unsigned constants in bit   To avoid signed-shift overflow and
  shifts?                             incorrect width behavior.

  What must be true for the common    Alignment is nonzero and a power of
  alignment mask formula?             two; overflow and types are
                                      handled.

  What is network byte order?         Big-endian byte order used for
                                      multi-byte protocol fields.

  What does `htons` do?               Converts a 16-bit host-order value
                                      to network order.

  Is `__func__` a macro?              No; it is a predefined
                                      function-local identifier.

  What does `NDEBUG` do?              It disables evaluation of standard
                                      `assert` expressions when set
                                      before `<assert.h>` is included.

  Why not put a function call inside  The call may disappear in a release
  `assert`?                           build.

  What does `__builtin_ctz(0)` do?    Its behavior is undefined; guard
                                      the zero case.

  Are `likely` and `unlikely`         No; common GCC/Clang built-ins are
  standard C?                         compiler extensions.

  Is `__attribute__((packed))`        No; it is a compiler extension.
  standard C?                         

  Are C bit-fields portable for       No; layout details are
  packet formats?                     implementation-defined.

  Is `__VA_OPT__` available in C11?   No; it is standardized in C23.

  Is `__COUNTER__` standard C?        No; it is a compiler extension.

  Is `offsetof` standard?             Yes; it is declared in
                                      `<stddef.h>`.

  Is a macro always faster than an    No. Measure; modern compilers
  inline function?                    inline small functions.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 11. Practical coding exercises

Try implementing these without looking at the examples above.

1.  Write `ARRAY_SIZE` and demonstrate why it fails on a pointer
    parameter.
2.  Write `BIT_U32(n)`, `SET_BIT`, `CLEAR_BIT`, and `TEST_BIT`; state
    the valid range of `n`.
3.  Write a safe IPv4 prefix-mask function for prefix lengths 0 through
    32.
4.  Write a `FIELD_GET` helper for a known register field and explain
    the mask and shift.
5.  Write a `container_of` example using a route entry that embeds a
    list node.
6.  Write a debug logging macro that supports both a format string alone
    and a format string with arguments.
7.  Write an X-macro list that generates an enum and a string table for
    protocol states.
8.  Explain why `MAX(i++, j++)` is unsafe as a general macro interface.
9.  Explain why `#if sizeof(int) == 4` is invalid and replace it with
    `_Static_assert`.
10. Parse the first 20 bytes of an IPv4 header from a raw byte buffer
    without reading beyond the available length.

For every implementation, test: - Zero and maximum values. - Invalid
shift counts. - Null pointers where applicable. - Side-effecting
arguments. - Truncated packet buffers. - 32-bit and 64-bit builds where
relevant. - GCC and Clang in the language modes used by the project.

------------------------------------------------------------------------

# 12. Recommended compiler checks

For a GCC/Clang-based project, a useful starting point is:

``` sh
gcc -std=c11 -Wall -Wextra -Wpedantic -Wconversion \
    -Wshadow -Wstrict-prototypes -O2 -c file.c

clang -std=c11 -Wall -Wextra -Wpedantic -Wconversion \
      -Wshadow -Wstrict-prototypes -O2 -c file.c
```

Some intentional compiler extensions will trigger pedantic diagnostics.
Isolate and document those extensions rather than disabling warnings
globally.

Inspect preprocessed output:

``` sh
gcc -std=c11 -E file.c > file.i
```

For macro-heavy code, reviewing the `.i` output is often the fastest way
to understand what the compiler actually sees.

------------------------------------------------------------------------

## Core principle to remember

**A macro is a preprocessor tool, not a substitute for a C function.**
Use it when preprocessing capabilities are needed. For ordinary
computation, prefer type-safe functions---often `static inline`
functions in headers. In packet-processing and ASIC-facing code,
correctness of widths, byte order, alignment, bounds, and side effects
matters more than saving a few lines of source code.
