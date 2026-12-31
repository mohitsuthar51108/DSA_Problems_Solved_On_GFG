## 01. Learn to Comment

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/learn-to-comment/1?selectedLang=java&source=java-programming)

### Problem Description

**Task:** Given a program that prints some statements about GeeksforGeeks, modify the program to:Use a single-line comment to comment out the line that prints Statement 2.Use a multi-line comment to comment out the block of code that prints Statement 4.The program should print only the first and third statements. Note: Comments are useful in any programming language to describe the purpose of functions or operations. They are ignored by the compiler, so they do not affect the execution of the code.Examples: Input: None

#### Examples

##### Example 1

- **Explanation:** GeeksforGeeks is a computer science portal.It helps to prepare for technical interviews.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 22:15:32
- **Status:** Correct
- **Marks:** 1

```java
class GFG {
    public static void main(String[] args) {

        // Statement 1
        System.out.println("GeeksforGeeks is a computer science portal.");

        // Statement 2
        //System.out.println("GeeksforGeeks provides coding practice problems.");

        // Statement 3
        System.out.println("It helps to prepare for technical interviews.");

         /*
        // Statement 4
        System.out.println(
            "GeeksforGeeks offers learning resources in various domains.");
        */
        // System.out.println("It helps learners improve their problem-solving skills.");
    }
}
```

*Generated on: 12/31/2026, 10:11:08 PM*