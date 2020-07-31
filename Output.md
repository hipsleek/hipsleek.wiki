This page documents the output of `hip` and `sleek`.

# Annotations

## `@L`
The `@L` annotation stands for _lend._ Its purpose is to denote an immutable heap. A particularity of this annotation is that the heaps annotated with `@L` are not consumed from the LHS during the entailment check:
```
x::node&lt;a,b&gt; |- x::node&lt;a,b&gt;@L.
```
is Valid with residue: `x::node&lt;a,b&gt;` , while
```
x::node&lt;a,b&gt; |- x::node&lt;a,b&gt;.
```
is Valid with residue: `emp`

To highlight some side-effects of _lend_, let’s assume you have the following methods (notice that the post-condition doesn’t assert anything about `x`:
```
int length (struct node* x)
/*@ requires x::ll&lt;n&gt;@L
    ensures  res=n; */
{...}

void main(){
....
// state before the call to length: y::node&lt;_,q&gt; * q::ll&lt;m&gt;
int i = length(y);
// state after the call to length: y::node&lt;_,q&gt; * q::ll&lt;m&gt; &amp; res = m+1
}
```
In contrast, without the `@L` annotation, the above could look like:
```
int length (struct node* x)
/*@ requires x::ll&lt;n&gt;
    ensures  x::ll&lt;n&gt; &amp; res=n; */
{...}

void main(){
....
// state before the call to length: y::node&lt;_,q&gt; * q::ll&lt;m&gt;
int i = length(y);
// state after the call to length: y::ll&lt;m+1&gt; &amp; res = m+1
}
```
Notice the difference in the final state - after the call to `length`. In the first case we retain more information about the abstract state before the method call than in the second case. That is because immutable heaps are not consumed from the state.