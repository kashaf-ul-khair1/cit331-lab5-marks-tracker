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

## Objects and JSON (Task 2)
 
1. G2 and G3 look similar. Why did only G3 change the original object?
g2 we made a new copy so the original did not change on the other hand in g3 both names point to the same object so original also changed.

2. Why is F2 undefined, and how would you fix it?
F2 is undefined because an arrow function cannot use its own this we can fix it by using a normal function.

3. When is ?? better than || ?
?? is better when we only want a default value for null or undefined. It keeps values like 0 and false.

4. Which error name did JSON.parse produce for single-quoted text?
It showed a SyntaxError because json uses double quotes not single quotes.

5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
JSON.stringify() changes an object into text so we can save it. on the other handJSON.parse() changes the text back into an object.

## Sorting
When we sort the original array the data order also changes so we should use a copy.

## Validation
Anchor help us to check that we write the complete course code correctly without them extra numbers or letters can also be accepted.

## Storage and security
1. The hostile record did not appear because it was not correct.
2. We checked the data when loading and used textContent to show text safely.
3. Client side checking is not enough because users can skip it we should also check data on the server.

## Bug log (Task 7)
| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | Double was not giving the answer | i forgot to use return | Added return |
| 2 | Numbers were not in right order | javaScript was sorting them like text | added a compare function |
| 3 | 50 was not passing the test | I used > instead of >= | Changed > to >= |
| 4 | Total was not correct | The loop was running one extra time | Changed <= to < |
| 5 | Average was not working for an empty array | I did not handle an empty array | added a check for an empty array |
| 6 | It was keeping the wrong item | I used = instead of !== | Changed it to !== |
| 7 | Names were not showing | I used forEach instead of map | Used map instead |
| 8 | original marks were also changing | i did not make a new copy | Made a new copy using spread |
| 9 | page showed an error for bad JSON | i did not handle the error | Added try...catch |
| 10 | CIT3315 was also accepted | I did not check the full course code | added ^ and $ in the regex |