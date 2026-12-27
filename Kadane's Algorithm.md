## 01. Kadane's Algorithm

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kadanes-algorithm-1587115620/1)

### Problem Description

**Task:** Given an integer array arr[], find the maximum sum of a contiguous subarray (containing at least one element).Examples:Input: arr[] = [2, 3, -8, 7, -1, 2, 3]

#### Examples

##### Example 1

- **Output:**
```text
11
```
- **Explanation:** The subarray [7, -1, 2, 3] has the largest sum 11.

##### Example 2

- **Input:**
```text
arr[] = [-2, -4]
```
- **Output:**
```text
25
```
- **Explanation:** The subarray [5, 4, 1, 7, 8] has the largest sum 25.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-27 09:18:49
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    int maxSubarraySum(int[] arr) {
        // Code here
         int ans = Integer.MIN_VALUE , prefix = 0;
         for(int i = 0 ; i<arr.length ; i++){
             prefix+=arr[i];
             ans = Math.max(ans , prefix);
             if(prefix<0){
                 prefix = 0;
             }
         }
         return ans;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-07 17:34:41
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  public:
    int maxSubarraySum(vector<int> &arr) {
        // Code here
        int Max = INT_MIN , prefix = 0;
        for(int i = 0 ; i<arr.size() ; i++)
        {
            prefix+=arr[i];
            Max = max(Max,  prefix);
            if(prefix<0)
            prefix = 0;
        }
        return Max;
        
    }
};
```

#### Solution 3 (Java)

- **Submitted:** 2026-04-18 10:51:17
- **Status:** Correct
- **Marks:** 4

```java
import sys
class Solution:
    def maxSubarraySum(self, arr):
        Max = -sys.maxsize -1
        prefix = 0
        for i in range(0 , len(arr)):
            prefix = int(prefix + arr[i])
            Max = max(Max , prefix)
            if prefix<0:
                prefix = 0
        return Max
```

*Generated on: 12/27/2026, 9:14:29 AM*