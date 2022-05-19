# Agenda May 19th 10:00 US Central (15:00 UTC)
- How JSON records are ingested into the database
- How to know what is happening during ingestion
- Pre-ingestion filtering for packages
- Q&A

# Attendees
- Robert McLay (TACC)
- Ben Fulton (Indiana University)
- Lisa Childers (Argonne National Lab)
- Zhi-Qiang (Wesley) You (OSC)
- Amit Ruhela (TACC)

# Notes:
- Slides can be found at: https://github.com/xalt/xalt/blob/master/my_docs/22/xalt_monthly_mtg_2022_05_19/presentation.pdf
- Talked about LESSOPEN issue on SLES. Suggested somehow to add LD_PRELOAD="" to just the less command.
- RabbitMQ was talked about: Robert pointed out that all transmission of json records goes through the routine src/util/transmit.c

# Next Meeting:
- June 16 at 10:00 US Central (15:00 UTC)
