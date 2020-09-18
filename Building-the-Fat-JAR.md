Successful [compilation of DyNet with SWIG support](https://github.com/clulab/fatdynet/wiki/Compiling-DyNet-with-SWIG-Support) enables DyNet use on the specific computer that compiled it, but the result may not be compatible with other computers or even the same computer if directories have been renamed or files moved.  Furthermore, it may not be clear how to transfer compilation output into the *fatdynet* project structure.  This page details the steps taken before and after compilation in order to produce the fat jar.

- <a href="#portability">Portability Issues</a>
  - <a href="#mac">Mac</a>
  - <a href="#linux">Linux</a>
  - <a href="#windows">Windows</a>
- <a href="#project">Project Structure</a>

***

# <a id="portability">Portability Issues</a>

## On <a id="mac">Mac</a> OS X

The build for Macintosh shares a problem with the Linux version in that some of the resulting files cannot be relocated.  They are hard-wired to expect a certain directory structure with certain file names.  One way around this is to relink the problem files.  This can be accomplished by issuing the following long command from the `dynet/build/dynet` directory sometime after the initial build stage:
```bash
/Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ -DEIGEN_FAST_MATH -fPIC -fno-finite-math-only -Wall -Wno-missing-braces -std=c++11 -g -funroll-loops -Ofast -march=native -dynamiclib -Wl,-headerpad_max_install_names -o libdynet_swig.jnilib -install_name libdynet_swig.dylib dynet/CMakeFiles/dynet.dir/aligned-mem-pool.cc.o dynet/CMakeFiles/dynet.dir/cfsm-builder.cc.o dynet/CMakeFiles/dynet.dir/deep-lstm.cc.o dynet/CMakeFiles/dynet.dir/devices.cc.o dynet/CMakeFiles/dynet.dir/dict.cc.o dynet/CMakeFiles/dynet.dir/dim.cc.o dynet/CMakeFiles/dynet.dir/dynet.cc.o dynet/CMakeFiles/dynet.dir/exec.cc.o dynet/CMakeFiles/dynet.dir/expr.cc.o dynet/CMakeFiles/dynet.dir/fast-lstm.cc.o dynet/CMakeFiles/dynet.dir/globals.cc.o dynet/CMakeFiles/dynet.dir/grad-check.cc.o dynet/CMakeFiles/dynet.dir/graph.cc.o dynet/CMakeFiles/dynet.dir/gru.cc.o dynet/CMakeFiles/dynet.dir/hsm-builder.cc.o dynet/CMakeFiles/dynet.dir/init.cc.o dynet/CMakeFiles/dynet.dir/io.cc.o dynet/CMakeFiles/dynet.dir/lstm.cc.o dynet/CMakeFiles/dynet.dir/mem.cc.o dynet/CMakeFiles/dynet.dir/model.cc.o dynet/CMakeFiles/dynet.dir/nodes-activations.cc.o dynet/CMakeFiles/dynet.dir/nodes-affinetransform.cc.o dynet/CMakeFiles/dynet.dir/nodes-argmax.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-const.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-cwise.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-sum.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-unary.cc.o dynet/CMakeFiles/dynet.dir/nodes-concat.cc.o dynet/CMakeFiles/dynet.dir/nodes-const.cc.o dynet/CMakeFiles/dynet.dir/nodes-contract.cc.o dynet/CMakeFiles/dynet.dir/nodes-conv.cc.o dynet/CMakeFiles/dynet.dir/nodes-conv2d.cc.o dynet/CMakeFiles/dynet.dir/nodes-dropout.cc.o dynet/CMakeFiles/dynet.dir/nodes-flow.cc.o dynet/CMakeFiles/dynet.dir/nodes-hinge.cc.o dynet/CMakeFiles/dynet.dir/nodes-linalg.cc.o dynet/CMakeFiles/dynet.dir/nodes-logsumexp.cc.o dynet/CMakeFiles/dynet.dir/nodes-losses.cc.o dynet/CMakeFiles/dynet.dir/nodes-lstm.cc.o dynet/CMakeFiles/dynet.dir/nodes-matrixmultiply.cc.o dynet/CMakeFiles/dynet.dir/nodes-maxpooling2d.cc.o dynet/CMakeFiles/dynet.dir/nodes-minmax.cc.o dynet/CMakeFiles/dynet.dir/nodes-moments.cc.o dynet/CMakeFiles/dynet.dir/nodes-cumulative.cc.o dynet/CMakeFiles/dynet.dir/nodes-normalization.cc.o dynet/CMakeFiles/dynet.dir/nodes-norms.cc.o dynet/CMakeFiles/dynet.dir/nodes-pickneglogsoftmax.cc.o dynet/CMakeFiles/dynet.dir/nodes-random.cc.o dynet/CMakeFiles/dynet.dir/nodes-select.cc.o dynet/CMakeFiles/dynet.dir/nodes-similarities.cc.o dynet/CMakeFiles/dynet.dir/nodes-softmaxes.cc.o dynet/CMakeFiles/dynet.dir/nodes-to-device.cc.o dynet/CMakeFiles/dynet.dir/nodes-trig.cc.o dynet/CMakeFiles/dynet.dir/param-init.cc.o dynet/CMakeFiles/dynet.dir/param-nodes.cc.o dynet/CMakeFiles/dynet.dir/pretrain.cc.o dynet/CMakeFiles/dynet.dir/rnn-state-machine.cc.o dynet/CMakeFiles/dynet.dir/rnn.cc.o dynet/CMakeFiles/dynet.dir/saxe-init.cc.o dynet/CMakeFiles/dynet.dir/shadow-params.cc.o dynet/CMakeFiles/dynet.dir/tensor.cc.o dynet/CMakeFiles/dynet.dir/training.cc.o dynet/CMakeFiles/dynet.dir/treelstm.cc.o dynet/CMakeFiles/dynet.dir/weight-decay.cc.o contrib/swig/CMakeFiles/dynet_swig.dir/java/src/edu/cmu/dynet/dynet_swigJAVA_wrap.cxx.o
```
This command has likely been [updated](https://github.com/clulab/fatdynet/blob/master/build/dynet/relink.mac.sh) to support new functionality.
Afterwards, the file `libdynet_swig.jnilib` should appear in the current directory.  The file can be used for *fatdynet* as described further below.


## On <a id="linux">Linux</a>

There are two issues to be addressed, one before the build and the other after.  The former involves the specified machine architecture and the latter the location of the linked, dependent libraries.

In the main, top-level `dynet` directory there is a file `CMakeLists.txt` which includes a line, presently the 85th, to specify the machine architecture used for compilation.
```cmake
  set(CMAKE_CXX_FLAGS_RELEASE "-funroll-loops -Ofast -march=native")
```
The value of `native` ensures that the resulting code will run on the machine at hand, but not necessarily that it will run on similar machines with, for example, an AMD or Xeon processor.  A more generic `x86-64` option is used for *fatdynet*.  The value should be changed before the build begins, i.e., before the `cmake` or `make` commands are issued.
```cmake
  set(CMAKE_CXX_FLAGS_RELEASE "-funroll-loops -Ofast -march=x86-64")
```
If you download from the DyNet fork, this change should already be in place.

At some time after the build stage has completed, the compiled files need to be relinked so that they can can be deployed more flexibly.  By default, they are hard-wired to their present location.  This will prevent them from working from within the fat jar produced by this project.  The following command should be executed from within the `dynet/build/dynet` directory:
```bash
/usr/bin/c++ -DEIGEN_FAST_MATH -fPIC -fno-finite-math-only -Wall -Wno-missing-braces -std=c++11 -g -funroll-loops -Ofast -march=x86-64 -shared -Wl,-soname,libdynet_swig.so,-z,muldefs -o libdynet_swig.so dynet/CMakeFiles/dynet.dir/aligned-mem-pool.cc.o dynet/CMakeFiles/dynet.dir/cfsm-builder.cc.o dynet/CMakeFiles/dynet.dir/deep-lstm.cc.o dynet/CMakeFiles/dynet.dir/devices.cc.o dynet/CMakeFiles/dynet.dir/dict.cc.o dynet/CMakeFiles/dynet.dir/dim.cc.o dynet/CMakeFiles/dynet.dir/dynet.cc.o dynet/CMakeFiles/dynet.dir/exec.cc.o dynet/CMakeFiles/dynet.dir/expr.cc.o dynet/CMakeFiles/dynet.dir/fast-lstm.cc.o dynet/CMakeFiles/dynet.dir/globals.cc.o dynet/CMakeFiles/dynet.dir/grad-check.cc.o dynet/CMakeFiles/dynet.dir/graph.cc.o dynet/CMakeFiles/dynet.dir/gru.cc.o dynet/CMakeFiles/dynet.dir/hsm-builder.cc.o dynet/CMakeFiles/dynet.dir/init.cc.o dynet/CMakeFiles/dynet.dir/io.cc.o dynet/CMakeFiles/dynet.dir/lstm.cc.o dynet/CMakeFiles/dynet.dir/mem.cc.o dynet/CMakeFiles/dynet.dir/model.cc.o dynet/CMakeFiles/dynet.dir/nodes-activations.cc.o dynet/CMakeFiles/dynet.dir/nodes-affinetransform.cc.o dynet/CMakeFiles/dynet.dir/nodes-argmax.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-const.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-cwise.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-sum.cc.o dynet/CMakeFiles/dynet.dir/nodes-arith-unary.cc.o dynet/CMakeFiles/dynet.dir/nodes-concat.cc.o dynet/CMakeFiles/dynet.dir/nodes-const.cc.o dynet/CMakeFiles/dynet.dir/nodes-contract.cc.o dynet/CMakeFiles/dynet.dir/nodes-conv.cc.o dynet/CMakeFiles/dynet.dir/nodes-conv2d.cc.o dynet/CMakeFiles/dynet.dir/nodes-dropout.cc.o dynet/CMakeFiles/dynet.dir/nodes-flow.cc.o dynet/CMakeFiles/dynet.dir/nodes-hinge.cc.o dynet/CMakeFiles/dynet.dir/nodes-linalg.cc.o dynet/CMakeFiles/dynet.dir/nodes-logsumexp.cc.o dynet/CMakeFiles/dynet.dir/nodes-losses.cc.o dynet/CMakeFiles/dynet.dir/nodes-lstm.cc.o dynet/CMakeFiles/dynet.dir/nodes-matrixmultiply.cc.o dynet/CMakeFiles/dynet.dir/nodes-maxpooling2d.cc.o dynet/CMakeFiles/dynet.dir/nodes-minmax.cc.o dynet/CMakeFiles/dynet.dir/nodes-moments.cc.o dynet/CMakeFiles/dynet.dir/nodes-cumulative.cc.o dynet/CMakeFiles/dynet.dir/nodes-normalization.cc.o dynet/CMakeFiles/dynet.dir/nodes-norms.cc.o dynet/CMakeFiles/dynet.dir/nodes-pickneglogsoftmax.cc.o dynet/CMakeFiles/dynet.dir/nodes-random.cc.o dynet/CMakeFiles/dynet.dir/nodes-select.cc.o dynet/CMakeFiles/dynet.dir/nodes-similarities.cc.o dynet/CMakeFiles/dynet.dir/nodes-softmaxes.cc.o dynet/CMakeFiles/dynet.dir/nodes-to-device.cc.o dynet/CMakeFiles/dynet.dir/nodes-trig.cc.o dynet/CMakeFiles/dynet.dir/param-init.cc.o dynet/CMakeFiles/dynet.dir/param-nodes.cc.o dynet/CMakeFiles/dynet.dir/pretrain.cc.o dynet/CMakeFiles/dynet.dir/rnn-state-machine.cc.o dynet/CMakeFiles/dynet.dir/rnn.cc.o dynet/CMakeFiles/dynet.dir/saxe-init.cc.o dynet/CMakeFiles/dynet.dir/shadow-params.cc.o dynet/CMakeFiles/dynet.dir/tensor.cc.o dynet/CMakeFiles/dynet.dir/training.cc.o dynet/CMakeFiles/dynet.dir/treelstm.cc.o dynet/CMakeFiles/dynet.dir/weight-decay.cc.o contrib/swig/CMakeFiles/dynet_swig.dir/java/src/edu/cmu/dynet/dynet_swigJAVA_wrap.cxx.o -lpthread 
```
This command has likely been [updated](https://github.com/clulab/fatdynet/blob/master/build/dynet/relink.linux.sh) to support new functionality.
If you are using an older version of Linux, such as Ubuntu 14, the very last file listed may need to be shortened to `contrib/swig/CMakeFiles/dynet_swig.dir/dynet_swigJAVA_wrap.cxx.o`.  

This should result in the file `libdynet_swig.so` being added to (or replaced in) the current directory.  This file can be used for *fatdynet*, but it is exceedingly large because the symbol table is still included.  To remove it, issue the command
```bash
strip --strip-unneeded libdynet_swig.so
```
The resulting file is fit for inclusion in *fatdynet* as described further below.


## On <a id="windows">Windows</a>

The operating system specific file `dynet_swig.dll`, which results from the Windows build, can be used directly for the fat jar.  There are various problems generating further files, but others are identical across platform, so the Linux versions have been used.  Nothing needs to be done after the build as long as the appropriate steps were taken before the build.

# <a id="project">Project Structure</a>

The diagram below shows the directory structure of the *fatdynet* project and explains briefly where the files originate when they are taken from the DyNet build.  Unless otherwise specified, files come from the Linux version.
```
- fatdynet
  - project
    - build.properties
    - plugins.sbt
  - src
    - main
      - java
        - edu
          - cmu
            - dynet
              - examples
                - XorExample.java comes from dynet/contrib/swig/src/main/java/edu/cmu/dynet/examples/XorExample.java
              - internal
                - * all come from dynet/build/contrib/swig/java/src/edu/cmu/dynet
      - resources
        - dynet_swig.dll comes from dynet/build/contrib/swig/Release/dynet_swig.dll on Windows
        - libdynet_swig.jnilib comes from dynet/build/contrib/swig/libdynet_swig.jnilib on Mac
        - libdynet_swig.so comes from dynet/build/contrib/swig/libdynet_swig.so on Linux
      - scala
        - edu
          - cmu
            - dynet
              - examples
                - XorScala.scala comes from dynet/contrib/swig/src/main/scala/edu/cmu/dynet/examples/XorExample.java
        - org
          - clulab
            - fatdynet
              - *
    - test
      - scala
        - org
          - clulab
            - fatdynet
              - test
                - *
  - .gitignore
  - .travis.yml
  - build.sbt
  - README.md
  - version.sbt
```
