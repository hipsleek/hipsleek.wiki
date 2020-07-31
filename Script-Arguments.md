This page documents arguments settable on invocations to `hip` and `sleek`.

# `-dre`
`-dre` is the flag we normally use for debugging purposes.
How does `dre` work?
1. Methods in the HIP/SLEEK implementation often come wrapped in a debugger method which provides printers for selected method’s parameters and output.
2. The argument of the `-dre` flag enables the printers corresponding to the methods the argument is referring to. e.g. `-dre "heap_entail"` will print the input/output of all the invoked methods whose names start with `heap_entail`.  
3. Each method call has a unique call id, identified by an integer (only includes the methods currently debugged). The first line printed by each debugger is the call trace leading to the current method.  e.g. `heap_entail_one_context_struc#4@446@445@444@443` states that the following output corresponds to method  `heap_entail_one_context_struc` whose call id is `446` , whose caller is `445` . The caller of `445`  is `444`, and the outer most debugged call is `443`.
4. Above the line with the call chain information, we also get the information about the call site of the underlying method in teh program code:
e.g.
`(==<http://solver.ml#3914==|solver.ml#3914==>)`
`heap_entail_one_context_struc#4@446@445@444@443`
stated that this call was invoked at line `3914` in the `<http://solver.ml|solver.ml>`  file
5. To wrap it up:
`(==<http://solver.ml#3914==|solver.ml#3914==>)`
`heap_entail_one_context_struc#4@446@445@444@443`
`heap_entail_one_context_struc#4 inp1 :conseq: exists (Impl)[Anon_25](exists q_272: x::node&lt;Anon_25,q_272&gt;@M&amp;q_272=q&amp; ..` 
`heap_entail_one_context_struc#4 inp2 :  x::lsegn&lt;q,flted_118_265&gt;@M&amp;flted_118_265=1&amp;{FLOW,(20,21)=__norm#E}[] ...`
`heap_entail_one_context_struc#4 inp3 :is_folding:false`
`heap_entail_one_context_struc#4 inp4 :has_post:true`
`heap_entail_one_context_struc#4@446 EXIT: MaybeErr Context: ...`
input 1 and 2 are the consequent and antecedent, respectively, of this entailment, and EXIT is the resulting context after attempting to solve this entailment.

You might notice multiple nested calls for the same entailment, that is because we are storing these entailments in data structures which require their deconstruction before actually applying an entailment rule.