# Scheme-Interpreter
A Python-based interpreter for a subset of the Scheme language. Once implemented, the game Schémémon runs entirely using this interpreter.

This project is part of UC Berkeley's CS61A: Structure and Interpretation of Computer Programs course and primarily used Python concepts, such as recursion and OOP. 

***All implementations from Problems 1-15 and EC 1 are entirely my own work.***

Below is a summary of the core components I implemented.

***Implementations***

_Problem 1:_ Implemented the `define` and `lookup` method for the `Frame class` in `scheme_classes.py`

_Problem 2:_ Completed the `BuiltinProcedure` case in the `scheme_apply` function within `scheme_eval_apply.py`

_Problem 3:_ Extended the `scheme_eval` function found in `scheme_eval_apply.py` to evaluate call expressions.

_Problem 4:_ Implemented the `do_define_form` function in `scheme_forms.py` to evaluate `define` expressions where the first operand is a symbol. 

_Problem 5:_ Implemented the `do_quote_form` function in `scheme_forms.py` to return unevaluated quoted expressions. ***(e.g, (quote (1 2 3)) -> (1 2 3))***

_Problem 6:_ Updated `eval_all` in `scheme_eval_apply.py` to support the `begin` special form. ***(begin evaluates all passed in expressions and returns the final value)***

_Problem 7:_ Implemented the `do_lambda_form` in `scheme_forms.py` to return a `LambdaProcedure` instance. 

_Problem 8:_ Implemented the `make_child_frame` method in the `Frame` class of `scheme_classes.py` to create new frames when calling user-defined functions. 

_Problem 9:_ Implemented the `LambdaProcedure` case in the `scheme_apply` function within `scheme_eval_apply.py` 

_Problem 10:_ Extended the `do_define_form` function in `scheme_forms.py` to support the shorthand procedure-definition syntax (define (f x) ...).

_Problem 11:_ Implemented `do_mu_form` in `scheme_forms.py` and the `MuProcedure` case within the `scheme_apply` in `scheme_eval_apply.py` to support dynamically scoped procedures.

_Problem 12:_ Added implementations for `do_and_form` and `do_or_form` in `scheme_forms.py`, enabling short-circuit behavior for `and` and `or` expressions

_Problem 13:_ Implemented `(enumerate s)` procedure in `questions.scm` to return a list of `(index value)` pairs beginning at index 0. 

_Problem 14:_ Implemented the `(get dict key)` and `(set dict key value)` procedures in `questions.scm` to retrieve and update key-value pairs within dictionary lists.

_Problem 15:_ Implemented `solution-code` in `questions.scm` to recursively replace blank placeholders (_____) in a Scheme expression with a provided solution expression.

_EC 1:_ Completed the `do_cond_form` in `scheme.forms.py` to correctly implement the `cond` procedure, which essentially acts as an `if-elif-else`.
