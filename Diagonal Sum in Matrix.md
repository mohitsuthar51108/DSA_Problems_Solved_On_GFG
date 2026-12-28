## 01. Diagonal Sum in Matrix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diagonal-sum0158/1)

### Problem Description

**Task:** Given a square matrix mat[][]. Your task is to calculate the sum of its diagonals.Note : When matrix size is odd, there is center value which is counted twice in the diagonal sum.Examples:Input: mat[][] = [[1, 0, 1], [0, 1, 0], [1, 0, 1]]Output: 6

#### Examples

##### Example 1

- **Input:**
```text
mat[][] = [[1, 2], [3, 4]] Output: 10
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 09:01:05
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public int diagonalSum(int[][] mat) {
        // code here
        int diagonalSum = 0;
        int firstDiagonal = 0 , secondDiagonal = 0;
        int i= 0 , j = mat[0].length-1;
        int n = mat.length;
        while(i<n){
            firstDiagonal+=mat[i][i];
            i++;
        }
        i = 0;
        while(i<n&&j>=0){
            secondDiagonal+=mat[i][j];
            i++;
            j--;
        }
        diagonalSum = firstDiagonal + secondDiagonal;
        return diagonalSum;
    }
}
```

*Generated on: 12/28/2026, 8:56:44 AM*