# Provided 

### int map_fn(struct map_reduce *mr, int infd, int id, int nmaps)

* Implements the application’s Map function, which will be run in parallel using the number of mapper threads specified in mr_create. 
* Returns 0 to indicate success and nonzero to indicate failure
* params: 
    * a pointer to your MapReduce structure
    * a file descriptor that can be used to read input
    * a unique mapper ID from 0 to one less than the number of mapper threads
    * the total number of mapper threads being used

### int reduce_fn(struct map_reduce *mr, int outfd, int nmaps)

* Implements the application’s Reduce function. 
* Returns 0 to indicate success and nonzero to indicate failure
* params: 
    * a pointer to your MapReduce structure
    * a file descriptor that can be used to write output
    * the number of mapper threads being used

# Need Implement 

### struct map_reduce *mr_create(map_fn map, reduce_fn reduce, int threads);

* Allocates, initializes, and returns a new instance of your MapReduce framework, which will eventually execute the given Map and Reduce callbacks using the specified number of mapper threads. 
* Returns NULL on error.
* paras: 
    * map_fn map (a callback function?)
    * reduce_fn reduce (another callback function?)
    * int threads

### void mr_destroy(struct map_reduce *mr);

* Destroys and cleans up an existing instance of your MapReduce framework. Any resources which were acquired or created in mr_create should be released or destroyed here.
* No returns.

### int mr_start(struct map_reduce *mr, const char *inpath, const char *outpath);

* Begins a multi-threaded MapReduce operation using the initialized framework, using the specified files for input and output. If the output file does not exist, it should be created; if it does, it should be truncated and overwritten. 
* Returns 0 if successful and nonzero on error.
* params: 
    * struct map_reduce *mr (a pointer points to map_reduce struct)

### int mr_finish(struct map_reduce *mr);

* Blocks until the entire MapReduce operation is complete and all threads are finished. 
* Returns 0 if every Map and Reduce callback returned 0 (success), or nonzero if any of them returned nonzero.
* params:
    * struct map_reduce *mr (a pointer points to map_reduce struct)

### mr_produce(struct map_reduce *mr, int id, const struct kvpair *kv);
* Adds the key-value pair kv to the buffer for the given mapper ID. If there is not enough room in the shared buffer, this function should block until there is. 
* Returns 1 if successful and -1 on error (this convention mirrors that of the standard “write” function).
* params:
    * struct map_reduce *mr, 
    * int id, 
    * const struct kvpair *kv

### int mr_consume(struct map_reduce *mr, int id, struct kvpair *kv);
* Retrieves the next key-value pair from the buffer for the given map- per ID and writes it in the locations indicated by kv. If no pair is available, this function should block until one is produced or the specified mapper thread returns. 
* Returns 1 if successful, 0 if the mapper returns without producing another pair, and -1 on error (this convention mirrors that of the standard “read” function).
* params:
    * struct map_reduce *mr, 
    * int id, 
    * struct kvpair *kv
* Note: The caller is responsible for allocating memory for the key and value, and will specify the size of the available space in the corresponding size fields. The mr_consume function should update the size fields to indicate the actual number of bytes placed in each.

#### Note
When talks about the "caller", this is the program,which is using the framework, not the framework itself. If the caller is required to do something, that means your code may assume it has been done.

# Struct Def

### kvpair (a general key-value pair structure)
```
struct kvpair {
	/* Pointers to the key and value data */
	void *key;
	void *value;

	/* Size of the key and value data in bytes */
	uint32_t keysz;
	uint32_t valuesz;
}; 
```

### map_reduce (need implement)
```
struct map_reduce {
	/* add your fields here */
	
};
```