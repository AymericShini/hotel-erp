# Glossary

The only vocabulary used in code, tests, issues and UI. No synonyms.

| Term             | Context      | Meaning                                                                                                      |
| ---------------- | ------------ | ------------------------------------------------------------------------------------------------------------ |
| Room             | Property     | A rentable room, identified by its room number.                                                              |
| Room type        | Property     | King, queen, double or single. Sets the expected cleaning time.                                              |
| Room location    | Property     | Floor and position on the floor. The planner measures walking from it.                                       |
| Room board       | Front office | The screen listing every room with its room condition and occupancy. Reception and housekeeping both use it. |
| Stay             | Front office | One guest party's period in one room, from arrival date to departure date.                                   |
| Arrival          | Front office | A stay that starts today.                                                                                    |
| Check in         | Front office | The guest party arrives and its stay starts.                                                                 |
| Check out        | Front office | The guest party leaves and its stay ends; the room becomes dirty.                                            |
| Departure        | Front office | A stay that ends today.                                                                                      |
| Stayover         | Front office | A stay that continues past today.                                                                            |
| Occupancy        | Front office | Whether a room is vacant or occupied right now. Comes from the front office or an external system (Opera).   |
| Room condition   | Housekeeping | Dirty, clean, inspected or out of order. Owned by housekeeping, never by the front office.                   |
| Out of order     | Housekeeping | A room that cannot be sold or cleaned until maintenance releases it.                                         |
| Housekeeper      | Housekeeping | A member of the housekeeping team who cleans rooms.                                                          |
| Head housekeeper | Housekeeping | Plans the day, inspects rooms and resolves status conflicts (gouvernante générale).                          |
| Shift            | Housekeeping | The hours a housekeeper is available on a given day.                                                         |
| Cleaning task    | Housekeeping | One room to clean on one day: a departure clean or a stayover clean, with an expected duration.              |
| Daily plan       | Housekeeping | The day's cleaning tasks, each assigned to one housekeeper in route order.                                   |
| Route            | Housekeeping | The ordered list of a housekeeper's cleaning tasks in a daily plan.                                          |
| Status conflict  | Housekeeping | Occupancy and room condition disagree, or one of them is too old to trust.                                   |
