# Operations
```
S? V(a, b, T, H) A?
```

## S: _Schwiegerfamilie_
```
S = x--oo--x
```
At the beginning of the path we have a partnership.

## V: _Verwandschaft_
```
    +
    | \
    |  \ b
  a |   \
    |    x
    |
V = x
```
The path goes up via parent relationships to a pair of common ancestors, then it goes down via child relationship.
* `a = b = 0` : x-ego
* `b = 0` : x-parent
* `a = 0` : x-child
* `a = b`: x-sibling
* `a > b` : x-parent-sibling
* `a < b` : x-sibling-child

**Some special modifiers:**

### T: _Stieffamilie_
```
          ...
           |
    +--oo--x
    |
    |
T = x
```
Once, somewhere while travelling up we jump to a partner of a x-parent which is not ego's x-parent.

### H: _Halbfamilie_
There is no pair of common ancestors, but only one.

## A: _Angeheiratet_
```
A = x--oo--x
```
At the end of the path we have a partnership.

# Names

## V
| Relationship          | V Singular                                          | V Plural              |
| --------------------- | --------------------------------------------------- | --------------------- |
| **x-ego**             | _Ego_                                               | -                     |
| **x-parent**          | _`{{a prefix}}`-Vater/-Mutter_                      | _Eltern_              |
| **x-child** `b = 1`   | _Sohn/Tochter_                                      | _Kinder_              |
| **x-child** `b > 1`   |  _`{{b prefix without "groß"}}`-Enkel/-Enkelin_     | _Enkel_               |
| **x-sibling** `a = 1` | _Bruder/Schwester_                                  | _Geschwister_         |
| **x-sibling** `a > 1` | _Cousin/Cousine `{{a-1}}`. Grad_                    | _Cousin und Cousinen_ |
| **x-parent-sibling**  | _`{{(a-b) prefix}}`-Onkel/-Tante `{{b}}`. Grad_     | _Onkel und Tanten_    |
| **x-sibling-child**   | _`{{(b-a) prefix}}`-Neffe/-Nichte `{{a}}`. Grad_    | _Neffen und Nichten_  |

### Prefixes are:
1. (nothing)
2. _Groß-_
3. _Urgroß-_
4. _Ururgroß-_
5. _Ur³groß-_
6. ...

## VA, SV, SVA
| Relationship          | VA                    | SV                    | SVA                            |
| --------------------- | --------------------- | --------------------- | ------------------------------ |
| **x-ego**             | _Partner/Partnerin_   | - (not part of)       | -                              |
| **x-parent**          | - (via T modifier)    | _Schwieger-~_         | - (via T modifier)             |
| **x-child** `b = 1`   | _Schwieger-~_         | _Stief-~_             | _Stief-Schwieger-~_            |
| **x-child** `b > 1`   | _Schwieger-~_         | _Stief-~_             | _Stief-Schwieger-~_            |
| **x-sibling** `a = 1` | _Schwager/Schwägerin_ | _Schwager/Schwägerin_ | _Schwipp-Schwager/-Schwägerin_ |
| **x-sibling** `a > 1` | _~ (angeheiratet)_    | _Schwieger-~_         | _Schwieger-~ (angeheiratet)_   |
| **x-parent-sibling**  | _~ (angeheiratet)_    | _Schwieger-~_         | _Schwieger-~ (angeheiratet)_   |
| **x-sibling-child**   | _~ (angeheiratet)_    | _Schwieger-~_         | _Schwieger-~ (angeheiratet)_   |

## T & H
Some T relationships do not exist because they are not defined via a common ancestor different from x-ego.
Some H relationships do not exist because they are not defined via an intermediate common ancestor.
If they exist, the V name is prepended by _Stief-_ and/or _Halb_.

| Relationship          | T exists? | H exists? |
| --------------------- | --------- | --------- |
| **x-ego**             | no        | no        |
| **x-parent**          | yes       | no        |
| **x-child** `b = 1`   | no        | no        |
| **x-child** `b > 1`   | no        | no        |
| **x-sibling** `a = 1` | yes       | yes       |
| **x-sibling** `a > 1` | yes       | yes       |
| **x-parent-sibling**  | yes       | yes       |
| **x-sibling-child**   | yes       | yes       |