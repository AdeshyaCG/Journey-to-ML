# Practice Set 1: Python + NumPy (Medium to Challenging)

**Topics covered:** list/dict comprehensions, functions, `lambda`, `map`/`filter`, `try/except`, NumPy arrays, boolean masks, `axis`, reshaping, slicing
**Where to run:** Google Colab
**Rules:** Try every question yourself first. Compare your output with the expected output. Use `help()` or `?` when you meet a new function.

---

## Level 1: Medium (Q1-Q5)

### Q1. Count the vowel-starting words
```python
words = ["apple", "banana", "orange", "kiwi", "umbrella", "mango"]
```
Use a list comprehension to count how many words start with a vowel (a, e, i, o, u).
**Expected:** `3`

### Q2. Pass and bonus
```python
marks = {"Ravi": 80, "Mina": 92, "Jay": 67, "Sita": 75}
```
Use a dictionary comprehension to build a new dictionary containing only students with marks of 70 or more, with 5 bonus marks added.
**Expected:** `{'Ravi': 85, 'Mina': 97, 'Sita': 80}`

### Q3. Primes up to 30
Write a function `is_prime(n)`. Then use a list comprehension to get all primes from 1 to 30.
**Expected:** `[2, 3, 5, 7, 11, 13, 17, 19, 23, 29]`

### Q4. Word frequency
```python
text = "the cat and the dog and the bird"
```
Count how many times each word appears and store it in a dictionary.
**Expected:** `{'the': 3, 'cat': 1, 'and': 2, 'dog': 1, 'bird': 1}`

### Q5. Celsius to Fahrenheit
Use `map` and `lambda` to convert `[0, 20, 40, 100]` from Celsius to Fahrenheit. Formula: `F = C * 9 / 5 + 32`
**Expected:** `[32.0, 68.0, 104.0, 212.0]`

---

## Level 2: Medium-Hard (Q6-Q10)

### Q6. Row sums of a reshaped array
Create the numbers 1 to 20 with `np.arange`, reshape them into 4 rows and 5 columns, and print the sum of each row.
**Expected:** `[15 40 65 90]`

### Q7. Cap the values
```python
arr = np.array([12, 45, 7, 23, 56, 89, 34])
```
Replace every value greater than 50 with 50, using a boolean mask and **no loop**.
**Hint:** `arr[condition] = value`
**Expected:** `[12 45  7 23 50 50 34]`

### Q8. Min-max normalization
```python
marks = np.array([40, 60, 80, 100])
```
Scale the values to the range 0 to 1 using `(x - min) / (max - min)`, in one line.
**Expected:** approximately `[0.  0.33333333  0.66666667  1.]`

### Q9. Diagonal of a matrix
Create `np.arange(1, 10).reshape(3, 3)`. Print the matrix, its transpose (`.T`), and the sum of the main diagonal.
**Hint:** try `np.trace(...)` or `np.diag(...)`
**Expected diagonal sum:** `15`

### Q10. Best student
```python
marks = np.array([[70, 80, 90],
                  [60, 50, 40],
                  [85, 95, 75],
                  [55, 65, 45]])
```
Each row is a student and each column is a subject. Find the **index** of the student with the highest average.
**Hint:** `axis=1`, then `np.argmax`
**Expected:** `2`

---

## Level 3: Challenging (Q11-Q15)

### Q11. Statistics without NumPy
Write a function `describe(numbers)` using **only pure Python** (no NumPy) that returns a dictionary with the mean, median, max, and min. Handle both even and odd list lengths for the median.
```python
describe([4, 8, 15, 16, 23, 42])
```
**Expected:** `{'mean': 18.0, 'median': 15.5, 'max': 42, 'min': 4}`

### Q12. Distance between two points
```python
a = np.array([1, 2, 3])
b = np.array([4, 6, 8])
```
Compute the Euclidean distance between `a` and `b` with NumPy, with no loop. Formula: square root of the sum of squared differences.
**Hint:** `np.sqrt` and `np.sum`
**Expected:** approximately `7.07`

### Q13. 3-day moving average
```python
prices = np.array([10, 12, 11, 15, 14, 18, 20])
```
For each window of 3 consecutive days, compute the average.
**Expected:** approximately `[11.  12.67  13.33  15.67  17.33]`
**Hint:** a list comprehension with slicing, like `prices[i:i+3]`, works well.

### Q14. Safe division
Write a function `safe_divide_all(pairs)` that divides each pair `(a, b)` and returns a list of results. If a pair causes an error (division by zero or invalid types), store `None` for that pair.
```python
safe_divide_all([(10, 2), (5, 0), (9, 3), ("a", 2)])
```
**Expected:** `[5.0, None, 3.0, None]`
**Hint:** catch `ZeroDivisionError` and `TypeError`.

### Q15. Checkerboard pattern
Create a 6x6 NumPy array of 0s and 1s in a checkerboard pattern with **no loops**. The first row should be `[1 0 1 0 1 0]` and the second `[0 1 0 1 0 1]`.
**Hint:** step slicing, `arr[start::step]`. For example, `a[::2]` means "every second element". Combine it for rows and columns: `arr[::2, ::2]`. Start with `np.zeros((6, 6), dtype=int)`.

---

## Self-Check

- [ ] Level 1 done (Q1-Q5)
- [ ] Level 2 done (Q6-Q10)
- [ ] Level 3 done (Q11-Q15)
- [ ] Outputs match the expected ones
- [ ] Solutions saved as `solutions-practice-01.py`

## My Notes (what was hard, what I learned)

-
