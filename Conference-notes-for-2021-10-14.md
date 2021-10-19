# Agenda for 2021-10-14 at 14:30 UTC (9:30 US Central)

- Questions and possibly Answers
- Discuss Python, R, MATLAB
- XALT and Containers Usage?
- Charlie Cloud?
- Short Presentation on XALT and Lmod's Reverse Map.

## Attendees

* Robert McLay (TACC)
* Kenneth Hoste (HPC-UGent)
* Lisa Childers (ANL)
* Ben Fulton (Indiana University)
* Zhi-Qiang (Wesley) You (OSC)
* Amit Ruhela (TACC)
* Kevin Manalo (Georgia Tech)

### Python, R, MATLAB

* XALT can track Python, R, MATLAB, but no documentation on this yet
    * coming soon!
* `packagestats` integrates R and XALT
    * https://github.com/jrmccombs/packagestats
    * see README at https://github.com/jrmccombs/packagestats/blob/master/packagestats/README.md
    * some R code needs to be added to an R startup script to set things up
    * is this similar for Python?
        * similar trick is needed there (by listing path to magic file picked up by Python to `$PYTHONPATH`)
        * may not work if there are two of those files?
    * for MATLAB: `finish.m` gets run when it's found in MATLAB search path
    * you also have to configure XALT to pick up on packages like this!
        * see `PKGS` entries in `path_patterns` at https://github.com/xalt/xalt/blob/6b2646c17443cacecba5e7424f50b7c748a6d1a1/Config/TACC_config.py#L45-L47
        * paths specified in `PKGS` entry specifies the name of the binary that loads these packages
            * for MATLAB, it should be `MATLAB` (since `matlab` is just a wrapper script)
            * for Python, use `python[0-9.]*` to ensure Python packages loaded by `python2` or `python3.6` are also tracked
        * this is separate from tracking the execution of binaries like `python` or `R`
* Python code that comes with XALT works in both Python 2 & 3


### XALT and containers usage

* Is anyone tracking what is being used in containers in XALT?
* TACC is doing this already
    * lots of bioinformatics stuff is being run through containers
* This is likely to become more important soon with latest Slurm release (21.08) having native support for running jobs in containers
    * see https://slurm.schedmd.com/containers.html
    * need to check whether XALT tracking works here too

### Charliecloud

* work on supporting Charliecloud containers in XALT
* requires `$LD_PRELOAD` going into container + XALT install directory is required to be there (at exact same location as outside the container)
    * write access to directory where records are kept is needed too (unless syslog is being used)
* can be made to work, but not automatically
* feature request with Charliecloud developers is open to be able to specify mounts to do via an environment variable
    * like $SINGULARITY_BIND
* what about Kubernetes?
    * relevant for systems like at TACC?
    * Amit: expected to be, yes
    * Kevin has been looking into another way too (to support rootless containers)
        * see https://github.com/NVIDIA/enroot

### Presentation on XALT and Lmod's Reverse Map

* see https://github.com/xalt/xalt/blob/master/my_docs/21/xalt_monthly_mtg_2021_10_14/presentation.pdf
* modules should set `<SITE>_<PKG>_DIR` to specify installation prefix
    * why the `<SITE>` part?
        * to avoid also picking up other `*_DIR` environment variables
        * XALT can be configured to pick up different environment variables (like `$EBROOT<PKG>`)
    * XALT then does exact match to figure out which module provides a given binary
        * what about resolved symbolic links?
        * XALT records only contain resolved paths
        * Lmod reverse map currently doesn't resolve paths, so this would lead to a mismatch
    * This information is only used when XALT records are ingested
        * XALT records themselves only have full paths

### Q&A

* How is reverse map related to function tracking?
    * reverse map also includes a list of libraries
    * when function tracking is enabled (and the library list is in the reverse map), XALT links twice
        * first time without linking in known libraries to figure out which functions are provided by those libraries (via unresolved symbols)
        * only happens at link time
        * this way XALT figures out which functions are being used from other libraries (in a cheap way)

* Ben: XALT can also be used for other use cases than tracking which science is done on HPC systems
    * for example who's running `touch` on login nodes to escape auto-cleanup on scratch filesystem

### Future topics

* Suggestions welcome!