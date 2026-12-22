# CC End Term: 4 Likely 8-Markers + Rest of Tier 1

Write each answer as **Approach → Code → Complexity**. Use pseudocode OR Python in the exam, not both.
Approach and complexity are below each pseudocode; reuse them if you write Python.

---

# PART 1: PSEUDOCODE

## 1. Middle of a Linked List
**Approach:** Use two pointers. `slow` moves 1 step, `fast` moves 2 steps. When `fast` reaches the end, `slow` is at the middle.
(For even length, this gives the second middle.)

```
FUNCTION findMiddle(head)
    slow ← head
    fast ← head
    WHILE fast ≠ NULL AND fast.next ≠ NULL
        slow ← slow.next
        fast ← fast.next.next
    END WHILE
    RETURN slow
END FUNCTION
```
**Time:** O(n), fast pointer crosses the list once. **Space:** O(1), only two pointers.

## 2. Kadane's Algorithm (Maximum Subarray Sum)
**Approach:** At each element, either extend the current subarray or start fresh from this element. Keep track of the best sum seen.

```
FUNCTION kadane(A, n)          // n ≥ 1
    current ← A[0]
    best ← A[0]
    FOR i ← 1 TO n-1
        current ← MAX(A[i], current + A[i])
        best ← MAX(best, current)
    END FOR
    RETURN best
END FUNCTION
```
**Time:** O(n), single pass. **Space:** O(1), two variables. Works with all-negative arrays.

## 3. Spiral Traversal of a Matrix
**Approach:** Keep four boundaries: top, bottom, left, right. Print top row, right column, bottom row, left column, shrinking the boundary after each.

```
FUNCTION spiral(M, rows, cols)
    top ← 0, bottom ← rows-1
    left ← 0, right ← cols-1
    WHILE top ≤ bottom AND left ≤ right
        FOR j ← left TO right: PRINT M[top][j]
        top ← top + 1
        FOR i ← top TO bottom: PRINT M[i][right]
        right ← right - 1
        IF top ≤ bottom
            FOR j ← right DOWN TO left: PRINT M[bottom][j]
            bottom ← bottom - 1
        END IF
        IF left ≤ right
            FOR i ← bottom DOWN TO top: PRINT M[i][left]
            left ← left + 1
        END IF
    END WHILE
END FUNCTION
```
**Time:** O(rows × cols), each element visited once. **Space:** O(1) extra.

## 4. Linked List (Insert, Delete, Reverse)
**Approach:** Traverse to the node just before the position and relink pointers. To reverse, flip each `next` pointer using `prev`, `curr`, `nxt`. Positions start at 1.

```
FUNCTION insert(head, pos, value)
    node ← NEW Node(value)
    IF pos = 1
        node.next ← head
        RETURN node
    END IF
    temp ← head
    FOR i ← 1 TO pos-2
        IF temp = NULL: BREAK
        temp ← temp.next
    END FOR
    IF temp = NULL: RETURN head      // invalid position
    node.next ← temp.next
    temp.next ← node
    RETURN head
END FUNCTION

FUNCTION delete(head, pos)
    IF head = NULL: RETURN NULL
    IF pos = 1: RETURN head.next
    temp ← head
    FOR i ← 1 TO pos-2
        IF temp.next = NULL: BREAK
        temp ← temp.next
    END FOR
    IF temp.next = NULL: RETURN head // invalid position
    temp.next ← temp.next.next
    RETURN head
END FUNCTION

FUNCTION reverse(head)
    prev ← NULL
    curr ← head
    WHILE curr ≠ NULL
        nxt ← curr.next
        curr.next ← prev
        prev ← curr
        curr ← nxt
    END WHILE
    RETURN prev
END FUNCTION
```
**Time:** O(n) each, at most one traversal. **Space:** O(1) each.

## 5. Max Product Subarray
**Approach:** Track both max and min product ending here, since a negative number swaps them.

```
FUNCTION maxProduct(A, n)
    hi ← A[0], lo ← A[0], best ← A[0]
    FOR i ← 1 TO n-1
        x ← A[i]
        IF x < 0: SWAP(hi, lo)
        hi ← MAX(x, hi*x)
        lo ← MIN(x, lo*x)
        best ← MAX(best, hi)
    RETURN best
```
**Time:** O(n). **Space:** O(1).

## 6. Majority Element (Moore's Voting)
**Approach:** Same value raises the count, a different one lowers it. The majority (> n/2) survives. Verify it at the end.

```
FUNCTION majority(A, n)
    count ← 0
    FOR each x IN A
        IF count = 0: cand ← x
        IF x = cand: count ← count+1
        ELSE: count ← count-1
    IF frequency of cand in A > n/2: RETURN cand
    RETURN -1
```
**Time:** O(n). **Space:** O(1).

## 7. Two Sum
**Approach:** For each element, check if target minus it was already seen in a hash map.

```
FUNCTION twoSum(A, target)
    map ← empty
    FOR i ← 0 TO n-1
        need ← target - A[i]
        IF need IN map: RETURN (map[need], i)
        map[A[i]] ← i
    RETURN none
```
**Time:** O(n) average. **Space:** O(n).

## 8. Count Elements with Maximum Frequency
**Approach:** Count each value, find the highest count, add up all counts equal to it.

```
FUNCTION countMaxFreq(A)
    freq ← empty map
    FOR each x IN A: freq[x] ← freq[x] + 1
    m ← maximum value in freq
    total ← 0
    FOR each f IN freq values
        IF f = m: total ← total + f
    RETURN total
```
**Time:** O(n) average. **Space:** O(n).

## 9. Rotate Array by k (Left/Right)
**Approach:** Reverse parts of the array. Right rotate: reverse all, first k, then the rest. Left by k = right by n-k.

```
PROCEDURE reverse(A, i, j)
    WHILE i < j: SWAP(A[i], A[j]), i ← i+1, j ← j-1

PROCEDURE rotateRight(A, n, k)
    k ← k MOD n
    reverse(A, 0, n-1)
    reverse(A, 0, k-1)
    reverse(A, k, n-1)

PROCEDURE rotateLeft(A, n, k)
    rotateRight(A, n, n - (k MOD n))
```
**Time:** O(n). **Space:** O(1).

## 10. Sort 0, 1, 2 (Dutch National Flag)
**Approach:** Three pointers: 0s go left, 2s go right, 1s stay in the middle.

```
PROCEDURE sort012(A, n)
    low ← 0, mid ← 0, high ← n-1
    WHILE mid ≤ high
        IF A[mid] = 0
            SWAP(A[low], A[mid]), low ← low+1, mid ← mid+1
        ELSE IF A[mid] = 1
            mid ← mid+1
        ELSE
            SWAP(A[mid], A[high]), high ← high-1
```
**Time:** O(n). **Space:** O(1).

## 11. Container With Most Water
**Approach:** Start at both ends and move the shorter wall inward, since it limits the area.

```
FUNCTION maxArea(H, n)
    l ← 0, r ← n-1, best ← 0
    WHILE l < r
        best ← MAX(best, MIN(H[l],H[r]) * (r-l))
        IF H[l] < H[r]: l ← l+1
        ELSE: r ← r-1
    RETURN best
```
**Time:** O(n). **Space:** O(1).

## 12. Trapping Rain Water
**Approach:** Two pointers with left max and right max. The smaller side decides the water on that bar.

```
FUNCTION trap(H, n)
    l ← 0, r ← n-1, lm ← 0, rm ← 0, water ← 0
    WHILE l < r
        IF H[l] < H[r]
            lm ← MAX(lm, H[l])
            water ← water + lm - H[l]
            l ← l+1
        ELSE
            rm ← MAX(rm, H[r])
            water ← water + rm - H[r]
            r ← r-1
    RETURN water
```
**Time:** O(n). **Space:** O(1).

## 13. Search and Count in Linked List
**Approach:** Walk the list once.

```
FUNCTION search(head, key)
    t ← head
    WHILE t ≠ NULL
        IF t.data = key: RETURN TRUE
        t ← t.next
    RETURN FALSE

FUNCTION count(head)
    c ← 0, t ← head
    WHILE t ≠ NULL: c ← c+1, t ← t.next
    RETURN c
```
**Time:** O(n). **Space:** O(1).

## 14. Merge Two Sorted Linked Lists
**Approach:** Use a dummy node and keep attaching the smaller head.

```
FUNCTION merge(a, b)
    dummy ← NEW Node(0), t ← dummy
    WHILE a ≠ NULL AND b ≠ NULL
        IF a.data ≤ b.data: t.next ← a, a ← a.next
        ELSE: t.next ← b, b ← b.next
        t ← t.next
    IF a ≠ NULL: t.next ← a
    ELSE: t.next ← b
    RETURN dummy.next
```
**Time:** O(n + m). **Space:** O(1).

## 15. Add Two Numbers
**Approach:** Digits are stored in reverse order (ones first). Add node by node with a carry.

```
FUNCTION addNumbers(a, b)
    dummy ← NEW Node(0), t ← dummy, carry ← 0
    WHILE a ≠ NULL OR b ≠ NULL OR carry > 0
        s ← carry
        IF a ≠ NULL: s ← s + a.data, a ← a.next
        IF b ≠ NULL: s ← s + b.data, b ← b.next
        carry ← s DIV 10
        t.next ← NEW Node(s MOD 10)
        t ← t.next
    RETURN dummy.next
```
**Time:** O(max(n, m)). **Space:** O(max(n, m)) for the result.

## 16. Rotate List (Right by k)
**Approach:** Make the list circular, then break it at the new tail.

```
FUNCTION rotate(head, k)
    IF head = NULL: RETURN NULL
    n ← 1, tail ← head
    WHILE tail.next ≠ NULL: tail ← tail.next, n ← n+1
    tail.next ← head
    t ← head
    FOR i ← 1 TO n - (k MOD n) - 1: t ← t.next
    head ← t.next
    t.next ← NULL
    RETURN head
```
**Time:** O(n). **Space:** O(1).

## 17. Remove Duplicates from Sorted List
**Approach:** Equal values are adjacent, so skip the next node if it matches.

```
FUNCTION removeDup(head)
    t ← head
    WHILE t ≠ NULL AND t.next ≠ NULL
        IF t.data = t.next.data: t.next ← t.next.next
        ELSE: t ← t.next
    RETURN head
```
**Time:** O(n). **Space:** O(1).

## 18. Lower Bound and Upper Bound
**Approach:** Lower bound: first index with value ≥ x. Upper bound: first index with value > x.

```
FUNCTION lowerBound(A, n, x)
    l ← 0, r ← n
    WHILE l < r
        m ← (l+r) DIV 2
        IF A[m] < x: l ← m+1
        ELSE: r ← m
    RETURN l

// upperBound: same code, but the condition is A[m] ≤ x
```
**Time:** O(log n). **Space:** O(1).

## 19. First Bad Version
**Approach:** All versions after the first bad one are bad, so binary search for that boundary.

```
FUNCTION firstBad(n)
    l ← 1, r ← n
    WHILE l < r
        m ← (l+r) DIV 2
        IF isBad(m): r ← m
        ELSE: l ← m+1
    RETURN l
```
**Time:** O(log n). **Space:** O(1).

## 20. Koko Eating Bananas
**Approach:** Binary search the speed from 1 to the biggest pile. Find the smallest speed that finishes within h hours.

```
FUNCTION minSpeed(P, h)
    l ← 1, r ← MAX(P)
    WHILE l < r
        k ← (l+r) DIV 2
        hours ← 0
        FOR each p IN P: hours ← hours + CEIL(p/k)
        IF hours ≤ h: r ← k
        ELSE: l ← k+1
    RETURN l
```
**Time:** O(n log M), M = biggest pile. **Space:** O(1).

## 21. Search in Rotated Sorted Array I and II
**Approach:** At every step one half is sorted; check if the target lies in it. II allows duplicates: shrink both ends when they can't tell you anything.

```
FUNCTION search(A, n, x)
    l ← 0, r ← n-1
    WHILE l ≤ r
        m ← (l+r) DIV 2
        IF A[m] = x: RETURN TRUE        // for I, return m
        IF A[l] = A[m] AND A[m] = A[r]  // only needed for II
            l ← l+1, r ← r-1
        ELSE IF A[l] ≤ A[m]             // left half sorted
            IF A[l] ≤ x < A[m]: r ← m-1
            ELSE: l ← m+1
        ELSE                            // right half sorted
            IF A[m] < x ≤ A[r]: l ← m+1
            ELSE: r ← m-1
    RETURN FALSE                        // for I, return -1
```
**Time:** O(log n); II is O(n) worst case. **Space:** O(1).

## 22. Aggressive Cows
**Approach:** Sort stalls, then binary search the minimum distance. Place cows greedily to test each distance.

```
FUNCTION canPlace(S, c, d)
    placed ← 1, last ← S[0]
    FOR i ← 1 TO n-1
        IF S[i] - last ≥ d: placed ← placed+1, last ← S[i]
    RETURN placed ≥ c

FUNCTION aggressiveCows(S, c)      // 2 ≤ c ≤ n
    SORT(S)
    l ← 0, r ← S[n-1] - S[0]
    WHILE l ≤ r
        m ← (l+r) DIV 2
        IF canPlace(S, c, m): ans ← m, l ← m+1
        ELSE: r ← m-1
    RETURN ans
```
**Time:** O(n log n + n log D), D = stall range. **Space:** O(1) besides sorting.

## 23. Stack using Array
**Approach:** Keep a top index; push and pop happen there.

```
PROCEDURE push(x)
    IF top = SIZE-1: PRINT "Overflow"
    ELSE: top ← top+1, S[top] ← x

FUNCTION pop()
    IF top = -1: PRINT "Underflow"
    ELSE: x ← S[top], top ← top-1, RETURN x

FUNCTION peek()
    IF top ≠ -1: RETURN S[top]
```
**Time:** O(1) per operation. **Space:** O(n).

## 24. Valid Parentheses
**Approach:** Push opening brackets; each closing bracket must match the top.

```
FUNCTION isValid(str)
    st ← empty stack
    FOR each ch IN str
        IF ch is opening: PUSH ch
        ELSE IF st empty OR POP does not match ch: RETURN FALSE
    RETURN st is empty
```
**Time:** O(n). **Space:** O(n).

## 25. Next Greater Element
**Approach:** Scan from the right, popping elements that are not greater.

```
FUNCTION nextGreater(A, n)
    st ← empty, res[n] ← all -1
    FOR i ← n-1 DOWN TO 0
        WHILE st not empty AND TOP ≤ A[i]: POP
        IF st not empty: res[i] ← TOP
        PUSH A[i]
    RETURN res
```
**Time:** O(n), each element is pushed and popped at most once. **Space:** O(n).

## 26. Previous Smaller Element (Smaller on Left)
**Approach:** Scan from the left, popping elements that are not smaller.

```
FUNCTION prevSmaller(A, n)
    st ← empty, res[n] ← all -1
    FOR i ← 0 TO n-1
        WHILE st not empty AND TOP ≥ A[i]: POP
        IF st not empty: res[i] ← TOP
        PUSH A[i]
    RETURN res
```
**Time:** O(n). **Space:** O(n).

## 27. Evaluate Postfix Expression
**Approach:** Push numbers; on an operator pop two, apply, push the result.

```
FUNCTION evaluate(tokens)
    st ← empty
    FOR each t IN tokens
        IF t is number: PUSH t
        ELSE
            b ← POP, a ← POP
            PUSH (a t b)
    RETURN POP
```
**Time:** O(n). **Space:** O(n).

## 28. Min Stack
**Approach:** Store each value along with the minimum so far.

```
PROCEDURE push(x)
    IF st empty: m ← x
    ELSE: m ← MIN(x, TOP.min)
    PUSH (x, m)

PROCEDURE pop():     POP
FUNCTION top():      RETURN TOP.value
FUNCTION getMin():   RETURN TOP.min
```
**Time:** O(1) per operation. **Space:** O(n).

## 29. Asteroid Collision
**Approach:** A collision happens only when the top moves right (+) and the new one moves left (-). Bigger size survives.

```
FUNCTION collide(A)
    st ← empty
    FOR each x IN A
        alive ← TRUE
        WHILE alive AND x < 0 AND st not empty AND TOP > 0
            IF TOP < -x: POP
            ELSE
                IF TOP = -x: POP
                alive ← FALSE
        IF alive: PUSH x
    RETURN st
```
**Time:** O(n). **Space:** O(n).

## 30. Stock Span
**Approach:** Span = days back (including today) with price ≤ today's. Keep a stack of indexes of greater prices.

```
FUNCTION span(P, n)
    st ← empty
    FOR i ← 0 TO n-1
        WHILE st not empty AND P[TOP] ≤ P[i]: POP
        IF st empty: S[i] ← i+1
        ELSE: S[i] ← i - TOP
        PUSH i
    RETURN S
```
**Time:** O(n). **Space:** O(n).

---

# PART 2: PYTHON

## Node class (write this before any linked list answer)
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
```

## 1. Middle of a Linked List
```python
def find_middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

## 2. Kadane's Algorithm
```python
def kadane(arr):
    current = best = arr[0]
    for x in arr[1:]:
        current = max(x, current + x)
        best = max(best, current)
    return best
```

## 3. Spiral Traversal
```python
def spiral(m):
    res = []
    top, bottom = 0, len(m) - 1
    left, right = 0, len(m[0]) - 1
    while top <= bottom and left <= right:
        for j in range(left, right + 1):
            res.append(m[top][j])
        top += 1
        for i in range(top, bottom + 1):
            res.append(m[i][right])
        right -= 1
        if top <= bottom:
            for j in range(right, left - 1, -1):
                res.append(m[bottom][j])
            bottom -= 1
        if left <= right:
            for i in range(bottom, top - 1, -1):
                res.append(m[i][left])
            left += 1
    return res
```
Space is O(1) extra, apart from the output list.

## 4. Linked List (Insert, Delete, Reverse)
```python
def insert(head, pos, value):
    node = Node(value)
    if pos == 1:
        node.next = head
        return node
    temp = head
    for _ in range(pos - 2):
        if temp is None:
            break
        temp = temp.next
    if temp is None:          # invalid position
        return head
    node.next = temp.next
    temp.next = node
    return head

def delete(head, pos):
    if head is None:
        return None
    if pos == 1:
        return head.next
    temp = head
    for _ in range(pos - 2):
        if temp.next is None:
            break
        temp = temp.next
    if temp.next is None:     # invalid position
        return head
    temp.next = temp.next.next
    return head

def reverse(head):
    prev, curr = None, head
    while curr:
        nxt = curr.next
        curr.next = prev
        prev = curr
        curr = nxt
    return prev
```

## 5. Max Product Subarray
```python
def max_product(a):
    hi = lo = best = a[0]
    for x in a[1:]:
        if x < 0:
            hi, lo = lo, hi
        hi = max(x, hi * x)
        lo = min(x, lo * x)
        best = max(best, hi)
    return best
```

## 6. Majority Element (Moore's Voting)
```python
def majority(a):
    count, cand = 0, None
    for x in a:
        if count == 0:
            cand = x
        count += 1 if x == cand else -1
    return cand if a.count(cand) > len(a) // 2 else -1
```

## 7. Two Sum
```python
def two_sum(a, target):
    seen = {}
    for i, x in enumerate(a):
        if target - x in seen:
            return [seen[target - x], i]
        seen[x] = i
    return []
```

## 8. Count Elements with Maximum Frequency
```python
def count_max_freq(a):
    freq = {}
    for x in a:
        freq[x] = freq.get(x, 0) + 1
    m = max(freq.values())
    return sum(f for f in freq.values() if f == m)
```

## 9. Rotate Array by k (Left/Right)
```python
def reverse_part(a, i, j):
    while i < j:
        a[i], a[j] = a[j], a[i]
        i += 1
        j -= 1

def rotate_right(a, k):
    n = len(a)
    k %= n
    reverse_part(a, 0, n - 1)
    reverse_part(a, 0, k - 1)
    reverse_part(a, k, n - 1)

def rotate_left(a, k):
    rotate_right(a, len(a) - k % len(a))
```

## 10. Sort 0, 1, 2 (Dutch National Flag)
```python
def sort012(a):
    low, mid, high = 0, 0, len(a) - 1
    while mid <= high:
        if a[mid] == 0:
            a[low], a[mid] = a[mid], a[low]
            low += 1
            mid += 1
        elif a[mid] == 1:
            mid += 1
        else:
            a[mid], a[high] = a[high], a[mid]
            high -= 1
```

## 11. Container With Most Water
```python
def max_area(h):
    l, r, best = 0, len(h) - 1, 0
    while l < r:
        best = max(best, min(h[l], h[r]) * (r - l))
        if h[l] < h[r]:
            l += 1
        else:
            r -= 1
    return best
```

## 12. Trapping Rain Water
```python
def trap(h):
    l, r = 0, len(h) - 1
    lm = rm = water = 0
    while l < r:
        if h[l] < h[r]:
            lm = max(lm, h[l])
            water += lm - h[l]
            l += 1
        else:
            rm = max(rm, h[r])
            water += rm - h[r]
            r -= 1
    return water
```

## 13. Search and Count in Linked List
```python
def search(head, key):
    while head:
        if head.data == key:
            return True
        head = head.next
    return False

def count(head):
    c = 0
    while head:
        c += 1
        head = head.next
    return c
```

## 14. Merge Two Sorted Linked Lists
```python
def merge(a, b):
    dummy = t = Node(0)
    while a and b:
        if a.data <= b.data:
            t.next, a = a, a.next
        else:
            t.next, b = b, b.next
        t = t.next
    t.next = a or b
    return dummy.next
```

## 15. Add Two Numbers
```python
def add_numbers(a, b):
    dummy = t = Node(0)
    carry = 0
    while a or b or carry:
        s = carry
        if a:
            s += a.data
            a = a.next
        if b:
            s += b.data
            b = b.next
        carry = s // 10
        t.next = Node(s % 10)
        t = t.next
    return dummy.next
```

## 16. Rotate List (Right by k)
```python
def rotate(head, k):
    if not head:
        return None
    n, tail = 1, head
    while tail.next:
        tail = tail.next
        n += 1
    tail.next = head
    t = head
    for _ in range(n - k % n - 1):
        t = t.next
    head = t.next
    t.next = None
    return head
```

## 17. Remove Duplicates from Sorted List
```python
def remove_dup(head):
    t = head
    while t and t.next:
        if t.data == t.next.data:
            t.next = t.next.next
        else:
            t = t.next
    return head
```

## 18. Lower Bound and Upper Bound
```python
def lower_bound(a, x):
    l, r = 0, len(a)
    while l < r:
        m = (l + r) // 2
        if a[m] < x:
            l = m + 1
        else:
            r = m
    return l

def upper_bound(a, x):
    l, r = 0, len(a)
    while l < r:
        m = (l + r) // 2
        if a[m] <= x:
            l = m + 1
        else:
            r = m
    return l
```

## 19. First Bad Version
```python
def first_bad(n, is_bad):
    l, r = 1, n
    while l < r:
        m = (l + r) // 2
        if is_bad(m):
            r = m
        else:
            l = m + 1
    return l
```

## 20. Koko Eating Bananas
```python
def min_speed(piles, h):
    l, r = 1, max(piles)
    while l < r:
        k = (l + r) // 2
        if sum((p + k - 1) // k for p in piles) <= h:
            r = k
        else:
            l = k + 1
    return l
```

## 21. Search in Rotated Sorted Array I and II
```python
def search_rotated(a, x):
    l, r = 0, len(a) - 1
    while l <= r:
        m = (l + r) // 2
        if a[m] == x:
            return True           # for I, return m
        if a[l] == a[m] == a[r]:  # only needed for II
            l += 1
            r -= 1
        elif a[l] <= a[m]:
            if a[l] <= x < a[m]:
                r = m - 1
            else:
                l = m + 1
        else:
            if a[m] < x <= a[r]:
                l = m + 1
            else:
                r = m - 1
    return False                  # for I, return -1
```

## 22. Aggressive Cows
```python
def can_place(s, c, d):
    placed, last = 1, s[0]
    for x in s[1:]:
        if x - last >= d:
            placed += 1
            last = x
    return placed >= c

def aggressive_cows(s, c):
    s.sort()
    l, r, ans = 0, s[-1] - s[0], 0
    while l <= r:
        m = (l + r) // 2
        if can_place(s, c, m):
            ans = m
            l = m + 1
        else:
            r = m - 1
    return ans
```

## 23. Stack using Array
```python
class Stack:
    def __init__(self, size):
        self.s = [None] * size
        self.top = -1

    def push(self, x):
        if self.top == len(self.s) - 1:
            print("Overflow")
            return
        self.top += 1
        self.s[self.top] = x

    def pop(self):
        if self.top == -1:
            print("Underflow")
            return None
        x = self.s[self.top]
        self.top -= 1
        return x

    def peek(self):
        return self.s[self.top] if self.top != -1 else None
```

## 24. Valid Parentheses
```python
def is_valid(s):
    pairs = {')': '(', ']': '[', '}': '{'}
    st = []
    for ch in s:
        if ch in pairs:
            if not st or st.pop() != pairs[ch]:
                return False
        else:
            st.append(ch)
    return not st
```

## 25. Next Greater Element
```python
def next_greater(a):
    st, res = [], [-1] * len(a)
    for i in range(len(a) - 1, -1, -1):
        while st and st[-1] <= a[i]:
            st.pop()
        if st:
            res[i] = st[-1]
        st.append(a[i])
    return res
```

## 26. Previous Smaller Element (Smaller on Left)
```python
def prev_smaller(a):
    st, res = [], []
    for x in a:
        while st and st[-1] >= x:
            st.pop()
        res.append(st[-1] if st else -1)
        st.append(x)
    return res
```

## 27. Evaluate Postfix Expression
```python
def evaluate(tokens):
    st = []
    for t in tokens:
        if t in ('+', '-', '*', '/'):
            b, a = st.pop(), st.pop()
            if t == '+': st.append(a + b)
            elif t == '-': st.append(a - b)
            elif t == '*': st.append(a * b)
            else: st.append(int(a / b))
        else:
            st.append(int(t))
    return st.pop()
```

## 28. Min Stack
```python
class MinStack:
    def __init__(self):
        self.st = []

    def push(self, x):
        m = min(x, self.st[-1][1]) if self.st else x
        self.st.append((x, m))

    def pop(self):
        self.st.pop()

    def top(self):
        return self.st[-1][0]

    def get_min(self):
        return self.st[-1][1]
```

## 29. Asteroid Collision
```python
def collide(a):
    st = []
    for x in a:
        alive = True
        while alive and x < 0 and st and st[-1] > 0:
            if st[-1] < -x:
                st.pop()
            else:
                if st[-1] == -x:
                    st.pop()
                alive = False
        if alive:
            st.append(x)
    return st
```

## 30. Stock Span
```python
def span(p):
    st, res = [], []
    for i, price in enumerate(p):
        while st and p[st[-1]] <= price:
            st.pop()
        res.append(i - st[-1] if st else i + 1)
        st.append(i)
    return res
```
