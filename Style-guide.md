In order to make the code more readable, we attempt to use a consistent style of coding. Two scripts, `tools/check_style.py` and `tools/fix_style.py`, work to help with keeping to this style. 

`tools/fix_style.py` edits files in-place to try to be consistent with the style guide. However, this script is by no means infallible, and tends to make some unhelpful edits. When using this script (by invoking `python tools/fix_style.py filename`, it is strongly recommended to have a backup of the file to revert to in case this script wrongly edits.

`tools/check_style.py` is a less aggressive script, that only checks a very few aspects of the styling. This is used within the testsuite to check the style. This works by creating a version of the source file which has been edited to ensure it passes certain tests. If this copy matches the original file, then the test passes. This script is safe to use, as it only writes to a `.cmp` file rather than the original. However, this script also doesn't cover all aspects of styling, so may miss some things.

Recommended usage is to only use `tools/fix_style.py` very infrequently, when making major changes, or when converting a source file from an old version. Otherwise, just use `tools/check_style.py` before submitting each PR, to check it meets those aspects of the style guide.

***
# Style guide recommendations
## General principles
* All code should be within a module structure, except the main program. In our case, due to a complicating factor with linking to CVODE, we also place `FCVFUN()` and `FCVJTIMES()` within the main file `atchem.f90`.
* Code is write in free-form Fortran, so source files should end in `.f90`
* Use two spaces to indent blocks
* Comment each procedure with a high-level explanation of what that procedure does.
* Comment at the top of each file with author, date, purpose of code.
* Anything in comments is not touched by the style guide, although common sense rules, and any code within comments should probably follow the rules below.

## Specific recommendations
* All **keywords** are lowercase, e.g. `if then`, `call`, `module`, `integer`, `real`, `only`, `intrinsic`. This also includes `(kind=XX)` and `(len=XX)` statements.
* All **intrinsic** function names are lowercase, e.g. `trim`, 'adjustl', 'adjustr`.
* **Relational operators** should use `>=`, `==` rather than `.GE.`, `.EQ.`.
* `=` should be surrounded by one space when used as assignment, except in the cases of `(kind=XX)` and `(len=XX)` where no spaces should be used.
* **Mathematical operators** should be surrounded by one space, e.g. `*`, `-`, `+`, `**`.
  * The case of scientific number notation requires no spaces around the `+` or `-`, e.g. `1.5e-9`.
* **Variables** begin with lowercase, while **procedures** (that is, subroutines and functions) begin with uppercase. An exception is **third-party functions**, which should be uppercase. Use either CamelCase or underscores to write multiple-word identifiers.
* Capitalise names of **constants** (Fortran calls these `parameter`s), e.g. `DP`, `NPI`.
* **All procedures and modules** should include the 'implicit none' statement.
* All variable **declarations** should include the `::` notation.
* All procedure dummy arguments should include an **intent** statement in their declaration.
* `call` statements, and the definitions of all procedures should contain **one** space inside the brackets before the first argument and after the last argument, e.g. `call function_name( arg1, arg2 )`, `subroutine subroutine_name( arg1 )`
* Functions calls, and array indices have **no such space** before the first argument or after the last argument.
