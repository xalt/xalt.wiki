Tracing script tell you
* How and where are things built?
* What version of XALT is being run?
* What compilers were used? For Intel compilers, mpicc calls mpiicc
* Where are the files stored?
* The script makes sure if link Record is doing the right thing.

Tracing Features on Frontera

* No tracing on login Node
* myinit and myfini are two functions that get called before and after an application executes.
* 0/1 says that tracing is done on task0 among one task. This second attribute after "/" shows job size (Number of Tasks). The first attribute is always zero as Xalt traces from task 0 only.
* No start record for a small size job. However, the end record will be there.
* Sampling can be turned off with XALT_SAMPLING=no
* XALT_MPI_ALWAYS_RECORD force start and end record generations.
* XALT_COMM_WORLD_SIZE changes the size of MPI_COMM_WORLD seen by XALT (For Testing only).

Question: Does the list of compilers get stored in the database or is used for tracing only?
[Robert]: Compilers get stored in the database.

Question: Does XALT record how many times a user runs a script on the login node?
[Robert]: Though it's possible to record, we don't do it as we want XALT to operate faster.

Question: Can we change the Sampling frequency?
[Robert]: XALT can be configured to change the sampling frequency for both MPI and non-MPI applications.

Question: How to lie to XALT?
[Robert]: Lying about the number of Tasks with XALT_COMM_WORLD_SIZE (can be done via regular user), or lying about the runtime of job, etc.

Subsequent Topic Request: How to make sure whether XALT is working correctly after system maintenance?
[Robert]: XALT has a few tests. Smoke test: Turn on Xalt, Set the transmission to a file and see if relevant files get created - whether link record and run records get generated.

[Request] New time for XALT Meeting: Can be planned for 10 AM Central Time. Four attendees agreed. Need to check with Kenneth.
