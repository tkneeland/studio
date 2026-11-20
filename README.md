# SQL Monkey Studios

Studio business and the studio hive's shared config.

- `accounts/<handle>.conf`: the studio hive's one roster. Every account can work on any project.
- `hive/projects.conf`: the project priority stack, top first.
- `hive/accounts-active.conf`: which accounts are switched in or out of the hive.

The hub app edits `hive/` by commit. The hive scripts read it (derelict epic #424).

**Never put SSNs, EINs, bank or card numbers in this repo.** A checklist says "EIN obtained ✓", never the EIN.
