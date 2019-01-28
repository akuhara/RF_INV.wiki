# 必要な環境
以下のライブラリをあらかじめインストールする必要がある．
* [FFTW](http://fftw.org/)
* [LAPACK](http://www.netlib.org/lapack/)
前者はフーリエ変換のため，後者は逆行列の計算に用いられる．
これらのライブラリをインストールした場所を`Makefile`に指定する必要がある．

また，並列計算のために，Open MPIを使用する．
* [Open MPI](https://www.open-mpi.org/)

GNU fortran compiler (いわゆる `gfortran`)を用いてOpen MPI をコンパイルすることを推奨する．その場合，`Makefile`すでに書かれているコンパイラのオプションをそのまま使用することができる．
