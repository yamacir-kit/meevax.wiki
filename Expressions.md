# Layer-0

## Primitive Expression Types
| Form | Description |
|:-|:-
| *variable* | Implicit variable reference
| (*operator* *operand1* ...) |
| (**lambda** *formals* *body*) |
| (**if** *test* *consequent* *alternate*) |
| (**if** *test* *consequent*) |
| (**quote** *datum*) |
| (**set!** *variable* *expression*) |

# Layer-1

## Derived Expression Types
| Form | Description |
|:-|:-|
| (**conditional** *clause1* *clause2* ...) |
| (**case** *key* *clause1* *clause2*)
| (**and** *test1* ...)

## Lists
| Form | Description |
|:-|:-|
| (**null?** *object*)
| (**list?** *object*)
| (**list-of** *object* ...)
| (**list-of-size** *k*)
| (**list-of-size** *k* *fill*)
| (**list-length** *list*)
| (**list-append** *list*)
| (**list-reverse** *list*)
| (**list-tail** *list* *k*)
