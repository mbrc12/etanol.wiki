# Details of the purity analysis implemented by Etanol

We have the following definitions :

* **Final Static** field: It is a `final static` field in the Java sense.
* **Basic** field: It is one of the basic types, i.e. `byte, char, short, boolean, int, long, double, float`
* **Normal** field: None of the above, that is either a Object or an Array reference.
* **Unanalyzable** field: Could not be found while analysis. Currently this does not occur.

* **Unanalyzable** method: A method "suffers" from one of the following:
> 1. It is recursive.
> 2. Its byte-code uses `monitor`-ops, that is `monitorexit` etc.
> 3. Uses varargs.
> 4. Calls an interface method using `invokeinterface`.
> 5. Uses the `invokedynamic` byte-code.
> 6. Uses fields, and calls methods which are either not analysed before, or is not loaded in the current analysis.
> 7. Loads `MethodHandles` etc from constant pool.
> 8. This isn't really a restriction, but is yet to implemented properly: the method shouldn't use the `wide` instruction. This is solely due to the laziness of the author.

* **StrongImpure** method: A method calls (or is) directly or transitively something in the so-called `initial strong impure list` which are everything in the following packages (this list is subject to revision):
> 1. java.io
> 2. java.net
> 3. javax.swing
> 4. java.awt
> 5. java.nio
> 6. java.sql
> 7. javax.imageio
> 8. javax.print
> 9. javax.sql
> 10. javax.rmi
> 11. javax.sound

* **Impure** method: A method is none of the above and suffers from one of:
> 1. Modifying or assigning Object/Array type values.
> 2. Returns an Object/Array type that was passed (or refers to something that was passed) as a parameter.

* **Local** method: A method is none of the above and modifies basic values (see defn. of basic fields) inside objects that were passed in as parameters.

* **Pure** method: A nice method that does none of the above.

