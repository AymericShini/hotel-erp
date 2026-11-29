# Room board

Desktop. Reception and head housekeeper. Roadmap slices 1, 2, 4, 5, 11.

```
Room board                                  Today 29 Nov    [Status conflicts: 1]
Floor (All v)   Room condition (All v)   Occupancy (All v)

Room  Room type  Floor  Price  Room condition       Occupancy  Stay
201   King       2      180    /!\ Status conflict  Occupied   Departure   [Resolve]
101   King       1      180    [!] Dirty            Vacant     Departure
102   Queen      1      140    [v] Clean            Occupied   Stayover    [Check out]
103   Double     1      120    [*] Inspected        Vacant     Arrival     [Check in]
104   Single     1       90    [x] Out of order     Vacant     -
```

- Clicking a room condition opens a menu: Dirty, Clean, Out of order. Inspected is offered only to the head housekeeper.
- Rows with a status conflict sort first.
