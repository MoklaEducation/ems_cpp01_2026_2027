# Standalone Recursion Programming Problems

A collection of 7 self-contained recursion problems designed to be solved using only **1 or 2 simple console inputs** (integers) and **no loops** (`for`, `while`).

---

## 1. Largest Prime Number Below $x$
**Description:**  
Given an integer $x$ ($x > 2$), write a recursive function to find the largest prime number strictly less than $x$. *(Tip: Use a helper recursive function `isPrime(n, divisor)` alongside your main recursive search function).*

**Examples:**
* **Input:** `10` $\rightarrow$ **Output:** `7`
* **Input:** `20` $\rightarrow$ **Output:** `19`
* **Input:** `3` $\rightarrow$ **Output:** `2`
* **Input:** `50` $\rightarrow$ **Output:** `47`

---

## 2. Collatz Conjecture Steps
**Description:**  
Given a positive integer $n$, repeatedly apply the following rules until $n$ reaches $1$, and return the total number of steps taken:
* If $n$ is even, divide it by $2$ ($n / 2$).
* If $n$ is odd, multiply it by $3$ and add $1$ ($3n + 1$).

**Examples:**
* **Input:** `1` $\rightarrow$ **Output:** `0` *(Already at 1)*
* **Input:** `6` $\rightarrow$ **Output:** `8` *(Sequence: 6 $\rightarrow$ 3 $\rightarrow$ 10 $\rightarrow$ 5 $\rightarrow$ 16 $\rightarrow$ 8 $\rightarrow$ 4 $\rightarrow$ 2 $\rightarrow$ 1)*
* **Input:** `19` $\rightarrow$ **Output:** `20`
* **Input:** `27` $\rightarrow$ **Output:** `111`

---

## 3. Integer Partitions (Ways to Sum to $n$)
**Description:**  
Given a positive integer $n$, return the total number of unique ways you can write $n$ as a sum of positive integers. The order of addends does not matter (`2 + 1` is the same as `1 + 2`).

**Examples:**
* **Input:** `3` $\rightarrow$ **Output:** `3` *(Ways: `3`, `2+1`, `1+1+1`)*
* **Input:** `4` $\rightarrow$ **Output:** `5` *(Ways: `4`, `3+1`, `2+2`, `2+1+1`, `1+1+1+1`)*
* **Input:** `5` $\rightarrow$ **Output:** `7`
* **Input:** `6` $\rightarrow$ **Output:** `11`

---

## 4. Digital Root (Repeated Sum of Digits)
**Description:**  
Given a non-negative integer $n$, recursively sum all of its digits. If the resulting sum has more than one digit, continue summing the digits recursively until a single-digit number is produced.

**Examples:**
* **Input:** `7` $\rightarrow$ **Output:** `7`
* **Input:** `942` $\rightarrow$ **Output:** `6` *($9 + 4 + 2 = 15 \rightarrow 1 + 5 = 6$)*
* **Input:** `132189` $\rightarrow$ **Output:** `6` *($1+3+2+1+8+9 = 24 \rightarrow 2 + 4 = 6$)*
* **Input:** `493193` $\rightarrow$ **Output:** `2` *($4+9+3+1+9+3 = 29 \rightarrow 2 + 9 = 11 \rightarrow 1 + 1 = 2$)*

---

## 5. Base Conversion (Decimal to Base $b$)
**Description:**  
Given a non-negative base-10 integer $n$ and a target base $b$ (where $2 \le b \le 9$), recursively convert $n$ into its base-$b$ representation.

**Examples:**
* **Input:** `13, 2` $\rightarrow$ **Output:** `1101` *(13 in binary)*
* **Input:** `45, 8` $\rightarrow$ **Output:** `55` *(45 in octal)*
* **Input:** `100, 5` $\rightarrow$ **Output:** `400` *(100 in base-5)*
* **Input:** `19, 3` $\rightarrow$ **Output:** `201` *(19 in ternary)*

---

## 6. Strictly Increasing Digit Numbers
**Description:**  
Given an integer $k$ representing the number of digits ($1 \le k \le 9$), recursively count how many $k$-digit positive integers have digits that are strictly increasing from left to right.

**Examples:**
* **Input:** `1` $\rightarrow$ **Output:** `9` *(1, 2, 3, 4, 5, 6, 7, 8, 9)*
* **Input:** `2` $\rightarrow$ **Output:** `36` *(12, 13... 19, 23... 89)*
* **Input:** `8` $\rightarrow$ **Output:** `9` *(12345678, 12345679, ..., 23456789)*
* **Input:** `9` $\rightarrow$ **Output:** `1` *(123456789)*

---

## 7. Josephus Survivor
**Description:**  
$n$ people stand in a circle numbered $1$ to $n$. Starting from person $1$, every $k$-th person is eliminated until only one person remains. Recursively find and return the starting position ($1$-indexed) of the last survivor.

**Examples:**
* **Input:** `5, 2` $\rightarrow$ **Output:** `3` *(Elimination order: 2, 4, 1, 5 $\rightarrow$ 3 survives)*
* **Input:** `7, 3` $\rightarrow$ **Output:** `4` *(Elimination order: 3, 6, 2, 7, 5, 1 $\rightarrow$ 4 survives)*
* **Input:** `6, 1` $\rightarrow$ **Output:** `6` *(Everyone is eliminated in order 1 through 5)*
* **Input:** `10, 4` $\rightarrow$ **Output:** `5`
