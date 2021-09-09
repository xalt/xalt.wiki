# Agenda for XALT Mtg 2021-09-09 at 9:00am (UTC-5)

- Next Meeting will be Oct 14 at 14:30 UTC (9:30 US Central)
- Release of XALT-2.10.30
- Support added for nim and ghc (haskell) compilers
- Was just chpl and rustc besides the usual C/C++/Fortran tracking
- New support for tracking MPI compilers: mpicc(gcc) instead of just gcc
- Demo on Site Config files: path_patterns
- Slides can be found here: https://github.com/xalt/xalt/blob/master/my_docs/21/xalt_monthly_mtg_2021_09_09/presentation.pdf
- The ignore list in spider interfering with function tracking.  How to handle?
- Other issues?

# Attendees

- Robert McLay (TACC)
- Kenneth Hoste (HPC-UGent)
- Amit Ruhela (TACC)
- Ben Fult50on (Indiana University)
- Kevin Manalo (Georgia Tech PACE)
- ngregg?
- Fang Liu (GATECH)
- Raghu Reddy (NOAA/GDIT)

# XALT 2.10.30 release

- Support added for nim (Nim) and ghc (Haskell) compilers
- Was just chpl (Chapel) and rustc (Rust) besides the usual C/C++/Fortran tracking
- New support for tracking MPI compilers: mpicc(gcc) instead of just gcc


# How to handle ignore list in spider interfering with function tracking?

- `/usr/lib/libmpi*` did not get picked up as library to do function tracking for
- Reverse map in Lmod determines to which module a given path belongs
    - reverse map needs to be updated every time modules are added
    - reverse map is used by XALT to map paths of executed binaries/libraries to modules 
- Lmod will be enhanced with an extra hook to control what goes into the list, so problem with not having function tracking for `/usr/lib/libmpi*` can be fixed


# Demo on site config files

- Easy to overwhelm XALT database, especially with XALT 2.x (also tracking non-MPI stuff)
- TACC's main goal is to track the **science** being done
- Still what to figure out what's running on your system, while filtering to keep control on influx of data
- 3 ways to control what gets recorded
    - Path patterns
        - at TACC: mainly interested in `/opt/apps`, where provided scientific software is available
    - Sampling
        - Examples: `cp`, `perl`, `awk`, `sed`, ...
    - Pre-ingest filtering
- Path patterns are baked into XALT at installation time for speed reasons
    - downside: need to rebuild to reconfigure XALT
    - TACC configuration: see https://github.com/xalt/xalt/blob/master/Config/TACC_config.py
    - (slide 9)
      ```
      interval_array = [
          ...
          [1800.0,  0.01],
          [7200.0,  1.0 ],
          ...
      ]
      ```
    - => 1% chance of being recorded for runtime of non-MPI stuff between 30min and 2h
- (slide 9) `PKGS`/`KEEP`/`SKIP` in `path_patterns` determine which actions should be taken for specific path patterns
- fix in XALT 2.10.30
    - path pattern that `KEEP`s XALT resulted in tracking XALT's own binaries => BAD!
    - in `src/tmpl/xalt_config.py` some `SKIP` patterns to ignore XALT's own binaries are baked in automatically
    - any paths that don't match a user-controlled pattern are automatically kept using `KEEP => .*`
    - (slide 12) rule 10 `SKIP => .*` (user-controlled) and rule 11 `KEEP => .*` (automatically added by XALT) seem to contradict, but first match wins to allow XALT user config to filter out everything that doesn't match
    - main goal for TACC to track stuff is to inform support efforts, so focus in on stuff in `/opt/apps`
        - also tracking stuff like `/bin/gawk` and `/bin/sed` just to get a feeling of how much time is spent with binaries like this

# Q&A

- How frequently can/should Lmod be updated?
    - At TACC: Lmod is updated on every maintenance (once a month on some systems, 6 months on others)

- (Fang Liu) Is an Lmod database (tracking of loaded modules) also needed?
    - Both (XALT + Lmod module load tracking) are used at TACC, module tracking mainly for tracking compiler usage
    - "light weight" way to track which modules are used
        - but actually only tracking which modules get *loaded* (not what's actually used)
    - Use of compilers is tracked through XALT at TACC (compilers are filtered out)
        - Linking is tracked on both login/compute nodes
        - Execution of stuff (incl. compilers) is only tracked on compute nodes (not on login nodes)
        - No interest in tracking execution of stuff on login nodes (assumption is that there's no scientific stuff on login nodes)
        - So usage of compilers on login nodes is not caught with XALT
        - Module load tracking in Lmod still gives some sense of which compiler were used
        - Compilers are also a special use case: lots of execution of compilers (after making changes to the source code), but very short runtime, frequent failing execution

- `xalt_report` currently only reports on binaries, not libraries

- Is any count being kept of how often XALT ignore stuff?
    - For sampled stuff, you basically know.
    - For `SKIP`'ed stuff, no, there's no trace how often stuff gets skipped.

- (Ben) Logging to JSON files
    - permissions on these files are sometimes such that a non-root user can't remove them
        - unclear why, could be Singularity (which has setuid permissions)
        - should be able to tell based on contents of JSON file
    - How are these files being created?
        - They're being created by user who runs the binaries tracked by XALT
        - Ingestion should be done by root
        - Could be due to binaries that have setuid bit (allows creating files as different user)

- (Fang) Question on pre-ingestion filtering
    - sampling rate can be controlled (say 10% for `/bin/sed`)
        - must also be taken into account when reporting!
        - `xalt_report` is doing that currently
        - but you can, sampling rate is stored in XALT DB

- (Ben) Tried out report script
    - XALT 2.10.19
    - More core hours than existed on the system were reported... (~5-10% over)
        - mostly due to a single user
    - May be due to 2 or more executables running on the same core, XALT doesn't discriminate
        - Could lead to double reporting
        - Could be jobs using a pipeline like `awk | perl | sed | ...`
    - Also check on core hours vs node hours
    - Ben will do some more research and come back to it

- (Fang) Any comparison done on core hours by XALT vs other tools (XDMod, TACCstats)?
    - Robert: yes, XALT is usually undercounting (due to sampling/filtering)

# Future topics

- (Lmod) reverse map
- (XALT) usage report



