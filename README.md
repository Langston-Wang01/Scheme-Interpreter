# Scheme-Interpreter
Scheme Interpreter uses Python to implement an interpreter for a subset of the Scheme Language. Once implemented, the game Schememon will use the implemented interpreter to run.

This project is a part of UC Berkeley's CS61A: Structure and Interpretation of Computer Programs course and utilized mainly Python concepts, like recursion, OOP, etc. 

***All implementations from Problems 1-15 and EC 1 are entirely my own work.***

Again, since a lot of my implementations are scattered I will briefly state what I did.

***Implementations***

_Problem 1:_ Implemented the `define` and `lookup` method for the `Frame class` in `scheme_classes.py`

_Problem 2:_ Completed the `BuiltinProcedure` case within the `scheme_apply` function in `scheme_eval_apply.py`

_Problem 3:_ Implemented the `scheme_eval` function found in `scheme_eval_apply.py` to evaluate call expressions, not just special forms, self-evalauting expressions, and symbol lookup.

_Problem 4:_ Implemented the `do_define_form` function in `scheme_forms.py` to evalaugte `define` expressions where the first operand is a symbol. 
