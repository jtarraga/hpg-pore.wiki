You can learn how to use some of the HPG Pore most important features in this 5-minutes tutorial. It is assumed that you have HPG Pore installed, otherwise please visit the section [Downloads](Downloads-and-installation).

To run this worked example you also need:

* A small FAST5 dataset from Chromosome 20: [test_paired_chr20.tar.gz](datasets/test_paired_chr20.tar.gz)

#### Preparing the environment

Create a folder and download there the compressed FAST5 dataset and human chromosome, then uncompress this file:

    mkdir tutorial
    cd tutorial
    tar zxvf test_fast5.tar.gz

HPG Pore script, jar and dynamic library are assumed to be in the same directory than data in this tutorial, so copy it into the folder. Now you should have these files:

    test_fast5
    hpg-pore.sh
    hpgpore.jar
    libhpgpore.so

HPG Pore runs both a) on a local environment, i.e., a single computer with a local or distributed POSIX file system, and b) on a Hadoop environment, a cluster of computers that implements the map-reduce paradigm.

To see all available commands and parameters, type:

    ./hpp-pore.sh -h


#### Running on a local environment



#### Running on a Hadoop environment