LLVM uses CMake as the primary build system that is translated to Makefiles and make does the build. A contemporary and faster (especially for rebuilds) alternative is [Ninja build](http://martine.github.com/ninja/). Here is how to build LLVM with Ninja.

First, you will need to install ninja, which is a part of Google depot_tools used in Chrome. Please, follow [these instructions](http://dev.chromium.org/developers/how-tos/install-depot-tools). Don't forget to add depot_tools into your $PATH env variable.

Second, let's assume that you have already checked out LLVM and maybe Clang and the current directory is top-level for the checkout.

```
# Configure
mkdir cbuild
cd cbuild
cmake -G Ninja ..

# Build
ninja 
# Install 
ninja install

# Run LLVM tests
ninja check

# Run Clang tests
ninja clang-test
```

That's it!

Benchmarks (on my machine):

```
Clean build:
make -j10: 329 sec
ninja: 335 sec # 2% slowdown

Dirty build (whitespace change of one file under lib/Target/MSP430):
make -j10: 19.8 sec
ninja: 19.0 sec # 4% speed up
```

Most of the time, it spends on linking. Let's try it with Gold linker:

```
Clean build:
make -j10: 310 sec
ninja: 317 sec # 2% slowdown

Dirty build
make -j10: 7.1 sec
ninja: 6.3 sec # 11% speedup

Dirty build if there's a compile error:
make -j10: 2.3 sec
ninja: 1.5 sec # 35% speedup
```

Resume: Gold is definitely useful. ninja is faster on real-case scenarios (when you iterate) but it's not that important.

Update (TODO: rewrite the text above): using ```cmake -G Ninja -DBUILD_SHARED_LIBS=true ..``` improves the time of dirty build to just 2.4 sec in Ninja case, which is really cool.