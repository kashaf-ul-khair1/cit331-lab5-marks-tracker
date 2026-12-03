## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | 101 | 101 |
| C2 | 102 | 102 |
| C3 | 1 | 1 |
| C4 | false | true |
| C5 | false | false |
| Order of D1 to D5 | D1 | D2 | D3 | D5 | D4 |

other() starts at 1 because each call of makeCounter() creates a separate private count. nextId() keep counting because its own count is saved between calls.

## Hoisting
Error: Cannot access 'isPass' before initialization.
percent function can be used before writing it because JavaScript moves it to the top but isPass is an arrow function stored in a const so we cannot use it before its created.

## this
The read function should be short method because it can use this to get the objects own value but arrow function cannot.
