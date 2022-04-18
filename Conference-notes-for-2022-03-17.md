# Agenda for XALT Zoom Mtg: 15:00 UTC (10:00 US Central)
- Hardening efforts for XALT (and not interfere with user experience)
-- like memory allocated by XALT causing trouble for code that wasn't properly initializing their data structures
- Q&A

## Notes

- slides at https://github.com/xalt/xalt/blob/master/my_docs/22/xalt_monthly_mtg_2022_03_17/presentation.pdf
- example code available at https://github.com/xalt/xalt/tree/master/my_docs/22/xalt_monthly_mtg_2022_03_17/code

- `code/bad_memory/ex1` shows how XALT works
    - run `make test` to run example
    - `xalt.c` shows how to append to init/fini array
        - code looks like we may be overwriting init/fini array, but we're not
- `code/bad_memory/ex2` shows how application gets broken because of side effect caused by XALT (allocated memory may no longer point to zeros
    - `make test` shows that allocated memory initialized by XALT is exposed to application
    - applicaton can avoid this by using `calloc` rather than `malloc`
- this is fixed in XALT by making it reset the memory it used before freeing it, see `code/bad_memory/ex3`
    - there's no guarantee that `printf` also does this however!
- same issue with apps assuming that memory is zeroed can also happen in other contexts (not using XALT)
- slide 15: "Fortran" should be "gfortran"
    - `-fno-underscoring` strips off trailing underscore, makes collisions with C routines more likely
- `code/random/ex1` shows trailing underscore in symbol
    - `make`
    - `nm try | grep msg`
- `code/random/ex3` shows the problem
    - `make test` triggers a segfault because of `random` routine defined in `random.f90` used by `try.f90`
    - happens because `random` function that is called by XALT is actually for Fortran routine named `random`
    - can only happen because `Makefile` uses `-fno-underscoring`
    - problem can be uncovered with `gdb`:
        - `LD_PRELOAD=./libxalt.so gdb try
        - `run` # to run the example
        - `bt`  # to print the backtrace
    - `dlopen` + `dlsym` to `libuuid.so` also helps to deal with container support in XALT
        - `libuuid.so` that is part of XALT installation can be traced down
        - see `build_uuid.c` in XALT source code (in `src/util`)
    - `random` function is not actually called directly by XALT, it gets called by `uuid_generate_random` routine from libuuid
    - to fully protect XALT from issues like this, XALT may need to dlopen a separate dynamic library to avoid any clashes between routines called by XALT and routines defined in user code
- XALT only frees memory when creating start record (in `init` part)
    - trying to free memory in `fini` suffers from application leaving behind a correct memor heap
- other tools that suffer from similar issues?
    - Darshan (I/O analysis tool), Mistral (commercial code) had to do similar things
    - libeatmydata probably has similar tricks
- parts of XALT that were implemented in C++ had to be rewritten in C to avoid trouble after MPI's fini call
    - XALT 1.x also had parts in Python, but hardening that turned out to be impossible

## Next XALT meeting

- Thu April 21st 2022 at 10:00 US Central
- topics:
    - other protection of XALT from users
        - incl. 
    - recent changes to importing JSON records