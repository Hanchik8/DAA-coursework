DAA Coursework - Recurrence Relations and Master Theorem

This repo has my solutions for the DAA coursework on recurrence relations and the Master Theorem.
Task 1 is about decreasing functions: T(n) = aT(n - b) + f(n).
Task 2 is about dividing functions: T(n) = aT(n / b) + f(n).

The Java files are in code/, and the hand-drawn recursion trees are in images/.
Everywhere below, log means log base 2, and basic operations (like println or checking if) take constant time O(1).


TASK 1: DECREASING FUNCTIONS

Master Theorem for decreasing functions

The general form is:

```
T(n) = aT(n - b) + f(n)
```

Here:
- a is the number of recursive calls (a > 0)
- b is how much n decreases by in each call (b > 0)
- f(n) is the work done outside the recursive calls (usually O(n^k) for k >= 0, or log n)

To know which case applies, we just look at a:

- Case 1 (a < 1): T(n) = O(f(n)) = O(n^k). The work shrinks fast, so the first call dominates.
- Case 2 (a = 1): T(n) = O(n * f(n)). For f(n) = n^k this gives O(n^(k + 1)), and for f(n) = log n it gives O(n log n). There is only one branch going down n/b levels, so we add up the work over all levels.
- Case 3 (a > 1): T(n) = O(n^k * a^(n/b)), or tightly Theta(a^(n/b)) when f(n) is constant or polynomial, because the number of calls grows exponentially with depth.


Function 1: T(n) = T(n - 1) + 1

```
void fun(int n) {
    if (n > 0) {
        System.out.println(n);
        fun(n - 1);
    }
}
```

a = 1, b = 1, f(n) = 1 (k = 0).

How the recurrence comes from the code:
If n > 0, it prints n once (constant work = 1) and makes one recursive call fun(n - 1), which takes T(n - 1). When n reaches 0, it stops in constant time T(0) = 1. So T(n) = T(n - 1) + 1.

Step-by-step solution:

```
T(n) = T(n - 1) + 1
     = T(n - 2) + 1 + 1 = T(n - 2) + 2
     = T(n - 3) + 3
     ...
     = T(n - k) + k

Stop at n - k = 0 -> k = n:
T(n) = T(0) + n = 1 + n = O(n)
```

Recursion depth: n (for example, n = 4 goes 4 -> 3 -> 2 -> 1 -> 0, which is 4 steps and 5 calls in total).

![Task 1 Function 1](images/IMG_20261127_211814.jpg)

Master Theorem case: a = 1, so Case 2 applies. With k = 0, T(n) = O(n^(0 + 1)) = O(n).

Final complexity: O(n), tight bound Theta(n).

Comparison: manual substitution gives 1 + n = O(n), which is the same result as Case 2 of the theorem.


Function 2: T(n) = T(n - 1) + n

```
void fun(int n) {
    if (n > 0) {
        for (int i = 0; i < n; i++) {
            System.out.println(n);
        }
        fun(n - 1);
    }
}
```

a = 1, b = 1, f(n) = n (k = 1).

How the recurrence comes from the code:
When n > 0, the for loop runs n times and prints n each time (work = n). After the loop finishes, it makes one recursive call fun(n - 1). Base case is T(0) = 1. Together this gives T(n) = T(n - 1) + n.

Step-by-step solution:

```
T(n) = T(n - 1) + n
     = T(n - 2) + (n - 1) + n
     = T(n - 3) + (n - 2) + (n - 1) + n
     ...
     = T(0) + 1 + 2 + ... + (n - 1) + n
     = 1 + n(n + 1) / 2
     = 1 + (n^2 + n) / 2
```

Recursion depth: n.

![Task 1 Function 2](images/IMG_20261127_211847.jpg)

Master Theorem case: a = 1, so Case 2 applies. Since f(n) = n (k = 1), T(n) = O(n^(1 + 1)) = O(n^2).

Final complexity: O(n^2), tight bound Theta(n^2).

Comparison: both manual substitution (1 + n(n + 1)/2) and Case 2 give O(n^2).


Function 3: T(n) = T(n - 1) + log n

```
void fun(int n) {
    if (n > 0) {
        for (int i = 1; i < n; i = i * 2) {
            System.out.println(n);
        }
        fun(n - 1);
    }
}
```

a = 1, b = 1, f(n) = log n.

How the recurrence comes from the code:
In the loop, i starts at 1 and doubles each time (1, 2, 4, 8, ...) while i < n, so the loop takes log n steps. After that, the function still calls fun(n - 1), reducing n by 1. With T(0) = 1, we get T(n) = T(n - 1) + log n.

Step-by-step solution:

```
T(n) = T(n - 1) + log n
     = T(n - 2) + log(n - 1) + log n
     ...
     = T(0) + log 1 + log 2 + ... + log n
     = 1 + log(1 * 2 * ... * n)
     = 1 + log(n!)
```

Bounding log(n!):
- Upper bound: each of the n terms is <= log n, so log(n!) <= n log n.
- Lower bound: the top n/2 terms are each >= log(n/2), so log(n!) >= (n/2) log(n/2) = Omega(n log n).
So log(n!) = Theta(n log n).

Recursion depth: n.

![Task 1 Function 3](images/IMG_20261127_211923.jpg)

Master Theorem case: a = 1, so Case 2 applies. Multiplying n levels by f(n) = log n gives O(n * f(n)) = O(n log n).

Final complexity: O(n log n), tight bound Theta(n log n).

Comparison: manual substitution gave 1 + log(n!) = O(n log n), matching Case 2.


Function 4: T(n) = 2T(n - 1) + 1

```
void fun(int n) {
    if (n > 0) {
        System.out.println(n);
        fun(n - 1);
        fun(n - 1);
    }
}
```

a = 2, b = 1, f(n) = 1 (k = 0).

How the recurrence comes from the code:
When n > 0, it prints n once (work = 1) and calls fun(n - 1) twice (2T(n - 1)). When n <= 0, it returns in constant time T(0) = 1. So T(n) = 2T(n - 1) + 1.

Step-by-step solution:

```
T(n) = 2T(n - 1) + 1
     = 2(2T(n - 2) + 1) + 1   = 2^2 T(n - 2) + 2 + 1
     = 2^3 T(n - 3) + 4 + 2 + 1
     ...
     = 2^k T(n - k) + (2^(k - 1) + ... + 2 + 1)
     = 2^k T(n - k) + (2^k - 1)

Stop at n - k = 0 -> k = n:
T(n) = 2^n * T(0) + 2^n - 1
     = 2^n + 2^n - 1
     = 2^(n + 1) - 1
```

Recursion depth: n. Each path from root to leaf has length n, and the number of calls doubles at every level (1, 2, 4, ..., 2^n).

![Task 1 Function 4](images/IMG_20261127_212008.jpg)

Master Theorem case: a = 2 > 1, so Case 3 applies. With b = 1 and k = 0, T(n) = O(n^0 * 2^(n/1)) = O(2^n).

Final complexity: O(2^n), tight bound Theta(2^n).

Comparison: manual substitution gives 2^(n + 1) - 1 = O(2^n), which matches Case 3.


Comparison of the four decreasing functions

```
Function 1: T(n) = T(n - 1) + 1      | a=1, b=1, f(n)=1     | depth=n | Case 2 | O(n)
Function 2: T(n) = T(n - 1) + n      | a=1, b=1, f(n)=n     | depth=n | Case 2 | O(n^2)
Function 3: T(n) = T(n - 1) + log n  | a=1, b=1, f(n)=log n | depth=n | Case 2 | O(n log n)
Function 4: T(n) = 2T(n - 1) + 1     | a=2, b=1, f(n)=1     | depth=n | Case 3 | O(2^n)
```

All four functions have the same depth n because n goes down by 1 each step. From fastest to slowest for large n: Function 1 (O(n)), Function 3 (O(n log n)), Function 2 (O(n^2)), and Function 4 (O(2^n)). Heavier loops make the polynomial time larger, while adding a second recursive call makes it exponential.


TASK 2: DIVIDING FUNCTIONS

Master Theorem for dividing functions

The general form is:

```
T(n) = aT(n / b) + f(n)
```

Here:
- a is the number of recursive subproblems (a >= 1)
- b is the factor by which n is divided (b > 1)
- f(n) is the work done outside the recursive calls

To decide which case applies, compute n^(log_b a) and compare it with f(n):

- Case 1: if f(n) = O(n^(log_b a - eps)) for some eps > 0 (f(n) grows polynomially slower), then T(n) = Theta(n^(log_b a)). Leaves dominate.
- Case 2: if f(n) = Theta(n^(log_b a)) (same growth rate), then T(n) = Theta(n^(log_b a) * log n). All levels do roughly equal work.
- Case 3: if f(n) = Omega(n^(log_b a + eps)) for some eps > 0 (f(n) grows polynomially faster) and a * f(n/b) <= c * f(n) for some c < 1 and large n, then T(n) = Theta(f(n)). Root dominates.

For the recursion trees below, I assume n = 2^k so n divides evenly down to 1. For other integers, Java integer division gives height floor(log2(n)), which does not change the Big-O result.


Function 1: T(n) = T(n / 2) + 1

```
void fun(int n) {
    if (n > 1) {
        System.out.println(n);
        fun(n / 2);
    }
}
```

a = 1, b = 2, f(n) = 1.

How the recurrence comes from the code:
If n > 1, it prints n once (work = 1) and calls fun(n / 2) once (T(n / 2)). When n <= 1, it stops in constant time T(1) = 1. So T(n) = T(n / 2) + 1.

![Task 2 Function 1](images/IMG_20261127_212102.jpg)

Levels (calls, input size, work):

```
Level 0:          1 call,  size n,       work = 1
Level 1:          1 call,  size n / 2,   work = 1
Level 2:          1 call,  size n / 4,   work = 1
Level i:          1 call,  size n / 2^i, work = 1
Level k=log2(n):  1 call,  size 1,       work = 1 (base case)
```

Height of tree: stops when n / 2^k = 1 -> 2^k = n -> k = log2(n). (For n = 8: 8 -> 4 -> 2 -> 1, height 3.)

Total work:

```
T(n) = 1 + 1 + ... + 1 (log2(n) times) + T(1)
     = log2(n) + 1
```

Master Theorem:
n^(log_b a) = n^(log_2 1) = n^0 = 1.
Since f(n) = 1 = Theta(1), Case 2 applies: T(n) = Theta(n^0 * log n) = Theta(log n).

Final complexity: O(log n), tight bound Theta(log n).

Comparison: recursion tree gives log2(n) + 1 = O(log n), which matches Case 2.


Function 2: T(n) = T(n / 2) + n

```
void fun(int n) {
    if (n > 1) {
        for (int i = 0; i < n; i++) {
            System.out.println(n);
        }
        fun(n / 2);
    }
}
```

a = 1, b = 2, f(n) = n.

How the recurrence comes from the code:
When n > 1, the loop prints n times (work = n), and then it calls fun(n / 2) once. Base case is T(1) = 1. So T(n) = T(n / 2) + n.

![Task 2 Function 2](images/IMG_20261127_212139.jpg)

Levels (calls, input size, work):

```
Level 0:          1 call,  size n,       work = n
Level 1:          1 call,  size n / 2,   work = n / 2
Level 2:          1 call,  size n / 4,   work = n / 4
Level i:          1 call,  size n / 2^i, work = n / 2^i
Level k=log2(n):  1 call,  size 1,       work = 1 (base case)
```

Height of tree: k = log2(n).

Total work (geometric sum):

```
T(n) = n + n/2 + n/4 + ... + 2 + 1
     = n * (1 + 1/2 + 1/4 + ... + 1/n)
     = n * (2 - 1/n)
     = 2n - 1
```

Master Theorem:
n^(log_b a) = n^(log_2 1) = n^0 = 1.
Here f(n) = n = Omega(n^(0 + 1)) with eps = 1, so f(n) is polynomially larger than 1.
Regularity check: a * f(n/b) = 1 * (n/2) = (1/2) * n <= c * n holds for c = 1/2 < 1.
So Case 3 applies: T(n) = Theta(f(n)) = Theta(n).

Final complexity: O(n), tight bound Theta(n).

Comparison: the geometric series from the tree sums to 2n - 1 = O(n), matching Case 3.


Function 3: T(n) = 2T(n / 2) + n

```
void fun(int n) {
    if (n > 1) {
        for (int i = 0; i < n; i++) {
            System.out.println(n);
        }
        fun(n / 2);
        fun(n / 2);
    }
}
```

a = 2, b = 2, f(n) = n.

How the recurrence comes from the code:
When n > 1, the loop prints n times (work = n), and then it makes two recursive calls fun(n / 2), giving 2T(n / 2). Base case is T(1) = 1. So T(n) = 2T(n / 2) + n.

![Task 2 Function 3](images/IMG_20261127_212218.jpg)

Levels (calls, input size, work):

```
Level 0:          1 call,    size n,       work = 1 * n = n
Level 1:          2 calls,   size n / 2,   work = 2 * (n/2) = n
Level 2:          4 calls,   size n / 4,   work = 4 * (n/4) = n
Level i:          2^i calls, size n / 2^i, work = 2^i * (n / 2^i) = n
Level k=log2(n):  n calls,   size 1,       work = n * 1 = n (base calls)
```

Height of tree: k = log2(n).

Total work:
Each of the log2(n) non-base levels does work n, and the n base calls at the bottom add another n:

```
T(n) = n + n + ... + n (log2(n) times) + n
     = n * log2(n) + n
```

Master Theorem:
n^(log_b a) = n^(log_2 2) = n^1 = n.
Since f(n) = n = Theta(n), Case 2 applies: T(n) = Theta(n log n).

Final complexity: O(n log n), tight bound Theta(n log n).

Comparison: the recursion tree gives n log2(n) + n = O(n log n), matching Case 2.


Comparison of the three dividing functions

```
Function 1: T(n) = T(n/2) + 1   | a=1, b=2, f(n)=1 | height=log2(n) | Case 2 | O(log n)
Function 2: T(n) = T(n/2) + n   | a=1, b=2, f(n)=n | height=log2(n) | Case 3 | O(n)
Function 3: T(n) = 2T(n/2) + n  | a=2, b=2, f(n)=n | height=log2(n) | Case 2 | O(n log n)
```

All three have height log2(n). Comparing Task 1 and Task 2: 2T(n - 1) + 1 is O(2^n), while 2T(n/2) + n is only O(n log n) even though both make two calls, because dividing by 2 reaches the base case in log2(n) steps instead of n.


Running the code

Files in code/:
- DecreasingFunctions.java (Task 1 functions fun1 - fun4)
- DividingFunctions.java (Task 2 functions fun1 - fun3)
- Main.java (runs all 7 functions on small inputs)

```
javac -d build code/*.java
java -cp build Main
```


References

- Coursework sheet: Recurrence Relations and Master Theorem (DAA)
- Cormen, Leiserson, Rivest, Stein - Introduction to Algorithms (CLRS), Chapter 4
- Abdul Bari - Algorithms lectures (Recurrence Relations and Master Theorem for decreasing and dividing functions)
- MIT OCW 6.006, Recitation 3 notes: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/1869dbf640ded6b31f1bd369d2001ef5_MIT6_006S20_r03.pdf
- Cornell CS 3110, Using the Substitution and Master Methods: https://www.cs.cornell.edu/courses/cs3110/2009sp/recitations/rec20.html
