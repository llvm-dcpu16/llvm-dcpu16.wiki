From time to time, we need to update LLVM and Clang versions to the tip of the tree. Below is the algorithm how to do that.

On the high level, the process consist of two stages. First, we need to update ```master``` branches in llvm-dcpu16 and clang repositories. After that, we need to merge ```dcpu16``` branch with ```master``` in both repositories.

### Updating ```master``` branches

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

# Delete the checkout, because it points to llvm-dcpu16/llvm-dcpu16, not the developer fork
cd ../..
rm -rf llvm-dcpu16
```

### Updating ```dcpu16``` branches

This stage should be done from the developer fork and the merge results should be sent us a pull request, because it's likely to have some non-trivial changes to merge the code, so this should be code-reviewed.

You can use the existing checkout, but the instructions below do not assume that. Also, I use ```developer``` as a substitute of your login.

```
# Checkout and update LLVM in your fork
git clone git@github.com:developer/llvm-dcpu16.git
cd llvm-dcpu16
git remote add upstream git@github.com:llvm-dcpu16/llvm-dcpu16.git
git checkout master
git pull upstream master
git push origin master
git checkout dcpu16
git pull upstream dcpu16
git push origin dcpu16
git merge master

# Optional stage of resolving merge conflicts
...

# Checkout and update Clang
cd tools
git clone git@github.com:developer/clang.git # Replace developer to your login
cd clang
git remote add upstream git@github.com:llvm-dcpu16/clang.git
git checkout master
git pull upstream master
git push origin master
git checkout dcpu16
git pull upstream dcpu16
git push origin dcpu16
git merge master

# Optional stage of resolving merge conflicts
...

# Testing that everything is fine
cd ../..
mkdir cbuild
cd cbuild
cmake ..
make -j4
make check -j4
make clang-test -j4
```

If everything looks fine, please make pull requests for llvm-dcpu16 and clang and fine someone to review the merge.
