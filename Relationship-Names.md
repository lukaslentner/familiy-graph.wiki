# Operations
```
S? V(a, b, St, H) A?
```

## "Schwiegerfamilie" (S)
```
S = x--oo--x
```
At the beginning of the path we have a partnership.

## "Verwandschaft" (V)
```
    +
    | \
  a |  \ b
    |   x
V = x
```
The path goes up via parent relationships to a pair of common ancestors, then it goes down via child relationship.
* `b = 0` : x-parent
  * Name: _{{a}}-Vater/Mutter_
* `a = 0` : x-child
  * Name: `b = 1` : `Sohn/Tochter`
  * Name: `b > 1` : `{{b ohne "groß"}}-Enkel/Enkelin`
* `a > b` : x-parent-sibling
  * Name: `{{a-b}}-Onkel/Tante {{b}}. Grad`
* `a = b`:
  * `a = 1`: Bruder/Schwester
  * `a > 1`: Cousin/Cousine {{b-1}}. Grad
* `a < b`: {{b-a}}-Neffe/Nichte {{a}}. Grad

Some special modifiers:

### "Stieffamilie" (St)
```
     +--oo--x
     |
     |
St = x
```
Once, somewhere while travelling up we jump to a partner of a x-parent which is not ego's x-parent.

### "Halbfamilie" (H)
There is no pair of common ancestors, but only one.

## "Angeheiratet" (A)
```
A = x--oo--x
```
At the end of the path we have a partnership.

# Generation Prefixes
1. -
2. Groß-
3. Urgroß-
4. Ur^{2}groß-
5. Ur^{3}groß-
6. ...