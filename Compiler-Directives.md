# Compiler Directives

The LFR compiler supports different kinds of compiler directives that allow the user to quickly perform operations that can help dictate the netlist optimization and synthesis process.

In order to declare a compiler directive, the user must declare the directive in the following format:

```
#<directive> <arg-1> <arg-2> ... <arg-n>
```

The presence of compiler directives ensures that the architecture synthesis process can be extended in the future with additional features.

## `MAP` Directive

The `MAP` directive allow the user to explicitly map an operator to a specific microfluidic component. 

### Example

```
#MAP  'MIXER' '~'
```

### Syntax

```
#MAP '<technology-string>' '<operator>'
```

### Arguments

1. `<technology-string>` - MINT component name
1. `<operator>` - Operator that needs to be overridden

## `CONSTRAIN` Directive

The `CONSTRAINT` directive  allows the user to attribute performance requirements for each of the components/operators during the architecture synthesis process.

Coming Soon...


