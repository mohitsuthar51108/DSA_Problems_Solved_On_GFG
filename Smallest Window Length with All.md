## 01. Smallest Window Length with All

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smallest-distant-window3132/1)

### Problem Description

**Task:** Given a string s, your task is to find the length of the smallest window that contains all the characters of the given string at least once.Example:Input: s = "aabcbcdbca"

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** Sub-String "dbca" has the smallest length that contains all the characters of string s.

##### Example 2

- **Input:**
```text
s = "aaab"
```
- **Output:**
```text
7
```
- **Explanation:** There are multiple substring with smallest length that contains all characters of string s, "eksforg" and "ksforge".

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2027-01-01 16:12:41
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public int findSubString(String ss) {
        // code here
       char ch[] = ss.toCharArray();
              int n = ch.length;
              Map<Character , Integer>m = new HashMap<>();
              for (int i = 0; i < ch.length; i++) {
                if (m.get(ch[i])==null) {
                    m.put(ch[i], 1);
                }
              }
              int count[][] = new int[256][1];
              for (int i = 0; i < count.length; i++) {
                    count[i][0] = 0;
              }
              int unique= m.size();
              int start = 0 , end = 0;
              int length = ss.length();
              while (end<n) {
                   while(unique>0&&end<n){
                int x = ch[end];
                count[x][0]++;
                if (count[x][0]==1) {
                   unique--;
                }
                end++;
                }
                length = Math.min(length , end-start);
                 while (unique==0) {
                   length = Math.min(length , end-start);
                   int back = ch[start];
                   count[back][0]--;
                   if (count[back][0]==0) {
                       unique++;
                   }
                   start++; 
                }
              }
              return length;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2027-01-01 16:12:27
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int findSubString(String ss) {
        // code here
       char ch[] = ss.toCharArray();
              int n = ch.length;
              Map<Character , Integer>m = new HashMap<>();
              for (int i = 0; i < ch.length; i++) {
                if (m.get(ch[i])==null) {
                    m.put(ch[i], 1);
                }
              }
              int count[][] = new int[256][1];
              for (int i = 0; i < count.length; i++) {
                    count[i][0] = 0;
              }
              int unique= m.size();
              int start = 0 , end = 0;
              int length = ss.length();
              while (end<n) {
                   while(unique>0&&end<n){
                int x = ch[end];
                count[x][0]++;
                if (count[x][0]==1) {
                   unique--;
                }
                end++;
                }
                length = Math.min(length , end-start);
                 while (unique==0) {
                   length = Math.min(length , end-start);
                   int back = ch[start];
                   count[back][0]--;
                   if (count[back][0]==0) {
                       unique++;
                   }
                   start++; 
                }
              }
              return length;
    }
}
```

*Generated on: 1/1/2027, 4:08:12 PM*