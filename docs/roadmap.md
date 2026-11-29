# Roadmap

One slice per pull request, in order. Terms from `docs/glossary.md`, screens from `docs/ui/`.

1. List rooms with their room type, room location and price. Screen: room board.
2. Set a room's condition (dirty, clean, out of order) and show it on the room board. Screen: room board.
3. Record a stay for a room, with arrival and departure dates (R-FO-001). Screen: stays.
4. Show each room's occupancy next to its condition on the room board. Screen: room board.
5. Check a stay in and out; checking out makes the room dirty. Screen: stays, room board.
6. Record today's shifts for each housekeeper. Screen: shifts.
7. Build the daily plan: one cleaning task per departure and stayover (R-HK-001). Screen: daily plan.
8. Assign each cleaning task to a housekeeper with a shift (R-HK-002). Screen: daily plan.
9. Order each route to cut walking time and fit the shift; list what fits nowhere (R-HK-003). Screen: daily plan.
10. Complete a cleaning task to make the room clean; the head housekeeper inspects it (R-HK-004). Screen: route, daily plan.
11. Flag status conflicts and notify the head housekeeper until resolved (R-HK-005). Screen: room board.
12. Generate the daily plan automatically every morning. Screen: none.
13. Feed stays from a fake Opera adapter instead of manual entry. Screen: none.
