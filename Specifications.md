**When running packagedataforlean with no command line arguments**

commandline help text should be output to the console containing a description of the available commandline arguments and should in particular note the required arguments.

***

**When running packagedataforlean without a source directory command line argument**

the program should exit with an error indicating that a source directory is required.

***

**When running packagedataforlean without a destination directory command line argument**

the program should exit with an error indicating that a destination directory is required.

***

**When running packagedataforlean with both source and destination directory command line arguments specified and no list of instruments specified**

the program should attempt to produce a single output file per instrument in the source data.

***

**When running packagedataforlean with both source and destination directory command line arguments specified and a list of instruments is specified as a comma separated string**

*given all the listed instruments do exist in the source data* 

the program should only attempt to produce a single output file per instrument in the list of instruments specified.

*given not all the listed instruments exist in the source data*

the program should only attempt to produce a single output file per instrument in the list of instruments specified and it should indicated which of the supplied instruments were not found, the program should still indicate successful completion.

***

**When running packagedataforlean with both source and destination directory command line arguments specified and a source file extension is specified**

the program should attempt to scan for source files using the specified extension only.

***