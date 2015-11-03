To Build:

Clone llvm git repo first.

    git clone http://llvm.org/git/llvm.git

Clone this repo (clang) into a folder tools/clang in that tree.

    cd tools
    git clone https://github.com/cbeck88/clang.git

Go back to llvm root, make a build directory.

    cd ..
    mkdir build

Now build with cmake like so:

    cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="X86" ..
    
    make clang-test