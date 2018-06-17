# Details of the nullability analysis

The current idea is that the implementation of the nullability analysis would be integrated into the purity analysis, to reduce re-iteration over all the bytecode. This document is to explain an initial draft for the proposed nullability analysis and how it would be integrated into the purity analysis framework.

For each field or method we will have three annotations : **Nullable**, **NonNullable**, **Unanalyzable**

**Unanalyzability** in the case of fields is only when the field is unknown (neither loaded nor previously analysed). Analyzable fields are of two types, final static / non final static. This identification is done by the purity analysis, and would be reused. Non final-static members which are non-basic will be marked Nullable, and for final static fields, we will analyse the `<clinit>` method of the class to figure them out.

For other methods, we will step through the code like in the purity analysis, maintaining a symbolic Local Heap and Stack, and check if any return instruction returns anything that is `NullRef`. [**Aside:** For the purposes of maintaining a stack we'll need `StackObjects`, which will probably be defined like `data StackObject = NullRef | NonNullRef`. `NullRef` will refer to a object that _may_ be `null`. In that sense, every object parameter will be passed in as a `NullRef`.]

It will be observed that the above strategy works if we know the details of the final static fields prior to analysing the methods, because a method might just return a final static constant. For this it is imperative that for any given class the `<clinit>` is analyzed before anything else. 

The current scheme for purity analysis for a method first checks if it has any unanalyzed dependencies, and if so, first analyzes them before working on this method. We can adapt this to ensure that `<clinit>` is worked on before any other method by just introducing an artificial dependency for every method on the `<clinit>` for that class (except of course, `<clinit>` itself). 

Also it is noted that the analysis for `<clinit>` is inherently different from other methods, in that it can modify final static fields (and can thus impact the field analyses as well). The current idea for doing this is just checking at the beginning of the analysis if this is a `<clinit>` and modifying the fields, if so, appropriately.


