*When running eoddatatolean with no command line arguments*

commandline help text should be output to the console containing a description of the available commandline arguments and should in particular note the required arguments.

***

*When running eoddatatolean without a source directory command line argument*

the program should exit with an error indicating that a source directory is required.

***

*When running eoddatatolean without a destination directory command line argument*

the program should exit with an error indicating that a destination directory is required.

***

*When running eoddatatolean with both source and destination directory command line arguments specified and no list of instruments specified*

the program should attempt to produce a single output file per instrument in the source data.

***

*When running eoddatatolean with both source and destination directory command line arguments specified and a list of instruments specified*

the program should only attempt to produce a single output file per instrument in the list of instruments specified.

***