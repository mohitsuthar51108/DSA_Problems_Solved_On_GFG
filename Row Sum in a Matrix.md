## 01. Row Sum in a Matrix

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/row-sum-in-a-matrix/1)

### Problem Description

**Task:** Given a 2-D integer matrix mat[][]. Return a list of integers where list[i] represents the sum of elements of the i^th row of the matrix.Note: The sum of any row will remain within the range of an integerExamples:Input: mat[][] = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]Output: [6, 15, 24]Explanation: Row 1 - > 1+2+3 = 6, Row 2 - > 4+5+6 = 15, Row 3 - > 7+8+9 = 24 Input: mat[][] = [[1, 2], [10, 2], [3, 3]]Output: [3, 12, 6]Explanation: Row 1 - > 1+2 = 3, Row 2 - > 10+2 = 12, Row 3 - > 3+3 = 6

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * m)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-28 08:44:19
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public static int[] rowSum(int mat[][]) {
        // Code here
        int row = mat.length;
        int list[] = new int[row];
        for(int i = 0 ; i<mat.length ; i++){
            int sum = 0;
            for(int j = 0 ; j<mat[i].length ; j++){
                sum+=mat[i][j];
            }
            list[i] = sum;
        }
        return list;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-08 18:16:20
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    vector<int> rowSum(vector<vector<int>>& mat) {
        // Code here
        int r = mat.size();
        int c = mat[0].size();
        int sum = 0;
        vector<int>maxsum(0 , 0);
        for(int i = 0 ; i<r ; i++)
        {
            sum = 0;
            for(int j = 0 ; j<c ; j++)
            {
                sum+=mat[i][j];
            }
            maxsum.push_back(sum);
        }
        return maxsum;
        
    }
};
```

*Generated on: 12/28/2026, 8:39:56 AM*