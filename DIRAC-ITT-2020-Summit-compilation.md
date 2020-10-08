```
##################
# prerequisites: Lime, MPFR place in $HOME/prefix
##################
export prefix=$HOME/ITT/prefix
export grid=$HOME/ITT/GridCompile
mkdir -p $prefix
mkdir -p $grid
echo GRID $grid
echo PREFIX $prefix

##################
#LIME
##################
cd $prefix
wget http://usqcd-software.github.io/downloads/c-lime/lime-1.3.2.tar.gz
tar xvzf lime-1.3.2.tar.gz
cd lime-1.3.2
./configure --prefix $prefix
make all install

##################
#MPFR - summit is badly configured
##################
cd $prefix
wget https://www.mpfr.org/mpfr-current/mpfr-4.1.0.tar.gz
tar xvzf mpfr-4.1.0.tar.gz
cd mpfr-4.1.0
./configure --prefix $prefix
make all install

##################
#Obtain Grid and support codes
##################
module load gcc/6.4.0
module load cuda
cd $grid
git clone https://paboyle@github.com/paboyle/Grid
cd Grid
./bootstrap.sh

##################
#build Grid
##################
cd $grid/Grid
mkdir build-Nc3
cd build-Nc3
../configure --enable-comms=mpi          \
             --enable-simd=GPU           \
             --enable-summit             \
             --enable-accelerator=cuda   \
             --prefix $HOME/prefix       \
             CXX=nvcc                    \
             LDFLAGS=-L$HOME/prefix/lib/ \
            CXXFLAGS="-ccbin mpicxx -gencode arch=compute_70,code=sm_70 -I$HOME/prefix/include/ -std=c++11" 
make -j 14
##################
#build Grid
##################
cd $grid/Grid
mkdir build-Nc4
cd build-Nc4
../configure --enable-comms=mpi          \
             --enable-simd=GPU           \
             --enable-accelerator=cuda   \
             --enable-summit             \
             --enable-Nc=4               \
             --prefix $HOME/prefix       \
             CXX=nvcc                    \
             LDFLAGS=-L$HOME/prefix/lib/ \
            CXXFLAGS="-ccbin mpicxx -gencode arch=compute_70,code=sm_70 -I$HOME/prefix/include/ -std=c++11" 
make -j 14
```