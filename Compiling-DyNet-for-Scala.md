*Although these instructions largely still apply, some of the steps can be simplified if you use a [fork](https://github.com/kwalcock/dynet) of DyNet.
The differences are explained on the page [Using the DyNet Fork](https://github.com/clulab/fatdynet/wiki/Using-the-DyNet-Fork).  Please still read
this page for orientation, but then consult the other for modifications.*

For the preparation of the DyNet libraries that are included in this repository, we standardized across the platforms on Oracle Java 1.8.0_162 and Scala 2.11.11 and 2.12.4.  These particular versions aren't necessarily required, but they are the ones tested and the ones to use for replication.

- <a href="#mac">Mac</a>
- <a href="#linux">Linux</a>
- <a href="#windows">Windows</a>

***

## On <a id="mac">Mac</a> OS X

###  Install homebrew, if you don't have it:
~~`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`~~

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

### Install necessary tools:
`xcode-select --install`

~~`brew install cmake hg`~~

`brew install cmake`

~~To get the very latest version of `eigen` use this command:~~

~~`brew install --HEAD eigen`~~

~~Alternatively, to get an "approved" version, use this command:~~

~~`hg clone https://bitbucket.org/eigen/eigen/ -r b2e267d`~~

Use your web browser to download an "approved" version of `eigen` from [https://github.com/clab/dynet/releases/download/2.1/eigen-b2e267dc99d4.zip](https://github.com/clab/dynet/releases/download/2.1/eigen-b2e267dc99d4.zip) and unzip it.  Remember the location of the directory that gets created, probably `eigen-b2e267dc99d4`, for later use.


Continue with

~~`brew install swig`~~

The version of `swig` that `brew` would install is too modern to work with this project.  Please use `swig-3.0.12`. possibly downloaded from [sourceforge](https://sourceforge.net/projects/swig/files/latest/download).  Unzip the file and then read the instructions in `INSTALL` to make it available on your computer.

`brew install sbt@1`

### Clone DyNet:
`git clone https://github.com/clab/dynet.git`
`cd dynet`

OPTIONAL, if you choose to use a stable tag:

`git checkout tags/2.1 -b 2.1`

### Compile the C++ DyNet with SWIG support:
`mkdir build`

`cd build/`

Before running the commands below:
* Make sure that you use `sbt` version `1.1.x`. sbt version `0.x` doesn't work.
* Open `../contrib/swig/build.sbt`, and add the `javaOptions` line discussed in [this issue](https://github.com/clab/dynet/issues/1416).
* If your goal to produce Java files that are also compatible with Windows, modify one line of `../contrib/swig/dynet_swig.i`.  The Linux <a href="#user-content-linuxswig">instructions</a> below explain a procedure that can be used on a Mac.
* Correct one bug in the code, which has been done for you in *fatdynet* versions 0.2.2 and above.  Again,
the Linux <a href="#user-content-linuxoverflow"> instructions</a> can be used for Mac.
* ~~If you installed the `--HEAD` version of `eigen`, use the installation directory that `brew` used in the following command.  Otherwise, change the example to specify the directory that `hg` used.~~
* Since you downloaded and unzipped `eigen`, it will be located in the `<eigen_directory>` that you noted earlier.  Substitute the directory for the placeholder.

~~`cmake .. -DEIGEN3_INCLUDE_DIR=/usr/local/include/eigen3/ -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON -DSCALA_VERSION=2.12.4`~~

`cmake .. -DEIGEN3_INCLUDE_DIR=<eigen_directory> -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON -DSCALA_VERSION=2.12.4`

If you happen to have an Apple processors, like an M1, instead of Intel, add `-DENABLE_APPLE` like this:

`cmake .. -DEIGEN3_INCLUDE_DIR=<eigen_directory> -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON -DENABLE_APPLE=ON -DSCALA_VERSION=2.12.4`

There may be complaints such as this:

```
Could NOT find JNI (missing: JAVA_INCLUDE_PATH JAVA_INCLUDE_PATH2 JAVA_SWT_INCLUDE_PATH)
```

In that case, add extra arguments to the `cmake` command like these, depending on your Java distribution and location:

```
-DJAVA_INCLUDE_PATH=<java_directory>/include
-DJAVA_INCLUDE_PATH2=<java_directory>/include/darwin
-DJAVA_AWT_INCLUDE_ATH=<java_directory>/include
```

If you want to generate the Python wrapper as well:
* Run `pip install cython` before running the `cmake` command above; then
* Add `` -DPYTHON=`which python` `` to the `cmake` command.

Make sure that the current directory (`build/`) contains a `Makefile` now.

`make -j 4`

Change `4` in the command above to the number of cores on your machine. The 13'' MacBook Pro, for example, has 2 cores.

### Check that the compilation succeeded (Scala):

`cd contrib/swig`

You should have 3 jar files in this directory. Then run this command in the same directory:

`scala -cp dynet_swigJNI.jar:dynet_swigJNI_dylib.jar:dynet_swigJNI_scala_2.12.jar:target/scala-2.12/classes/ edu.cmu.dynet.examples.XorScala`

You should see some output ending with these lines:
```
...
iter = 27, loss = 1.8207658E-13
iter = 28, loss = 5.77316E-14
iter = 29, loss = 1.15463195E-14
```

### Check that the compilation succeeded (Python):

```
cd python
python
```

In the Python REPL type:

```
import dynet as dy
print(dy.__version__)
pc = dy.ParameterCollection()
```

## On <a id="linux">Linux</a>

These instructions are written with Ubuntu 18.04 in mind, but notes are being added for other versions as issues are encountered.  For reference, these are the relevant parts of the directory structure that result from these instructions:
```
- swig
  - swig-3.0.12.tar.gz
  - swig-3.0.12
    - configure
- eigen
- dynet
  - build
    - dynet
      - libdynet.so
    - contrib
      - swig
        - dynet_swigJNI.jar
        - dynet_swigJNI_dylib.jar
        - dynet_swigJNI_scala_2.11.jar
        - target
          - scala-2.11
            - classes
              - edu
                - cmu
                  - dynet
                    - examples
                      - XorScala.class
  - contrib
    - swig
      - build.sbt
      - dynet_swig.i
  - dynet
    - io.cc
```
### Tool

You may not have pre-installed all the tools required for the procedure.  Depending on the completeness of the installation, possible missing pieces include "essential build tools," `hg` (mercurial), `git`, `cmake`, `swig`, `java`, `sbt`, and `scala`.  Whether or not these are already installed can often be tested with the `which` command.

1. "Essential build tools" are miscellaneous utility programs that yet other programs expect to have already been installed.  To avoid surprises, double check:<br>
`sudo apt-get install build-essential`
1. `hg` (mercurial) is used only to fetch the source code to the Eigen vector library which DyNet depends on.<br>
`sudo apt-get install mercurial`
1. `git` is used to fetch the source code for DyNet.<br>
`sudo apt-get install git-core`
1. `cmake` is used by DyNet to build its Makefile.<br>
`sudo apt-get install cmake`
1. `swig` eventually creates the `scala` interface for DyNet.  Version 3.0.11+ is required.
    1. For Ubuntu 18.04, the standard version suffices.<br>
    `sudo apt-get install swig`
    1. For Ubuntu 20.04, the standard version, 4.0.1 at this time, is too new and will generate Java code that will not compile, at least not with Java 8.  The earlier version of `swig` works, though.
    `sudo apt-get install swig3.0`
    1. For earlier versions of Ubuntu (like 16.04 or 14.04), the standard version is too old and an alternative procedure is required.
    These are based on instructions at [http://weegreenblobbie.com/?p=263](http://weegreenblobbie.com/?p=263).
      ```
        mkdir swig
        cd swig
        sudo apt-get install libpcre3-dev
        wget -O swig-3.0.12.tar.gz https://downloads.sourceforge.net/project/swig/swig/swig-3.0.12/swig-3.0.12.tar.gz?r=https%3A%2F%2Fsourceforge.net%2Fprojects%2Fswig%2Ffiles%2Fswig%2Fswig-3.0.12%2Fswig-3.0.12.tar.gz%2Fdownload&ts=1486782132&use_mirror=superb-sea2
        tar xf swig-3.0.12.tar.gz
        cd swig-3.0.12
        ./configure --prefix=/usr
        make
        sudo make install
        swig -version
        cd ../..
      ```
1. `java` is used both by `sbt` and `scala`.  It is likely to be pre-installed, but this command will get the current version if not.  We used version 1.8.0_162, which may require a different installation procedure.<br>
`sudo apt-get install default-jdk`
1. `sbt` helps `swig` provide the `scala` interface.  It is unfortunately not available from a preconfigured server, so more than one command is involved:<br>
   ```
   echo "deb https://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
   sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2EE0EA64E40A89B84B2DF73499E82A75642AC823
   sudo apt-get update
   sudo apt-get install sbt
   ```
1. `scala` is used at the end to test an example application.  Version 2.11.12 is the version that will be installed by default at the time of this writing, and it matches the `swig` configuration that expects 2.11.X.<br>
`sudo apt-get install scala`

### Code

The Eigen vector library and DyNet "Dynamic Neural Network Toolkit" are distributed in source form and must be downloaded before they can be built.  These files will be written locally to the current directory, so `cd` to a good place first.

1. Eigen is retrieved with `hg` (mercurial) and will be automatically saved to a newly created `eigen` directory.<br>
`hg clone https://bitbucket.org/eigen/eigen/ -r b2e267d`
1. DyNet is similarly retrieved with `git` and will be automatically saved to a newly created `dynet` directory.<br>
`git clone https://github.com/clab/dynet.git`<br>
`cd dynet`<br>
`git checkout tags/2.1`
1. A single line needs to be appended to one of the DyNet files, which can be done with the `echo` command.  This has to end up on a single line, but it is otherwise a good job for copy and paste.
   ```
   echo -e "\njavaOptions in Test ++= Seq(\"-Xms1G\", \"-XX:+CMSClassUnloadingEnabled\", \"-XX:+UseConcMarkSweepGC\")" >> contrib/swig/build.sbt
   ```
1. <a id="linuxswig">There</a> is one source file, `dynet_swig.i`, that contains a command that Windows will not heed.  For the sake of compatibility, the line should be changed for all platforms.  The old line looks like<br>
`File tempFile = File.createTempFile("dynet", "");`<br>
and the new line should be<br>
`File tempFile = File.createTempFile("dynet", ".dll");`<br>
This can be accomplished with a text editor, of course, or with the command<br>
    ```
    sed -i 's/createTempFile("dynet", ""/createTempFile("dynet", ".dll"/' contrib/swig/dynet_swig.i
    ```
1. <a id="linuxoverflow">Versions</a> of *fatdynet* starting with 0.2.2 include a correction to the code in `io.cc`.  The lines
    ```cpp
    size_t strsize = p.dim.size() * (FLOAT32_PRECISION + FLOAT32_EXPONENT + 6) + 1;
    ...
    size_t strsize = p.all_dim.size() * (FLOAT32_PRECISION + 8) + 1;
    ```
    should be changed to
    ```cpp
    size_t strsize = static_cast<size_t>(p.dim.size()) * (FLOAT32_PRECISION + FLOAT32_EXPONENT + 6) + 1;
    ...
    size_t strsize = static_cast<size_t>(p.all_dim.size()) * (FLOAT32_PRECISION + 8) + 1;
    ```

### Build

Once everything is in place, only a few commands are necessary for the build.  These commands assume that you are still in the `dynet` subdirectory and using Ubuntu 18.04.
```
mkdir build
cd build
cmake .. -DSCALA_VERSION=2.11.11 -DEIGEN3_INCLUDE_DIR=../../eigen -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON 
```
If you are using an earlier version of Linux and get an error message, try changing `../../eigen` to just `../eigen`.

This should result in a `Makefile` having been placed in the current directory.  For this next step, you need to know the number of cores your machine has.  Don't be surprised if this step shows many compiler warnings, but hopefully no errors.
```
make
```

Unit testing is performed as part of the build process.  If unit tests fail for any reason, the build does not complete.
This has happened with older versions of Ubuntu.  You may be able to force the build to completion by hiding the unit tests in a renamed directory and trying again.
```
mv ../contrib/swig/src/test ../contrib/swig/src/test-hide
make
```

### Test

The build should have resulted in several files having been placed in `contrib/swig`:

* `dynet_swigJNI_dylib.jar` which contains the compiled DyNet library
* `dynet_swigJNI.jar` which contains the `java` interface to DyNet
* `dynet_swigJNI_scala_2.11.jar` (version number may differ) which contains the `scala` interface to DyNet

A test program is available to check the build.
```
cd contrib/swig
scala -cp dynet_swigJNI.jar:dynet_swigJNI_dylib.jar:dynet_swigJNI_scala_2.11.jar:target/scala-2.11/classes/ edu.cmu.dynet.examples.XorScala
```

Expected output is something substantially similar to the text below:
```
Running XOR example
[dynet] random seed: 2817614717
[dynet] allocating memory: 512MB
[dynet] memory allocation done.
Dynet initialized!

Computation graphviz structure:
digraph G {
...
}

Training...
iter = 0, loss = 20667546
...
iter = 29, loss = 8.7239105E-10
...
```
### Update

The instructions above resulted in a jar file appropriate for Scala 2.11, which is the default set in one of the files.  It is possible to build for version 2.12 as well.

1. If you just finished testing, it is probably better to get out of the build directory and back into the one that contains subdirectories `eigen` and `dynet`.<br>
`cd ../../../..`
1. Remove the older version of `scala`.<br>
`sudo apt-get remove scala`
1. Download the newer version, which doesn't seem to be available via `apt-get`.  This will write the file to the current directory.<br>
`sudo wget http://scala-lang.org/files/archive/scala-2.12.4.deb`
1. Now install it.<br>
`sudo dpkg -i scala-2.12.4.deb`
1. Change directory again in preparation for a new build.<br>
`cd dynet`
1. Move the previous build out of the way.<br>
`mv build build_scala_2.11`
1. Create a directory for the new build and `cd` to it.<br>
`mkdir build`<br>
`cd build`
1. Run the `cmake` command again, but add a parameter that specifies the Scala version to be used.
   ```
   cmake .. -DSCALA_VERSION=2.12.4 -DEIGEN3_INCLUDE_DIR=../../eigen -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON
   ```
Again, if you are using an Ubuntu version earlier than 18.04, you may have to change `../../eigen` to `../eigen`.
1. Run `make` as before.<br>
`make`
1. Test again, using the updated but abbreviated Scala version number, which is 2.12 here.
   ```
   cd contrib/swig
   scala -cp dynet_swigJNI.jar:dynet_swigJNI_dylib.jar:dynet_swigJNI_scala_2.12.jar:target/scala-2.12/classes/ edu.cmu.dynet.examples.XorScala
   ```

## On <a id="windows">Windows</a>

The Windows edition of DyNet is the least tested of the platforms and not all components could be built successfully.  Instead, the crucial platform-specific `dynet_swig.dll` was built on Windows and other cross-platform files were borrowed from the Linux version.  The parts of the directory structure relevant to the instructions below are shown here:
```
- dynet-2.1
  - dynet-2.1
    - dynet
      - build
        - contrib
          - swig
            - Debug
              - dynet_swig.dll
            - Release
              - dynet_swig.dll
        - dynet.sln
        - examples
          - Debug
            - xor.exe
          - Release
            - xor.exe
      - contrib
        - swig
          - dynet_swig.i
      - dynet
        - io.cc
- eigen-eigen-b2e267dc99d4
  - eigen-eigen-b2e267dc99d4
    - Eigen
- swigwin-3.0.12
  - swigwin-3.0.12
    - swig.exe
- dynet-2.1.zip
- eigen-eigen-b2e267dc99d4.zip
- swigwin-3.0.12.zip
```
The redundant directories are a side-effect of using the default `Extract All...` option when unzipping.

### Tool

All of the necessary tools can be obtained with a web browser and do not require separate download programs.  Since only a partial build is performed, neither the `scala` nor `sbt` tools needs to be installed.
1. `cmake` will be used to generate the Visual Studio project files.  It can be downloaded and installed in the normal way from `https://cmake.org/files/v3.12/cmake-3.12.0-win64-x64.msi`.  It is necessary that `cmake` be available from the command line, so be sure that it is added to your `Path`, if only temporarily.
1. A pre-build version of `swig` can be downwloaded from `https://sourceforge.net/projects/swig/files/swigwin/swigwin-3.0.12/swigwin-3.0.12.zip/download` and unzipped into the directory structure shown above.  It is not necessary to adjust the `Path` variable to account for it.
1. Visual Studio can be downloaded from somewhere near `https://visualstudio.microsoft.com/vs/older-downloads/`.  The 2015 version was used for this project.  Visual Studio will not be called from the command line, so it is not necessary to alter the path for it.
1. Java will be needed.  It can be downloaded from `https://www.java.com/en/download/` and installed interactively.  It may be difficult to match the exact version used to build *fatdynet*, but any Version 8 should be compatible.
1. Neither `scala` nor `sbt` are needed for this abbreviated build, since they only create files that are available from builds on the other platforms.  They are only needed to make use of *fatdynet* after it has been built.

### Code

As with many of the tools, the code can be downloaded without specialized programs.
1. The preferred release of Eigen is found at `https://bitbucket.org/eigen/eigen/get/b2e267d.zip`.  Download it and install into the directory structure shown above.
1. DyNet itself is available from `https://github.com/clab/dynet/archive/2.1.zip`.  Again download and unzip to match the structure above.
1. As with the Macintosh and Linux versions, some changes to the code are required.  The first change is to a file that will affect compatability with the Macintosh and Linux versions, so this change should probably be made for all platforms.  In file `dynet_swig.i` that is shown in the directory structure above, the line<br>
`File tempFile = File.createTempFile("dynet", "");`<br>
should be changed to<br>
`File tempFile = File.createTempFile("dynet", ".dll");`<br>
as can be performed with any reasonable text editor.
1. The next set of changes apply to the same file, but don't adversely affect other platforms.  The change need only be made for Windows, whose Visual Studio seems to be more sensitive to multiply defined functions.  Several duplicates need to be commented out:
    1. Starting at approximately line 541, the code<br>
        ```
        // We need two overloaded versions of `max`, but apparently %template
        // gets unhappy when you use it to overload a function, so we have to define
        // the `ExpressionVector` version of `max` explicitly.
        %{
        namespace dynet {
        Expression max(const std::vector<Expression>& xs) {
          return detail::f<Max, std::vector<Expression>>(xs);
        };
        }
        %}
        ```
        can be commented out like so:<br>
        ```
        // We need two overloaded versions of `max`, but apparently %template
        // gets unhappy when you use it to overload a function, so we have to define
        // the `ExpressionVector` version of `max` explicitly.
        // %{
        // namespace dynet {
        // Expression max(const std::vector<Expression>& xs) {
        //   return detail::f<Max, std::vector<Expression>>(xs);
        // };
        // }
        // %}
        ```
    1. Similarly, code starting at line 610,<br>
        ```
        // Concatenate and ConcatenateCols got changed around, need to implement
        // explicitly now.
        %{
        namespace dynet {
        inline Expression concatenate_to_batch(const std::vector<Expression>& xs) {
          return detail::f<ConcatenateToBatch>(xs);
        };

        inline Expression concatenate_cols(const std::vector<Expression>& xs) {
          return detail::f<Concatenate>(xs, 1);
        };

        inline Expression concatenate(const std::vector<Expression>& xs, unsigned d) {
          return detail::f<Concatenate>(xs, d);
        };
        }
        %}
        ```
        can be removed with comments as such:<br>
        ```
        // Concatenate and ConcatenateCols got changed around, need to implement
        // explicitly now.
        // %{
        // namespace dynet {
        // inline Expression concatenate_to_batch(const std::vector<Expression>& xs) {
        //   return detail::f<ConcatenateToBatch>(xs);
        // };
        // 
        // inline Expression concatenate_cols(const std::vector<Expression>& xs) {
        //   return detail::f<Concatenate>(xs, 1);
        // };
        // 
        // inline Expression concatenate(const std::vector<Expression>& xs, unsigned d) {
        //   return detail::f<Concatenate>(xs, d);
        // };
        // }
        // %}
        ```
1. One bug fix has been included with *fatdynet* versions 0.2.2 and higher.  Two lines in `io.cc`
    ```cpp
    size_t strsize = p.dim.size() * (FLOAT32_PRECISION + FLOAT32_EXPONENT + 6) + 1;
    ...
    size_t strsize = p.all_dim.size() * (FLOAT32_PRECISION + 8) + 1;
    ```
    should be changed to
    ```cpp
    size_t strsize = static_cast<size_t>(p.dim.size()) * (FLOAT32_PRECISION + FLOAT32_EXPONENT + 6) + 1;
    ...
    size_t strsize = static_cast<size_t>(p.all_dim.size()) * (FLOAT32_PRECISION + 8) + 1;
   ```

### Build

The Windows build begins with a few commands at the prompt which create the files necessary to continue interactively with Visual Studio.
1. On the command line (`cmd` is recommended over PowerShell for this), create the `build` directory so that it fits into the directory structure shown above and `cd` into it:<br>
`cd dynet-2.1\dynet-2.1\dynet`<br>
`mkdir build`<br>
`cd build`
1. Issue the `cmake` command to generate the Visual Studio project files.  This assumes that `cmake` is accessible via the `Path` variable.  It is safer to specify the full path to the Eigen files starting with the drive letter, but use forward slashes (/) instead of backward (\\).  Adjust the following command for your directory structure and then execute:
```
cmake .. -DSWIG_EXECUTABLE=D:/Users/you/Projects/dynet/swigwin-3.0.12/swigwin-3.0.12/swig.exe -DSWIG_DIR=D:/Users/you/Projects/dynet/swigwin-3.0.12/swigwin-3.0.12 -DEIGEN3_INCLUDE_DIR=D:/Users/you/Projects/dynet/eigen-eigen-b2e267dc99d4/eigen-eigen-b2e267dc99d4 -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON -G"Visual Studio 14 2015 Win64"
```
Successful execution should end in a message similar to
```
-- Build files have been written to: D:/Users/you/Projects/dynet/dynet-2.1/dynet-2.1/build
```
1. Next start Visual Studio and open the solution file `dynet.sln`, perhaps by double clicking on it.
1. You may want to set the Solution Configuration to `Release` instead of `Debug`.
1. The `dynet_swig` project is the target here, so ignore others like `ZERO_CHECK`, `ALL_BUILD`, and `INSTALL`.  Instead, right click on the `dynet_swig` project and choose `build`.  The result of a successful build is the file `dynet_swig.dll`, which is needed for *fatdynet*.  The file needs to be combined with other Java and Scala files in this *fatdynet* project before it can be reasonably exercised on Windows, because some of the other Visual Studio projects do not build properly.

### Test

You may want to build the `xor` project as well, because it results in an executable file which will test C++ execution of DyNet code.  Right click on the project in Visual Studio and choose `Build`.  Find the resulting `xor.exe`, execute from the command line, and inspect the output.  It should look something like
```
[dynet] random seed: 298588161
[dynet] allocating memory: 512MB
[dynet] memory allocation done.
digraph G {
  rankdir=LR;
  nodesep=.05;
  N0 [label="v0 = parameters({8,2}) @ 000002B0380DD050"];
  N1 [label="v1 = parameters({8}) @ 000002B0380DD190"];
  N2 [label="v2 = parameters({1,8}) @ 000002B0380DD2D0"];
  N3 [label="v3 = parameters({1}) @ 000002B0380DD410"];
...
E = 1.95219e-08
E = 7.85351e-09
E = 3.15605e-09
E = 1.27642e-09
E = 5.14582e-10
```

### Update

The Scala code is not generated for Windows, so there is no need to perform the additional steps.  Borrow the Java and Scala files that result from builds on the other platforms.
