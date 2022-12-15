# Agenda for XALT Zoom Mtg Dec. 15, 2022 @ 16:00 UTC (10:00 am US Central)

- Q/A
- Presentation on Collecting and Filtering Packages from R and Python
- Next Meeting Jan 19th 2023 at 10am, US Central (16:00 UTC)

## Attendees

- Robert McLay (TACC)
- Kenneth Hoste (HPC-UGent)
- Lisa Childers (Argonne National Lab)
- Brian Toonen (Argonne National Lab)
- Thomas Röblitz (Univ. of Bergen, Norway)

## Notes

- slides available at https://github.com/xalt/xalt/blob/main/my_docs/22/xalt_monthly_mtg_2022_12_15/presentation.pdf
- can all records for imported packages be saved in a single file rather than a whole bunch of them?
    - there's an opportunity there indeed
    - but we need to keep in mind that XALT doesn't have any control after package has been imported
        - XALT only saves a record the first time a package is imported
- XALT is filtering package records in two places
    - in Python code, based on patterns specified in python_pkg_patterns (slow, since that's done for every import)
    - compiled into XALT library (via flex, based on pkg_patterns in configuration file)
- open question: how to deal with lots of records for imports coming from the same location?
    - summarizing data on ingestion has to be cheap (should certainly avoiding doing lots of DB queries)
    - implies that some information needs to get lost (like exact timestamps of when events happened)
- what's included in a record currently?
    - user X ran Python, took T amount of time (+ start/end), + list of imports that were triggered (no timestamp per import)