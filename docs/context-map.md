# Context map

| Context      | Kind                   | Owns                                                         | Depends on                                                  |
| ------------ | ---------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| Housekeeping | Core domain            | Room condition, cleaning tasks, daily plan, status conflicts | Property (room ids, types, locations), Front office (stays) |
| Front office | Supporting             | Stays and occupancy; the Opera adapter lives here            | Property (room ids)                                         |
| Property     | Supporting, plain CRUD | Rooms, room types, room locations                            | Nothing                                                     |

- Housekeeping receives stays as events or by id (`StayCheckedIn`, `StayCheckedOut`). It never sees guest names: a room's occupancy is all it needs.
- Opera's model stops at the front office adapter. If Opera becomes the source of truth for stays, only that adapter changes.
- The route planner is a proposal: the daily plan accepts it only if R-HK-001 to R-HK-003 hold.
