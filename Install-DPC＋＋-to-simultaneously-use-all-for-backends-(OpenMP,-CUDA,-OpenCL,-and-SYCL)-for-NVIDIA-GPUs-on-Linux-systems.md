(See also: https://intel.github.io/llvm-docs/GetStartedGuide.html#build-dpc-toolchain-with-support-for-nvidia-cuda)

### Specify and create DPC++ install directory
```bash
export DPCPP_HOME=~/dpcpp_install_dir
mkdir -p $DPCPP_HOME
cd $DPCPP_HOME
```

### Clone Intel's LLVM fork SYCL branch
```bash
git clone git@github.com:intel/llvm.git -b sycl
cd llvm
```

### Optionally: check out the most tested DPC++ commit
```bash
git checkout faaba28541138d7ad39a7fa85fa85b863560b45f
```

### Patch DPC++ to also support OpenMP and add necessary libraries for code coverage analysis
Create patch file:
```bash
touch dpcpp.patch
```
Add the patch specification to the created patch file `dpcpp.patch`:
```diff
index 283ffbd5dd91..ae7aae00d486 100644
--- a/buildbot/configure.py
+++ b/buildbot/configure.py
@@ -13,7 +13,7 @@ def do_configure(args):
     if not os.path.isdir(abs_obj_dir):
       os.makedirs(abs_obj_dir)
 
-    llvm_external_projects = 'sycl;llvm-spirv;opencl;libdevice;xpti;xptifw'
+    llvm_external_projects = 'sycl;llvm-spirv;opencl;libdevice;xpti;xptifw;clang-tools-extra;compiler-rt;openmp'
 
     libclc_amd_target_names = ';amdgcn--;amdgcn--amdhsa'
     libclc_nvidia_target_names = 'nvptx64--;nvptx64--nvidiacl'
@@ -147,7 +147,8 @@ def do_configure(args):
         "-DLLVM_ENABLE_LLD={}".format(llvm_enable_lld),
         "-DSYCL_BUILD_PI_ESIMD_EMULATOR={}".format(sycl_build_pi_esimd_emulator),
         "-DXPTI_ENABLE_WERROR={}".format(xpti_enable_werror),
-        "-DSYCL_CLANG_EXTRA_FLAGS={}".format(sycl_clang_extra_flags)
+        "-DSYCL_CLANG_EXTRA_FLAGS={}".format(sycl_clang_extra_flags),
+        "-DENABLE_LIBOMPTARGET=OFF"
     ]
 
     if args.l0_headers and args.l0_loader:
```
Apply the patch:
```bash
git apply dpcpp.patch
```

### Configure DPC++:
```bash
python buildbot/configure.py --cuda
```
If CUDA couldn't be found (only results in a CMake warning!), add `"-DCUDA_TOOLKIT_ROOT_DIR=/path/to/cuda/installation"` to the end of the `cmake_cmd` array in `buildbot/configure.py`.

### Build DPC++ with OpenMP support
```bash
python buildbot/compile.py
cmake --build build -- omp
cmake --build build -- install
```

### Set necessary environment variabes
```bash
export LD_LIBRARY_PATH=$DPCPP_HOME/llvm/build/install/lib:$DPCPP_HOME/llvm/build/lib:$LD_LIBRARY_PATH
export LIBRARY_PATH=$DPCPP_HOME/llvm/build/lib:$LIBRARY_PATH
export CPLUS_INCLUDE_PATH=$DPCPP_HOME/llvm/build/projects/openmp/runtime/src:$DPCPP_HOME/llvm/build/install/include:$CPLUS_INCLUDE_PATH
export PATH=$DPCPP_HOME/llvm/build/bin:$PATH
export OpenCL_INCLUDE_DIR=$DPCPP_HOME/llvm/build/include/sycl 
export OpenCL_LIBRARY=$DPCPP_HOME/llvm/build/lib
```

***
After that, running
```bash
cmake -DPLSSVM_TARGET_PLATFORMS="cpu;nvidia:sm_80" -DCMAKE_BUILD_TYPE=Release -DPLSSVM_ENABLE_LTO=OFF -DCMAKE_CXX_COMPILER=clang++ ..
```
on the PLSSVM library should result in a message like (at the end of the CMake output):
```
-- Enabled backends with respective targets:
--  - OpenMP: cpu
--  - CUDA: nvidia (sm_80)
--  - OpenCL: cpu, nvidia
--  - SYCL (dpcpp*): cpu, nvidia (sm_80)
```

***
last tested on 2022-04-05 with `clang version 14.0.0 (https://github.com/intel/llvm faaba28541138d7ad39a7fa85fa85b863560b45f)`