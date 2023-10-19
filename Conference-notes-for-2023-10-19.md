# XALT Conference notes for 2023 10 19

## Attendees

- Robert McLay (TACC)
- Kenneth Hoste (HPC-UGent)
- Ben Fulton (Indiana University)
- Amit Ruhela (TACC)

## Agenda

- XALT vs Clang-based Intel compilers
- Q&A

## XALT vs Clang-based Intel compilers

- Clang used to use `ld` that it knew about at build time (rather than the `ld` wrapper provided by XALT at runtime)
- But seems to be just working now (for all Intel oneAPI compiler versions? - unclear)
    - Ben checked: working fine with Intel oneAPI compilers 2021 update 2
- May depend on how Clang was configured/built
- Intel oneAPI compiler is still being reported as `clang`, should be changed to `icx`, etc.

## Q&A

## Next meeting

- no XALT monthly in Nov 2023
- next XALT monthly: Thu 14 Dec 2023, 16:00 UTC