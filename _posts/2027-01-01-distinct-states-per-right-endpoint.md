---
layout: post
title: "[Tech] Distinct states per right endpoint trick"
---

Happy new year everyone, I hope you all are doing right. Today I want to share a cool trick which is widely applicable in many problems.

Consider this problem: Given this array `A` of size `N`(`N` `<=` `10^5`), calculate the sum of gcd of all subarrays.

Anything that is or slower than `O(N^2)` is obviously too slow. I watched a lecture some time ago and I know this solution using segment tree walk technique. Consider every starting point `i`, instead of iterating all the possible `j`, we are going to walk on segment tree to find first `j` that `gcd(A[i..j])` is not `A[i]`. One important observation: The gcd can only be the divisors of `A[i]`. For example, you are considering `A[i] = 140`, the gcd values that you will collect to your answer can possibly be 70, 35, 7, 5, 1 and it those will be decreasing from i. The number of distinct GCD values is `O(logV)` which is small. So for every starting point `i`. You do segment tree walk to the right of i to get the first number `p` that the gcd of anything from `i` to `p` is **not** X (it must be divisor of X or out of bound), then add the contribution to the answer and continue walking on the tree from `p`.
Here is the code illustrated that:
```cpp
int findFirst(int u, int l, int r, int from, int cur_gcd) {
    if (r < from || seg[u] % cur_gcd == 0) return n;
    if(l == r) return l;
    int mid = (l + r) / 2;
    int res = findFirst(2 * u, l, mid, from, cur_gcd);
    if(res != n) return res;
    return findFirst(2 * u + 1, mid + 1, r, from, cur_gcd);
}
int main() {
    // reading N, A, putting A into a segment tree
    int answer = 0;
    for(int l = 0; l < N; l++){
        int pos = l;
        int g = A[l];
        while(pos < N) {
            // find first index to the right of pos that the value is *not* divisable by g
            int p = findFirst(1, 0, N - 1, pos, g); 
            answer += g * (p - pos);
            if(p == N) break;
            g = __gcd(g, A[p]);
            pos = p;
        }
    }
    cout<<answer<<'\n';
}
```
The total time complexity here is `O(N * logV * logN)` where `V` is the max value of `A`.

This will pass, but it is tricky to write and hard to explain because it involves segment tree. Here is a easier solution based on the fact that number of a divisor is small. For every right point `r`, collect all the possible gcd sum and its count of all subarray up to this point `r`. Iterate over that storage, adding all the contribution to the answer.
Here is the code to illustrate that 
```cpp
long long answer = 0;
vector<pair<int,int>> cur, nxt;   // {gcd, count of left endpoints}
for (int x : nums) {
    nxt.clear();
    auto push = [&](int g, int c) {
        if (!nxt.empty() && nxt.back().first == g)
            nxt.back().second += c;
        else
            nxt.push_back({g, c});
    };
    for (auto& [g, c] : cur) push(__gcd(g, x), c);
    push(x, 1);                   // subarray starting at this element
    for (auto& [g, c] : nxt) answer += 1LL * g * c; // collecting the contribution up to this right endpoint
    swap(cur, nxt); // typical rolling dp
}
// output answer
```

Here is another example [4155. Number of Subarrays With Bitwise AND Equal to GCD I](https://leetcode.com/problems/number-of-subarrays-with-bitwise-and-equal-to-gcd-i/). Return the number of subarray of A that the GCD and bitwise AND of all subarray equal.

It is pretty much the same idea with the previous one, now we are also putting the bitwise AND into the equation, similar observation from the gcd: for a given `r` extending from  a fixed `l`, the bitwise AND also decreasing. Because the `log2` function grows very slow, we can pass this problem with another factor of `log`. Total complexity `O(N * log ^ 2 (V))` where `V` is the max value of `A`.

The same pattern works for any operation that is monotone as the left end extends: AND, OR, gcd, lcm with a cap, min, max. For min and max, it becomes the monotonic stack.

Hope you learn a thing. That's it for today, see you in the next one.