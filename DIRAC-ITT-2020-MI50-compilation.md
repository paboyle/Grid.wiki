Similar to other systems for prerequisites.

```
../configure --enable-unified=no \
	     --enable-accelerator=hip \
	     --enable-comms=mpi3-auto \
	     --enable-precision=single \
	     --disable-openmp \
	     --enable-simd=GPU \
	     --enable-gen-simd-width=64 \
	     CXX=hipcc \
	     MPICXX=mpicxx \
	     CPPFLAGS="-I/opt/rocm-3.7.0/rocthrust/include/"
	     LDFLAGS="-L/opt/rocm-3.7.0/rocthrust/lib/"
```
Manually removed Gparity code due to HIP compiler internal compiler error, then it worked.