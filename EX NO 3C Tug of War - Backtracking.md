
# EX 3C Tug of War problem - Backtracking.
## DATE: 9.12.2026
## AIM:
To write a Java program to for given constraints.
Given an integer array nums, return true if you can partition the array into two subsets such that the sum of the elements in both subsets is equal or false otherwise.
Example 1:
Input: Enter the number of elements: 4
Enter the elements of the array:
1 5 11 5
Output: true
Explanation: The array can be partitioned as [1, 5, 5] and [11].

Constraints:

1 <= nums.length <= 200
1 <= nums[i] <= 100

## Algorithm:

1.Start the program and read the number of elements n, then input n integers into the array nums.

2.Calculate the total sum of all elements in the array.

3.If the total sum is odd, print false (since it cannot be divided equally).

4.Set the target as half of the total sum and create a boolean array dp to track possible subset sums.

5.Use dynamic programming to fill the dp array and finally print true if a subset with the target sum exists, else false.

## Program:
```
/*
Program to implement Reverse a String
Developed by: Prithivirajan V
Register Number: 212223100042
*/
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] nums = new int[n];
        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }
        int k = sc.nextInt();
        Solution sol = new Solution();
        boolean result = sol.canPartitionKSubsets(nums, k);
        System.out.println("Output: " + result);
    }
}

class Solution {
    public boolean canPartitionKSubsets(int[] arr, int k) {
        int sum = 0;
        for (int x : arr) sum += x;
        if (sum % k != 0) return false;
        int target = sum / k;
        Arrays.sort(arr);
        int n = arr.length;
        if (arr[n - 1] > target) return false;
        
        boolean[] visited = new boolean[n];
        return dfs(arr, visited, 0, k, 0, target);
    }

    private boolean dfs(int[] arr, boolean[] visited, int startIndex, int k, int currentSum, int target) {
        if (k == 1) return true;
        if (currentSum == target) {
            return dfs(arr, visited, 0, k - 1, 0, target);
        }
        for (int i = startIndex; i < arr.length; i++) {
            if (!visited[i] && currentSum + arr[i] <= target) {
                visited[i] = true;
                if (dfs(arr, visited, i + 1, k, currentSum + arr[i], target)) return true;
                visited[i] = false;
                if (currentSum == 0) break;
            }
        }
        return false;
    }
}
```

## Output:

<img width="501" height="255" alt="image" src="https://github.com/user-attachments/assets/3bb9abd7-6a1d-4a10-adce-827e9f3c45d1" />



## Result:
The program successfully implemented and the expected output is verified.
