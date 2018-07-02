# Details related to GSoC

Since Etanol is a GSoC 2018 project, this Wiki-page will serve to document all details that are related to GSoC, including the details of the First, Second and Third Evaluation goals.

## People

This GSoC project will be done by me, [Mriganka Basu Roy Chowdhury](https://github.com/mbrc12) under the supervision/mentorship of [Rahul Muttineni](https://github.com/rahulmutt) and [Jyothsna Patnam](https://github.com/Jyothsnasrinivas), for [TypeLead](https://github.com/typelead/), an organization that develops [Eta](https://github.com/typelead/eta), which aims to bring Haskell to the JVM.

## First Evaluation Goals

Basic CLI tool that:
- [x] Can take a jar file as input an output a file that stores the mutability output for all the arguments of all the methods of all the classes.
- [x] Can read files from previous analysis to aid in the current analysis.
- [x] The analysis must at minimum create a control flow graph.

## Second Evaluation Goals:
### Analysis
- [x] Nullability analysis would be implemented, as described on the nullability analysis page for this wiki.
- [x] Previously `java.io` etc. were being considered as strongly impure without any check. What has been decided now is that this is not required as most of these methods would have exceptions, which are already considered `StrongImpure`. So this check will be removed.
- [x] `Varargs` check will be removed, because at the bytecode level, varargs are just simple arrays, which are already accounted for in the present analysis.
- [ ] `Local` already calculates the positions of the mutations. But this information is disregarded during the final output. This will no longer be the case, and `Local` will carry with itself the positions of the parameter objects it modifies.
- [x] If something reads from a field, it should be marked as `Impure`, if the accessed field is not `FinalStatic`. The final static case is already handled by `getstatic`, so `getfield` accesses make everything
`Impure`.

#### Low priority changes
- [ ] Analyze `invokedynamic`, but before that check if that actually impacts anything by first comparing the results of `Java 7` and `Java 8`'s `rt.jar`.
- [ ] Handle the `wide` instruction.

### Architecture
- [x] It has been decided that the tool should work on a per-package system rather than committing everything to a central database.

### UI
- [x] Currently the tool manually parses command-line arguments. For more idiomatic code, this should be refactored to use the `optparse-applicative` library.

### Testing
- [x] The test suite should be built, and uploaded for stable test-sets across builds.
> - This involves writing code in the `test/` directory.
> - The test data would be `rt.jar` from Java 7, Java 8, and the Google Guava library.
> **NOTE:** The test data has been uploaded in `mbrc12/test-suites` and consists of the above libraries.
- [ ] Continuous Integration via CircleCI should be setup.

### Performance improvements.
- [x] It appears that reading of files from disk is causing significant slowdown for the tool. To address this, atleast for `.jar` files, it is required that all the extraction is done _in-RAM_.
- [x] Verbosity option should be added, to disable the global `trace` behaviour. At present this would be implemented via `unsafePerformIO` and `IORef`s, but future migration to `Reader` monads is expected.
> **Post Implementation Note** : This was finally implemented without `IORef`'s by reading in a global config file (only once though), but used `unsafePerformIO`. The code for this is in `EtanolTools.Unsafe`, and does not allow any write access externally. Logging support was added, which has several levels of severity (verbosity), which is used to replace the `trace` and `traceM` functions for more specific control.
