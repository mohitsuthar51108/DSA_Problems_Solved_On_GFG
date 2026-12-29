## 01. Search in a Row-Column Sorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/search-in-a-matrix17201720/1)

### Problem Description

**Task:** Given a 2D integer matrix mat[][], where every row and column is sorted in increasing order and a number x, return true if the element x is present in the matrix. Otherwise, return false.Examples:Input: mat[][] = [[3, 30, 38], [20, 52, 54], [35, 60, 69]], x = 62

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** 3 is present in the matrix.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 13:09:43
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public static boolean matSearch(int mat[][], int x) {
        // code here
        int row = mat.length;
        int col = mat[0].length;
        int start = row-1 , end = 0;
        while(start>=0&&end<col){
            int value = mat[start][end];
            if(value==x){
                return true;
            }
            else if(value<x){
                end++;
            }
            else{
                start--;
            }
        }
        return false;
    }
}
```

*Generated on: 12/29/2026, 1:05:24 PM*