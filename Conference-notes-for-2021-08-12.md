## Agenda for XALT Mtg 2021-08-12 at 9:00am (UTC-5)

*(see https://github.com/xalt/xalt/wiki)*

1. Release of XALT-2.10.28
2. New Support for tracking compilers: rustc, nim, chpl
3. Do you know of other compilers beside C, C++ and Fortran (not Go -> static binaries)?
4. Cool Hack using Variadic C macros: DEBUG0,...,DEBUG4 -> DEBUG(...) 
    See https://github.com/xalt/xalt/blob/master/src/util/debug_macros.h for details
5. Use of XALT: How many one node jobs are there? (threaded?)
6. Q1: What version of XALT are you using?
7. Q2: Using mysql db or something else?
8. Other Topics of interest?

## Attendees

* Robert McLay (TACC)
* Kenneth Hoste (HPC-UGent)
* Amit Ruhela (TACC)
* Ben Fulton (Indiana University)
* Brian Toonen (Argonne National Lab)
* Lisa Childers (Argonne National Lab)
* Hyun Choi (Gatech)
* Fang Liu (Gatech)

## XALT 2.10.28 release

- includes pre-filtering
    - reports # ignored JSON records due to pre-filtering
- multiplies probability in record with prob pre-filtering
    - affects prob that it makes it in the DB
- support for tracking new compilers: Rust, Nim, Chapel

### New Support for tracking compilers

- Rust (rustc), Nim (nim), Chapel (chpl)
- XALT can track these too, hooks work as expected
- execution of binaries produced by these compilers is tracked
- paper from CSCS (Switzerland) studying use of Rust in HPC

### Other compilers beside C, C++ and Fortran (and Rust/Nim/Chapel)?

* (not Go -> static binaries)
    * can't be tracked via ld hack
    * could be made to work by embedding XALT in the binaries (but still needs to support dynamic linking due to support for containers)
* OCaml, Haskell?
* should be easy to support as long as they rely on ld (Linux loader)
* additional suggestions welcome via e-mail to Robert

## Cool Hack using Variadic C macros

* DEBUG0,...,DEBUG4 -> DEBUG(...) 
* See https://github.com/xalt/xalt/blob/master/src/util/debug_macros.h for details
* `MAIN_DEBUG_base` macro supports variable number of arguments (even zero!)
* replaces set of macros like `DEBUG4` intended for 4 arguments


## Use of XALT: How many one node jobs are there? (threaded?)

* Replacement for Frontera coming up at TACC (2025-2026)
* Question that was raised:
    * How many single-node jobs were run?
    * Are they multi-threaded?
* Answer at TACC: yes to multi-threaded workloads with high thread counts
* At TACC: only non-MPI jobs that run 2h or more are guarenteed to be caught
    * significant number of jobs with high thread count (256)
    * median # threads was 53

## Questions

### Q1: What version of XALT are you using?

- Lisa: learning with XALT 2.10.24
- Amit @ Frontera: 2.10.27
- Ben: 3 different version of 3 different clusters: 2.8.8, 2.10.10, 2.10.19
- Brian: 1.1.2 (modified) on Cray XC40 (Theta)

- main reason to use recent XALT version is support for containers
    - also significant speedups

###  Q2: Using MyQL database or something else?

- Ben: MySQL
- Lisa: future deployments of XALT at ANL will be ingesting data into our business intelligence (BI) system
    - Brian: XALT data from Theta is added to BI system, which ETLs data into DB2 from individual files per link/aprun

## Other Topics of interest?

- Should there be a specific (tutorial/demo) topic for these monthly meetings?
    - suggestions are welcome!
- Ben: reporting
    - dashboard of data collected with XALT in MySQL DB?
    - Robert: can use XALT reporting function for top libs, split between C/C++/Fortran, etc.
    - Ben: demo of this would be nice!
    - Robert: database is currently optimized for minimal storage, not optimal speed
        - large impact of running database on SSD machine
    - quick demo by Robert on reporting
        - XALT report produced for Frontera for last 30 days and last 365 days
        - 1024M core hours spent with software built by users vs 40M spent with software built by TACC staff
        - top 20 executables (mapped to software)
            - no idea what `a.out` is...
            - sorted by core hours, # users
        - MPI vs non-MPI executables
        - top 20 most used modules
        - in XALT 2.x, XALT installation includes `xalt_usage_report.py`
            - see also https://github.com/xalt/xalt/blob/master/py_src/xalt_usage_report.in.py
        - for other questions like "average thread counts for single-node jobs" SQL statements are used
- Brian: moving of hooks implemented in XALT 1 to XALT 2
    - Robert may look into supports for hooks in XALT 2
    - shouldn't prevent XALT from being fast
- Fang: performance overhead of using XALT?
    - Robert: if it's recording, about 1/100th of a second overhead
      - if not recording, order of microseconds overhead
    - for MPI jobs: overhead is there twice per execution
        - for non-MPI jobs: only once (when recording)
    - see `XALT_measureT` at the top of JSON records produced by XALT
    - focus is on not imposing overhead on scalar programs
        - for MPI jobs (# tasks > 1), overhead is only imposed on rank 0
    - Lisa: can total time be counted as 100% of XALT overhead?
        - Robert: yes, 100% of what XALT did
    - Brian: total time doesn't include loaded time of XALT shared library
        - which hopefully is in buffer cache after first use
    - Robert: occurences of XALT causing trouble with user programs has happened
        - all known occurences have been fixed
- Robert: handy tool to inspect JSON records produced by XALT
    - `jcat` shell alias which wraps around `python -m json.tool`:
        jcat () {
            for i in "$@"; do
                python -mjson.tool $i | less;
            done
        }

- Brian: how do you deal with mix of compilers/versions?
    - seen occurences of trouble when preloaded library (like XALT) was built with different compiler than software being tracked
        - same symbol used by different compilers
    - Robert: XALT is built with GCC from OS
        - very careful with how it gets built
        - XALT works really hard to obfuscate itself to avoid symbol clashes with user software
        - XALT symbols are prefixed with `__XALT_` and suffixed with `_xalt_1_5`
        - there was an issue with `random` Fortran routine (reported by Ben), fixed by dynamically linking `libuuid`
        - `libxalt_init.so` is pretty self-contained w.r.t. the libraries it requires
            - only `libm`, `libc`, `libdl`
            - for everything else, it's dynamically linking at runtime
    - there were some problems in context of tracking containers
        - involved Alpine Linux (not built with GCC)
        - that should be fixed now
- XALT 3 is coming soon
    - but at this point, XALT 2 is latest and greatest
    - version bump to XALT 3.0 probably close to SC'21?
- XALT 2
    - good news: it tracks everything
    - bad news: it tracks everything
    - you have to figure out what you want to record, how much data you want to manage
- potential topic for future session: getting started with XALT
    - installation + start collecting data (filtering, etc.)
    - could start by only activating XALT for staff, but that won't give you a lot of data
    - randomly pick subset of users initially?
    - a single user can generate a lot of data
        - example at TACC (on just 2 nodes): took 4.5 days to ingest generated records...
    - just ignoring `/usr/bin` is not ideal, miss stuff like `grep`, `awk`
        - sampling is better
- suggestions for topics for future meetings are welcome!