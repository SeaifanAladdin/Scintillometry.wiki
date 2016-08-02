We start with an n=2048 and m=50 matrix. After zero padding, our final matrix will be n=4096, m=200

In Scinet, we've selected the following:

    NP=4096
    OMP=4
    RPN=16

With the yty2 method, it took 214m12.415s, or 3h34m12s to factorize. The result can be found [here](https://github.com/SeaifanAladdin/Scintillometry/blob/master/src/results/2048x200_yty2_uc.npy)

Comparing our raw results with Niliou's, we have
![Comparing Niliou's raw results with yty2](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/plots/2048x200%20abs_diff%20yty2%20Niliou.png)

When doing the factorization with the the seq method, and comparing the results with Niliou's, we have
![Comparing Niliou's raw results with seq](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/plots/2048x200%20abs_diff%20seq%20Niliou.png)

Finally, comparing the seq with yty2
![Comparing seq raw results with seq](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/plots/2048x200%20abs_diff%20yty2%20seq.png)

By comparing seq with yty2, we can see that the increase in difference could be coming from roundoff error. Whereas the difference between Niliou's and my results might come from how we coded our algorithms.


Finally, we plot our results.
First, let us plot Niliou's results

![Niliou's result](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/plots/2048x200%20Niliou's%20result.png)


Now let's plot the yty2 result

![yty2](https://raw.githubusercontent.com/SeaifanAladdin/Scintillometry/master/src/plots/2048x200%20yty2%20result.png)
