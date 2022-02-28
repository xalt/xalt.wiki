# Agenda for XALT Monthly Mtg 2022-02-17 16:00 UTC (10:00 US Central)

- Tracking imports from Python and R
- Q&A

## Attendees

- Robert McLay (TACC)
- Kenneth Hoste (HPC-UGent)
- Amit Ruhela (TACC)
- Ben Fulton (Indiana University)

## Tracking imports from Python and R

- Slides available at https://github.com/xalt/xalt/blob/master/my_docs/22/xalt_monthly_mtg_2022_02_17/presentation.pdf
- no changes needed to Python to enable tracking of imports with XALT, will work with any Python
- MATLAB also supported (but not covered in talk)
- Perl not supported yet, but should also be possible
- Ben is using the Python tracking at IU

## Q&A

- usage analysis done @ Archer 2 in UK based on Slurm job scripts
    - see https://github.com/ARCHER2-HPC/usage-analysis
    - definitely not as detailed/accurate as using XALT...

## Next meeting

- every 3rd Thu of the month
- 17 March 2022 at 10:00 US Central (which is 15:00 UTC?)
- potential topics:
    - how the XALT testing system works 
    - hardening efforts for XALT (to not interfere with the user experience)
        - like memory allocated by XALT causing trouble for code that wasn't properly initializing their data structures
    - voyage of how XALT is implemented
        - used to be partially in C, involving system call to call the C part (didn't work to get finalise records in MPI software)
    - make XALT import process more "talkative"