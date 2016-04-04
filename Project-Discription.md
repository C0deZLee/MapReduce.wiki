# Purpose and Background
This project is designed to give you experience in writing multi-threaded systems by implementing a simplified “MapReduce” framework. The end product will be a base on which a variety of different parallel computations can be run, including a parallel version of the word-counting application.
Many commonly occurring data processing tasks can be expressed as “feed-forward sequences” of stages wherein: (i) the first stage s1 reads inputs from one or more files, (ii) stage sk (1 ≤ k ≤ n) applies some transformation upon its input to create an intermediate output which serves as the input for sk+1, and (iii) the last stage sn writes the final output to one or more files. Furthermore, very often individual stages are highly parallelizable (offering the user an effective knob for using available machines/resources for performance improvements). Consider how the following two popular tasks can be programmed to fit this basic structure:

• wordcount: The first stage reads individual words and produces key-value pairs of the form (word, 1). The second stage consumes these, groups them by key, and sums up the counts in each group to produce the final output. Notice how the first stage can be parallelized (very similar to what you did in P2).

• grep: The first stage reads individual lines from a file or set of files and matches each line against a given regular expression, producing key-value pairs of the form (match, 1). The second stage, as in wordcount, consumes these and sums the number of occurrences.

Given this staged structure, many researchers/engineers have found it beneficial to implement a com- mon software infrastructure (“framework”) for the task-independent portions of this processing (e.g., setting up threads). This allows programmers to focus on coding their task-specific stages and simply re-use the task-independent functionality offered by the framework. MapReduce, developed by Google, is among the most popular examples of such a framework.

This project brings together many different ideas covered in class and will introduce you to several challenges and best practices in systems programming. Most notable among these are as follows.

• You will learn to write multi-threaded code that correctly deals with race conditions.
• You will appreciate the role of layering and interfaces in the design of systems software.
• You will continue to carry out simple performance evaluation experiments to examine the per- formance impact of (i) the degree of parallelism in one of the stages and (ii) the size of the shared buffers using which the two stages of your application communicate.