## Abstract

An [alpha version](https://github.com/clulab/fatdynet/tree/kwalcock-threaded) of this project with multithreading capability is available.  The information in the following sections may be critical to making sense of it.

## Introduction
DyNet is designed for single-threaded operation.  This can be observed from messages such as

* "WARNING: Attempting to initialize dynet twice. Ignoring duplicate initialization." and
* "Memory allocator assumes only a single ComputationGraph at a time."

Internally, DyNet is implemented with several mutable global variables and singleton objects in either the C++ layer or Java and Scala layers built on top of it.  Together, these make it difficult or impossible to train multiple models at the same time or to run mutiple inputs (e.g., sentences) through a single model in parallel.

That is, unless DyNet was to be modified to make such things possible, and that is exactly what has been done.  By "such things" is not meant any such thing, but one specific thing which is the forward pass operation needed for inference.  Again, this is not the training phase but rather the testing phase of operation.  It can be used when there is a large set of data that needs to be classified or whatever else the neural network has been trained to do.

## Configuration

Standard operation of DyNet should not be affected by any of the changes made.  To access the extended functionality, one needs to include two arguments with the initialization: `forward-only` and `dynamic-mem`.  The first argument is one already known to DyNet and is specified as an integer (0 or usually 1) while the second is a newcomer specified as a boolean.  In the Scala implementation which is the focus of this documentation, initialization code might look like this taken from the [Xor](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/xor/Xor.scala#L33-L42) test case:

```scala
def initialize(train: Boolean = true): Unit = {
  val map = Map(
    Initializer.RANDOM_SEED -> 411865951L,
    Initializer.DYNET_MEM -> "2048",
    Initializer.FORWARD_ONLY -> { if (train) 0 else 1 },
    Initializer.DYNAMIC_MEM -> !train
  )

  Initializer.initialize(map)
}
```

Please keep in mind these limitations:

* DyNet can still only be initialized once.  If it is to be run in forward-only, dynamic-memory mode with multithreaded operation like this, it should not also be used for training.  Except for the random seed, re-initializations of DyNet are ignored and the mode will not change.
* The multithreaded forward pass is not intended for operation on the GPU and so far this project has not been built with both multithreading and GPU operation enabled.  Dynamic memory allocation is performed in a CPU-centric way.

## Operation

There are (at least) two major components of DyNet which need special consideration in multithreaded environments: the computation graph and builders.  They need to be handled in different ways.  There is another minor concern with random number generation.  Please file issues if you notice problems with any other components.

### Computation Graph

The C++ layer in DyNet has enforced a one computation graph at a time policy even though much of DyNet is able to deal with multiple instances.  The enforcement has been removed and the (dynamic) memory allocator in particular modified to match.  At the Java layer, the policy was enforced with a singleton, which is now being sidestepped.  The Scala layer makes such extensive use of the expected Java singleton, that it is infeasible to allow for explicit `ComputationGraph` objects being constructed and passed around.  Instead, the multithreaded implementation is a compromise, one which strongly influences how code can be structured.

Rather than there being a single `ComputationGraph` per program, there is now an (implicit) single `ComputationGraph` per thread.  This means that if you write `ComputationGraph.renew()` or `builder.newGraph()`, you will not be renewing or building *the* `ComputationGraph`, but rather the `ComputationGraph` of the current thread.  If your threads are somehow aware of each other, it won't work to have one thread manipulate the computation graphs of other threads.  It also means that there needs to be enough memory to account for one computation graph per thread even though it looks like there is only one total.  Neither the Scala nor Java computation graphs should be created directly from their constructors in client code.
If one can follow these rules, there should be little code related to computation graphs that needs to change in order to achieve multithreaded operation.  There are examples in [Xor](https://github.com/clulab/fatdynet/blob/kwalcock-threaded/src/test/scala/org/clulab/dynet/xor/Xor.scala#L46) which uses a `ComputationGraph` directly and in [Lstm](https://github.com/clulab/fatdynet/blob/kwalcock-threaded/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L67) which manipulates one through a `VanillaLstmBuilder`.  Both are able to operate in single and multithreaded modes.

### Builders

The builders such as `LstmBuilder` (`VanillaLstmBuilder`, `CoupledLstmBuilder`, `CompactVanillaLSTMBuilder`, `FastLstmBuilder`), `GruBuilder`, `RnnBuilder`, etc. have fewer constraints and are free to be (mis)used in ways that should be avoided.  The following information should help you to do that.

Builders have mutable state that only one thread at a time should manipulate.  Many can be created but they should not be shared across threads.  They  have access to a parameter collection, sometimes called the model, which can be very large.  It is therefore advantageous for the separate builders to share the same model.  Luckily, the builders do not seem to modify the parameter collections but only the computation graphs described above.  Taken together, these observations lead to the following strategy:

1. Create one [model](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L23-L35) (a ParameterCollection), lookup parameters, parameters, and builders in the main thread and then [populate](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L29-L32) the model by reading it from disk.  (This is for the forward pass, so the values have to have been calculated earlier.)  Call this collection the reference parameters.
1. When it is time for a forward pass which is to take place in a thread of its own, [clone](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L62) the elements of these reference parameters which need to be specific to a thread.  This should include any builders.
1. One way to do this to place the [raw reference parameters](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L45) (a parameter pack) into a case class so that it can be automatically copied.  Next add a [clone method](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L37-L41) to the abstract reference parameters class which while copying the parameter pack replaces the critical parts like the builder with clones.  Use the modified parameter pack to [initialize](https://github.com/clulab/fatdynet/blob/0307d428eedaa8aa32aacaecf08add43f9735465/src/test/scala/org/clulab/dynet/lstm/Lstm.scala#L19-L21) what is now a clone of the reference parameters.
1. The new builder will run it its thread and automatically access that thread's computation graph when it calls `newGraph()`.

This strategy has the advantage of working whether or not there are multiple threads so that code does not need to change.  Most of it is unaware of the multithreaded environment.  However, it is not especially efficient.  If one of the threads processes multiple inputs sequentially, the builder will be unnecessarily copied for each input.  A thread-aware component could make just enough copies for each thread and reuse those copies for each serially executed forward pass.

### Random Number Generation

DyNet uses a single random number generator.  Access to it has been protected by mutexes so that operation is safe.  However, in multithreaded environments the threads may not access the generator in the same order during consecutive runs so that the sequence of random numbers that a particular thread sees can differ.  This has been observed especially with uninitialized parameter collections used by builders.  Since models should already have been trained for use in the forward pass and then populated with trained values, there should be nothing random about them and results should be consistent.  Please report any evidence to the contrary.
