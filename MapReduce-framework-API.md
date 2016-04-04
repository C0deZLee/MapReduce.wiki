# Provided 

## map(mr, infd, id, nmaps): 

    * Implements the application’s Map function, which will be run in parallel using the number of mapper threads specified in mr_create. 
    * Returns 0 to indicate success and nonzero to indicate failure
    * params: 
        * a pointer to your MapReduce structure
        * a file descriptor that can be used to read input
        * a unique mapper ID from 0 to one less than the number of mapper threads
        * the total number of mapper threads being used

## reduce(mr, outfd, nmaps): 
    * Implements the application’s Reduce function. 
    * Returns 0 to indicate success and nonzero to indicate failure
    * params: 
        * a pointer to your MapReduce structure
        * a file descriptor that can be used to write output
        * the number of mapper threads being used

# Need Implement 

* mr_create(mapfn, reducefn, threads): 
    * Allocates, initializes, and returns a new instance of your MapReduce framework, which will eventually execute the given Map and Reduce callbacks using the specified number of mapper threads. 
    * Returns NULL on error.
    * paras: 
        * map_fn map (a callback function?)
        * reduce_fn reduce (another callback function?)
        * int threads

* mr_destroy(mr): Destroys and cleans up an existing instance of your MapReduce framework. Any resources which were acquired or created in mr_create should be released or destroyed here.
* mr_start(mr, inpath, outpath): Begins a multi-threaded MapReduce operation using the initialized framework, using the specified files for input and output. If the output file does not exist, it should be created; if it does, it should be truncated and overwritten. Returns 0 if successful and nonzero on error.
2
* mr_finish(mr): Blocks until the entire MapReduce operation is complete and all threads are finished. Returns 0 if every Map and Reduce callback returned 0 (success), or nonzero if any of them returned nonzero.