[strlib](https://codeberg.org/jhxnnat/strlib) is a small strings implementation inspired by the [Simple Dynamic Strings](https://github.com/antirez/sds) library.
Strings are heap allocated, a header stores information like capacity and length, the rest is the actual string and it can be used with standart functions like printf.
Examples are on main.c. Still on development btw.

*issues:*
- unicode text bugs
