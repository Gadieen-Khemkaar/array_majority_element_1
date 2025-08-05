# 🧠 Majority Element Finder using Hash Map in C++

## 📌 Problem Statement

Given an array of size `n`, find the element that appears **more than ⌊n / 2⌋ times**.  
Assume that the input array **always contains a majority element**.

---

## ✅ Approach

We use a **hash map (C++ `map`)** to **count the frequency** of each element and then find the one whose frequency exceeds `n/2`.

---

## 💡 Hash Map in C++

A **hash map** (or associative array) is a data structure that stores data in **key-value pairs**. In C++, the commonly used associative containers are:

- `map` (ordered, based on binary search tree)
- `unordered_map` (unordered, based on hashing)

### 🔹 Syntax:
```cpp
#include <map>
map<int, int> myMap;
````

### 🔹 Insertion and Value Incrementation:

```cpp
myMap[5] = 1;       // Set value for key 5
myMap[5] += 1;      // Increment value by 1
```

If key `5` doesn't exist, `myMap[5]` will default to `0`, and then become `1`.

### 🔹 Iteration (Range-based for loop):

```cpp
for (auto& pair : myMap) {
    cout << "Key: " << pair.first << ", Value: " << pair.second << endl;
}
```

---

## 🚀 Code

```cpp
class Solution {
public:
    int majorityElement(vector<int>& nums) {
        map<int, int> mpp;                // Hash map to store frequencies
        int n = nums.size();
        
        // Count frequencies
        for (int i = 0; i < n; i++) {
            mpp[nums[i]]++;
        }

        // Find element with frequency > n/2
        for (auto it : mpp) {
            if (it.second > n / 2) {
                return it.first;
            }
        }

        return -1;  // Only reached if no majority element exists
    }
};
```

---

## 🧠 Explanation

1. Initialize an empty map `mpp` to count frequencies.
2. Iterate through the vector `nums`, and increment the count of each element in the map.
3. Iterate through the map to find an element whose frequency is greater than `n/2`.
4. Return that element.

---

## ⏱️ Time and Space Complexity

| Metric           | Complexity                           |
| ---------------- | ------------------------------------ |
| Time Complexity  | O(n log n) — due to `map` operations |
| Space Complexity | O(n) — for storing frequencies       |

---

## 🛠️ Alternative (Faster) Solution

For O(n) time and O(1) space, use **Boyer-Moore Voting Algorithm** if the majority element is guaranteed to exist.

---

## 📚 Useful Notes

### 🧩 Difference Between `map` and `unordered_map`

| Feature       | `map`           | `unordered_map`      |
| ------------- | --------------- | -------------------- |
| Ordered?      | Yes (ascending) | No                   |
| Underlying DS | Red-Black Tree  | Hash Table           |
| Time per op   | O(log n)        | O(1) avg, O(n) worst |

---

## ✅ Sample Input & Output

**Input:**

```
[2,2,1,1,1,2,2]
```

**Output:**

```
2
```

**Explanation:**
`2` appears 4 times, which is more than `7/2 = 3.5`.

