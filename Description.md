You will implement a simplified version of the MapReduce framework. Note that you are not writing the application (e.g., wordcount); you are writing the system, or framework, on which these applications will run. In other words, you will still be using the C library and UNIX system call APIs to implement the given functions, but unlike previous projects, you will also be providing a precisely specified API to allow other software to utilize your system. You are required to ensure that your framework correctly implements this precise interface expected by the application.

In the simplified MapReduce framework (illustrated in Figure 1), there are only two stages: Map and Reduce. We will call the individual threads carrying out Map and Reduce “mappers” and “reducers,” respectively. 

**The mappers will read from an input file and produce key-value pairs to use as input for the reducer.** 

**The single reducer will consume these key-value pairs and write its results to an output file.**

The application will provide you with functions “Map” and “Reduce” to be executed in each stage, and your code will create a thread for each mapper and one for the reducer and run them concurrently. Each mapper thread will share a separate buffer with the reducer for transferring data between stages, and you will need to be sure to synchronize their access to this shared data.

You will be given a header file defining the API, a source file which contains the functions you must implement, and a set of pre-compiled MapReduce tasks. These tasks will include mr-wordc as well as some basic tools and unit tests to help with development, and more tools and tests may be provided as the project progresses. This code has been written by Devin Pohly, who will offer an in-depth description of the API and general tips for the project during the lectures on March 28 (Monday).