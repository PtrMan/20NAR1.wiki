quirks:
* copula must always have a space infront and behind it, ex: `<a --> b>` is valid, but `<a -->b>` is not.
* only product supports leading and trailing spaces, but spaces are not removed after the opening brace and before the closing brace ex: `(a*b)` or `(a * b)`

not supported:
* shorthands for sets and Statements, ex: `<a }-> b>`, `<a --[ b>`, `<a }-[ b>`
<br />
grammar:<br />
products: `(a*b)`<br />
sequence: `(a,b)`<br />
sets: `[a b]` `{a}`<br />
<br />
TV are expressed with `{Freq Conf}` , ex: `<a --> b>. {1.0 0.9}` <br />
