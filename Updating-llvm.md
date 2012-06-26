From time to time, we need to update LLVM and Clang versions to the tip of the tree. Below is the algorithm how to do that.

On the high level, the process consist of two stages. First, we need to update ```master``` branches in llvm-dcpu16 and clang repositories. After that, we need to merge ```dcpu16``` branch with ```master``` in both repositories.

    *** Updating ```master``` branches

This requires to create a new checkout to avoid any hiccups. ```master``` branches do not have any local modifications and are always pushed (no pull requested).

```
# Checkout LLVM
git clone git@github.com:llvm-dcpu16/llvm-dcpu16.git
cd llvm-dcpu16
git remote add mainline http://llvm.org/git/llvm.git
git checkout master
git pull --rebase mainline master
git push origin master

# Checkout Clang
cd tools
git clone git@github.com:llvm-dcpu16/clang.git
cd clang
git remote add mainline http://llvm.org/git/clang.git
git checkout master
git pull --rebase mainline master
git push origin master

# Test that the current LLVM revision is sane
cd ../..
mkdir cbuild
cd cbuild
cmake ..
make -j4
make check -j4
make clang-test -j4
```
