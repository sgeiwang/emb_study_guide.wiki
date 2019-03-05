# Table of contents

# Type qualifiers
Type qualifiers are keywords that are used to modify the properties of a variable. As of 2014 and C11, there are four type qualifiers in standard C:
1. `const` (C89)
2. `volatile` (C89)
3. `restrict` (C99)
4. `_Atomic` (C11)
## `const`
Indicates that the data is read only and cannot be modified. The compiler will provide a diagnostic at any attempts to do so.
```c
// Set up a reference to a read-only hardware register that is
// mapped in a hard-coded memory location.
const volatile int & hardwareRegister  = *reinterpret_cast<int*>(0x8000);

int currentValue = hardwareRegister; // Read the memory location
int newValue = hardwareRegister;     // Read it again

hardwareRegister = 5; // Error, cannot write to a const location
```
## `volatile`
Warns the compiler than an interrupt routine might change the value of a variable so that the compiler will not optimize the code in a way that will make it fail.

## `restrict`
Indicates that for the lifetime of the pointer, only the pointer itself or a value directly derived from it (e.g., ptr + 1) will be used to access the object to which it points. This limits the effects of pointer aliasing and aides optimizations.

```c
void updatePtrs(size_t *ptrA, size_t *ptrB, size_t *val)
{
  *ptrA += *val;
  *ptrB += *val;
}
```
> **Without** `restrict`: pointers `ptrA`, `ptrB`, and `val` might refer to the same memory location, so the compiler may generate less optimal code.

```asm
load R1 ← *val    ; Fetch from memory the value at address val
load R2 ← *ptrA   ; Fetch from memory the value at address ptrA
add R2 += R1      ; Perform addition
store R2 → *ptrA  ; Update the value in memory location at ptrA
load R2 ← *ptrB   ; 'load' may have to wait until preceding 'store' completes
load R1 ← *val    ; Have to load a second time to ensure consistency
add R2 += R1
store R2 → *ptrB
```
> **With** `restrict`: the compiler is allowed to assume that `ptrA`, `ptrB`, and `val` point to different locations and updating one pointer will not affect the other pointers.
```c
void updatePtrs(size_t *ptrA, size_t *ptrB, size_t *val)
{
  *ptrA += *val;
  *ptrB += *val;
}
```
```asm
load R1 ← *val    ; Note that val is now only loaded once
load R2 ← *ptrA   ; Also, all 'load's in the beginning ...
load R3 ← *ptrB
add R2 += R1
add R3 += R1
store R2 → *ptrA  ; ... all 'store's in the end.
store R3 → *ptrB
```

# Storage class specifiers
Storage class specifiers define the storage duration and linkage of objects and functions. There are four storage class specifiers in standard C:
1. `auto`
2. `register`
3. `static`
4. `extern`
## `auto`
- **Lifetime:** Block (stack)
- **Visibility:** Block
- **Usage:** Default for function-local variables, so rarely used.
## `register`
- **Lifetime:** Block (stack or CPU register)
- **Visibility:** Block
- **Usage:** Used to define local variables that should be stored in a register instead of RAM. This means that the variable has a maximum size equal to the register size (usually one word) and can't have the unary '&' operator applied to it (as it does not have a memory location). `register` should only be used for variables that require quick access such as counters.
## `static`
- **Lifetime:** Program
- **Visibility:** Translation unit (source file)
- **Usage:** Default for function-local variables, so rarely used.
## `extern`
- **Lifetime:** Program
- **Visibility:** Whole program
- **Usage:** Used to define local variables that should be stored in a register instead of RAM. This means that the variable has a maximum size equal to the register size (usually one word) and can't have the unary '&' operator applied to it (as it does not have a memory location). register should only be used for variables that require quick access such as counters.

## Linkage
Linkage
Linkage refers to the ability of an identifier (variable or function) to be referred to in other scopes. If a variable or function with the same identifier is declared in several scopes, but cannot be referred to from all of them, then several instances of the variable are generated. The following linkages are recognized:

no linkage. The identifier can be referred to only from the scope it is in. All function parameters and all non-extern block-scope variables (including the ones declared static) have this linkage.
internal linkage. The identifier can be referred to from all scopes in the current translation unit. All static file-scope identifiers (both functions and variables) have this linkage.
external linkage. The identifier can be referred to from any other translation units in the entire program. All non-static functions, all extern variables (unless earlier declared static), and all file-scope non-static variables have this linkage.