Seven different methods will be timed. These methods are 
* seq
* wy1
* wy2
* yty1
* yty2
* numpy
* Niliou's seq

Aladdin Seaifan has coded the first five methods.  Niloufar Afsariardchi has coded the last method. Finally, we compare to numpy's cholesky function.

# Efficiency Test on the GPC
The following commands are an example of how to run these tests on the GPC

`$cd Scintillometry/src/Test/timingTest`  
`$module load intel/15.0.2 openmpi/intel/1.6.4 gcc python`  
`$WRITE_TO="/scratch2/p/pen/USER/" python timing.py numOfThreads numOfProcessors numOfBlocks sizeOfBlocks blockingFactor numberOfRuns`

_numberOfRuns_ is the number of times to time each method for a more statistical answer  

Each arguments can take an integer. Additionally, each argument excluding __numberOfRuns__ is allowed a _initial-final_ format, where you can submit a range of values to time. For example

`$WRITE_TO="/scratch2/p/pen/seaifan/" python timing.py 1-8 1 8 300 20 3`

measures the execution time of each of the methods 3 times, while varying the number of threads from 1 to 8. Other properties used here includes; 1 processor, 8 blocks of size 300, and a blocking factor of 20.
### Threading Results
![4 blocks of size 300. Varying thread count from 1 to 8.](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/Test/timingTest/results/n4_m300_p10_thread1-8.png)

![8 blocks of size 200. Varying thread count from 1 to 8.](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/Test/timingTest/results/n8_m200_p10_thread1-8.png)

The first notable things from this figure is that all new methods are in fact faster than the sequential method coded by Niloufar Afsariardchi. Unfortunately, they all still remain to be slower than Numpy's method. However, as the number of blocks increases, the gap between the blocking methods and numpy's method do close!

The most important result is that although numpy's function does get significantly faster as the number of threads increases, we do not see the same in the other methods. 

###Numpy dot function
Initially, we believed the cause might be because numpy's dot function are not threading properly. Therefore, we decided to test numpy's dot function. Here are our results.

![Testing threading impact on Numpy's dot function with varying matrix size](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/Test/TestNumpy/NumpyDotSpeedTest.png)

As we see from the figure above, numpy.dot does thread! However, the smaller the matrix, the less it threads. Therefore, we require our matrix to be big enough to thread properly. It might be simple to assume that the bigger the block size (m), the bigger the matrix will be when applying numpy.dot. However, this is not the case. In our methods, what directly determines how big a matrix will be when applying numpy.dot is the blocking factor (p). The blocking factor must always be smaller than the block size. It is also recommended that the block size is an integer multiple of the blocking factor. 
