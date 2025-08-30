# Partas.Fable.PluginHelper

Boiler plate helpers for Fable Plugin development (with JavaScript since we just ignore types), ~~just download the package and you can access its helpers via `Fable.AST.Fable`~~ just copy paste the contents of `Program.fs` (not worth packaging as of yet).


## Creating expressions

Simplified expression creation for Jsx and others. All expressions have ranges and types of `None` and `Any` respectively.

### AstUtils

```fsharp
AstUtils.Value( 5 ): Expr
AstUtils.Value ( "const" ): Expr
AstUtils.Value ( false ): Expr
AstUtils.Value (0.5): Expr
AstUtils.Sequential(expr1, expr2, expr3, ..., exprN): Expr
AstUtils.Import(selector, path): Expr
AstUtils.Unit: Expr
AstUtils.Null: Expr
AstUtils.Object([
    "numField", AstUtils.Value(5)
    "stringField", AstUtils.Value( "day" )
  ]): Expr
AstUtils.Ident("sim"): Expr
AstUtils.EmitStatement( "let x = $0" ): CallInfo -> Expr
AstUtils.EmitStatement( "let x = $0", callinfo ): Expr
AstUtils.Emit( ... same as above )
AstUtils.EmitPure("3 + 5"): Expr
AstUtils.EmitPureStatement("let x = 3 + 5"): Expr
AstUtils.GetProp("someIdent", "fieldName"): Expr // `someIdent.fieldName`
AstUtils.GetProp(identObject, "fieldName"): Expr
AstUtils.Flatten(exprList): Expr
```

### JsxUtils

This contains helpers to create key value pairs, key value pairs with value typecast
to any, references to the DeclaredType for JSX.Element, and create jsx func in fable library.

However, the most useful member to use is:

```fsharp
type JsxUtils =
    static member CreateElement
        (tagName: string | Expr,
         properties: (string * Expr) list,
         children: Expr list): Expr
// ...
JsxUtils.CreateElement("div", keyValList, childrenExprs): Expr
```

### Patterns

Module with commonly used patterns in plugin development

* `Patterns.StartsWith` and `Patterns.EndsWith` will match on strings that start or end with the given string
* `Patterns.StartsWithTrimmed` and `Patterns.EndsWithTrimmed` are the same as above, but they will return the matched string, with the match trimmed (useful for matching identifiers with "_$ctor" etc)
* `Patterns.ExprTypeCastDrill` will get you straight to the first type expression node that is not a type cast
* `Patterns.GetDeclaredType` will try to find a declared type node (ie not a tuple, option, list, array type node etc)
* `Patterns.EntityRefHasAttribute` will match an entityRef with the given attribute name (it will also need the PluginHelper passed to it) and returns the attribute object that was matched
* `Patterns.TypeHasAttribute` is similar to above, but for type nodes/objects

### StringUtils

A single helper that will remove reserved identifiers such as `'` and `'1`

```fsharp
StringUtils.TrimReservedIdentifiers: string -> string
```
