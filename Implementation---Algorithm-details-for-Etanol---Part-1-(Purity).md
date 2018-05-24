# Implementation / Algorithm details for Etanol - Part 1 (Purity)

Etanol attempts to implement a purity system inspired from what is outlined by David J. Pearce [here](http://homepages.ecs.vuw.ac.nz/~djp/jpure/#download) for a purity analysis/annotation checking tool titled JPure.

This page is intended to document the analysis as implemented, and may change from time to time depending on various decisions made. 

## 1. Purity

We call a method `pure` if it satisfies the following, all of which strive to make it free from any side-effect:

* The method does not modify any state visible in the prestate (that is class fields, and objects passed in as parameters).
* The method does not read from any non-`final static` class fields. 
* The method does not attempt to perform any IO or throw exceptions.

We also call methods `strong-impure` if it violates the third point of the definition, and simply `impure` if it doesn't (but does violate any of the first two)

Since we cannot guarantee that all pure methods will be identified, our working guideline is 

**No method marked `pure` should offend the above definition of purity.**

Trivially, no method marked `pure` should call any `strong-impure` method. Also method marked `pure` should call any `impure` method on any object which transitively reaches a object existing in the prestate (non - `fresh`, see the next section), that is class fields or object parameters. This brings us to `fresh`ness.

**N.B. :** For what happens when a method calls a `strong-impure` method inside a method, we simply mark this method as `strong-impure` as well.

## 2. Freshness

We call an object `fresh` if it does not transitively reach any object existing in the prestate (as above). Note that all object parameters are non-`fresh` and within a method call, all class fields are non-`fresh` as well. 

Note that `pure` methods can call other `impure` methods (not `strong-impure`) only on `fresh` objects. Freshness is not preserved in either of these two cases:

* We call a method that not pure on the fresh object.
* We assign a non-`fresh` object to somewhere within a `fresh` object as a field.

Initially all objects formed from `new` statements are `fresh`.


## 3. Analysis

For the purposes of analysis, we perform a kind of fixed-point algorithm. We assign all methods as pure, and all objects as fresh, and constantly update what we know, by going through the current methods and all referred methods, till we reach a fixed point. 
