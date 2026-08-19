# 📕 CTF PWN HANDBOOK

### Beginner → Stack Overflow → Ret2win → ROP

> **Scope:** এই handbook CTF/lab এবং নিজের intentionally vulnerable binary শেখার জন্য।
>  লক্ষ্য: অন্যের system attack নয়—নিজের/local challenge-এ vulnerability বুঝে exploit development শেখা।

---

# 📌 Table of Contents

1.  Pwn কী? 
2.  C-এর Memory Fundamentals 
3.  Pointers 
4.  Arrays & Strings 
5.  Stack বনাম Heap 
6.  Linux & ELF 
7.  x86-64 Registers 
8.  Assembly 
9.  Calling Convention 
10.  Stack Frame 
11.  GDB 
12.  Binary Recon 
13.  Buffer Overflow 
14.  Offset 
15.  Little Endian 
16.  Ret2win 
17.  Pwntools 
18.  ROP 
19.  NX / Canary / PIE / ASLR / RELRO 
20.  Leak 
21.  GOT / PLT 
22.  ret2libc 
23.  Format String 
24.  Heap Pwn 
25.  Full Pwn Workflow 
26.  Debugging Checklist 
27.  Practice Labs 
28.  Mastery Checklist 
29.  Quick Cheat Sheet 

---

# 1. 🧠 Pwn কী?

CTF-এর **Pwn** category মূলত binary program-এর vulnerability বুঝে তার behavior/control flow manipulate করার বিষয়।

সাধারণ mental model:

```
Program
```

   ↓

Understand memory

   ↓

Find vulnerability

   ↓

Control data

   ↓

Control execution

   ↓

Achieve challenge goal

Beginner Pwn-এর সবচেয়ে গুরুত্বপূর্ণ concepts:

```
Pointer
```

Memory

Assembly

Stack

GDB

Buffer Overflow

RIP control

Ret2win

ROP

---

# 2. 🧱 C Memory Fundamentals

একটা program চলার সময় memory-কে roughly কয়েকটি অংশে ভাবতে পারো:

```
High Address
```

┌──────────────────┐

│      Stack       │

│        ↓         │

│                  │

│                  │

│        ↑         │

│       Heap       │

├──────────────────┤

│ .bss             │

├──────────────────┤

│ .data            │

├──────────────────┤

│ .rodata          │

├──────────────────┤

│ .text            │

└──────────────────┘

Low Address

এটা simplified diagram; actual process memory layout OS, loader এবং protections-এর ওপর নির্ভর করে।

### `.text`

Executable code।

### `.rodata`

Read-only data, যেমন অনেক string literal।

### `.data`

Initialized writable global/static data।

### `.bss`

Uninitialized/zero-initialized global/static data।

### Heap

Dynamic allocation:

```
malloc()
```

free()

### Stack

Function calls এবং local variables-এর জন্য ব্যবহৃত memory area।

---

# 3. 👉 Pointer

Pwn-এর জন্য pointer **অবশ্যই** বুঝতে হবে।

```
int x = 10;
```

int \*p = &x;

এখানে:

```
x   → 10
```

&x  → x-এর address

p   → সেই address

\*p  → address-এর ভিতরের value

তাই:

```
*p = 50;
```

করলে:

```
x = 50
```

হয়ে যায়।

---

## `&` বনাম `*`

```
int x = 10;
```

int \*p = &x;

মনে রাখো:

```
x   = value
```

&x  = address

p   = address

\*p  = value at address

---

# 4. ➡️ Pointer Arithmetic

```
int a[4] = {10,20,30,40};
```

int \*p = a;

Conceptually:

```
p + 0 → a[0]
```

p + 1 → a[1]

p + 2 → a[2]

p + 3 → a[3]

Pointer arithmetic element size অনুযায়ী এগোয়।

এটা পরে memory layout বুঝতে খুব কাজে লাগবে।

---

# 5. 📦 Array

```
char buf[32];
```

মানে 32-byte character array।

Memory:

```
buf
```

↓

┌──┬──┬──┬──┬── ... ──┐

│  │  │  │  │         │

└──┴──┴──┴──┴─────────┘

        32 bytes

যদি program 32 byte-এর বেশি data সেখানে লিখতে দেয়, adjacent memory overwrite হওয়ার সম্ভাবনা তৈরি হয়।

এটাই Buffer Overflow-এর foundation।

---

# 6. 📝 String

C string সাধারণত `\0` দিয়ে শেষ হয়।

```
char name[] = "ABC";
```

Memory:

```
41 42 43 00
```

 A  B  C \0

Unsafe input-এর classic example:

```
gets(buf);
```

`gets()` input-এর length properly limit করে না।

আর:

```
printf(user_input);
```

হলে format-string vulnerability হতে পারে।

---

# 7. 🏠 Stack বনাম Heap

## Stack

```
void test() {
```

char buf[32];

}

`buf` সাধারণত stack frame-এর অংশ।

## Heap

```
char *p = malloc(32);
```

free(p);

এটা dynamically allocated memory।

### Beginner rule

```
প্রথমে Stack
```

       ↓

তারপর ROP

       ↓

তারপর Heap

একসাথে heap শুরু করার দরকার নেই।

---

# 8. 🐧 Linux Basics

Pwn-এর জন্য Linux-এর এই জিনিসগুলো জানতে হবে:

```
Process
```

PID

stdin

stdout

stderr

file descriptor

permissions

ELF

shared library

Basic commands:

```
ls
```

file ./chall

strings ./chall

ps

Binary information:

```
file ./chall
```

---

# 9. 📦 ELF

Linux executable সাধারণত ELF format ব্যবহার করে।

Useful commands:

```
file ./chall
```

readelf -h ./chall

readelf -s ./chall

readelf -r ./chall

objdump -d ./chall

nm ./chall

strings ./chall

সব মুখস্থ করার দরকার নেই।

প্রথমে বুঝবে:

```
ELF
```

 ├── code

 ├── data

 ├── symbols

 ├── relocations

 └── dynamic linking information

---

# 10. 🔥 `checksec`

Pwn challenge পাওয়ার পর প্রথম কাজ:

```
checksec ./chall
```

সাধারণত:

```
RELRO
```

Canary

NX

PIE

দেখবে।

---

# 11. 🛡️ NX

NX = Non-Executable memory protection।

সহজভাবে:

```
Data memory ≠ executable code
```

তাই stack-এ arbitrary bytes লিখে সেগুলোকে সরাসরি code হিসেবে execute করা সবসময় সম্ভব নয়।

এখান থেকেই:

```
ROP
```

ret2libc

এর মতো techniques গুরুত্বপূর্ণ হয়।

---

# 12. 🛡️ Canary

Stack-এর corruption detect করার জন্য ব্যবহৃত protection।

Concept:

```
buffer
```

 ↓

canary

 ↓

saved RBP

 ↓

saved RIP

Canary পরিবর্তন হলে program বুঝতে পারে stack corruption হয়েছে।

---

# 13. 🛡️ PIE

PIE enabled হলে executable-এর code addresses runtime-এ randomized হতে পারে।

তাই:

```
static address
```

      ↓

runtime address

একই নাও হতে পারে।

পরে leak/ASLR বুঝতে হবে।

---

# 14. 🛡️ ASLR

ASLR = Address Space Layout Randomization।

Memory locations randomize করতে সাহায্য করে।

যেমন:

```
Run 1 → libc @ address A
```

Run 2 → libc @ address B

তাই অনেক exploit-এ:

```
Leak
```

 ↓

Calculate address

 ↓

Exploit

pattern দেখা যায়।

---

# 15. 🛡️ RELRO

RELRO মূলত dynamic linking/GOT-related protections-এর সঙ্গে সম্পর্কিত।

দুইটা নাম বেশি দেখবে:

```
Partial RELRO
```

Full RELRO

Beginner stage-এ শুধু এই distinction এবং GOT-এর ওপর effect বুঝলেই যথেষ্ট।

---

# 16. ⚙️ x86-64 Registers

সবচেয়ে গুরুত্বপূর্ণ:

```
RAX → return value
```

RDI → argument 1

RSI → argument 2

RDX → argument 3

RCX → argument 4

R8  → argument 5

R9  → argument 6

RSP → stack pointer

RBP → base/frame pointer

RIP → instruction pointer

এগুলো **মুখস্থ না করে ব্যবহার করে শিখবে।**

---

# 17. 🎯 RDI কেন এত গুরুত্বপূর্ণ?

ধরো:

```
foo(123);
```

x86-64 Linux calling convention অনুযায়ী প্রথম argument সাধারণত:

```
RDI = 123
```

তাই ROP-তে:

```
pop rdi
```

ret

gadget অত্যন্ত গুরুত্বপূর্ণ।

---

# 18. 🔧 Assembly

Pwn-এর জন্য শুরুতে এই instructions master করো:

```
mov
```

lea

push

pop

call

ret

cmp

test

jmp

je

jne

---

# 19. `mov`

```
mov rax, rdi
```

মানে:

```
RAX ← RDI
```

অর্থাৎ RDI-এর value copy হচ্ছে।

---

# 20. `lea`

```
lea rax, [rbp-0x20]
```

এখানে address calculation হচ্ছে।

`lea` দেখে সবসময় memory থেকে value load হচ্ছে ধরে নেবে না।

---

# 21. `push` / `pop`

```
push rax
```

Stack-এ value রাখে।

```
pop rax
```

Stack থেকে value নিয়ে RAX-এ রাখে।

Conceptually:

```
push
```

 ↓

stack

pop

 ↓

register

---

# 22. `call`

Function call-এর জন্য:

```
call function
```

Return করার information stack-এর মাধ্যমে manage করা হয়।

---

# 23. `ret`

সবচেয়ে গুরুত্বপূর্ণ instruction:

```
ret
```

Conceptually:

```
stack-এর top
```

     ↓

return address

     ↓

RIP

এই কারণেই stack overflow-এর সময় saved return address গুরুত্বপূর্ণ।

---

# 24. 📐 Calling Convention

System V AMD64:

```
argument 1 → RDI
```

argument 2 → RSI

argument 3 → RDX

argument 4 → RCX

argument 5 → R8

argument 6 → R9

return value → RAX

Example:

```
long add(long a, long b) {
```

return a + b;

}

Function entry:

```
RDI = a
```

RSI = b

Return:

```
RAX = a+b
```

---

# 25. 🧱 Stack Frame

ধরো:

```
void vuln() {
```

char buf[32];

}

Simplified:

```
Higher Address
```

┌───────────────────┐

│ Saved RIP         │

├───────────────────┤

│ Saved RBP         │

├───────────────────┤

│ Local variables   │

│ buf               │

└───────────────────┘

Lower Address

Compiler optimization/alignment অনুযায়ী exact layout বদলাতে পারে।

---

# 26. Function Prologue

Common:

```
push rbp
```

mov rbp, rsp

sub rsp, 0x20

Conceptually:

```
save old frame
```

      ↓

create new frame

      ↓

reserve local space

---

# 27. Function Epilogue

Common:

```
leave
```

ret

তারপর function return করে।

---

# 28. 🐞 GDB

Pwn-এর সবচেয়ে important toolগুলোর একটি।

Start:

```
gdb ./chall
```

---

# 29. Run

```
run
```

Argument:

```
run AAAA
```

---

# 30. Breakpoint

```
break main
```

Address:

```
break *0x401234
```

---

# 31. Continue

```
continue
```

---

# 32. Assembly দেখো

```
disassemble main
```

---

# 33. Registers

```
info registers
```

Specific:

```
p/x $rip
```

p/x $rsp

p/x $rbp

p/x $rdi

---

# 34. Stack দেখো

```
x/20gx $rsp
```

Meaning:

```
x  → examine
```

20 → 20 units

g  → 8-byte units

x  → hexadecimal

Bytes:

```
x/32bx $rsp
```

String:

```
x/s ADDRESS
```

---

# 35. Step

```
si
```

এক instruction step।

```
ni
```

Next instruction; সাধারণত function call-এর ভিতরে না ঢুকে এগোয়।

---

# 36. Backtrace

```
bt
```

Call stack দেখতে।

---

# 37. Frame

```
info frame
```

Current stack frame-এর information।

---

# 38. 🔍 Binary Recon

Challenge পেলে:

```
file ./chall
```

checksec ./chall

strings ./chall

nm ./chall

তারপর:

```
gdb ./chall
```

ভিতরে:

```
info functions
```

তারপর relevant function:

```
disassemble vuln
```

---

# 39. 💥 Buffer Overflow

Classic vulnerable code:

```
void vuln(void) {
```

char buf[32];

gets(buf);

}

Problem:

```
Input size
```

    ↓

32 bytes-এর বেশি

    ↓

buffer-এর বাইরে write

Concept:

```
Input
```

 ↓

┌───────────┬───────────┬─────────────┐

│  buffer   │ saved RBP │ saved RIP   │

└───────────┴───────────┴─────────────┘

                           ↑

                       target

---

# 40. 🎯 Offset

Offset = input-এর beginning থেকে target পর্যন্ত byte count।

ধরো:

```
AAAAAAAAAAAAAAAAAAAAAAAA
```

তারপর target।

তোমাকে জানতে হবে:

```
কত byte পরে saved RIP?
```

এটাই offset।

---

# 41. Cyclic Pattern

Pwntools:

```
from pwn import *
```

pattern = cyclic(200)

print(pattern)

Crash হওয়ার পর observed value থেকে:

```
cyclic_find(value)
```

দিয়ে offset বের করা যায়।

---

# 42. Little Endian

x86-64 সাধারণত little-endian।

Address:

```
0x401234
```

Memory byte order conceptually:

```
34 12 40 00 ...
```

তাই address payload-এ:

```
p64(0x401234)
```

ব্যবহার করবে।

---

# 43. 🏆 Ret2win

Beginner Pwn-এর সবচেয়ে important exercise।

Source:

```
#include <stdio.h>
```

void win(void) {

puts("WIN");

}

void vuln(void) {

char buf[32];

gets(buf);

}

int main(void) {

vuln();

}

Concept:

```
overflow
```

   ↓

saved RIP overwrite

   ↓

win()

---

# 44. Ret2win Recon

প্রথমে:

```
checksec ./chall
```

তারপর:

```
p win
```

অথবা:

```
info functions
```

Target:

```
win address
```

তারপর offset।

---

# 45. Ret2win Payload

Conceptually:

```
payload = b"A" * offset
```

payload += p64(win)

মানে:

```
AAAA...
```

  ↓

RIP পর্যন্ত padding

  ↓

win address

---

# 46. 🐍 Pwntools

Start:

```
from pwn import *
```

Binary:

```
elf = ELF("./chall")
```

Local:

```
p = process("./chall")
```

Send:

```
p.send(b"AAAA")
```

Line:

```
p.sendline(b"AAAA")
```

Receive:

```
p.recv()
```

Until:

```
p.recvuntil(b"> ")
```

Interactive:

```
p.interactive()
```

---

# 47. Packing

64-bit:

```
p64(address)
```

32-bit:

```
p32(address)
```

Unpack:

```
u64(data)
```

এগুলো Pwn script-এর daily tools।

---

# 48. 🔗 ROP

ROP = Return-Oriented Programming।

Existing code-এর ছোট instruction sequence ব্যবহার করে নতুন control-flow chain বানানো হয়।

এগুলোকে বলা হয়:

```
Gadget
```

Example:

```
pop rdi
```

ret

---

# 49. `pop rdi ; ret`

Stack:

```
┌─────────────────────┐
```

│ pop rdi ; ret       │

├─────────────────────┤

│ desired value       │

├─────────────────────┤

│ next address         │

└─────────────────────┘

Execution:

```
pop rdi
```

   ↓

RDI = desired value

   ↓

ret

   ↓

next address

---

# 50. ROP Mental Model

সবচেয়ে গুরুত্বপূর্ণ:

```
RSP → stack
```

ret:

    RIP = [RSP]

    RSP += 8

pop rdi:

    RDI = [RSP]

    RSP += 8

অর্থাৎ ROP মূলত stack-এর ওপর control করে sequence execute করানো।

---

# 51. Gadget খোঁজা

Tool:

```
ROPgadget --binary ./chall
```

Useful gadget:

```
pop rdi ; ret
```

ret

pop rsi ; ret

pop rdx ; ret

সব binary-তে সব gadget থাকবে না।

---

# 52. Pwntools ROP

```
from pwn import *
```

elf = ELF("./chall")

rop = ROP(elf)

Gadget:

```
rop.find_gadget(["pop rdi", "ret"])
```

Chain inspect:

```
print(rop.dump())
```

---

# 53. Stack Alignment

64-bit ABI-তে stack alignment গুরুত্বপূর্ণ।

কখনো ROP chain-এর মাঝখানে:

```
ret
```

gadget ব্যবহার করতে হতে পারে alignment ঠিক করার জন্য।

কিন্তু blindly `ret` যোগ করবে না—GDB দিয়ে verify করবে।

---

# 54. 🕵️ Information Leak

Advanced Pwn-এর সবচেয়ে important pattern:

```
Randomized address
```

       ↓

Leak address

       ↓

Calculate base

       ↓

Use known offsets

       ↓

Exploit

Common targets:

```
libc
```

stack

PIE

GOT

---

# 55. GOT / PLT

Dynamic linking-এর সময়:

```
Binary
```

  ↓

PLT

  ↓

GOT

  ↓

Library

Common imported functions:

```
puts
```

printf

read

write

Classic Pwn challenge-এ GOT-related leak দেখা যায়।

---

# 56. ret2libc

Classic progression:

```
Leak libc address
```

       ↓

Calculate libc base

       ↓

Find function/gadget addresses

       ↓

ROP

Formula:

```
libc_base = leaked_address - known_offset
```

তারপর:

```
function_address
```

\= libc\_base + function\_offset

---

# 57. Format String

Dangerous:

```
printf(user_input);
```

Safer:

```
printf("%s", user_input);
```

Potentially useful format specifiers:

```
%p
```

%x

%s

%n

Format string bugs দিয়ে information leak বা কিছু পরিস্থিতিতে controlled write সম্ভব হতে পারে।

প্রথমে শুধু leak mechanics শিখবে।

---

# 58. 🗃️ Heap Pwn

Stack-এর পরে:

```
malloc
```

free

তারপর:

```
chunk
```

tcache

fastbin

unsorted bin

Vulnerabilities:

```
Use-After-Free
```

Double Free

Heap Overflow

Out-of-Bounds

তারপর:

```
Tcache Poisoning
```

Heap অনেক বেশি complex, তাই foundation solid হওয়ার আগে শুরু করো না।

---

# 59. 🔄 Full Pwn Workflow

একটা challenge পেলেই:

```
                 ┌──────────────┐
```

                 │ ./chall      │

                 └──────┬───────┘

                        ↓

                    checksec

                        ↓

                 Run normally

                        ↓

                Find input point

                        ↓

               Reverse / GDB

                        ↓

             Find vulnerability

                        ↓

             Determine primitive

                        ↓

          ┌─────────────┴─────────────┐

          ↓                           ↓

      Stack BOF                    Format

          ↓                           ↓

       Offset                      Leak

          ↓                           ↓

      RIP control                 Write/ROP

          ↓

      Ret2win / ROP

          ↓

       Success

---

# 60. 🧪 Local Practice Strategy

প্রথমে নিজের toy binary বানাও।

### Level 1

```
Pointer
```

### Level 2

```
Stack inspection
```

### Level 3

```
Assembly
```

### Level 4

```
Intentional buffer overflow
```

### Level 5

```
Ret2win
```

### Level 6

```
ROP
```

### Level 7

```
PIE + leak
```

### Level 8

```
ret2libc
```

### Level 9

```
Format string
```

### Level 10

```
Heap
```

---

# 61. 🧩 Pwn Challenge Analysis Template

প্রতিটা challenge-এর জন্য নিজের notes-এ এই format রাখো:

```
[Challenge]
```

Architecture:

    x86 / x86-64 / ARM

Protections:

    NX:

    PIE:

    Canary:

    RELRO:

Input:

    কোথায় input নেয়?

Vulnerability:

    কী bug?

Primitive:

    Read?

    Write?

    Control RIP?

Offset:

    ?

Important addresses:

    vuln:

    win:

    gadget:

Plan:

    1\.

    2\.

    3\.

Payload:

    ...

Result:

    ...

এভাবে note করলে কয়েক মাস পরে পুরনো challenge revise করা অনেক সহজ হবে।

---

# 62. 🚨 Exploit কাজ না করলে

এই checklist:

```
[ ] Architecture ঠিক?
```

[ ] Binary ঠিক?

[ ] checksec দেখেছি?

[ ] Offset ঠিক?

[ ] Endianness ঠিক?

[ ] Address ঠিক?

[ ] PIE আছে?

[ ] ASLR issue?

[ ] Canary আছে?

[ ] ROP gadget ঠিক?

[ ] Stack alignment ঠিক?

[ ] Input newline সমস্যা?

[ ] Local/remote environment আলাদা?

সবচেয়ে গুরুত্বপূর্ণ debugging rule:

> **Exploit fail করলে payload randomভাবে পরিবর্তন না করে GDB-তে দেখো ঠিক কোথায় state ভুল হচ্ছে।**

---

# 63. 🧠 20 প্রশ্নের Final Test

নিজে answer করতে পারো কিনা দেখো:

```
1. Pointer কী?
```

2\. &x কী?

3\. \*p কী?

4\. Stack কী?

5\. Heap কী?

6\. RSP কী?

7\. RBP কী?

8\. RIP কী?

9\. RDI কী?

10\. call কী করে?

11\. ret কী করে?

12\. Saved RIP কী?

13\. Buffer overflow কী?

14\. Offset কী?

15\. Little endian কী?

16\. p64() কেন?

17\. Ret2win কী?

18\. ROP gadget কী?

19\. pop rdi; ret কী করে?

20\. Calling convention ROP-এ কেন গুরুত্বপূর্ণ?

যদি এগুলোর উত্তর **না দেখে পরিষ্কারভাবে explain** করতে পারো, তাহলে beginner foundation ভালো।

---

# 64. ⭐ Pwn-এর সবচেয়ে জরুরি Cheatsheet

```
REGISTERS
```

────────────────────────

RAX → return

RDI → arg1

RSI → arg2

RDX → arg3

RCX → arg4

R8  → arg5

R9  → arg6

RSP → stack

RBP → frame

RIP → instruction



ASSEMBLY

────────────────────────

mov   → copy

lea   → address calculation

push  → stack-এ রাখে

pop   → stack থেকে নেয়

call  → function call

ret   → return

cmp   → compare

test  → bit/test condition

jmp   → jump



GDB

────────────────────────

run

break main

continue

si

ni

info registers

disassemble main

x/20gx $rsp

x/32bx $rsp

x/s ADDRESS

bt

info frame

p/x $rip



RECON

────────────────────────

file ./chall

checksec ./chall

strings ./chall

nm ./chall

readelf -h ./chall

readelf -s ./chall

objdump -d ./chall



PWNTOOLS

────────────────────────

from pwn import \*

ELF()

process()

remote()

send()

sendline()

recv()

recvuntil()

p64()

u64()

cyclic()

cyclic\_find()

ROP()

interactive()



EXPLOIT FLOW

────────────────────────

Bug

 ↓

Crash

 ↓

Offset

 ↓

RIP control

 ↓

Target

 ↓

Ret2win

 ↓

ROP

 ↓

Leak

 ↓

ret2libc

---

# 65. 🏁 তোমার প্রথম Milestone

**এই ৭টা perfect করো:**

```
1. C Pointer
```

2\. x86-64 Register

3\. Stack

4\. GDB

5\. Buffer Overflow

6\. Ret2win

7\. ROP

তারপর:

```
NX
```

 ↓

PIE

 ↓

ASLR

 ↓

Information Leak

 ↓

GOT/PLT

 ↓

ret2libc

 ↓

Canary

 ↓

Format String

 ↓

Heap

### Golden Rule

```
Theory
```

  ↓

নিজে ছোট C program লেখো

  ↓

Compile

  ↓

GDB

  ↓

Assembly দেখো

  ↓

Memory দেখো

  ↓

Crash বুঝো

  ↓

CTF challenge solve করো

**Pwn মুখস্থ করার জিনিস না—memory + registers + control flow চোখে দেখতে শেখার জিনিস।** এই তিনটা পরিষ্কার হয়ে গেলে বাকি exploit technique অনেক সহজ হয়ে যায়।


---

# 66. 🛠️ Pwn Lab Setup

A beginner-friendly Linux environment should have these tools:

```bash
sudo apt update
sudo apt install -y gcc gdb binutils file binutils-common \
    python3 python3-pip python3-venv git
```

Pwntools:

```bash
python3 -m pip install --user pwntools
```

Useful optional tools:

```bash
ROPgadget --help
checksec --help
```

> Tool installation can vary by distro. For CTF practice, Kali Linux, Ubuntu, or another Debian-based Linux VM is convenient.

---

# 67. 🧪 Compile Your Own Vulnerable Lab

For learning, create intentionally vulnerable binaries locally instead of testing random real systems.

Example:

```c
#include <stdio.h>

void win(void) {
    puts("You reached win()!");
}

void vuln(void) {
    char buf[32];
    puts("Input:");
    gets(buf);
}

int main(void) {
    vuln();
    return 0;
}
```

Compile a simple lab binary:

```bash
gcc -o chall chall.c -fno-stack-protector -no-pie
```

Then inspect it:

```bash
file ./chall
checksec ./chall
```

### Why these flags?

```text
-fno-stack-protector → removes the compiler stack canary for this toy lab
-no-pie              → makes the executable easier to study with fixed addresses
```

These options are useful for understanding the basic mechanics. After learning the basics, practice again with protections enabled.

---

# 68. 🔬 Protected vs Unprotected Binary

A useful learning progression is:

```text
No Canary + No PIE
        ↓
Understand Stack Overflow
        ↓
Ret2win
        ↓
NX enabled
        ↓
ROP
        ↓
PIE + ASLR
        ↓
Information Leak
        ↓
Canary
        ↓
More advanced exploitation
```

Don't jump directly into the hardest setup.

---

# 69. 🧭 GDB Beginner Workflow

A simple routine:

```bash
gdb ./chall
```

Inside GDB:

```gdb
set disassembly-flavor intel
break main
run
disassemble main
info registers
```

When you reach the vulnerable function:

```gdb
disassemble vuln
break vuln
continue
```

Inspect stack:

```gdb
x/20gx $rsp
x/32bx $rsp
```

Inspect important registers:

```gdb
p/x $rip
p/x $rsp
p/x $rbp
p/x $rdi
```

Step through instructions:

```gdb
si
ni
```

See the call stack:

```gdb
bt
```

### Golden GDB habit

Before changing an exploit, answer these three questions:

```text
1. Where is my input?
2. What value changed unexpectedly?
3. Which instruction caused the change?
```

---

# 70. 🧠 Crash → Control → Execute

For a basic stack overflow, think in three stages:

```text
CRASH
  ↓
Program crashes with controlled input
  ↓
CONTROL
  ↓
Determine the exact offset and control saved RIP
  ↓
EXECUTE
  ↓
Redirect execution to a valid target
```

For Ret2win:

```text
Input
  ↓
Padding
  ↓
Saved RIP
  ↓
win()
```

For ROP:

```text
Input
  ↓
Padding
  ↓
Gadget
  ↓
Argument setup
  ↓
Next gadget/function
```

This mental model is more important than memorizing payloads.

---

# 71. 🧩 Common Pwn Terms

| Term | Simple meaning |
|---|---|
| Vulnerability | A bug that can be abused |
| Primitive | What control the bug gives you |
| Read primitive | Ability to read useful data |
| Write primitive | Ability to modify data |
| RIP control | Ability to influence execution flow |
| Leak | Getting an address/value that should be hidden |
| Gadget | Small existing instruction sequence ending in `ret` |
| ROP chain | Multiple gadgets arranged on the stack |
| libc | Common Linux C library |
| PIE | Randomizable executable base |
| ASLR | Randomizes memory locations |
| NX | Makes certain memory regions non-executable |
| Canary | Detects some stack corruption |
| GOT | Table used for dynamically linked addresses |
| PLT | Stubs used for dynamic function calls |

---

# 72. 🔎 Recon Decision Tree

When you receive a challenge:

```text
                 Start
                   │
                   ▼
                checksec
                   │
          ┌────────┴────────┐
          ▼                 ▼
      Canary?            No Canary?
          │                 │
       inspect          inspect input
          │                 │
          └───────┬─────────┘
                  ▼
             Find bug
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
      BOF      Format     Other bug
        │       String
        ▼
    Find offset
        │
        ▼
   Can control RIP?
        │
   ┌────┴────┐
   ▼         ▼
  Yes        No
   │       Analyze
   ▼       primitive
Ret2win /
  ROP
```

---

# 73. 🧰 Minimal Pwntools Template

Use a small template instead of writing everything from scratch:

```python
from pwn import *

context.binary = elf = ELF("./chall")
context.log_level = "info"

p = process("./chall")

# Example:
# offset = ...
# win = elf.symbols["win"]
# payload = b"A" * offset + p64(win)
# p.sendline(payload)

p.interactive()
```

For a remote CTF target, the connection details should come from the challenge itself:

```python
p = remote("HOST", PORT)
```

Keep local and remote exploitation separate while debugging.

---

# 74. 🧪 Better Offset Workflow

Instead of guessing the offset:

```text
Generate cyclic pattern
        ↓
Send pattern
        ↓
Crash
        ↓
Inspect RIP / stack
        ↓
Find matching pattern value
        ↓
Calculate offset
        ↓
Verify with a small controlled payload
```

Pwntools example:

```python
from pwn import *

pattern = cyclic(200)
print(pattern)

# After observing the overwritten value:
# print(cyclic_find(observed_value))
```

Always verify the result in GDB before building the final payload.

---

# 75. 🧱 Stack Layout: Don't Assume Exact Offsets

A common beginner mistake is assuming:

```text
buf[32]
+
saved RBP = 8
=
RIP offset = 40
```

Sometimes that is correct, but **not always**.

Compiler behavior, alignment, optimization, extra local variables, and stack layout can change the exact distance.

Therefore:

```text
Source code estimate
        ↓
GDB observation
        ↓
Cyclic pattern
        ↓
Confirmed offset
```

The confirmed runtime layout is what matters.

---

# 76. 🧠 Common Beginner Mistakes

### Mistake 1 — Guessing addresses

Don't assume an address is correct because it appeared in another run.

Check:

```gdb
p/x ADDRESS
info proc mappings
```

### Mistake 2 — Ignoring protections

Always start with:

```bash
checksec ./chall
```

### Mistake 3 — Changing payload randomly

Use GDB and identify the exact failure point.

### Mistake 4 — Forgetting architecture

Check:

```bash
file ./chall
```

### Mistake 5 — Forgetting endianness

Use:

```python
p64(address)
```

instead of manually typing bytes.

### Mistake 6 — Ignoring stack alignment

If a 64-bit ROP chain behaves strangely, inspect alignment.

### Mistake 7 — Jumping to Heap Pwn too early

Master:

```text
C → Memory → Assembly → GDB → BOF → Ret2win → ROP
```

first.

---

# 77. 📚 Learning Order

A clean learning roadmap:

```text
Phase 1 — C
├── Variables
├── Arrays
├── Strings
├── Pointers
└── Functions

Phase 2 — Linux
├── Processes
├── File descriptors
├── ELF
├── Permissions
└── Basic shell

Phase 3 — Assembly
├── Registers
├── mov
├── lea
├── push/pop
├── call
├── ret
└── cmp/test/jump

Phase 4 — Debugging
├── GDB
├── Breakpoints
├── Registers
├── Stack
├── Memory
└── Backtrace

Phase 5 — Stack Pwn
├── Buffer overflow
├── Offset
├── RIP control
└── Ret2win

Phase 6 — ROP
├── Gadgets
├── pop rdi ; ret
├── Arguments
├── Stack alignment
└── ROP chain

Phase 7 — Mitigations
├── NX
├── PIE
├── ASLR
├── Canary
└── RELRO

Phase 8 — Advanced
├── Information leaks
├── GOT/PLT
├── ret2libc
├── Format string
└── Heap
```

---

# 78. 📝 Per-Challenge Quick Notes

Copy this for every new challenge:

```text
Challenge:
Binary:
Architecture:

checksec:
    NX:
    PIE:
    Canary:
    RELRO:

Input:
    Where?
    How much?

Bug:
    What is vulnerable?

Primitive:
    Read:
    Write:
    RIP control:

Offset:

Important symbols:
    vuln:
    win:
    main:

Useful gadgets:
    pop rdi ; ret:
    ret:

Plan:
    1.
    2.
    3.

Debugging notes:

Final result:
```

---

# 79. 🎯 Beginner Pwn Completion Checklist

```text
[ ] I can explain a pointer
[ ] I understand & and *
[ ] I understand stack vs heap
[ ] I know RSP, RBP and RIP
[ ] I understand RDI as argument 1
[ ] I can read basic x86-64 assembly
[ ] I can start and use GDB
[ ] I can inspect registers
[ ] I can inspect stack memory
[ ] I can use checksec
[ ] I can identify a basic stack overflow
[ ] I can calculate an offset
[ ] I understand little endian
[ ] I understand saved RIP
[ ] I can solve a basic Ret2win
[ ] I understand pop rdi ; ret
[ ] I can build a basic ROP chain
[ ] I understand NX
[ ] I understand PIE and ASLR
[ ] I understand why leaks are useful
[ ] I understand the basic GOT/PLT idea
[ ] I understand the basic ret2libc idea
[ ] I can explain a format string bug
[ ] I know why Heap Pwn comes later
```

---

# 80. 🏁 Final Mental Model

Don't memorize Pwn as a collection of commands.

Think:

```text
                PROGRAM
                   │
                   ▼
               MEMORY
                   │
                   ▼
              BUG / BOUNDARY
                   │
                   ▼
               PRIMITIVE
                   │
          ┌────────┼────────┐
          ▼        ▼        ▼
        READ     WRITE     CONTROL
          │        │        │
          └────────┼────────┘
                   ▼
              INFORMATION
                / CONTROL
                   │
                   ▼
             EXECUTION FLOW
                   │
          ┌────────┴────────┐
          ▼                 ▼
       Ret2win              ROP
          │                 │
          └────────┬────────┘
                   ▼
              Advanced Pwn
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
    Leak       ret2libc      Heap
```

The core skill is:

> **See the memory → understand the registers → understand the control flow → identify what the bug gives you → turn that primitive into the challenge goal.**

Use this handbook only for CTFs, labs, and binaries you are authorized to test.
