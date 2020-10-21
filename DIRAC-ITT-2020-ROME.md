Use AVX2, similar to ICEXA (CPU), but suggest LLVM:
```
../configure --enable-comms=mpi     \
             --enable-simd=AVX2          \
             --prefix $HOME/prefix-cpu   \
             MPICXX=mpicxx              \
             LDFLAGS=-L$HOME/prefix/lib/ \
             CXXFLAGS="-I$HOME/prefix/include/ -std=c++11 -fpermissive"
make -j 24
```

