# C Macros Interview Guide: Network Control & Data Plane

Frequently asked C macro questions for protocol, control-plane and data-plane developer roles, each with a model answer and code you can write on a whiteboard.

> Compile the snippets and puzzles yourself before relying on them. Examples assume GCC/Clang on a 64-bit (LP64) little-endian target unless stated.

## Table of contents

1. [Fundamentals](#1-fundamentals)
2. [Pitfalls and safe macro writing](#2-pitfalls-and-safe-macro-writing)
3. [Utility macros you must be able to write](#3-utility-macros-you-must-be-able-to-write)
4. [Bit manipulation and byte-order macros](#4-bit-manipulation-and-byte-order-macros)
5. [Protocol and data-plane macros](#5-protocol-and-data-plane-macros)
6. [Conditional compilation, include guards and variadic macros](#6-conditional-compilation-include-guards-and-variadic-macros)
7. [Advanced macro techniques](#7-advanced-macro-techniques)


## 1. Fundamentals

### Q1. What is a macro, and when is it expanded?

A macro is pure text substitution done by the preprocessor before the compiler runs. It has no type, no scope, no address, and the compiler never sees its name. Expansion is rescanned until no macro names remain, except that a macro is never re-expanded inside its own expansion.

### Q2. Object-like vs function-like macros?

```c
#define MAX_PORTS 64                /* object-like */
#define MTU_OK(len) ((len) <= 1500) /* function-like: '(' must follow the name immediately */
```

A function-like macro name not followed by `(` is left alone, so `MTU_OK` without arguments is not expanded.

### Q3. Macro vs const vs enum vs static inline: when do you use which?

| Feature | `#define` | `const` object | `enum` | `static inline` |
| --- | --- | --- | --- | --- |
| Type checking | none | yes | int-like | yes |
| Visible in debugger | no (unless `-g3`) | yes | yes | yes |
| Constant expression in C (array size, `case` label) | yes | no | yes | no |
| Arguments evaluated once | no | n/a | n/a | yes |
| Works for types and tokens | yes | no | no | no |

Rule of thumb: use `enum` for related integer constants, `static inline` for logic, and macros only when you need token pasting, stringification, types as arguments, `__FILE__`/`__LINE__`, or guaranteed inlining in a hot path.

### Q4. What do `#` and `##` do?

`#x` turns the argument into a string literal. `a ## b` pastes two tokens into one.

```c
#define STR(x)        #x
#define CAT(a, b)     a##b
#define PROTO_NAME(p) proto_##p##_rx   /* PROTO_NAME(ospf) -> proto_ospf_rx */
```

### Q5. Why does `STR(VERSION)` sometimes print `"VERSION"` and not its value?

Arguments next to `#` or `##` are not macro-expanded first. Use two levels so the argument is expanded before stringification:

```c
#define STR_(x) #x
#define STR(x)  STR_(x)
#define VER 5
STR_(VER)  /* "VER" */
STR(VER)   /* "5"   */
```

### Q6. Can a macro call itself recursively?

No. A macro name found during its own expansion is not expanded again, so `#define foo foo + 1` yields `foo + 1`. Recursion needs tricks such as deferred expansion (used by macro libraries), which interviewers rarely expect.

### Q7. Which predefined names should you know?

`__FILE__`, `__LINE__`, `__DATE__`, `__TIME__`, `__STDC_VERSION__` (e.g. `201112L` for C11, `201710L` for C17) are standard. `__func__` is a predefined identifier (C99), not a macro. `__COUNTER__`, `__GNUC__` and `__attribute__` are compiler extensions.

### Q8. Can `#if` use `sizeof` or enum constants?

No. `#if` is evaluated by the preprocessor, which knows only integer constant expressions and macros. `sizeof`, casts and enum names are not understood (unknown identifiers become 0). Use `_Static_assert(sizeof(struct hdr) == 20, "hdr")` for those checks.

### Q9. What happens if you redefine a macro?

Redefining with an identical body is allowed. A different body is a constraint violation (compilers warn or error). Use `#undef` first when you really want to change it.

---

## 2. Pitfalls and safe macro writing

### Q1. Why must you parenthesize every macro argument and the whole expansion?

Because substitution is textual, operator precedence is not preserved.

```c
#define SQUARE(x)  x * x
SQUARE(a + 1)        /* a + 1 * a + 1  -> wrong */

#define DOUBLE(x)  (x) * 2
10 / DOUBLE(5)       /* 10 / (5) * 2 = 4, not 1 */

#define SQUARE_OK(x) ((x) * (x))   /* correct */
```

### Q2. What is the double-evaluation problem?

An argument that appears twice in the body is evaluated twice, so side effects repeat.

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))
int m = MAX(i++, j);   /* i can be incremented twice */
```

Fix: use a `static inline` function, or on GCC/Clang a statement expression with temporaries:

```c
#define MAX(a, b) ({ __typeof__(a) _a = (a); __typeof__(b) _b = (b); _a > _b ? _a : _b; })
```

Caveats to mention: statement expressions are a GNU extension, cannot be used in constant expressions, and `MAX(_a, _b)` would shadow the temporaries unless you use unique names.

### Q3. Why wrap multi-statement macros in `do { ... } while (0)`?

So the macro behaves as one statement that needs a trailing semicolon, including inside `if`/`else` without braces.

```c
#define RESET_STATS(s)  memset((s), 0, sizeof(*(s))); (s)->ts = now()   /* BAD */
if (flush) RESET_STATS(&st);   /* only memset is conditional */

#define RESET_STATS(s) do { memset((s), 0, sizeof(*(s))); (s)->ts = now(); } while (0)
```

### Q4. What is the dangling-else problem with `if`-based macros?

```c
#define LOG(msg)  if (debug) puts(msg)
if (err) LOG("x"); else recover();   /* else binds to the if inside LOG */
```

`do { } while (0)` fixes it. A lighter form is `if (!debug) {} else puts(msg)`.

### Q5. Should a macro end with a semicolon?

No. `#define FOO(x) bar(x);` breaks `if (a) FOO(1); else ...` because the extra `;` ends the `if` early.

### Q6. How do you define a debug macro that compiles to nothing but still type-checks its arguments?

```c
#ifdef DEBUG
#define DBG(...) fprintf(stderr, __VA_ARGS__)
#else
#define DBG(...) do { if (0) fprintf(stderr, __VA_ARGS__); } while (0)
#endif
```

The compiler removes the dead branch but still checks the format string and arguments.

### Q7. What goes wrong with commas in macro arguments?

The preprocessor splits arguments on top-level commas outside parentheses. `FOO(int a, b)` passes two arguments. Initializer lists such as `{1, 2}` split too, because braces do not protect commas. Wrap the argument in parentheses or take `...` and forward `__VA_ARGS__`.

### Q8. Why is hidden control flow inside macros discouraged?

A macro containing `return`, `goto` or `break` hides exits from the reader and from static analyzers, and `break` binds to whichever loop the caller is in. Error-check helpers like `CHECK(rc)` that `return` are common in real code, so be ready to defend them as a team convention and show the `do/while(0)` form.

### Q9. What is macro hygiene?

A macro should not capture or clobber caller names. Use unique temporaries, never rely on a variable the caller must have, and evaluate each argument at most once.

---

## 3. Utility macros you must be able to write

### Q1. Write `ARRAY_SIZE`. What is the trap?

```c
#define ARRAY_SIZE(a)  (sizeof(a) / sizeof((a)[0]))
```

If `a` is a pointer (e.g. a function parameter declared `int a[]`), `sizeof(a)` is the pointer size and the result is silently wrong. The Linux kernel version adds a compile-time check that `a` is an array, not a pointer.

### Q2. Write `offsetof` without the library.

```c
#define my_offsetof(type, member)  ((size_t)&(((type *)0)->member))
```

It takes the address of a member of a struct placed at address 0. Strictly this is undefined behavior; production code uses `__builtin_offsetof(type, member)`, which `<stddef.h>` provides as `offsetof`.

### Q3. Write `container_of`. Where is it used?

It recovers the enclosing struct from a pointer to one of its members. It is the basis of intrusive lists in kernels, routers and data-plane code: a route, session or flow entry embeds a `list_head` or hash node, and the walker gets back to the entry.

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))

struct route {
    uint32_t prefix;
    uint8_t  plen;
    struct list_node link;      /* embedded node */
};

struct route *r = container_of(node_ptr, struct route, link);
```

The kernel version also assigns `ptr` to a temporary of the member's type first, so passing the wrong pointer type produces a compile warning:

```c
#define container_of(ptr, type, member) ({ \
    const __typeof__(((type *)0)->member) *__mptr = (ptr); \
    (type *)((char *)__mptr - offsetof(type, member)); })
```

### Q4. `MIN`/`MAX`/`CLAMP` safely?

See the statement-expression form in [section 2](#2-pitfalls-and-safe-macro-writing). For constants (array sizes, static initializers) only the plain ternary form works.

### Q5. Alignment macros: `ALIGN_UP`, `ALIGN_DOWN`, `IS_ALIGNED`.

```c
#define ALIGN_UP(x, a)    (((x) + ((a) - 1)) & ~((a) - 1))   /* a must be a power of 2 */
#define ALIGN_DOWN(x, a)  ((x) & ~((a) - 1))
#define IS_ALIGNED(x, a)  (((x) & ((a) - 1)) == 0)
#define IS_POWER_OF_2(n)  ((n) != 0 && (((n) & ((n) - 1)) == 0))
```

Gotcha: if `x` is 64-bit and `a` is a 32-bit unsigned, `~((a) - 1)` is computed in 32 bits and clears the upper half of `x`. Cast the mask to the type of `x`.

### Q6. `DIV_ROUND_UP`, `SWAP`, `UNUSED`.

```c
#define DIV_ROUND_UP(n, d)  (((n) + (d) - 1) / (d))   /* e.g. bytes -> 32-bit words */
#define SWAP(a, b)  do { __typeof__(a) _t = (a); (a) = (b); (b) = _t; } while (0)
#define UNUSED(x)   ((void)(x))
```

### Q7. Why is the XOR swap `a ^= b; b ^= a; a ^= b;` a bad macro?

It breaks when `a` and `b` are the same object (the value becomes 0), is no faster on modern compilers, and is harder to read.

---

## 4. Bit manipulation and byte-order macros

### Q1. Write the standard set/clear/toggle/test macros.

```c
#define BIT(n)            (1UL << (n))
#define SET_BIT(x, n)     ((x) |=  BIT(n))
#define CLR_BIT(x, n)     ((x) &= ~BIT(n))
#define TOGGLE_BIT(x, n)  ((x) ^=  BIT(n))
#define TEST_BIT(x, n)    (((x) >> (n)) & 1UL)
```

Pitfall: `1 << 31` on a 32-bit `int` is signed overflow (undefined). Use `1U`, `1UL` or `1ULL` to match the width of the target.

### Q2. Write a mask for bits `l` through `h` (`GENMASK`) and field get/set macros.

```c
#define GENMASK(h, l)  (((~0UL) << (l)) & (~0UL >> (BITS_PER_LONG - 1 - (h))))
#define FIELD_GET(mask, reg)       (((reg) & (mask)) >> __builtin_ctzl(mask))
#define FIELD_PREP(mask, val)      (((val) << __builtin_ctzl(mask)) & (mask))
```

`BITS_PER_LONG` is `sizeof(long) * 8` (64 on LP64). Example: the IPv4 first byte is `version(4) | IHL(4)`, so `ver = (b >> 4) & 0xF; ihl = b & 0xF;` and the header length in bytes is `ihl * 4`.

### Q3. How do you build and apply a prefix mask for a /len route?

```c
#define PLEN_TO_MASK(len)   ((len) == 0 ? 0u : (0xFFFFFFFFu << (32 - (len))))
#define IN_PREFIX(ip, net, len)  (((ip) & PLEN_TO_MASK(len)) == ((net) & PLEN_TO_MASK(len)))
```

The `len == 0` special case matters: shifting a 32-bit value by 32 is undefined. All values here are in host byte order; convert first.

### Q4. What is the difference between `htons`, `htonl`, `ntohs`, `ntohl`, and why do protocol developers care?

Network byte order is big-endian. On little-endian CPUs (x86, most ARM) the functions swap bytes; on big-endian CPUs they are no-ops. Every multi-byte header field (EtherType, IP length, TCP ports, sequence numbers, OSPF/BGP lengths) must be converted when read from or written to a packet. Forgetting it gives values like port 80 appearing as 20480.

### Q5. Write your own byte-swap macros and a compile-time endianness check.

```c
#define BSWAP16(x)  ((uint16_t)((((x) & 0x00FFu) << 8) | (((x) & 0xFF00u) >> 8)))
#define BSWAP32(x)  ((uint32_t)((((x) & 0x000000FFu) << 24) | (((x) & 0x0000FF00u) << 8) | \
                                (((x) & 0x00FF0000u) >> 8)  | (((x) & 0xFF000000u) >> 24)))

#if defined(__BYTE_ORDER__) && __BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__
#  define HTONS(x) BSWAP16(x)
#else
#  define HTONS(x) (x)
#endif
```

Upper-case macro versions work in constant expressions (static initializers, `case` labels), which the library functions do not. Note that the argument is evaluated several times, so never pass `i++`. Production code uses `__builtin_bswap16/32/64`.

### Q6. Runtime endianness check without a macro?

```c
uint16_t v = 1;
int little = *(uint8_t *)&v == 1;
```

### Q7. Why do networking codebases mark fields with types like `__be16` / `__be32`?

They are typedefs (sparse annotations in Linux) that mark a value as big-endian so static checkers flag arithmetic or comparison on unconverted values. Expect a follow-up asking how you would compare a port read from a packet with a configured constant: convert the constant once with `htons` and compare in network order.

### Q8. Extract the TCP flags and check SYN-only.

```c
#define TCP_FIN 0x01
#define TCP_SYN 0x02
#define TCP_RST 0x04
#define TCP_ACK 0x10
#define IS_SYN_ONLY(f)  (((f) & (TCP_SYN | TCP_ACK | TCP_RST | TCP_FIN)) == TCP_SYN)
```

### Q9. Count the set bits / find the first set bit quickly?

`__builtin_popcount`, `__builtin_ctz`, `__builtin_clz` map to single CPU instructions. They are undefined for an argument of 0 for `ctz`/`clz`, so guard the zero case.

---

## 5. Protocol and data-plane macros

### Q1. How do you overlay a header struct on packet bytes safely?

Define the struct packed so the compiler adds no padding, and static-assert its size.

```c
#define PACKED  __attribute__((packed))

struct ipv4_hdr {
    uint8_t  ver_ihl;
    uint8_t  tos;
    uint16_t tot_len;     /* network order */
    uint16_t id;
    uint16_t frag_off;
    uint8_t  ttl;
    uint8_t  proto;
    uint16_t csum;
    uint32_t saddr;
    uint32_t daddr;
} PACKED;

_Static_assert(sizeof(struct ipv4_hdr) == 20, "ipv4_hdr size");
```

Follow-ups: packed structs can cause unaligned loads (fine on x86, a fault or slow path on some ARM/MIPS targets), and C bit-fields have implementation-defined order, so mask and shift for portable wire formats.

### Q2. What are `likely` and `unlikely`?

They hint branch prediction and code layout so the hot path falls through. Typical for error handling in packet loops.

```c
#define likely(x)    __builtin_expect(!!(x), 1)
#define unlikely(x)  __builtin_expect(!!(x), 0)

if (unlikely(pkt->len < sizeof(struct ipv4_hdr))) { drop(pkt); continue; }
```

The `!!` normalizes any non-zero value to 1 so the comparison with the expected value works. C++20 adds the `[[likely]]`/`[[unlikely]]` attributes; C has no equivalent, so use the builtin.

### Q3. Why align structures to a cache line?

To avoid false sharing between cores (two CPUs updating different counters in one 64-byte line) and to keep per-packet state in one line.

```c
#define CACHE_LINE_SIZE 64
#define CACHE_ALIGNED   __attribute__((aligned(CACHE_LINE_SIZE)))

struct percpu_stats { uint64_t rx_pkts, rx_bytes, drops; } CACHE_ALIGNED;
```

### Q4. Prefetch macro?

```c
#define PREFETCH(p)  __builtin_prefetch((p), 0, 3)   /* read, keep in all cache levels */
```

Used in burst loops to fetch the next packet header while processing the current one.

### Q5. Print a MAC and an IPv4 address with macros.

```c
#define MAC_FMT       "%02x:%02x:%02x:%02x:%02x:%02x"
#define MAC_ARGS(m)   (m)[0], (m)[1], (m)[2], (m)[3], (m)[4], (m)[5]
#define IP4_FMT       "%u.%u.%u.%u"
#define IP4_ARGS(a)   (unsigned)((a) >> 24), (unsigned)(((a) >> 16) & 0xFF), \
                      (unsigned)(((a) >> 8) & 0xFF), (unsigned)((a) & 0xFF)

printf("src " MAC_FMT " ip " IP4_FMT "\n", MAC_ARGS(eth->src), IP4_ARGS(ntohl(ip->saddr)));
```

The `FMT`/`ARGS` pair relies on adjacent string literal concatenation. The same idea gives `PRIu64` in `<inttypes.h>`.

### Q6. How do intrusive list/queue macros work (`<sys/queue.h>`, `TAILQ_*`, kernel `list_head`)?

The node lives inside the object, so insertion needs no allocation and removal is O(1). The macros generate the struct type and the link code, and `container_of` (or `TAILQ_FOREACH`) walks back to the object.

```c
TAILQ_HEAD(route_q, route);
struct route { uint32_t pfx; TAILQ_ENTRY(route) link; };

struct route_q rq = TAILQ_HEAD_INITIALIZER(rq);
TAILQ_INSERT_TAIL(&rq, r, link);
TAILQ_FOREACH(r, &rq, link) { /* ... */ }
```

Ask yourself what happens if you remove while iterating: use the `_SAFE` variant (kernel `list_for_each_safe`), which saves the next pointer first.

### Q7. Compile-time sizing and feature tables for fast paths.

Power-of-two ring or hash sizes are expressed as macros so the compiler turns `% N` into `& (N - 1)`:

```c
#define RING_SIZE   1024
_Static_assert((RING_SIZE & (RING_SIZE - 1)) == 0, "RING_SIZE must be power of 2");
#define RING_MASK   (RING_SIZE - 1)
idx = (head + 1) & RING_MASK;
```

### Q8. Per-core and burst constants (DPDK style).

Libraries define macros such as burst size and mbuf sizes at compile time. Know the idea: a fixed `BURST_SIZE` (32 is typical) lets loops be unrolled and arrays sit on the stack; you still handle a short final burst.

### Q9. What are `offsetof` and `sizeof` used for in protocol parsing?

Validating that `len >= offsetof(struct hdr, field) + sizeof(field)` before reading a field, so truncated packets cannot cause out-of-bounds reads. A reusable form: `#define HAS_ROOM(len, type) ((len) >= sizeof(type))`.

---

## 6. Conditional compilation, include guards and variadic macros

### Q1. How do include guards work, and how do they compare with `#pragma once`?

```c
#ifndef NET_IPV4_H
#define NET_IPV4_H
/* declarations */
#endif /* NET_IPV4_H */
```

The guard makes the second inclusion of the same header expand to nothing, which prevents redefinition errors. `#pragma once` is shorter and supported by all major compilers but is not in the C standard, and can misbehave with symlinks or duplicate copies of a file. Guard names must be unique across the project.

### Q2. `#ifdef X` vs `#if X` vs `#if defined(X)`?

`#ifdef` only asks whether the name is defined, so `-DFEATURE=0` still counts as enabled. `#if FEATURE` tests the value (an undefined name evaluates to 0). `#if defined(A) && defined(B)` combines conditions, which `#ifdef` cannot. For feature switches, prefer `#if` with an explicit 0 or 1 and give a default:

```c
#ifndef ENABLE_IPV6
#define ENABLE_IPV6 1
#endif
#if ENABLE_IPV6
    /* v6 code */
#endif
```

### Q3. Why does `assert` vanish in release builds, and what is the trap?

Defining `NDEBUG` (usually `-DNDEBUG`) turns `assert(x)` into `((void)0)`, so the expression is not evaluated. Never put side effects such as `assert(send(pkt) == 0)` inside an assert. Assert is for programmer errors, not for validating packets from the wire.

### Q4. Write a leveled logging macro using `__FILE__`, `__LINE__` and `__func__`.

```c
enum { LOG_ERR, LOG_WARN, LOG_INFO, LOG_DBG };
extern int g_loglevel;

#define LOG(lvl, fmt, ...) do {                                    \
    if ((lvl) <= g_loglevel)                                       \
        fprintf(stderr, "%s:%d %s(): " fmt "\n",                   \
                __FILE__, __LINE__, __func__, ##__VA_ARGS__);      \
} while (0)

LOG(LOG_WARN, "bad checksum on port %u", port);
LOG(LOG_INFO, "adjacency up");     /* works with no variadic args */
```

### Q5. What is the problem with `fmt, __VA_ARGS__` when no extra arguments are passed?

`LOG(x, "hi")` would expand to `fprintf(stderr, "hi", )` with a trailing comma, which is a syntax error. Two fixes: GNU `##__VA_ARGS__` swallows the comma when the variadic part is empty, and C23 standardizes `__VA_OPT__(, __VA_ARGS__)` (also in C++20). Standard C99/C11 requires at least one variadic argument, so portable code wraps the format into the variadic part.

### Q6. Count the arguments of a variadic macro.

```c
#define NARGS(...)  NARGS_(__VA_ARGS__, 5, 4, 3, 2, 1, 0)
#define NARGS_(_1, _2, _3, _4, _5, N, ...)  N
/* NARGS(a, b, c) -> 3 */
```

The extra numbers push a trailing count into slot `N`. Caveat: `NARGS()` returns 1 in standard C because an empty argument still counts as one.

### Q7. Compile-out logging by level, with zero cost.

```c
#if LOG_BUILD_LEVEL >= LOG_DBG
#  define DLOG(...)  LOG(LOG_DBG, __VA_ARGS__)
#else
#  define DLOG(...)  do { } while (0)
#endif
```

### Q8. `#error`, `#warning`, `#pragma`, `_Pragma`?

`#error msg` stops compilation with a message (e.g. an unsupported architecture). `#warning` is a widely supported extension, standard only from C23. `#pragma` is implementation-defined (packing, diagnostics). `_Pragma("...")` is the operator form usable inside macro bodies, since a `#pragma` directive cannot appear in a macro definition.

### Q9. How do you see what a macro expands to?

`gcc -E file.c` prints the preprocessed source, `gcc -E -dM - </dev/null` lists all predefined macros, `gcc -save-temps` keeps the `.i` file, and `-g3` keeps macro definitions in debug info so gdb can run `macro expand`.

---

## 7. Advanced macro techniques

### Q1. What is an X-macro? Show it on a protocol state machine.

One list defines every item once; you redefine `X` to generate an enum, a name table, handlers or whatever else, so the pieces never drift apart. This is the most-asked advanced macro for control-plane work.

```c
#define BGP_STATES(X) \
    X(IDLE) X(CONNECT) X(ACTIVE) X(OPENSENT) X(OPENCONFIRM) X(ESTABLISHED)

enum bgp_state {
#define X(n) BGP_##n,
    BGP_STATES(X)
#undef X
    BGP_NSTATES
};

static const char *bgp_state_str[] = {
#define X(n) [BGP_##n] = #n,
    BGP_STATES(X)
#undef X
};
```

Adding a state means editing one line. A two-argument form, `X(TYPE, handler)`, generates a message-type enum and a dispatch table for OPEN/UPDATE/KEEPALIVE/NOTIFICATION.

### Q2. What is `_Generic` and how does it replace overloaded macros?

C11 selects an expression by the type of its controlling expression at compile time.

```c
#define BSWAP(x) _Generic((x),  \
    uint16_t: __builtin_bswap16, \
    uint32_t: __builtin_bswap32, \
    uint64_t: __builtin_bswap64)(x)
```

The selection uses the type after lvalue conversion, and integer promotions can surprise you (a `uint8_t` argument is its own type here, but arithmetic results promote to `int`). All branches must still be valid expressions.

### Q3. How do you assert something at compile time?

C11: `_Static_assert(cond, "msg")` (C23: `static_assert`). Before C11 the trick is a negative array size:

```c
#define BUILD_BUG_ON(c)  ((void)sizeof(char[1 - 2 * !!(c)]))
```

If `c` is true the array size is -1 and compilation fails.

### Q4. Generate unique identifiers inside a macro.

Paste `__LINE__` or `__COUNTER__` with an extra indirection so the argument expands first:

```c
#define CAT_(a, b)  a##b
#define CAT(a, b)   CAT_(a, b)
#define UNIQUE(p)   CAT(p, __COUNTER__)

#define STATIC_ASSERT_FN(c)  static char UNIQUE(sa_)[(c) ? 1 : -1] __attribute__((unused))
```

`__COUNTER__` is a GCC/Clang/MSVC extension; `__LINE__` is standard but gives duplicates if two uses share a line.

### Q5. Auto-register handlers (plugin or protocol table) with macros.

A macro can place a struct in a named linker section or run a constructor before `main`:

```c
#define REGISTER_PROTO(name, rx_fn)                                   \
    static const struct proto_ops proto_##name                        \
        __attribute__((section("proto_table"), used)) = { #name, rx_fn }
```

The stack walks the section at startup (using the linker-provided start and stop symbols) to build the dispatch table, so adding a protocol touches only its own file.

### Q6. Generate similar functions with token pasting. Is that a good idea?

```c
#define DEFINE_COUNTER(name)                                \
    static uint64_t cnt_##name;                             \
    static inline void cnt_##name##_inc(void) { cnt_##name++; } \
    static inline uint64_t cnt_##name##_get(void) { return cnt_##name; }

DEFINE_COUNTER(rx_pkts)
DEFINE_COUNTER(drops)
```

It removes boilerplate, but generated names are not greppable and debugging steps through macro bodies. Mention the trade-off, and that you would use `gcc -E` and keep generated code small.

### Q7. A scoped-lock macro using a `for` loop. What is the catch?

```c
#define WITH_LOCK(l)  for (int _once = (lock(l), 1); _once; _once = 0, unlock(l))
```

The body runs once and the lock is released after it, but `break`, `return` or `goto` out of the body skips the unlock. GCC's `__attribute__((cleanup(fn)))` handles early exits correctly.

### Q8. Macro vs inline function in a hot path?

Modern compilers inline `static inline` reliably and give type checks and single evaluation. Choose a macro only for token tricks, constant expressions, generic code, or when you need `__FILE__`/`__LINE__` at the call site. `__attribute__((always_inline))` forces inlining where the compiler ignores the hint.

---

## 8. Output-prediction puzzles

Interviewers often paste a snippet and ask what it prints or whether it compiles. Try each before reading the answer.

### P1

```c
#define SQ(x) x * x
printf("%d", SQ(2 + 3));
```

<details>
<summary>Answer</summary>

11. It expands to `2 + 3 * 2 + 3`.

</details>

### P2

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))
int i = 1, j = 2;
int m = MAX(i++, j++);
```

<details>
<summary>Answer</summary>

`m = 3`, `i = 2`, `j = 4`. The condition evaluates `i++` and `j++` once each, 1 > 2 is false, then the chosen branch `j++` runs again and yields 3. The `?:` operator has a sequence point after the condition, so this is defined, just surprising.

</details>

### P3

```c
#define STR(x)  #x
#define XSTR(x) STR(x)
#define N 10
printf("%s %s", STR(N), XSTR(N));
```

<details>
<summary>Answer</summary>

`N 10`. `#` stops expansion; the extra level expands `N` first.

</details>

### P4

```c
#define CAT(a, b) a##b
int x = CAT(CAT(1, 2), 3);
```

<details>
<summary>Answer</summary>

Compile error. Operands of `##` are not expanded first, so the preprocessor tries to paste `)` and `3`, which is not a valid token.

</details>

### P5

```c
#define SWAP(a, b) { int t = a; a = b; b = t; }
if (x > y) SWAP(x, y); else puts("ordered");
```

<details>
<summary>Answer</summary>

Syntax error. After expansion the `;` ends the `if`, leaving `else` with no matching `if`. Fix with `do { } while (0)`.

</details>

### P6

```c
#define SIZE(a) (sizeof(a) / sizeof((a)[0]))
void f(int a[10]) { printf("%zu", SIZE(a)); }
```

<details>
<summary>Answer</summary>

On a 64-bit target it prints 2 (8-byte pointer divided by 4-byte int). A parameter declared as an array is really a pointer.

</details>

### P7

```c
#define X 3
#define Y X + 1
printf("%d", Y * Y);
```

<details>
<summary>Answer</summary>

7. It becomes `3 + 1 * 3 + 1`.

</details>

### P8

```c
#define IS_ODD(n) ((n) % 2 == 1)
IS_ODD(-3)
```

<details>
<summary>Answer</summary>

0 (false). In C, `-3 % 2` is `-1`. Test `((n) & 1)` or `((n) % 2 != 0)` instead.

</details>

### P9

```c
#define BIT(n) (1 << (n))
unsigned long mask = BIT(31);
```

<details>
<summary>Answer</summary>

Undefined behavior with a 32-bit `int`: `1 << 31` overflows a signed value. In practice you often get `0xFFFFFFFF80000000` after sign extension. Use `1UL << (n)`.

</details>

### P10

```c
#define foo foo + 1
int v = foo;
```

<details>
<summary>Answer</summary>

`v = foo + 1`, which fails to compile unless a variable `foo` exists. A macro is not re-expanded inside its own expansion.

</details>

### P11

```c
#if sizeof(int) == 4
  /* ... */
#endif
```

<details>
<summary>Answer</summary>

Compile error. The preprocessor does not understand `sizeof` or type names. Use `_Static_assert` or `<limits.h>` macros such as `INT_MAX`.

</details>

### P12

On a little-endian CPU, what is `htons(0x1234)`?

<details>
<summary>Answer</summary>

`0x3412`. On a big-endian CPU it stays `0x1234`.

</details>

### P13

```c
#define IP int *
IP a, b;
```

<details>
<summary>Answer</summary>

`a` is `int *` but `b` is plain `int`, because it expands to `int * a, b;`. This is why types use `typedef`, not `#define`.

</details>

---

## 9. Rapid-fire answers and preparation checklist

| Question | Short answer |
| --- | --- |
| When does macro expansion happen? | In the preprocessor, before compilation proper. |
| Does a macro have scope or an address? | No. It lasts from `#define` to `#undef` or end of the translation unit and has no address. |
| Can a macro take a type as an argument? | Yes: `sizeof`, `offsetof`, `container_of`, `va_arg`-style helpers. |
| Can macros have default arguments? | No. Emulate with variadics, `__VA_OPT__` or `_Generic`. |
| `#define` vs `typedef` for types? | `typedef`; `#define IP int *` makes `IP a, b;` declare one pointer and one int. |
| `-DNAME` with no value? | Defines `NAME` as 1. `-DNAME=0` defines it as 0, which `#ifdef` still sees as defined. |
| `#include <x.h>` vs `"x.h"`? | Angle brackets search system paths; quotes search the including file's directory first, then fall back. |
| Why `(void)0` as an empty macro body? | It is a valid expression statement that does nothing and requires the caller's semicolon. |
| How do you get the length of a string literal at compile time? | `sizeof("abc") - 1`. |
| Is `__func__` a macro? | No. It is a predefined `static const char[]` identifier from C99. |
| Why do protocol constants use `UL`/`U` suffixes? | To avoid signed overflow and wrong-width shifts and masks. |
| Why avoid macros with side-effecting arguments? | Arguments may be evaluated 0, 1 or many times. |
| How do you remove all debug code from release builds? | Guard with `#if`/`NDEBUG` and define the macros to `do { } while (0)`. |
| `static inline` in a header vs a macro? | The function gives type safety and single evaluation and is inlined at -O2; the macro wins only for token tricks and constants. |
| Is `offsetof` standard? | Yes, from `<stddef.h>`; the null-pointer form you write by hand is not portable. |
