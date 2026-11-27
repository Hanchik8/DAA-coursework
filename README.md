DAA Coursework - Recurrence Relations and Master Theorem

This repository has my solutions for the DAA coursework on recurrence relations and the Master Theorem. Task 1 covers four decreasing functions of the form T(n) = aT(n - b) + f(n), and Task 2 covers three dividing functions of the form T(n) = aT(n / b) + f(n).

The Java implementations are in the code folder, and the hand-drawn recursion tree photos are in the images folder. Throughout the explanations below, log means log base 2, and single basic operations like println or checking an if condition take constant time O(1).


Task 1: Decreasing Functions

Master Theorem for decreasing functions

A decreasing recurrence has the form T(n) = aT(n - b) + f(n), where a > 0 is the number of recursive calls made in each step, b > 0 is the constant amount subtracted from n in each recursive call, and f(n) is the work done outside the recursive calls (usually O(n^k) for k >= 0, or log n).

To see which case applies, we check the value of a:

Case 1 (a < 1): T(n) = O(f(n)) = O(n^k). The work shrinks quickly, so the first call dominates.

Case 2 (a = 1): T(n) = O(n f(n)). For f(n) = n^k this gives O(n^(k + 1)), and for f(n) = log n it gives O(n log n). Since a = 1, there is just a single chain of about n / b calls, so we add the work across all of them.

Case 3 (a > 1): T(n) = O(n^k a^(n / b)), and tightly Theta(a^(n / b)) when f(n) is constant or polynomial. Because each call spawns more than one recursive call, the number of calls grows exponentially with the depth.


Function 1: T(n) = T(n - 1) + 1

a = 1, b = 1, f(n) = 1 (so k = 0).

Derivation from code: when n > 0, the function prints n once, which is constant work 1, and makes one recursive call with n - 1, which takes T(n - 1). When n <= 0, it stops immediately in constant time T(0) = 1. Together this gives T(n) = T(n - 1) + 1.

Step-by-step solution:  
T(n) = T(n - 1) + 1  
T(n) = T(n - 2) + 1 + 1 = T(n - 2) + 2  
T(n) = T(n - 3) + 3  
...  
T(n) = T(n - k) + k

The recursion stops when n - k = 0, so k = n. Substituting k = n gives T(n) = T(0) + n = 1 + n = O(n).

Recursion depth: n. For example, n = 4 goes 4 -> 3 -> 2 -> 1 -> 0, which is 4 recursive steps and 5 calls in total.

![Task 1 Function 1](images/IMG_20261127_211814.jpg)

Master Theorem case: a = 1, so Case 2 applies. With k = 0, T(n) = O(n^(0 + 1)) = O(n).

Final complexity: O(n), tight bound Theta(n).

Comparison: manual substitution gives 1 + n = O(n), which matches Case 2 of the theorem.


Function 2: T(n) = T(n - 1) + n

a = 1, b = 1, f(n) = n (so k = 1).

Derivation from code: when n > 0, the for loop runs from i = 0 up to n - 1 and prints n on every iteration, which takes n work. After the loop finishes, it makes one recursive call with n - 1. With base case T(0) = 1, this gives T(n) = T(n - 1) + n.

Step-by-step solution:  
T(n) = T(n - 1) + n  
T(n) = T(n - 2) + (n - 1) + n  
T(n) = T(n - 3) + (n - 2) + (n - 1) + n  
...  
T(n) = T(0) + 1 + 2 + ... + (n - 1) + n  
T(n) = 1 + n(n + 1) / 2 = 1 + (n^2 + n) / 2

Recursion depth: n.

![Task 1 Function 2](images/IMG_20261127_211847.jpg)

Master Theorem case: a = 1, so Case 2 applies. With f(n) = n (k = 1), T(n) = O(n^(1 + 1)) = O(n^2).

Final complexity: O(n^2), tight bound Theta(n^2).

Comparison: manual substitution gives 1 + n(n + 1) / 2 = O(n^2), which matches Case 2.


Function 3: T(n) = T(n - 1) + log n

a = 1, b = 1, f(n) = log n.

Derivation from code: when n > 0, the for loop starts at i = 1 and doubles i each step (1, 2, 4, 8, ...) while i < n, so the loop runs about log n times. After the loop, the function still calls itself with n - 1. With base case T(0) = 1, this gives T(n) = T(n - 1) + log n.

Step-by-step solution:  
T(n) = T(n - 1) + log n  
T(n) = T(n - 2) + log(n - 1) + log n  
...  
T(n) = T(0) + log 1 + log 2 + ... + log n  
T(n) = 1 + log(1 x 2 x ... x n) = 1 + log(n!)

To simplify log(n!): there are n terms and each is at most log n, so log(n!) <= n log n. On the other hand, the largest n / 2 terms are each at least log(n / 2), so log(n!) >= (n / 2) log(n / 2) = Omega(n log n). That means log(n!) = Theta(n log n).

Recursion depth: n.

![Task 1 Function 3](images/IMG_20261127_211923.jpg)

Master Theorem case: a = 1, so Case 2 applies. Multiplying n levels by f(n) = log n gives O(n f(n)) = O(n log n).

Final complexity: O(n log n), tight bound Theta(n log n).

Comparison: manual substitution gives 1 + log(n!) = O(n log n), matching Case 2.


Function 4: T(n) = 2T(n - 1) + 1

a = 2, b = 1, f(n) = 1 (so k = 0).

Derivation from code: when n > 0, the function prints n once (work 1) and makes two recursive calls with n - 1, giving 2T(n - 1). When n <= 0, it stops in constant time T(0) = 1. Together this gives T(n) = 2T(n - 1) + 1.

Step-by-step solution:  
T(n) = 2T(n - 1) + 1  
T(n) = 2(2T(n - 2) + 1) + 1 = 2^2 T(n - 2) + 2 + 1  
T(n) = 2^3 T(n - 3) + 4 + 2 + 1  
...  
T(n) = 2^k T(n - k) + (2^(k - 1) + ... + 2 + 1) = 2^k T(n - k) + (2^k - 1)

Stopping at n - k = 0 gives k = n, so T(n) = 2^n T(0) + 2^n - 1 = 2^n + 2^n - 1 = 2^(n + 1) - 1.

Recursion depth: n. Every root-to-leaf path has length n, and the number of calls doubles at every level (1, 2, 4, ..., 2^n).

![Task 1 Function 4](images/IMG_20261127_212008.jpg)

Master Theorem case: a = 2 > 1, so Case 3 applies. With b = 1 and k = 0, T(n) = O(n^0 2^(n / 1)) = O(2^n).

Final complexity: O(2^n), tight bound Theta(2^n).

Comparison: manual substitution gives 2^(n + 1) - 1 = O(2^n), matching Case 3.


Comparison of the four decreasing functions

Function 1: T(n) = T(n - 1) + 1, a = 1, b = 1, f(n) = 1, depth n, Case 2, O(n).  
Function 2: T(n) = T(n - 1) + n, a = 1, b = 1, f(n) = n, depth n, Case 2, O(n^2).  
Function 3: T(n) = T(n - 1) + log n, a = 1, b = 1, f(n) = log n, depth n, Case 2, O(n log n).  
Function 4: T(n) = 2T(n - 1) + 1, a = 2, b = 1, f(n) = 1, depth n, Case 3, O(2^n).

All four functions have the same depth n because n decreases by 1 at every step. For large n, from fastest to slowest they order as Function 1 (O(n)), Function 3 (O(n log n)), Function 2 (O(n^2)), and Function 4 (O(2^n)). Making the loop heavier raises the polynomial growth, while adding a second recursive call turns the complexity exponential.


Task 2: Dividing Functions

Master Theorem for dividing functions

A dividing recurrence has the form T(n) = aT(n / b) + f(n), where a >= 1 is the number of recursive subproblems, b > 1 is the factor by which n is divided, and f(n) is the work done outside the recursive calls.

To decide which case applies, we compute n^(log base b of a) and compare its growth rate with f(n):

Case 1: if f(n) = O(n^(log base b of a - eps)) for some eps > 0 (meaning f(n) grows polynomially slower), then T(n) = Theta(n^(log base b of a)). Most of the work is at the leaves.

Case 2: if f(n) = Theta(n^(log base b of a)) (same growth rate), then T(n) = Theta(n^(log base b of a) log n). Every level does roughly the same amount of work.

Case 3: if f(n) = Omega(n^(log base b of a + eps)) for some eps > 0 (meaning f(n) grows polynomially faster) and the regularity condition a f(n / b) <= c f(n) holds for some c < 1 and large n, then T(n) = Theta(f(n)). Most of the work is near the root.

For the recursion tree steps below, I assume n = 2^k so n divides evenly down to 1. For other integers, Java integer division gives height floor(log2(n)), which does not change the final asymptotic bounds.


Function 1: T(n) = T(n / 2) + 1

a = 1, b = 2, f(n) = 1.

Derivation from code: when n > 1, the function prints n once (work 1) and makes one recursive call with n / 2, taking T(n / 2). When n <= 1, it stops in constant time T(1) = 1. So T(n) = T(n / 2) + 1.

![Task 2 Function 1](images/IMG_20261127_212102.jpg)

Level breakdown (calls, input size, work):  
Level 0: 1 call, size n, work 1  
Level 1: 1 call, size n / 2, work 1  
Level 2: 1 call, size n / 4, work 1  
Level i: 1 call, size n / 2^i, work 1  
Level k = log2(n): 1 call, size 1, work 1 (base case)

Height of the recursion tree: recursion stops when n / 2^k = 1, so 2^k = n and k = log2(n). For example, n = 8 goes 8 -> 4 -> 2 -> 1, which is height 3.

Total work: there are log2(n) non-base levels doing 1 unit of work each, plus the base call:  
T(n) = 1 + 1 + ... + 1 (log2(n) times) + T(1) = log2(n) + 1

Master Theorem: n^(log base 2 of 1) = n^0 = 1. Since f(n) = 1 = Theta(1), Case 2 applies and gives T(n) = Theta(n^0 log n) = Theta(log n).

Final complexity: O(log n), tight bound Theta(log n).

Comparison: the recursion tree gives log2(n) + 1 = O(log n), which matches Case 2.


Function 2: T(n) = T(n / 2) + n

a = 1, b = 2, f(n) = n.

Derivation from code: when n > 1, the for loop runs n times and prints n each time (work n), and then the function makes one recursive call with n / 2. With base case T(1) = 1, we get T(n) = T(n / 2) + n.

![Task 2 Function 2](images/IMG_20261127_212139.jpg)

Level breakdown (calls, input size, work):  
Level 0: 1 call, size n, work n  
Level 1: 1 call, size n / 2, work n / 2  
Level 2: 1 call, size n / 4, work n / 4  
Level i: 1 call, size n / 2^i, work n / 2^i  
Level k = log2(n): 1 call, size 1, work 1 (base case)

Height of the recursion tree: k = log2(n).

Total work (geometric series):  
T(n) = n + n / 2 + n / 4 + ... + 2 + 1  
T(n) = n (1 + 1 / 2 + 1 / 4 + ... + 1 / n)  
T(n) = n (2 - 1 / n) = 2n - 1

Master Theorem: n^(log base 2 of 1) = n^0 = 1. Here f(n) = n = Omega(n^(0 + 1)) with eps = 1, so f(n) is polynomially larger than 1. Checking regularity: a f(n / b) = 1 (n / 2) = (1 / 2) n <= c n holds with c = 1 / 2 < 1. So Case 3 applies and gives T(n) = Theta(f(n)) = Theta(n).

Final complexity: O(n), tight bound Theta(n).

Comparison: the geometric series from the tree sums to 2n - 1 = O(n), matching Case 3.


Function 3: T(n) = 2T(n / 2) + n

a = 2, b = 2, f(n) = n.

Derivation from code: when n > 1, the for loop prints n times (work n), and then the function calls itself twice with n / 2, giving 2T(n / 2). With base case T(1) = 1, we get T(n) = 2T(n / 2) + n.

![Task 2 Function 3](images/IMG_20261127_212218.jpg)

Level breakdown (calls, input size, work):  
Level 0: 1 call, size n, work 1 x n = n  
Level 1: 2 calls, size n / 2, work 2 x (n / 2) = n  
Level 2: 4 calls, size n / 4, work 4 x (n / 4) = n  
Level i: 2^i calls, size n / 2^i, work 2^i x (n / 2^i) = n  
Level k = log2(n): n calls, size 1, work n x 1 = n (base calls)

Height of the recursion tree: k = log2(n).

Total work: each of the log2(n) non-base levels does work n, and the n base calls at the bottom add another n:  
T(n) = n + n + ... + n (log2(n) times) + n = n log2(n) + n

Master Theorem: n^(log base 2 of 2) = n^1 = n. Since f(n) = n = Theta(n), Case 2 applies and gives T(n) = Theta(n log n).

Final complexity: O(n log n), tight bound Theta(n log n).

Comparison: the recursion tree gives n log2(n) + n = O(n log n), matching Case 2.


Comparison of the three dividing functions

Function 1: T(n) = T(n / 2) + 1, a = 1, b = 2, f(n) = 1, height log2(n), Case 2, O(log n).  
Function 2: T(n) = T(n / 2) + n, a = 1, b = 2, f(n) = n, height log2(n), Case 3, O(n).  
Function 3: T(n) = 2T(n / 2) + n, a = 2, b = 2, f(n) = n, height log2(n), Case 2, O(n log n).

All three have height log2(n). Comparing Task 1 and Task 2 shows how big a difference dividing makes: 2T(n - 1) + 1 takes O(2^n), while 2T(n / 2) + n also makes two calls (and runs a linear loop) but only takes O(n log n) because halving reaches the base case in log2(n) steps instead of n.


Running the code

The Java files are in the code folder: DecreasingFunctions.java has fun1 to fun4 from Task 1, DividingFunctions.java has fun1 to fun3 from Task 2, and Main.java runs all seven on small sample inputs.

To compile and run from the project root:  
javac -d build code/*.java  
java -cp build Main


References

Coursework instructions: Recurrence Relations and Master Theorem (Design and Analysis of Algorithms)

Cormen, Leiserson, Rivest, Stein - Introduction to Algorithms (CLRS), Chapter 4

Abdul Bari - Algorithms lectures on Recurrence Relations and Master Theorem for decreasing and dividing functions

MIT OpenCourseWare 6.006, Recitation 3 notes: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/1869dbf640ded6b31f1bd369d2001ef5_MIT6_006S20_r03.pdf

Cornell CS 3110, Using the Substitution and Master Methods: https://www.cs.cornell.edu/courses/cs3110/2009sp/recitations/rec20.html
