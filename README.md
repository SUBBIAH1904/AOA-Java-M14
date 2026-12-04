
# EX 4A Kadane's Algorithm - Dynamic Programming. 
## DATE: 24.11.2026
## AIM:
To Write a Java program to solve the below problem using Kadane's Algorithm.
A solar company installs solar panels around a circular grid of n buildings. Each building either generates or consumes net energy, represented by integers (+ve for generated, -ve for consumed).

The company wants to find a contiguous sequence of buildings (possibly wrapping around from the end to the beginning) that maximizes the total net energy.

Write a program to compute the maximum net energy that can be collected from any contiguous block of buildings on the circular grid.

Input Format:
First line: Integer n (number of buildings)

Second line: n space-separated integers: net energy for each building

Output Format:
A single integer: Maximum net energy collectable from a contiguous block (wrapping allowed)

Constraints:
1 <= n <= 10^6
## Algorithm
1.Start and read the number of solar panels and their energy values into an array.

2.Calculate the total sum of all energy values.

3.Find the maximum subarray sum (non-circular case) using Kadane’s algorithm.

4.Find the minimum subarray sum and compute the circular sum as totalSum - minSum.

5.Return the maximum of maxSum and circularSum (handle all-negative case separately).


## Program:
```
Program to find maximum subarray sum using Kadane's Algorithm
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class SolarEnergyMaximizer {

    public static int maxCircularEnergy(int[] energy)     {
        //Type your code
        int sum=0;
        for(int i: energy){
            sum+=i;
        }
        int maxSum=maxSubArraySum(energy);
        int minSum=minSubArraySum(energy);
        int wrappedDifference=sum-minSum;
        if(maxSum<0) return maxSum;
        return Math.max(maxSum,wrappedDifference);
        
    }
    
    public static int maxSubArraySum(int[] energy){
        int sum=0,maxSum=energy[0];
        for(int i:energy){
            sum+=i;
            if(sum>maxSum){
                maxSum=sum;
            }
            if(sum<0) sum=0;
        }
        return maxSum;
    }
    
    public static int minSubArraySum(int[] energy){
        int sum=0,minSum=energy[0];
        for(int i:energy){
            sum+=i;
            if(sum<minSum) minSum=sum;
            if(sum>0) sum=0;
        }
        return minSum;
    }

    
    

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] energy = new int[n];
        for (int i = 0; i < n; i++) {
            energy[i] = sc.nextInt();
        }
        System.out.println(maxCircularEnergy(energy));
    }
}

```


## Output:

<img width="405" height="229" alt="image" src="https://github.com/user-attachments/assets/11ca4a91-fbc6-4f23-8eb3-0dcbe2393599" />


## Result:
The program successfully Implemented and the output is verified. 

# EX 4B Frog Jump - Dynamic Programming.
## DATE: 24.11.2026
## AIM:
To write a Java program to for given constraints.
A Frog Jump 1 or 2 steps at a time.
Problem Statement:

A frog is at the bottom of the stairs with n steps. It can jump either 1 or 2 steps at a time. Write a program to find the number of distinct ways the frog can reach the top (n-th step).

Input Format:

A single integer n (1 ≤ n ≤ 45) – number of steps.
 Output Format:

A single integer – number of distinct ways to reach step n.

## Algorithm
1.Start and read the number of steps n.

2.If n <= 1, there is only one way to reach the top.

3.Create a DP array dp[] where dp[i] stores the number of ways to reach step i.

4.Initialize dp[0] = 1 and dp[1] = 1, then use the relation dp[i] = dp[i-1] + dp[i-2] for i ≥ 2.

5.Output dp[n], which represents the total number of ways the frog can reach the top.


## Program:
```
Program to solve Frog Jump using Dynamic Programming
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.Scanner;

public class FrogJump {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int n = scanner.nextInt();
        scanner.close();
        System.out.println(countWays(n));
    }

    public static int countWays(int n) {
        if (n <= 1) return 1;
        int[] dp = new int[n + 1];
        dp[0] = 1;
        dp[1] = 1;
        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }
}

```


## Output:

<img width="321" height="182" alt="image" src="https://github.com/user-attachments/assets/ff2462bc-1737-4f29-ba66-c61d96f933b8" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 4C Coin Change Problem - Dynamic Programming.
## DATE: 24.11.2026
## AIM:
To write a Java program to for given constraints.
You are given an integer array coins representing coins of different denominations and an integer amount representing a total amount of money.

Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

You may assume that you have an infinite number of each kind of coin.

## Algorithm
1.Start and read the list of coin denominations and the target amount.

2.Initialize a DP array dp[] of size amount + 1, where dp[i] stores the minimum number of coins to make amount i.

3.Set all values in dp[] to a large number (amount + 1) and set dp[0] = 0.

4.For each amount i from 1 to amount, check all coins:
If coin <= i, update dp[i] = min(dp[i], dp[i - coin] + 1).

5.Return dp[amount] if it’s valid; otherwise, return -1 (not possible).


## Program:
```
Program to solve Coin Change problem using Dynamic Programming
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class Solution {
    public int coinChange(int[] coins, int amount) {
        //ADD YOUR CODE HERE
        int max=amount+1;
        int[] dp =new int[amount+1];
        Arrays.fill(dp,max);
        dp[0]=0;
        for(int i=1;i<=amount;i++) {
            for(int coin : coins) {
                if(coin<=i) {
                    dp[i]=Math.min(dp[i],dp[i-coin]+1);
                }
            }
        }
       return dp[amount]>amount?-1:dp[amount]; 
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Solution solution = new Solution();
        String coinsLine = scanner.nextLine(); 
        String amountLine = scanner.nextLine();
        coinsLine = coinsLine.replaceAll("[^0-9,]", ""); 
        String[] coinsStr = coinsLine.split(",");
        int[] coins = new int[coinsStr.length];
        for (int i = 0; i < coinsStr.length; i++) {
            coins[i] = Integer.parseInt(coinsStr[i]);
        }
        int amount = Integer.parseInt(amountLine.replaceAll("[^0-9]", ""));
        int result = solution.coinChange(coins, amount);
        System.out.println(result);

        scanner.close();
    }
}
```


## Output:

<img width="330" height="237" alt="image" src="https://github.com/user-attachments/assets/1f5a12a7-91cc-43c4-adef-77e96d3751ef" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 4D Longest Common SubSequence - Dynamic Programming.
## DATE: 24.11.2026
## AIM:
To write a Java program to for given constraints.
Given two strings text1 and text2, return the length of their longest common subsequence. If there is no common subsequence, return 0.
A subsequence of a string is a new string generated from the original string with some characters (can be none) deleted without changing the relative order of the remaining characters.

For example, "ace" is a subsequence of "abcde".
A common subsequence of two strings is a subsequence that is common to both strings.

Input: text1 = "abcde", text2 = "ace" 
Output: 3  
Explanation: The longest common subsequence is "ace" and its length is 3.
Constraints:

1 <= text1.length, text2.length <= 1000
text1 and text2 consist of only lowercase English characters.

## Algorithm
1.Start and read two input strings text1 and text2.

2.Create a 2D array dp[m+1][n+1], where m and n are the lengths of the strings.

3.For each character pair (i, j), compare text1[i-1] and text2[j-1].

4.If they match, set dp[i][j] = dp[i-1][j-1] + 1; else set dp[i][j] = max(dp[i-1][j], dp[i][j-1]).

5.After filling the table, dp[m][n] gives the length of the Longest Common Subsequence.


## Program:
```
Program to find Longest Common Subsequence using Dynamic Programming
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.Scanner;

public class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        int m = text1.length();
        int n = text2.length();
        int[][] dp = new int[m + 1][n + 1];
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    dp[i][j] = dp[i - 1][j - 1] + 1;
                } else {
                    dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
                }
            }
        }
        return dp[m][n];
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Solution sol = new Solution();
        String text1 = sc.nextLine().replaceAll("\"", "");
        String text2 = sc.nextLine().replaceAll("\"", "");
        int lcsLength = sol.longestCommonSubsequence(text1, text2);
        System.out.println("Length of Longest Common Subsequence: " + lcsLength);
        sc.close();
    }
}

```


## Output:

<img width="844" height="245" alt="image" src="https://github.com/user-attachments/assets/62e92dc5-1f0e-43f7-bd5a-3c73a331617b" />


## Result:
The program successfully implemented and the expected output is verified.

# EX 4E Longest Increasing Subsequence - Dynamic Programming.
## DATE: 24.11.2026
## AIM:
To write a Java program to for given constraints.
Given an integer array nums, return the length of the longest strictly increasing subsequence.
Example 1:
Input: nums = [10,9,2,5,3,7,101,18]
Output: 4
Explanation: The longest increasing subsequence is [2,3,7,101], therefore the length is 4.
## Algorithm
1.Start and read the number of elements n, then input the array nums[].

2.Initialize a DP array dp[] with all values as 1 (each element is an LIS of length 1).

3.For each element i from 1 to n-1, compare with all previous elements j < i.

4.If nums[i] > nums[j], update dp[i] = max(dp[i], dp[j] + 1).

5.After filling the DP array, the maximum value in dp[] is the length of the Longest Increasing Subsequence.


## Program:
```
Program to find Longest Increasing Subsequence using Dynamic Programming
Developed by: SUBBIAH S
Register Number: 212223220111
```
```
import java.util.*;

public class LongestIncreasingSubsequence {

    public static int lengthOfLIS(int[] nums) {
        
       int[] dp=new int[nums.length];
       Arrays.fill(dp,1);
       for(int i=1;i<nums.length;i++){
           for(int j=0;j<i;j++){
               if(nums[i]>nums[j]){
                   dp[i]=Math.max(dp[i],dp[j]+1);
               }
           }
       }
       int longest=0;
       for(int c:dp){
           longest=Math.max(longest,c);
       }
       return longest;
        
    }

public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Prompt user input
        int n = scanner.nextInt();
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = scanner.nextInt();
        }

        // Calculate and display the length of LIS
        int result = lengthOfLIS(nums);
        System.out.println("Length of Longest Increasing Subsequence: " + result);

        scanner.close();
    }
}

```


## Output:

<img width="815" height="249" alt="image" src="https://github.com/user-attachments/assets/66bd3506-249e-4700-b247-c4ef978cd779" />


## Result:
The program successfully implemented and the expected output is verified.
