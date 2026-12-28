## 01. Reverse Columns of Matrix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reversing-the-columns-of-a-matrix-1587115621/1)

### Problem Description

**Task:** Given a matrix mat[][], reverse the order of its columns in-place so that the last column becomes the first, the second-last becomes the second, and so on.Examples:Input: mat[][] = [[1, 2, 3], [5, 6, 7], [11, 10, 9], [13, 14, 15]]

#### Examples

##### Example 1

- **Output:**
```text
[[5, 4, 3, 2, 1], [10, 9, 8, 7, 6]]
```
- **Explanation:** After reversing the column of matrix: [[5, 4, 3, 2, 1], [10, 9, 8, 7, 6]]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 09:39:33
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    // Function to reverse the columns of a matrix.
    static void reverseCol(int mat[][]) {
        // code here
        for(int i = 0 ; i<mat.length ; i++){
            int start = 0 , end = mat[0].length-1;
            while(start<end){
                int num1 = mat[i][start] , num2 = mat[i][end];
                num1= num1 + num2;
                num2 = num1- num2;
                num1 = num1  - num2;
                mat[i][start] = num1;
                mat[i][end] = num2;
                start++;
                end--;
            }
        }
    }
}
```

*Generated on: 12/28/2026, 9:35:16 AM*