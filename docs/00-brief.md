# Brief

Answers come from `docs/standards/brief-questions.md`.

## Purpose and users

Built as a portfolio project, designed as if a real hotel's team used it.

An ERP made for the gouvernant team and reception team.
It shows the status of every rooms, if they are clean, dirty, or in maintenance. It also shows the status of every guests, if they are checked-in, checked-out.
Also shows the kind of rooms, king, queen, double, single, price.
The ERP on every morning based on the needed activity of the day, will generate a well thought list of which rooms need to be cleaned. For that it needs to know how many cleaning lady are available, then try to optimize the cleaning list based on the number of available cleaning ladies and the location of the rooms. The goal is to minimize the time spent by the cleaning ladies walking from one room to another.

## The one thing it must get right

When in doubt about the status of a room or a guest, it must be able to ask the user for clarification or sends a notification to the attendant gouvernant chief

## Success

Fast and efficient morning planning of the cleaning ladies, with a minimum of time spent walking from one room to another.

## Non-goals

It won't yet allow the reception to book rooms for the guests.

## Constraints

Should accomodate the idea of integrating from other sources, like Opera system, to get the status of the rooms and guests.

## Stakes tier

Tier 1 => Always used internaly for the working team, but not yet for the guests. It is a tool to help the gouvernant team and reception team to do their job more efficiently.

## Data and privacy

No idea yet.

## Shape

To be determined

## Open questions

Visual style: answered in `docs/decisions/0002-ui.md` (minimal, easy to read, clarity over decoration).
