| Join Type | The Logic | Explanation |
| :--- | :--- | :--- |
| **INNER JOIN** | **Intersection** | Returns records **only** when there is a match in both tables. Non-matching rows are excluded. |
| **LEFT JOIN** | **Keep the Left** | Returns **all** rows from the Left table. If the Right table has no match, it fills the gap with `NULL`. |
| **RIGHT JOIN** | **Keep the Right** | Returns **all** rows from the Right table. If the Left table has no match, it fills the gap with `NULL`. |
| **FULL OUTER** | **Keep Everything** | Returns **all** rows from both tables. Wherever a match is missing on either side, it uses `NULL`. |
