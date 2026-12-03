## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | false | true |
| C5 | false | false |
| Order of D1 to D5 | D1 | D2 | D3 | D4 | D5 |

other() starts at 1 because each call of makeCounter() creates a separate private count. nextId() keep counting because its own count is saved between calls.