Welcome to the wiki!
## TODO
* Figure out what needs to be done to make threading more significant
    * Test threading for Numpy's dot function
    * Vary the blocking factor of the blocking methods and compare how threading effects their execution speed

* Time how much faster MPI is compared to non-MPI

* Implement zero padding optimization (Refer to Niliou's code)

* Scale the MPI code so that there can be an integer multiple of blocks to processors used.

* Compare results to Niliou's results and check that they match.

* Do final tests (unit testing maybe?) to confirm that there aren't any bugs.

* Keep in contact with SciNet BGQ so that they can get threading to work.