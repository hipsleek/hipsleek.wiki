Universal quant.

    \forall x,a,b . (x::node<a> & b>=0 |- x::node<b>)
    -----------------------------------------------------
    x::node<a> & b>=0 |- x::node<b>


***


Implicit quant - early instantiation

    \forall x,a,b . (x::node<a> & a=b |- x::node<b>)
    -----------------------------------------------------
    x::node<a> |- x::node<b>


***


Explicit quant - late instantiation

    \forall x,a . (x::node<a> |- x::node<b> & a=b)`
    -----------------------------------------------------`
    x::node<a> |- [b] x::node<b>`


***


Existential - substitution

    \forall x,a . (x::node<a> |- [a/b] x::node<b> )`
    -----------------------------------------------------`
    x::node<a> |- exists b.  x::node<b>`