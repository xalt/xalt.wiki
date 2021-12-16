Agenda 12/16 UTC 16:00 for XALT Zoom Mtg.
- Question and Answers
- Simple testing to make sure that XALT is working at your site.

### Attendees

- Robert McLay (TACC)
- Kenneth Hoste (HPC-UGent)
- Lisa Childers (ANL)
- Amit Ruhela (TACC)
- Ben Fulton (Indiana University)

### Simple testing to make sure that XALT is working at your site

- https://github.com/xalt/xalt/blob/master/my_docs/21/xalt_monthly_mtg_2021_12_16/presentation.pdf
- when file transport is used, you can control where XALT records are created by redefining `$HOME`
    - records go into `$HOME/.xalt.d`
    - location can also be controlled directly via `$XALT_FILE_PREFIX`
- XALT test suite:
    - see `rt` subdirectory in source tree (https://github.com/xalt/xalt/tree/master/rt)
    - requires https://github.com/TACC/Themis
    - use `rtm .` to run tests

#### Other

* Ben ran into an issue with the `six` Python package and XALT

### Next meeting

- 20 Jan 2022 - 16:00 UTC
- potential topics
    - XALT reports being used at TACC
    - What other reports sites might like?
