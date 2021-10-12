## How to install DPC++ to simultaneously use all for backends (OpenMP, CUDA, OpenCL, and SYCL) for NVIDIA GPUs on Linux systems

See also: https://intel.github.io/llvm-docs/GetStartedGuide.html#build-dpc-toolchain-with-support-for-nvidia-cuda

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

### Patch DPC++ to also support OpenMP and add necessary libraries for code coverage analysis
Create patch file:
```bash
touch dpcpp.patch
```
Add the patch specification to the created patch file `dpcpp.patch`:
```diff
index c8daa90492a4..81ffcbb37ed4 100644
--- a/buildbot/configure.py
+++ b/buildbot/configure.py
@@ -13,7 +13,7 @@ def do_configure(args):
     if not os.path.isdir(abs_obj_dir):
       os.makedirs(abs_obj_dir)
 
-    llvm_external_projects = 'sycl;llvm-spirv;opencl;libdevice;xpti;xptifw'
+    llvm_external_projects = 'sycl;llvm-spirv;opencl;libdevice;xpti;xptifw;clang-tools-extra;compiler-rt'
 
     if args.llvm_external_projects:
         llvm_external_projects += ";" + args.llvm_external_projects.replace(",", ";")
@@ -25,7 +25,7 @@ def do_configure(args):
     xptifw_dir = os.path.join(abs_src_dir, "xptifw")
     libdevice_dir = os.path.join(abs_src_dir, "libdevice")
     llvm_targets_to_build = 'X86'
-    llvm_enable_projects = 'clang;' + llvm_external_projects
+    llvm_enable_projects = 'clang;openmp;' + llvm_external_projects
     libclc_targets_to_build = ''
     libclc_gen_remangled_variants = 'OFF'
     sycl_build_pi_cuda = 'OFF'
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
--  - OpenCL: cpu, nvidia (sm_80)
--  - SYCL (DPC++): cpu, nvidia (sm_80)
```

***
last tested on 2021-10-12 with `clang version 14.0.0 (git@github.com:intel/llvm.git 1a08b7e2486416e2b87b06c95076dd36f85302da)`