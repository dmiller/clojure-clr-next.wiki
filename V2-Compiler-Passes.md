* Pass 0: Lexical analysis
* Pass 1: Local variable identification and macroexpansion
* Pass 2: TBD

### Pass 0: Lexical analysis

Done by the Lisp reader.  'Nuff said.

### Pass1: Local variable identification and macroexpansion

Hard to go further without knowing the code to be compiled.  This involves macroexpansion to all levels.  Examining a form `(op arg1 arg2 ... )`, there are several possibilities:

1. `op` is a _special form_
1. `op` signifies a macro
1. `op` is of the form `.name`
1. `op` is a symbol of the form `ns/name` where `ns` is an existing `Namespace` or alias for one in the `CurrentNamespace` and `ns` names a type
1. `op` is of the form `name.`
1. otherwise

Result of macroexpansion is, respectively,

1. the original form itself (no macroexpansion)
1. Result of calling `Var` identified by `op` on the entire form, the local variable environment, the `next` of the form.
1. `(. name arg1 arg2 ... )`  (host expression, either static or virtual method call, depending on whether `arg1` names a type
1. `(. ns name arg1 arg2 ...)`  (static method)
1. '(new name arg1 args 2 ... )` (new expression)
1. the original form itself (no macroexpansion)

Determining where `op` is a macro:

1. `op` is a `Symbol` and _not a local variable_
1. `op` is a `Var` or a `Symbol` naming a `Var`, the `Var` is marked as a macro and is not marked as private

By inspection, macroexpansion and the identification of local variable scopes are intertwined.  This pass must walk the form being compiled, keeping track of the local variable environment and macroexpanding along the way.

Output TBD:  could be a simple structure with local variable introduction nodes and expression nodes and leave it at that. Or, one could go to gross level of analysis as done by `Compiler.analyze` and bottom out with `SymbolExpr`, `KeywordExpr`, etc.









