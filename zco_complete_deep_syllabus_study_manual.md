# ZCO Complete Deep Syllabus & Study Manual (Python)

This manual is a comprehensive, deep-dive study reference for the **Zonal Computing Olympiad (ZCO)**—the first stage of the Indian Computing Olympiad (leading to **INOI** and **IOI**). Instead of surface-level summaries, every module below explains **what the concept is**, **why ZCO problem setters test it**, **how to recognize it in a problem statement**, **exact time/space limits**, and **worked examples with concrete Python patterns**.

---

## Module 0: How ZCO Works, Scoring Mechanics & Subtask Strategy

### 1. Exam Structure & Official Rules
* **Format:** 2 algorithmic programming problems (Problem 1 and Problem 2), typically 3 hours, 100 points per problem (200 points total).
* **Subtask Stitching:** Each problem is divided into **6 to 10 subtasks**. Your final score for a problem is the sum of all subtasks passed across **any** of your valid submissions—you do not need a single program to pass all subtasks at once.
* **Language Note:** ZCO supports **Python**, C++, and Java. *(Note: The second round, **INOI**, restricts submissions to **C++**, so mastering algorithmic thinking in Python now is ideal, and you can transition your syntax to C++ once you qualify.)*

### 2. Time Complexity & Python Operation Budgets
In ZCO, your code usually has **1.0 to 2.0 seconds** per test file. In standard CPython, a simple loop executes roughly **$10^6$ to $10^7$ basic operations per second**. Use this table to immediately tell from constraints whether an algorithm will pass or get **TLE (Time Limit Exceeded)**:

| Constraint Size ($N$) | Required Time Complexity | Allowed Algorithmic Approaches | What Will TLE in Python |
| :--- | :--- | :--- | :--- |
| $N \le 10$ | $O(N!)$ or $O(2^N \cdot N)$ | Permutations, recursive backtracking, brute force | Almost nothing if written cleanly |
| $N \le 16\text{–}20$ | $O(2^N)$ or $O(2^N \cdot N)$ | Bitmask enumeration, subset DP (e.g., *Rows* 2026 P2, *Messages* 2022 P2) | $O(3^N)$ without pruning |
| $N \le 400\text{–}500$ | $O(N^3)$ | Interval DP, Floyd-Warshall, triple nested loops | $O(N^4)$ |
| $N \le 2000\text{–}5000$ | $O(N^2)$ | 2D DP, simple pair comparisons, basic graph scans | $O(N^3)$ |
| $N \le 2 \times 10^5$ | $O(N \log N)$ or $O(N)$ | Greedy, sorting, two pointers, prefix sums, binary search, BFS/DFS, segment/Fenwick ideas | Any $O(N^2)$ nested loop ($4 \times 10^{10}$ ops!) |
| $N \le 10^9\text{–}10^{18}$ | $O(\log N)$ or $O(1)$ | Direct math formulas, binary search on answer, matrix exponentiation | Even a single $O(N)$ loop |

### 3. Systematic Subtask-Hunting Workflow
Never stare at a 100-point problem trying to invent the optimal $O(N \log N)$ algorithm immediately:
1. **Read Constraints First:** Check $N$, $M$, $Q$, and value bounds ($A_i \le 10^6$ or $10^9$). Notice that in Python, integers have **arbitrary precision** (they never overflow 32-bit or 64-bit limits), though huge numbers slow down arithmetic slightly.
2. **Solve Special-Case Subtasks:** Subtasks like $N = 1$, $Q = 0$, $A_i = 1$ (*Vegetables* 2024 P1), $B_i = 1000$ (*Queue* 2026 P1), or "all cells have cost 1" (*Vacation* 2022 P1) are placed there intentionally by problem setters to reveal the structure of the full solution.
3. **Lock In Brute-Force Points Early:** If Subtask 1–3 has $N \le 10$ or $N \le 1000, Q = 0$, code the simplest brute-force solution and submit it to bank 20–40 points before optimizing.

---

## Module 1: Deep Python Internals for Competitive Programming

### 1. Memory, References & Common Python Traps
* **2D List Trap (Shallow Copy Bug):**
  * **Wrong:** `grid = [[0] * m] * n` — All `n` rows point to the **exact same list object** in memory. Changing `grid[0][1] = 5` changes `grid[1][1]`, `grid[2][1]`, etc.!
  * **Right:** `grid = [[0] * m for _ in range(n)]` — Creates `n` independent lists.
* **Recursion Limit:** Python's default recursion depth is **1000**. In DFS or recursive DP on $N = 2 \times 10^5$, Python crashes with `RecursionError`.
  * **Fix:** Prefer iterative loops (`while` stack/queue) over recursion, or increase recursion limit carefully when needed.
* **List Operations Complexity:**
  * `arr.append(x)` and `arr.pop()` (from the **end**): **$O(1)$** amortized.
  * `arr.insert(0, x)` and `arr.pop(0)` (from the **front**): **$O(N)$** because Python shifts every remaining element in memory! Never use a standard list as a queue; use two index pointers (`head = 0`) or `collections.deque`.
  * `x in my_list`: **$O(N)$** linear scan.
  * `x in my_set` or `x in my_dict`: **$O(1)$** average hash lookup.

### 2. Data Representation Patterns (Direct Arrays vs. Judge I/O)
* When practicing locally with direct arrays, packing all problem parameters into a structured list `data = [...]` and slicing (`data[2 : 2 + n]`) lets you inspect every single index cleanly without file or console blocking.
* When submitting to an online judge, the judge streams text through standard input (`input()` or `sys.stdin.read().split()`). Because both tokenize whitespace-separated integers into a flat list of numbers, **the exact same pointer/slicing logic works for both!**

---

## Module 2: Mathematical & Logical Foundations

### 1. Parity, Zero/One Invariants & Modular Arithmetic
* **Multiplicative Zero Property:** In *Vacation* (ZCO 2022 P1), path cost is the **product** of cells containing `0` or `1`. Because $0 \times x = 0$ and $1 \times 1 \times \dots \times 1 = 1$, minimizing a product reduces completely to a boolean reachability question: *"Does there exist at least one valid right/down path containing a `0`?"*
* **Integer Division & Ceiling Formula:**
  * Floor division: `a // b` computes $\lfloor a / b \rfloor$.
  * Ceiling division (for positive integers $a, b$): `(a + b - 1) // b` computes $\lceil a / b \rceil$ without floating-point precision loss.
* **Modular Arithmetic:** When answers ask for "modulo $10^9 + 7$":
  * $(a + b) \bmod M = ((a \bmod M) + (b \bmod M)) \bmod M$
  * $(a \times b) \bmod M = ((a \bmod M) \times (b \bmod M)) \bmod M$

### 2. Coordinate Geometry on Grids (Manhattan vs. Chebyshev Distance)
* **Manhattan Distance (4-directional grid moves — Up, Down, Left, Right):**
  * Shortest time/steps between $(x_1, y_1)$ and $(x_2, y_2)$ is:
    $$d((x_1, y_1), (x_2, y_2)) = |x_1 - x_2| + |y_1 - y_2|$$
  * **Key Algebraic Trick (used in *Fruits* ZCO 2024 P2):** Absolute values split into 4 linear sign combinations:
    $$|x_1 - x_2| + |y_1 - y_2| = \max\Big((x_1 + y_1) - (x_2 + y_2),\ (x_1 - y_1) - (x_2 - y_2),\ (-x_1 + y_1) - (-x_2 + y_2),\ (-x_1 - y_1) - (-x_2 - y_2)\Big)$$
    This means maximizing Manhattan distance between two sets of points reduces to tracking the minimum and maximum of $(x + y)$ and $(x - y)$ in each set!

### 3. Combinatorics & Pigeonhole Principle
* **Subsets:** A set of $K$ items has $2^K$ subsets.
* **Pairs:** Choosing 2 distinct items from $N$ items gives $\binom{N}{2} = \frac{N(N - 1)}{2}$ pairs.
* **Pigeonhole Principle:** If you place $N + 1$ items into $N$ boxes, at least one box contains $\ge 2$ items (often used to prove ties, cycles, or forced duplicates in problems like *Messages* 2022 P2).

---

## Module 3: Core ZCO Algorithmic Paradigms (In Depth)

### 1. Greedy Algorithms & Exchange Arguments
* **Deep Definition:** A greedy algorithm constructs an optimal solution by making a sequence of locally optimal decisions. Unlike DP, it never reconsiders past decisions.
* **How to Verify Whether Greedy Is Valid (The Exchange Argument):**
  Before trusting a greedy rule in an exam, ask: *"Suppose an optimal solution did NOT follow my greedy rule at step $i$. If I swap its choice for my greedy choice, does the total cost stay the same or get strictly better?"*
  * **Example 1 (*Queue* ZCO 2026 P1):** For person $i$, waiting costs $A_i$ and bribing costs $B_i$. Because both add linearly to $T + M$ and swapping past person $i$ does not alter anyone else's $A_j$ or $B_j$, replacing the larger of $(A_i, B_i)$ with $\min(A_i, B_i)$ strictly improves or preserves the total cost.
  * **Example 2 (*Vegetables* ZCO 2024 P1):** Initial water is $\sum A_i B_i$. Reducing $A_i$ by $1$ saves $B_i$ units of water; reducing $B_i$ by $1$ saves $A_i$ units of water. Notice that reducing the **larger** of $(A_i, B_i)$ always gives the larger immediate drop, AND leaves the larger remaining multiplier for future reductions!
  * **When Greedy Fails:** When a local choice blocks future options (e.g., taking a cheap step into a dead-end row of expensive cells). That is the signal to switch to **Dynamic Programming** or **Graph Search**.

### 2. Sorting & Two-Pointer Technique
* **Deep Definition:** Sorting orders elements in $O(N \log N)$ time so monotonicity holds (as index increases, values never decrease). Two pointers (`left`, `right`) exploit that order to find pairs, subarrays, or thresholds in a single $O(N)$ pass.
* **Classic ZCO Archetype (*Variation*):** Given $N$ integers and a threshold $K$, count pairs $(i, j)$ with $|A_i - A_j| \ge K$.
  * Sort `A`. Maintain `j = 0`. For each `i` from `0` to `N - 1`, advance `j` until `A[j] - A[i] >= K`. Once `A[j] - A[i] >= K`, **every** index from `j` to `N - 1` also satisfies the condition, adding `N - j` pairs at once! Because `j` only moves forward, total work across the entire loop is $O(N)$.

### 3. Prefix Sums & Difference Arrays (1D and 2D)
* **1D Prefix Sums:**
  * Build: `pref[i + 1] = pref[i] + arr[i]` ($O(N)$).
  * Query sum of `arr[L .. R]` inclusive: `pref[R + 1] - pref[L]` ($O(1)$).
* **2D Prefix Sums (Essential for Grid Sub-Rectangle Queries):**
  * Build `pref[r + 1][c + 1]` storing the sum of rectangle `(0, 0)` to `(r, c)`:
    $$\text{pref}[r+1][c+1] = \text{grid}[r][c] + \text{pref}[r][c+1] + \text{pref}[r+1][c] - \text{pref}[r][c]$$
  * Query sum of any sub-rectangle from `(r1, c1)` to `(r2, c2)` in **$O(1)$**:
    $$\text{sum} = \text{pref}[r_2+1][c_2+1] - \text{pref}[r_1][c_2+1] - \text{pref}[r_2+1][c_1] + \text{pref}[r_1][c_1]$$
  * *Exam Connection:* In *Vacation* (2022 P1), if $N = 1$ (Subtask 6), checking whether a `0` exists between column $B_i$ and $D_i$ is just checking whether a 1D prefix sum of zeros in $[B_i, D_i]$ is $\ge 1$!
* **Difference Arrays (Range Updates in $O(1)$):**
  * To add `+val` to every element in `arr[L .. R]` across $Q$ offline updates, set `diff[L] += val` and `diff[R + 1] -= val`, then take a single prefix sum at the end.

### 4. Binary Search & "Binary Search on the Answer"
* **Standard Binary Search:** Finding the first index in a sorted list where `arr[idx] >= target` in $O(\log N)$.
* **Binary Search on the Answer (Major ZCO Technique):**
  * **When to use it:** The problem asks for the **minimum possible maximum** (e.g., *"minimize the maximum distance/time"*) or **maximum possible minimum** (*"maximize the minimum gap"*), and given a candidate number `X`, you can write a fast $O(N)$ function `can_achieve(X)` returning `True` or `False`.
  * **Template:**
    ```python
    low, high = min_possible_ans, max_possible_ans
    ans = high
    while low <= high:
        mid = (low + high) // 2
        if can_achieve(mid):
            ans = mid
            high = mid - 1   # Try to find an even smaller valid answer
        else:
            low = mid + 1    # mid was too small; must increase
    ```

### 5. Graph Theory & Grid Shortest Paths (BFS / DFS / Dijkstra)
* **Modeling Problems as Graphs:** Whenever entities have connections, transitions, or grid neighbor moves, think **Nodes (vertices)** and **Edges**.
* **Breadth-First Search (BFS):**
  * Explores layer by layer using a FIFO queue.
  * Guarantees the **shortest path** when all moves/edges have equal cost (`1` step).
  * Complexity: $O(V + E)$ (on an $N \times M$ grid, $V = N \cdot M$ and $E \le 4 N \cdot M$).
* **Depth-First Search (DFS):**
  * Explores as deep as possible along one branch before backtracking.
  * Used for connected components, cycle detection, and tree traversals.
* **0-1 BFS (Directly Applicable to *Vacation* 2022 P1!):**
  * When edge/cell weights are strictly `0` or `1`, pushing `0`-cost moves to the **front** of a deque and `1`-cost moves to the **back** finds shortest paths in $O(V + E)$ without needing Dijkstra's priority queue.

---

## Module 4: Dynamic Programming (DP) — Deep Breakdown & The 5 Patterns

### 1. How to Design Any DP Solution (The 4-Step Framework)
Whenever greedy fails because decisions interact across steps, define these four things on paper before writing a single line of code:
1. **State:** What parameters uniquely describe a subproblem? (e.g., `dp[i]` = best answer for prefix `0..i`, or `dp[r][c]` = best answer reaching cell `(r, c)`).
2. **Transition:** How does `dp[state]` depend on smaller, already-solved states?
3. **Base Cases:** What are the smallest states whose answers are known immediately without transitions? (e.g., `dp[0] = grid[0][0]`).
4. **Computation Order & Final Answer:** In what loop order must we fill the table so every dependency is ready when needed, and which cell(s) hold the final answer?

### 2. Deep Analysis of the 5 DP Patterns (From Your Reference Image)

#### Pattern 1: Prefix DP (`Subproblem: first i elements`)
* **Structure:** Linear sequence of $N$ items; state `dp[i]` depends on `dp[i - 1]`, `dp[i - 2]`, or `dp[i - k]`.
* **Classic Examples:** Climbing Stairs, House Robber (cannot pick adjacent items: `dp[i] = max(dp[i - 1], val[i] + dp[i - 2])`), Coin Change (`dp[amt] = 1 + min(dp[amt - coin])`).
* **ZCO Application:** Any problem moving left-to-right along a sequence with cooldowns, skips, or step choices.

#### Pattern 2: Sorted Prefix DP (`Sort input, then prefix`)
* **Structure:** Items have start/end times, weights, or sizes with no fixed initial order. Sorting items first guarantees all valid predecessors of item `i` appear at indices `j < i`.
* **Classic Examples:** Weighted Job Scheduling (sort by end time; binary search the latest non-overlapping job), Longest Increasing Subsequence (LIS).
* **ZCO Application:** Scheduling tasks, stacking blocks, or chaining non-overlapping intervals to maximize total value.

#### Pattern 3: Two Sequences DP (`Prefixes of both inputs`)
* **Structure:** Two arrays/strings $A$ (length $N$) and $B$ (length $M$). State `dp[i][j]` solves the problem for `A[0..i-1]` and `B[0..j-1]`.
* **Classic Examples:** Longest Common Subsequence (LCS), Edit Distance (insert, delete, replace).
* **Transition Pattern:**
  * If `A[i - 1] == B[j - 1]`: match them (`dp[i - 1][j - 1]`).
  * Else: take best of skipping from $A$ (`dp[i - 1][j]`) or skipping from $B$ (`dp[i][j - 1]`).

#### Pattern 4: Interval DP (`Contiguous range [i, j]`)
* **Structure:** Operations merge, split, or remove adjacent elements inside a subarray `arr[i..j]`. State `dp[i][j]` stores the optimal cost for range `[i, j]`, computed in increasing order of **range length** `length = 2 .. N`.
* **Classic Examples:** Matrix Chain Multiplication, Burst Balloons, Minimum Insertions for Palindrome.
* **Transition Pattern:** Try every split point $k$ ($i \le k < j$):
  $$\text{dp}[i][j] = \min_{i \le k < j} \big(\text{dp}[i][k] + \text{dp}[k + 1][j] + \text{merge\_cost}(i, k, j)\big)$$

#### Pattern 5: Grid DP (`Each state is a cell`)
* **Structure:** An $N \times M$ matrix where movement is restricted (typically Right `(r, c + 1)` and Down `(r + 1, c)`, or diagonal).
* **Classic Examples:** Unique Paths, Minimum Path Sum, Maximum Square of 1s.
* **ZCO Connection (*Vacation* ZCO 2022 P1):** In *Vacation*, movement is restricted to Right and Down on a grid of `0`s and `1`s. For Subtask 4 ($Q \le 5$), Grid DP computes for every cell `(r, c)` whether a path with product `0` exists from `(A_i, B_i)` to `(r, c)` in $O(N \cdot M)$ per query!

---

## Module 5: Bitmasks & Subset State DP (ZCO Problem 2 Specialty)

### 1. Why Bitmasks Appear in ZCO Problem 2
Look closely at the constraints of the Problem 2s in your PYQ papers:
* **ZCO 2026 P2 (*Rows*):** $1 \le N \le 100$, **$1 \le K \le 16$** (buy a subset of rows, pick 1 cell per column to maximize `beauty - cost`).
* **ZCO 2022 P2 (*Messages*):** **$1 \le N \le 17$**, $M = 2^N$ (binary bitmasks of length $N$ control equality vs. inequality at each position).

Whenever a constraint is **$\le 16$ or $\le 20$**, an integer `mask` from `0` to `(1 << K) - 1` (i.e., $0$ to $2^K - 1$) represents a **subset of columns or items** using its binary bits!

### 2. Essential Bitwise Operations in Python
* `1 << k`: Computes $2^k$ (a binary `1` followed by `k` zeros).
* `(mask >> j) & 1`: Checks whether the $j$-th bit of `mask` is `1` (item $j$ is included) or `0` (excluded).
* `mask | (1 << j)`: Turns ON the $j$-th bit (adds item $j$ to the subset).
* `mask ^ (1 << j)`: Flips the $j$-th bit.
* `mask & (mask - 1)`: Clears the lowest set bit.

### 3. How Bitmask DP Solves *Rows* (ZCO 2026 P2 Concept)
In *Rows*, there are $K \le 16$ columns. Define `dp[mask]` = **maximum `(sum of chosen cells - sum of bought row costs)`** after covering the subset of columns represented by `mask`:
* Start with `dp[0] = 0` and `dp[mask] = -infinity` for all `mask > 0`.
* For each row $i$ (which costs $A_i$), if you buy row $i$, you can assign any subset of uncovered columns `sub` to take their values from row $i$ (`B[i][col]`) while paying $A_i$ once:
  $$\text{dp}[\text{mask} \mid \text{sub}] = \max\big(\text{dp}[\text{mask} \mid \text{sub}],\ \text{dp}[\text{mask}] + \text{sum\_of\_sub\_in\_row\_i} - A_i\big)$$
* The final answer is `dp[(1 << K) - 1]` (all $K$ columns covered)!

---

## Part 2: Custom ZCO-Style Practice Problem 1 (Greedy + Point Updates)

### Problem Statement: "Express Toll Booths" (ZCO P1 Style)
You are driving through $N$ toll booths numbered $1$ to $N$ in order. At booth $i$:
* You can pay the **standard cash fee** of $C_i$ rupees, **OR**
* You can use a **fast-pass ticket** that costs $F_i$ rupees.

You want to pass all $N$ booths with the **minimum total rupees spent**.
After finding the initial minimum total cost, there are $Q$ updates. Each update gives three integers `[booth_number, new_c, new_f]` that permanently change $C_{\text{booth}}$ and $F_{\text{booth}}$. Print the minimum total cost before any updates and after each update.

### Subtasks (Exam Practice Ladder)
* **Subtask 1 (25 points):** $N \le 10$, $Q = 0$
* **Subtask 2 (35 points):** $N \le 1000$, $Q = 0$
* **Subtask 3 (40 points):** $N \le 2 \times 10^5$, $Q \le 2 \times 10^5$

### Exchange-Argument Proof (Why Greedy Is 100% Exact)
Each booth $i$ is independent: choosing cash ($C_i$) or fast-pass ($F_i$) at booth $i$ has zero effect on the options or prices at any other booth $j \ne i$. Therefore, picking $\min(C_i, F_i)$ at every booth guarantees the global minimum total cost. When booth `idx` is updated, subtracting its old minimum and adding its new minimum maintains the exact answer in $O(1)$ time per update ($O(N + Q)$ overall).

### Heavily Commented Python Solution (Direct Array — No Libraries or Files)

```python
def solve_toll_booths():
    # Direct test data packed into a single Python array:
    # Slot 0 -> N (number of toll booths)
    # Slot 1 -> Q (number of permanent updates)
    # Next N numbers -> Cash fees C[0 .. N-1]
    # Next N numbers -> Fast-pass fees F[0 .. N-1]
    # Remaining numbers -> Q triples of [booth_number (1-based), new_c, new_f]
    data = [
        4, 2,               # N = 4 booths, Q = 2 updates
        10, 4, 9, 7,        # C = [10, 4, 9, 7]
        6, 8, 5, 12,        # F = [6, 8, 5, 12]
        2, 11, 3,           # Update 1: booth 2 becomes C=11, F=3
        1, 2, 6             # Update 2: booth 1 becomes C=2, F=6
    ]

    # Step 1: Unpack N and Q from the first two array positions
    n = data[0]
    q = data[1]

    # Step 2: Slice out arrays C and F cleanly using list slicing
    c = data[2 : 2 + n]
    f = data[2 + n : 2 + 2 * n]

    # Step 3: Compute initial minimum cost using greedy choice min(C[i], F[i])
    total_cost = 0
    for i in range(n):
        cheaper = c[i] if c[i] < f[i] else f[i]
        total_cost += cheaper

    print("Initial minimum cost:", total_cost)

    # Step 4: Process each of the Q updates in O(1) time without re-looping over N
    ptr = 2 + 2 * n  # Index in 'data' where the first update begins
    for step in range(1, q + 1):
        booth_idx = data[ptr] - 1   # Convert 1-based booth number to 0-based index
        new_c = data[ptr + 1]
        new_f = data[ptr + 2]
        ptr += 3                    # Advance pointer by 3 slots to the next update

        # Calculate the old best contribution of this booth before modifying it
        old_best = c[booth_idx] if c[booth_idx] < f[booth_idx] else f[booth_idx]

        # Apply the permanent update to both arrays
        c[booth_idx] = new_c
        f[booth_idx] = new_f

        # Calculate the new best contribution and adjust running total in O(1)
        new_best = c[booth_idx] if c[booth_idx] < f[booth_idx] else f[booth_idx]
        total_cost = total_cost - old_best + new_best

        print(f"After update {step}:", total_cost)


solve_toll_booths()
```

**Trace & Expected Output:**
* Initial: $\min(10, 6) + \min(4, 8) + \min(9, 5) + \min(7, 12) = 6 + 4 + 5 + 7 = 22$
* After update 1 (booth 2 becomes `C=11, F=3`): $22 - 4 + 3 = 21$
* After update 2 (booth 1 becomes `C=2, F=6`): $21 - 6 + 2 = 17$

---

## Part 3: Custom ZCO-Style Practice Problem 2 (Grid Dynamic Programming)

### Problem Statement: "Mountain Valley Energy" (ZCO P2 Style)
You are hiking across a rectangular mountain grid with $N$ rows and $M$ columns. Each cell $(r, c)$ has an energy drain `grid[r][c]`.
* You start at the **top-left cell** `(0, 0)` and must reach the **bottom-right cell** `(N - 1, M - 1)`.
* On each move, you can step **only Right** `(r, c + 1)` or **Down** `(r + 1, c)`.
* Find the **minimum total energy drain** from `(0, 0)` to `(N - 1, M - 1)` (including both the starting and ending cells).

### Subtasks (Exam Practice Ladder)
* **Subtask 1 (20 points):** $N = 1$ (only one row—just sum all cells in that row)
* **Subtask 2 (30 points):** $N, M \le 10$ (small enough for recursive search over all $\binom{N+M-2}{N-1}$ paths)
* **Subtask 3 (50 points):** $N, M \le 1000$ (requires 2D Grid DP in $O(N \times M)$ time)

### Why Grid DP (Pattern #5) Beats Greedy
At `(0, 0)` in the sample below, stepping Right costs `1` while stepping Down costs `6`. A blind greedy choice always picks the smaller immediate neighbor—which in general grids can walk straight into a high-cost trap (`9, 8` along Row 0). Grid DP computes the **exact cheapest path** `dp[r][c]` to every cell `(r, c)` systematically:
$$\text{dp}[r][c] = \text{grid}[r][c] + \min(\text{dp}[r - 1][c],\ \text{dp}[r][c - 1])$$

### Heavily Commented Python Solution (Direct Array — No Libraries or Files)

```python
def solve_mountain_grid():
    # Direct test data packed into a single Python array:
    # Slot 0 -> N (number of rows)
    # Slot 1 -> M (number of columns)
    # Remaining N * M numbers -> Grid energy values row by row
    data = [
        3, 4,               # N = 3 rows, M = 4 columns
        2, 1, 9, 8,         # Row 0
        6, 3, 2, 7,         # Row 1
        4, 8, 1, 2          # Row 2
    ]

    # Step 1: Extract grid dimensions N and M
    n = data[0]
    m = data[1]

    # Step 2: Reconstruct the 2D grid from the flat 'data' list
    grid = []
    ptr = 2
    for _ in range(n):
        row = data[ptr : ptr + m]
        grid.append(row)
        ptr += m

    # Step 3: Allocate an independent N x M DP table filled with 0s
    # State definition: dp[r][c] = minimum total energy to reach cell (r, c) from (0, 0)
    dp = [[0] * m for _ in range(n)]

    # Base case 1: Starting cell (0, 0) requires paying its own energy cost
    dp[0][0] = grid[0][0]

    # Base case 2: Top row (r = 0) can ONLY be reached by moving Right from (0, c - 1)
    for c in range(1, m):
        dp[0][c] = dp[0][c - 1] + grid[0][c]

    # Base case 3: Leftmost column (c = 0) can ONLY be reached by moving Down from (r - 1, 0)
    for r in range(1, n):
        dp[r][0] = dp[r - 1][0] + grid[r][0]

    # Step 4: Fill all interior cells in top-to-bottom, left-to-right order
    # Every cell (r, c) can only be entered from Above (r - 1, c) or Left (r, c - 1)
    for r in range(1, n):
        for c in range(1, m):
            from_above = dp[r - 1][c]
            from_left = dp[r][c - 1]
            smaller_prev = from_above if from_above < from_left else from_left
            dp[r][c] = grid[r][c] + smaller_prev

    # Step 5: The bottom-right corner dp[n - 1][m - 1] holds the global optimal answer
    print("Minimum energy to reach bottom-right:", dp[n - 1][m - 1])


solve_mountain_grid()
```

**Trace & Expected Output:**
* Optimal path: `(0,0)[2] -> (0,1)[1] -> (1,1)[3] -> (1,2)[2] -> (2,2)[1] -> (2,3)[2]`
* Total energy drain: `2 + 1 + 3 + 2 + 1 + 2 = 11`

---

## Part 4: Self-Study & Research Checklist (Where to Go Deeper)

Use this checklist to explore topics independently and build real mastery:
1. **Complexity & Python Internals:** Research why `collections.deque` is $O(1)$ at both ends while `list.pop(0)` is $O(N)$, and practice estimating operation counts for $N = 2 \times 10^5$.
2. **Greedy Exchange Arguments:** Practice proving *why* sorting by end-time works in **Activity Selection / Interval Scheduling**, whereas sorting by duration or start-time fails.
3. **2D Prefix Sums & Binary Search on Answer:** Practice writing a 2D prefix sum table from scratch and solving classic "minimize the maximum capacity/distance" binary search problems.
4. **DP State Transitions & Space Optimization:** Once 2D Grid DP feels natural, research how to reduce `dp[N][M]` memory down to a single 1D row `dp[M]` by overwriting row by row.
5. **Bitmask DP:** Practice writing `for mask in range(1 << k):` and tracing binary bits on $K = 3$ or $K = 4$ items before attempting ZCO 2026 P2 (*Rows*).