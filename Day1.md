There isn't an official Amazon-published "Top 25 LeetCode Questions" list, but based on frequently reported Amazon interview experiences and commonly recurring patterns, these 25 problems are among the most valuable to master.

I'll provide:

* Problem name
* LeetCode number
* Brute-force approach
* Optimal approach
* Java solution (optimal)

---

# 1. Two Sum (LC 1)

### Brute Force

Check every pair.

**Time:** O(n²)

### Optimal

Use HashMap.

**Time:** O(n)

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> map = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int need = target - nums[i];

            if (map.containsKey(need))
                return new int[]{map.get(need), i};

            map.put(nums[i], i);
        }
        return new int[]{};
    }
}
```

---

# 2. Valid Parentheses (LC 20)

### Brute Force

Repeatedly remove matching pairs.

**Time:** O(n²)

### Optimal

Stack.

```java
class Solution {
    public boolean isValid(String s) {
        Stack<Character> st = new Stack<>();

        for(char c : s.toCharArray()) {
            if(c=='(') st.push(')');
            else if(c=='{') st.push('}');
            else if(c=='[') st.push(']');
            else {
                if(st.isEmpty() || st.pop()!=c)
                    return false;
            }
        }
        return st.isEmpty();
    }
}
```

---

# 3. Merge Two Sorted Lists (LC 21)

### Brute Force

Copy values into array and sort.

### Optimal

Two pointers.

```java
class Solution {
    public ListNode mergeTwoLists(ListNode a, ListNode b) {

        ListNode dummy = new ListNode(0);
        ListNode cur = dummy;

        while(a!=null && b!=null){
            if(a.val < b.val){
                cur.next = a;
                a = a.next;
            }else{
                cur.next = b;
                b = b.next;
            }
            cur = cur.next;
        }

        cur.next = (a!=null)?a:b;

        return dummy.next;
    }
}
```

---

# 4. Best Time to Buy and Sell Stock (LC 121)

### Brute Force

Try every buy-sell pair.

O(n²)

### Optimal

Track minimum price.

O(n)

```java
class Solution {
    public int maxProfit(int[] prices) {

        int min = Integer.MAX_VALUE;
        int profit = 0;

        for(int p : prices){
            min = Math.min(min, p);
            profit = Math.max(profit, p - min);
        }

        return profit;
    }
}
```

---

# 5. Maximum Subarray (LC 53)

### Brute Force

All subarrays.

O(n²)

### Optimal (Kadane)

O(n)

```java
class Solution {
    public int maxSubArray(int[] nums) {

        int sum = nums[0];
        int best = nums[0];

        for(int i=1;i<nums.length;i++){
            sum = Math.max(nums[i], sum + nums[i]);
            best = Math.max(best, sum);
        }

        return best;
    }
}
```

---

# 6. Product of Array Except Self (LC 238)

### Brute Force

For each index multiply all others.

O(n²)

### Optimal

Prefix + Suffix products.

O(n)

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {

        int n = nums.length;
        int[] ans = new int[n];

        ans[0] = 1;

        for(int i=1;i<n;i++)
            ans[i] = ans[i-1] * nums[i-1];

        int right = 1;

        for(int i=n-1;i>=0;i--){
            ans[i] *= right;
            right *= nums[i];
        }

        return ans;
    }
}
```

---

# 7. Contains Duplicate (LC 217)

### Brute Force

Nested loops.

O(n²)

### Optimal

HashSet.

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {

        Set<Integer> set = new HashSet<>();

        for(int num : nums){
            if(!set.add(num))
                return true;
        }

        return false;
    }
}
```

---

# 8. Group Anagrams (LC 49)

### Brute Force

Compare all strings.

O(n²·k)

### Optimal

Sorted string key.

```java
class Solution {
    public List<List<String>> groupAnagrams(String[] strs) {

        Map<String,List<String>> map = new HashMap<>();

        for(String s : strs){
            char[] arr = s.toCharArray();
            Arrays.sort(arr);

            String key = new String(arr);

            map.computeIfAbsent(key,x->new ArrayList<>()).add(s);
        }

        return new ArrayList<>(map.values());
    }
}
```

---

# 9. Longest Substring Without Repeating Characters (LC 3)

### Brute Force

Check all substrings.

O(n²)

### Optimal

Sliding Window.

```java
class Solution {
    public int lengthOfLongestSubstring(String s) {

        Set<Character> set = new HashSet<>();

        int left = 0;
        int ans = 0;

        for(int right=0; right<s.length(); right++){

            while(set.contains(s.charAt(right))){
                set.remove(s.charAt(left++));
            }

            set.add(s.charAt(right));

            ans = Math.max(ans, right-left+1);
        }

        return ans;
    }
}
```

---

# 10. 3Sum (LC 15)

### Brute Force

Three nested loops.

O(n³)

### Optimal

Sort + Two pointers.

O(n²)

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {

        Arrays.sort(nums);

        List<List<Integer>> res = new ArrayList<>();

        for(int i=0;i<nums.length-2;i++){

            if(i>0 && nums[i]==nums[i-1])
                continue;

            int l=i+1,r=nums.length-1;

            while(l<r){

                int sum=nums[i]+nums[l]+nums[r];

                if(sum==0){

                    res.add(Arrays.asList(nums[i],nums[l],nums[r]));

                    while(l<r && nums[l]==nums[l+1]) l++;
                    while(l<r && nums[r]==nums[r-1]) r--;

                    l++;
                    r--;
                }
                else if(sum<0) l++;
                else r--;
            }
        }

        return res;
    }
}
```

---

# 11–25 Additional Must-Know Amazon Questions

| LC  | Problem                           | Pattern          |
| --- | --------------------------------- | ---------------- |
| 102 | Binary Tree Level Order Traversal | BFS              |
| 104 | Maximum Depth of Binary Tree      | DFS              |
| 226 | Invert Binary Tree                | Tree             |
| 543 | Diameter of Binary Tree           | DFS              |
| 200 | Number of Islands                 | DFS/BFS          |
| 133 | Clone Graph                       | Graph            |
| 127 | Word Ladder                       | BFS              |
| 146 | LRU Cache                         | Design           |
| 23  | Merge K Sorted Lists              | Heap             |
| 347 | Top K Frequent Elements           | Heap             |
| 56  | Merge Intervals                   | Sorting          |
| 57  | Insert Interval                   | Intervals        |
| 139 | Word Break                        | DP               |
| 322 | Coin Change                       | DP               |
| 300 | Longest Increasing Subsequence    | DP/Binary Search |

---

# Most Important Amazon Patterns

Amazon interviews are usually more pattern-focused than problem-focused.

### Sliding Window

* LC 3
* LC 76
* LC 209

### Trees

* LC 102
* LC 104
* LC 543
* LC 236

### Graphs

* LC 200
* LC 127
* LC 133

### Dynamic Programming

* LC 139
* LC 322
* LC 300

### Heap

* LC 23
* LC 347

### Intervals

* LC 56
* LC 57

### Design

* LC 146 (LRU Cache)

### Arrays/Hashing

* LC 1
* LC 49
* LC 217
* LC 238

For Amazon SDE-1 preparation, a strong strategy is to solve these 25 problems thoroughly, understand the brute-force → optimized progression, and be able to explain the time/space complexity and trade-offs for each solution.
