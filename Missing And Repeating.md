## 01. Missing And Repeating

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-missing-and-repeating2512/1)

### Problem Description

**Task:** Given an unsorted array arr[] of size n, containing elements from the range 1 to n, it is known that one number in this range is missing, and another number occurs twice in the array, find the both numbers.Examples:Input: arr[] = [2, 2]

#### Examples

##### Example 1

- **Output:**
```text
[3, 2]
```
- **Explanation:** Repeating number is 3 and the missing number is 2.Input: arr[] = [4, 3, 6, 2, 1, 1]Output: [1, 5]Explanation: Repeating number is 1 and the missing number is 5.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-29 18:21:29
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    ArrayList<Integer> findTwoElement(int nums[]) {
        // code here
        int n = nums.length;
        for(int i = 0 ; i<n ; i++) {
            nums[i]-=1;
        }
        for(int i = 0 ; i<n ; i++){
            nums[nums[i]%n]+=n;
        }
        int missing = -1 , repeating = -1;
        for(int i = 0 ; i<n; i++){
            int occurence = nums[i]/n;
            if(occurence==0){
                missing = i+1;
            }
            if(occurence>1){
                repeating = i+1;
            }
        }
        ArrayList<Integer>ans = new ArrayList<>();
        ans.add(repeating);
        ans.add(missing);
        return ans;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-29 17:39:20
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    ArrayList<Integer> findTwoElement(int nums[]) {
        // code here
        int n = nums.length;
                int count[][] = new int[n+1][1];
                for (int i = 0; i <count.length; i++) {
                     count[i][0] = 0;
                }
                for (int i = 0; i <n; i++) {
                     int value = nums[i];
                     count[value][0]+=1;
                }
                int Missing = -1 , Repeating = -1;
                for (int i = 0; i < count.length; i++) {
                    if (count[i][0]==0) {
                        Missing = i;
                    }
                    if (count[i][0]>1) {
                        Repeating = i;
                    }
                }
                ArrayList<Integer>ans = new ArrayList<>();
                ans.add(Repeating);
                ans.add(Missing);
                return ans;
    }
}
```

*Generated on: 12/29/2026, 6:17:09 PM*