## 01. Two Equal Sum Subarrays

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/split-an-array-into-two-equal-sum-subarrays/1)

### Problem Description

**Task:** Given an array of integers arr[], return true if it is possible to split it in two subarrays (without reordering the elements), such that the sum of the two subarrays are equal. If it is not possible then return false.Examples:Input: arr[] = [1, 2, 3, 4, 5, 5]Output: trueExplanation: We can divide the array into [1, 2, 3, 4] and [5, 5]. The sum of both the subarrays are 10.Input: arr[] = [4, 3, 2, 1]Output: falseExplanation: We cannot divide the array into two subarrays with equal sum.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-27 08:57:53
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public boolean canSplit(int arr[]) {
        // code here
        int prefix = 0;
        int totalSum = 0;
        for(int i = 0 ; i<arr.length ; i++){
            totalSum+=arr[i];
        }
        for(int i = 0 ; i<arr.length ; i++){
            prefix+=arr[i];
            int leftSum = prefix;
            int rightSum = totalSum - leftSum;
            if(leftSum==rightSum)
            return true;
        }
        return false;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-06-07 17:16:51
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
  public:
    bool canSplit(vector<int>& arr) {
        // code here
        int prefix = 0 , leftsubarray = 0 , rightsubarray = 0 , maxsum = 0,ans = false;
        for(int i = 0 ; i<arr.size() ; i++ )
        {
            maxsum+=arr[i];
        }
        for(int i = 0 ; i<arr.size() ; i++)
        {
            prefix+=arr[i];
            leftsubarray = prefix;
            rightsubarray = maxsum-leftsubarray;
            if(leftsubarray==rightsubarray)
            {
                ans = true;
                break;
            }
        }
        return ans;
    }
};
```

*Generated on: 12/27/2026, 8:53:33 AM*