## 01. Product Pair

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/equal-to-product3836/1)

### Problem Description

**Task:** Given an integer array arr[] and an integer target, determine whether there exists a pair of elements in the array whose product is equal to target.Return true if such a pair exists; otherwise, return false.Examples:Input: arr[] = [10, 20, 9, 40], target = 400

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** As 10 * 40 = 400, the answer is true.

##### Example 2

- **Input:**
```text
arr[] = [-10, 20, 9, -40], target = 30
```
- **Output:**
```text
true
```
- **Explanation:** As -10 * 0 = 0, the answer is true.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-04-19 21:29:19
- **Status:** Correct
- **Marks:** 0

```java
#User function Template for python3

class Solution:
    def isProduct(self, arr, target):
        arr.sort()
        start = 0
        end = len(arr)-1
        while start<end:
            x = arr[start]*arr[end]
            if x==target:
                return True
            elif x<target:
                start+=1
            else:
                end-=1
        return False
```

#### Solution 2 (Java)

- **Submitted:** 2026-04-17 21:10:40
- **Status:** Correct
- **Marks:** 4

```java
#User function Template for python3

class Solution:
    def isProduct(self, arr, target):
       arr.sort()
       start = 0
       end = len(arr)-1
       while start<end:
           x = arr[start]*arr[end]
           if x==target:
               return True
           elif x<target:
               start = int(start + 1)
           else:
               end = int(end-1)
       return False
```

*Generated on: 12/26/2026, 10:17:35 PM*