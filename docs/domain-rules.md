# Domain rules

One sentence each, testable. The id appears in the test name. See `docs/standards/ddd.md`.

| Id       | Rule                                                                                                                                   | Owner (aggregate or value object) |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| R-HK-001 | Every departure and every stayover of the day gets exactly one cleaning task in the daily plan, unless its room is out of order.       | Daily plan                        |
| R-HK-002 | A cleaning task is assigned to exactly one housekeeper who has a shift that day.                                                       | Daily plan                        |
| R-HK-003 | A housekeeper's route, cleaning time plus walking time, fits inside their shift; tasks that fit nowhere are listed as unassigned.      | Daily plan                        |
| R-HK-004 | A room becomes clean only by completing its cleaning task, and inspected only from clean, by the head housekeeper.                     | Housekeeping room                 |
| R-HK-005 | A status conflict is never resolved automatically: the room is flagged and the head housekeeper is notified until someone resolves it. | Housekeeping room                 |
| R-FO-001 | A stay's departure date is after its arrival date.                                                                                     | Date range                        |
