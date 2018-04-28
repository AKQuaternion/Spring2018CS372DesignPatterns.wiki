# Installation:
Install [homebrew](https://brew.sh/) if you don't already have it installed.

`% brew install llvm` will install clang and all the llvm tools. But because these are different than the Xcode installed versions of clang, they will not be in your path, so any time you want to use them you will need to update your path in your current terminal session:

`% export PATH=/usr/local/Cellar/llvm/6.0.0/bin/:/usr/local/Cellar/llvm/6.0.0/share/clang:"${PATH}"`

You will then be able to run `% clang-tidy somefile.cpp` (or other llvm tools.)

To run clang-tidy on all of the source in your project, use the script `% run-clang-tidy.py`. You will probably have to `%brew install libyaml` and `%sudo python -m easy_install pyyaml` first.

For information on things clang-tidy can check, see the [docs](http://clang.llvm.org/extra/clang-tidy/).

I found [this post](https://www.kdab.com/clang-tidy-part-1-modernize-source-code-using-c11c14/) helpful when setting things up.

# Usage
Navigate to your cmake build directory and do a
`% cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=1 /path/to/src` which will build the `compile_commands.json` file. Move this file to your source directory, navigate to your source directory. You are now ready to run `clang-tidy` on a specific file, or `run-clang-tidy.py` to run clang-tidy on all of your source files.

It's often easier to use a .clang-tidy file instead of typing your checks on the command line all the time. Here is my current [.clang-tidy](https://gist.github.com/AKQuaternion/4f35116a2a58436c8adeb8033b697f6f) file.