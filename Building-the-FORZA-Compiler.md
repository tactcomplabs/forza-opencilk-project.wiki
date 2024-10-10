Steps to build the FORZA compiler (assumes that you have riscv64-unknown-elf-gcc installed)

Clone the repo:
```
git clone https://github.com/tactcomplabs/forza-opencilk-project.git
cd forza-opencilk-project
git checkout dev/18.x-FORZA
mkdir build
cd build
````

Build + Install LLVM+Clang (change the paths for your environment):
```
cmake -DLLVM_ENABLE_PROJECTS="clang;clang-tools-extra;lld" -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="RISCV" -DCMAKE_INSTALL_PREFIX=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09 -DLLVM_DEFAULT_TARGET_TRIPLE="riscv64-unknown-elf" -DLLVM_INSTALL_TOOLCHAIN_ONLY=On -DDEFAULT_SYSROOT=/scratch/opt/ohpc/pub/compiler/riscv-gcc/12.2.0/bin/../riscv64-unknown-elf ../llvm
make -j
make install
```

Build + Install Compiler-RT (change the paths for your environment):
```
cd ..
mkdir build_Rt
cd build_rt
cmake -DCMAKE_INSTALL_PREFIX=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09 -DCMAKE_TRY_COMPILE_TARGET_TYPE=STATIC_LIBRARY -DCMAKE_AR=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09/bin/llvm-ar -DCMAKE_NM=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09/bin/llvm-nm -DCMAKE_RANLIB=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09/bin/llvm-ranlib -DCMAKE_C_FLAGS="--target=riscv64-unknown-elf -mcpu=forza" -DCMAKE_ASM_FLAGS="--target=riscv64-unknown-elf -mcpu=forza" -DCMAKE_C_COMPILER=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09/bin/clang -DCMAKE_C_COMPILER_TARGET=riscv64-unknown-elf -DCMAKE_ASM_COMPILER_TARGET=riscv64-unknown-elf -DCOMPILER_RT_OS_DIR="clang/18.1.8/lib" -DCMAKE_EXE_LINKER_FLAGS="-fuse-ld=lld" -DCOMPILER_RT_BUILD_BUILTINS=ON -DCOMPILER_RT_BUILD_SANITIZERS=OFF -DCOMPILER_RT_BUILD_XRAY=OFF -DCOMPILER_RT_BUILD_LIBFUZZER=OFF -DCOMPILER_RT_BUILD_MEMPROF=OFF -DCOMPILER_RT_BUILD_PROFILE=OFF -DCOMPILER_RT_BAREMETAL_BUILD=ON -DCOMPILER_RT_DEFAULT_TARGET_ONLY=ON -DLLVM_CMAKE_DIR=/opt/ohpc/pub/compiler/forza-compiler/2024-10-09/lib/cmake ../compiler-rt
make -j
make install
```

Build your test:
```
clang --target=riscv64-unknown-elf -mcpu=forza test.c -L/opt/ohpc/pub/compiler/forza-compiler/2024-10-09/lib/clang/18.1.8/lib
```