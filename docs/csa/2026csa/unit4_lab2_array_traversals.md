---
title: Unit 4 Lab 2 - Initializer Lists, Traversals & 1D Array Algorithms
layout: page
nav_order: 20
parent: 2026csa
math: mathjax
---

# Unit 4 Lab 2: Initializer Lists, Traversals & 1D Array Algorithms
{: .no_toc }

## Goals
{: .no_toc }
* Create pre-populated 1D arrays using **initializer lists** (`int[] nums = {10, 20, 30};`) and understand their compile-time syntax rules (**AP CSA Topic 4.3**).
* Access and modify elements using **0-based indexing**, recognize valid bounds (`0` to `arr.length - 1`), and diagnose `ArrayIndexOutOfBoundsException` and `NullPointerException` (**AP CSA Topic 4.3**).
* Traverse 1D arrays using **standard `for` loops**, **`while` loops**, and **enhanced `for` (for-each) loops** (**AP CSA Topic 4.4**).
* Explain why reassigning the loop variable inside an enhanced `for` loop does **not** modify the underlying array, and distinguish that from calling a mutator method on an object element (**AP CSA Topic 4.4**).
* Implement all standard **AP CSA 1D array algorithms**: sum/average, min/max (value and index), counting, existence ("at least one") and universal ("all") checks, consecutive pairs, duplicate detection, in-place transformation, reversal, and left/right shifting (**AP CSA Topic 4.5**).
* Apply fixed-size array resizing and short-circuit `while` loops in an **AP CSA FRQ-style** audio processing problem (`Sound.java`, modeled after AP CSA 2011 FRQ #1).

## Task Summary
{: .no_toc .text-delta }
1. TOC
{:toc}

---

## Part 1: Concepts — Initializer Lists, Indexing & Array Traversals

In **Unit 4 Lab 1**, you created empty 1D arrays of a fixed size with `new type[size]`, where every slot began at its default value (`0`, `0.0`, `false`, or `null`). In this lab, you will populate arrays immediately, access and update individual slots, and use loops to analyze and transform entire arrays.

### 1. Creating Arrays with Initializer Lists

When you already know the exact elements an array should hold, you can declare, allocate, and populate it in a single statement using an **initializer list** enclosed in curly braces `{ }`:

```java
int[] scores = {82, 91, 76, 88, 95};
String[] quizzes = {"Q1", "Q2", "Q3", "Q4", "Q5"};
```

Java automatically counts the elements and sets `.length` accordingly (`scores.length` is `5`, `quizzes.length` is `5`).

```
Index:          0      1      2      3      4
             +------+------+------+------+------+
scores ───►  |  82  |  91  |  76  |  88  |  95  |   (length = 5)
             +------+------+------+------+------+
                ▲                            ▲
           First Element                Last Element
             scores[0]               scores[scores.length - 1]
```

{: .important }
> **AP CSA Syntax Rule — Initializer Lists Only Work at Declaration:**
> ```java
> int[] a = {1, 2, 3};         // VALID: declaration + initializer list together
>
> int[] b;
> b = {1, 2, 3};               // COMPILE ERROR! Cannot use bare { } for reassignment
> b = new int[]{1, 2, 3};      // VALID: anonymous array syntax works for reassignment
> ```

### 2. Index Access, Modification & Boundary Exceptions

Use square brackets `arrayName[index]` to read or update an element:

```java
int first = scores[0];                   // Reads 82
int last = scores[scores.length - 1];    // Reads 95
scores[2] = 80;                          // Replaces 76 with 80
scores[0] += 5;                          // Increments 82 to 87
```

Valid indices for any non-empty array `arr` are always **`0` through `arr.length - 1` inclusive**.

{: .warning }
> **Two Classic AP CSA Runtime Exceptions with 1D Arrays:**
> 1. **`ArrayIndexOutOfBoundsException`** — Thrown at runtime if you access any index `< 0` or `>= arr.length` (most commonly `arr[arr.length]` or `arr[-1]`).
> 2. **`NullPointerException`** — Thrown when an array of objects (such as `String[] words = new String[4];` or `{"Hi", null, "Bye"}`) contains a `null` element and you call a method on it (`words[1].length()`). Always guard with `if (words[i] != null)` when `null` elements are possible!

{: .note }
> **Why `System.out.println(scores)` Looks Strange:**
> Arrays do not override `toString()`. Printing an array reference directly outputs a type code and memory hash like `[I@251a69d7` (`[I` means "1D array of `int`"). To display an array's contents, traverse it with a loop!

### 3. Three Ways to Traverse a 1D Array

Visiting every element of an array one by one is called **traversing** the array. AP CSA tests three loop structures for array traversal:

#### A. Standard `for` Loop (Index-Based)
```java
for (int i = 0; i < scores.length; i++) {
  System.out.print(scores[i] + " ");
}
```
Use a standard `for` loop whenever you need:
* To **modify** array elements (`scores[i] = ...;`).
* The **index** `i` itself (e.g., finding the index of the minimum value).
* To traverse **backwards** (`for (int i = scores.length - 1; i >= 0; i--)`).
* To visit **part** of the array or compare **adjacent pairs** (`scores[i]` and `scores[i + 1]`).

#### B. `while` Loop
```java
int i = 0;
while (i < scores.length) {
  System.out.print(scores[i] + " ");
  i++;
}
```
A `while` loop is especially useful when stopping early on a compound condition — for example, scanning past leading zeros:
```java
while (i < samples.length && samples[i] == 0) {
  i++;
}
```
Notice the order: `i < samples.length` **must** come first! Because `&&` uses **short-circuit evaluation**, if `i == samples.length`, Java stops immediately and never evaluates `samples[i]`, preventing an `ArrayIndexOutOfBoundsException`.

#### C. Enhanced `for` Loop (For-Each Loop)
```java
for (int score : scores) {
  System.out.print(score + " ");
}
```
Read `for (int score : scores)` as *"for each `int` `score` in `scores`"*. On each iteration, Java automatically copies the next element (from index `0` to `scores.length - 1`) into the local loop variable `score`.

| Feature | Standard `for` Loop | `while` Loop | Enhanced `for` Loop |
| :--- | :---: | :---: | :---: |
| Can read every element forward | Yes | Yes | Yes |
| Can traverse backwards or skip elements | Yes | Yes | **No** |
| Has direct access to index `i` | Yes | Yes | **No** |
| Can replace elements in the array (`arr[i] = ...`) | Yes | Yes | **No** |
| Can call mutator methods on object elements | Yes | Yes | **Yes** |
| Immune to index off-by-one errors | No | No | **Yes** |

{: .warning }
> **The #1 AP CSA Enhanced `for` Loop Trap:**
> The loop variable holds a **copy** of the array element!
> * **Primitive arrays (`int[]`, `double[]`, `boolean[]`):** Writing `score += 5;` inside `for (int score : scores)` modifies only the local copy `score`. The `scores` array is **unchanged**.
> * **Object arrays (`String[]`, `ScoreBoard[]`, etc.):** Reassigning `word = "NEW";` inside `for (String word : words)` redirects only the local copy `word` — the array still points to the original `String`. However, calling a **mutator method** on a mutable object (`board.setScore(0, 100);`) **does** mutate that object's internal state on the heap!

### 4. Standard AP CSA 1D Array Algorithm Blueprints (Topic 4.5)

The AP CSA Exam expects you to recognize, trace, and implement these core 1D array algorithms fluently:

| Algorithm Pattern | Key Implementation Detail | Common AP Exam Pitfall |
| :--- | :--- | :--- |
| **Sum & Average** | Accumulate `sum`, cast `(double) sum / arr.length` | Forgetting `(double)` causes integer division truncation |
| **Min / Max Value** | Initialize `best = arr[0]` (not `0`!) | Initializing `max = 0` fails when all elements are negative |
| **Index of Min / Max** | Track `bestIdx = 0`, loop `i = 1` to `arr.length - 1` | Using enhanced `for` (loses index) or wrong tie-break (`<=` vs `<`) |
| **Count Matching** | Increment `count++` inside `if` | Resetting `count = 0` inside the loop instead of before it |
| **At Least One (Any)** | `if (cond) return true;` inside loop; `return false;` after | Adding `else return false;` inside the loop (exits on index `0`!) |
| **All Elements (Every)** | `if (!cond) return false;` inside loop; `return true;` after | Returning `true` after checking only the first matching element |
| **Consecutive Pairs** | Loop `i < arr.length - 1`, compare `arr[i]` and `arr[i + 1]` | Looping `i < arr.length` causes `ArrayIndexOutOfBoundsException` at `i + 1` |
| **Has Duplicates** | Nested loop: `i` from `0` to `length - 2`, `j` from `i + 1` to `length - 1` | Starting `j = 0` compares `arr[i]` with itself (`i == j`)! |
| **Reverse In-Place** | Loop `i < arr.length / 2`, swap `arr[i]` & `arr[arr.length - 1 - i]` | Looping to `arr.length` swaps every pair *twice* (leaves array unchanged!) |
| **Shift Left / Right** | Save boundary value in `temp`; shift **away** from vacated slot | Overwriting uncopied elements by looping in the wrong direction |

---

## Part 2: Starter Project Setup & Predict and Run

Create a new file `ArrayTraversalDemo.java` in your workspace with the following starter code:

### Starter Code: `ArrayTraversalDemo.java`

```java
public class ArrayTraversalDemo {
  public static void main(String[] args) {
    int[] scores = {82, 91, 76, 88, 95};
    String[] quizzes = {"Q1", "Q2", "Q3", "Q4", "Q5"};

    System.out.println("Direct print of scores: " + scores);
    System.out.println("First quiz: " + quizzes[0] + " -> " + scores[0]);
    System.out.println("Last quiz: " + quizzes[quizzes.length - 1] + " -> " + scores[scores.length - 1]);

    // Attempt to curve every score up by 5 using an enhanced for loop
    for (int score : scores) {
      score += 5;
    }

    System.out.print("Scores after enhanced for loop: ");
    for (int i = 0; i < scores.length; i++) {
      System.out.print(scores[i] + " ");
    }
    System.out.println();

    /* ---- ADD YOUR INVESTIGATE & MODIFY CODE BELOW THIS LINE ---- */
  }
}
```

### Predict and Run
Easy
{: .label .label-green }

**Before running `ArrayTraversalDemo.java`**, write down your predictions:
1. What will `System.out.println("Direct print of scores: " + scores);` print?
2. What will `quizzes[quizzes.length - 1]` and `scores[scores.length - 1]` evaluate to?
3. After the enhanced `for` loop executes `score += 5;`, what numbers will print on the last line?

Now compile and run `ArrayTraversalDemo.java` to check your predictions.

<details markdown="block">
<summary>Expected Output & Explanation (Predict and Run)</summary>

```text
Direct print of scores: [I@251a69d7
First quiz: Q1 -> 82
Last quiz: Q5 -> 95
Scores after enhanced for loop: 82 91 76 88 95 
```
*(The exact hex digits after `[I@` will vary on each run.)*

**Explanation:**
* Printing `scores` directly prints its default `Object.toString()` representation (`[I@<hexHash>`), not the elements.
* Valid indices for length `5` are `0..4`, so `length - 1` cleanly accesses the last element (`Q5 -> 95`).
* The scores stayed **`82 91 76 88 95`**! Inside `for (int score : scores)`, `score` is only a local copy of each `int`. Adding `5` to `score` never modifies the `scores` array on the heap.
</details>

---

## Part 3: Investigate and Modify — Bounds, Mutation & Object Arrays

Experiment with `ArrayTraversalDemo.java` by making each change below **one step at a time**, running the program after each step, and recording what happens.

### TO DO #1: Off-by-One `ArrayIndexOutOfBoundsException`
Easy
{: .label .label-green }

In the printing `for` loop of `ArrayTraversalDemo.java`, change `i < scores.length` to `i <= scores.length`:

```java
for (int i = 0; i <= scores.length; i++) {
  System.out.print(scores[i] + " ");
}
```

Compile and run the program, then answer:
1. Does the error happen at **compile time** or **run time**?
2. Which elements printed *before* the program crashed, and what exact index caused the exception?
3. Change `<=` back to `<` before moving to TO DO #2.

<details markdown="block">
<summary>Observation & Explanation (TO DO #1)</summary>

**Result:** Compiles without error, prints `82 91 76 88 95 `, and then crashes at **runtime** with:
```text
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException: Index 5 out of bounds for length 5
```

**Why:** Java does not check array indices at compile time. When `i` reaches `5` (`scores.length`), `5 <= 5` is still `true`, so Java attempts to read `scores[5]`. Because valid indices are `0` through `4`, the JVM throws `ArrayIndexOutOfBoundsException`.
</details>

---

### TO DO #2: Fixing the In-Place Score Curve
Easy
{: .label .label-green }

Replace the enhanced `for` loop in `ArrayTraversalDemo.java` with a **standard `for` loop** that adds `5` to every score **and** caps any score above `100` at `100`.

Also print the curved scores in **reverse order** (from `Q5` down to `Q1`).

<details markdown="block">
<summary>Expected Output & Solution (TO DO #2)</summary>

```java
for (int i = 0; i < scores.length; i++) {
  scores[i] += 5;
  if (scores[i] > 100) {
    scores[i] = 100;
  }
}

System.out.print("Curved scores (reverse): ");
for (int i = scores.length - 1; i >= 0; i--) {
  System.out.print(quizzes[i] + "=" + scores[i] + " ");
}
System.out.println();
```

**Output:**
```text
Curved scores (reverse): Q5=100 Q4=93 Q3=81 Q2=96 Q1=87 
```
Notice how `82+5=87`, `91+5=96`, `76+5=81`, `88+5=93`, and `95+5=100`. If a score had been `98`, `if (scores[i] > 100)` would clamp it to `100`.
</details>

---

### TO DO #3: Initializer List Reassignment & `NullPointerException` in `String[]`
Medium
{: .label .label-yellow }

Below `/* ---- ADD YOUR INVESTIGATE & MODIFY CODE BELOW THIS LINE ---- */`, test these two snippets one at a time:

**Snippet A (Initializer List Reassignment):**
```java
scores = {100, 90, 80};
```
1. What compiler error do you get?
2. Fix it using `scores = new int[]{100, 90, 80};` and verify it compiles.

**Snippet B (`null` Element Inside an Object Array):**
```java
String[] roster = {"Ada", null, "Grace", "Alan"};
for (String name : roster) {
  System.out.println(name + " has length " + name.length());
}
```
1. What happens when `name` reaches index `1`?
2. Modify the loop so it safely prints `"<empty slot>"` when an element is `null`, and otherwise prints its length.

<details markdown="block">
<summary>Observation & Safe Traversal Solution (TO DO #3)</summary>

* **Snippet A:** Bare `{100, 90, 80}` is a **compile-time error** (`illegal start of expression`) outside a variable declaration. Writing `scores = new int[]{100, 90, 80};` creates a new length-3 array on the heap and reassigns `scores` to reference it.
* **Snippet B:** Calling `name.length()` when `name` is `null` throws a **`NullPointerException`** at runtime!
* **Safe Traversal Fix:**
```java
String[] roster = {"Ada", null, "Grace", "Alan"};
for (String name : roster) {
  if (name == null) {
    System.out.println("<empty slot>");
  } else {
    System.out.println(name + " has length " + name.length());
  }
}
```
</details>

---

## Part 4: Hands-On Practice — AP CSA 1D Array Algorithms

Now implement three classes that cover every required AP CSA 1D array algorithm from Topics 4.3, 4.4, and 4.5.

---

### Task 1: Weather Data Analyzer (`WeatherStats.java`)
Easy
{: .label .label-green }

Build a class `WeatherStats` that encapsulates a `private int[] dailyHighs;` array of daily high temperatures (in °F) and implements six foundational read-only array algorithms.

#### Requirements
1. **Instance Variable & Constructor:**
   * `private int[] dailyHighs;`
   * `public WeatherStats(int[] dailyHighs)` — Precondition: `dailyHighs.length >= 1`.
2. **Methods to Implement:**
   * `public double getAverageHigh()` — Returns the exact `double` average of all temperatures in `dailyHighs`. *(Use an enhanced `for` loop and avoid integer division!)*
   * `public int getMaxHigh()` — Returns the maximum temperature in `dailyHighs`. *(Must work even if all temperatures are negative!)*
   * `public int getIndexOfMinHigh()` — Returns the **first** index (`0`-based) where the minimum temperature occurs. *(Requires a standard `for` loop!)*
   * `public int countAboveThreshold(int threshold)` — Returns how many days had a temperature strictly greater than `threshold`.
   * `public boolean hasFreezingDay()` — Returns `true` if **at least one** temperature is `<= 32`, and `false` otherwise.
   * `public boolean allAbove(int minTemp)` — Returns `true` if **every** temperature is strictly greater than `minTemp`, and `false` otherwise.

#### Starter Code Skeleton (`WeatherStats.java`)

```java
public class WeatherStats {
  private int[] dailyHighs;

  public WeatherStats(int[] dailyHighs) {
    this.dailyHighs = dailyHighs;
  }

  // TODO 1: Return the double average of dailyHighs (no integer truncation!)
  public double getAverageHigh() {
    return 0.0;
  }

  // TODO 2: Return the highest temperature (must work for negative values too!)
  public int getMaxHigh() {
    return 0;
  }

  // TODO 3: Return the FIRST index of the lowest temperature
  public int getIndexOfMinHigh() {
    return 0;
  }

  // TODO 4: Return the number of days with temperature > threshold
  public int countAboveThreshold(int threshold) {
    return 0;
  }

  // TODO 5: Return true if AT LEAST ONE day has temperature <= 32
  public boolean hasFreezingDay() {
    return false;
  }

  // TODO 6: Return true if ALL days have temperature > minTemp
  public boolean allAbove(int minTemp) {
    return false;
  }
}
```

#### Client Verification (`WeatherStatsRunner.java`)

```java
public class WeatherStatsRunner {
  public static void main(String[] args) {
    int[] springWeek = {68, 72, 65, 79, 74, 65, 70};
    WeatherStats spring = new WeatherStats(springWeek);

    System.out.println("Spring Average High: " + spring.getAverageHigh());
    System.out.println("Spring Max High: " + spring.getMaxHigh());
    System.out.println("Spring Min High Index: " + spring.getIndexOfMinHigh());
    System.out.println("Days > 70: " + spring.countAboveThreshold(70));
    System.out.println("Has freezing day (<= 32): " + spring.hasFreezingDay());
    System.out.println("All days > 60: " + spring.allAbove(60));
    System.out.println("All days > 70: " + spring.allAbove(70));

    // Edge case: all negative temperatures (tests max initialization!)
    int[] arcticWeek = {-12, -5, -18, -3, -9};
    WeatherStats arctic = new WeatherStats(arcticWeek);
    System.out.println("Arctic Max High: " + arctic.getMaxHigh());
    System.out.println("Arctic Min High Index: " + arctic.getIndexOfMinHigh());
    System.out.println("Arctic Has freezing day: " + arctic.hasFreezingDay());
  }
}
```

<details markdown="block">
<summary>Expected Output for Task 1</summary>

```text
Spring Average High: 70.42857142857143
Spring Max High: 79
Spring Min High Index: 2
Days > 70: 3
Has freezing day (<= 32): false
All days > 60: true
All days > 70: false
Arctic Max High: -3
Arctic Min High Index: 2
Arctic Has freezing day: true
```

**Checkpoint:**
* Did `Arctic Max High` print `-3` (and **not** `0`)? If it printed `0`, you initialized `max = 0` instead of `max = dailyHighs[0]`!
* Did `Spring Min High Index` print `2` (and **not** `5`)? Because `65` appears at both index `2` and index `5`, strict `<` preserves the first occurrence.
</details>

---

### Task 2: In-Place Array Transformer (`ArrayTransformer.java`)
Medium
{: .label .label-yellow }

In Java, passing an array as a parameter passes a **copy of the array reference** — meaning a `static` method can modify the caller's array **in place** without returning a new array!

Implement six classic AP CSA transformation and structural algorithms in `ArrayTransformer.java`:

1. **`scaleAndClamp(int[] arr, int bonus, int maxCap)`**
   * Adds `bonus` to every element in `arr`. If any updated element exceeds `maxCap`, sets it to `maxCap`.
2. **`reverseInPlace(int[] arr)`**
   * Reverses the order of elements in `arr` **without creating a second array**.
   * *Hint:* Loop only halfway (`i < arr.length / 2`) and swap `arr[i]` with `arr[arr.length - 1 - i]` using a temporary variable `temp`.
3. **`shiftLeft(int[] arr)`**
   * Rotates every element one position to the **left**, wrapping `arr[0]` around to `arr[arr.length - 1]`.
   * Example: `{1, 2, 3, 4, 5}` → `{2, 3, 4, 5, 1}`. Handle `arr.length <= 1` safely.
4. **`shiftRight(int[] arr)`**
   * Rotates every element one position to the **right**, wrapping `arr[arr.length - 1]` around to `arr[0]`.
   * Example: `{1, 2, 3, 4, 5}` → `{5, 1, 2, 3, 4}`. Handle `arr.length <= 1` safely.

```
Why Direction Matters When Shifting Right:
  arr: [ 1 | 2 | 3 | 4 | 5 ]   Save last = 5

  WRONG (left to right): arr[1] = arr[0] overwrites 2 with 1 -> [ 1 | 1 | 1 | 1 | 1 ] !
  RIGHT (right to left): i = 4..1, arr[i] = arr[i - 1], then arr[0] = last
                         -> [ 5 | 1 | 2 | 3 | 4 ]
```

5. **`isNonDecreasing(int[] arr)`**
   * Traverses all **consecutive pairs** (`arr[i]` and `arr[i + 1]`) and returns `true` if `arr[i] <= arr[i + 1]` for every adjacent pair, `false` otherwise.
   * *Guard:* Stop at `i < arr.length - 1` so `arr[i + 1]` never goes out of bounds!
6. **`hasDuplicates(int[] arr)`**
   * Uses a **nested `for` loop** to return `true` if any two elements at different indices (`i < j`) are equal, and `false` otherwise.

#### Starter Code Skeleton (`ArrayTransformer.java`)

```java
public class ArrayTransformer {

  // TODO 1: Add bonus to each element and clamp any value > maxCap to maxCap
  public static void scaleAndClamp(int[] arr, int bonus, int maxCap) {

  }

  // TODO 2: Reverse arr in place (no second array!)
  public static void reverseInPlace(int[] arr) {

  }

  // TODO 3: Rotate all elements left by 1 (wrap index 0 to the end)
  public static void shiftLeft(int[] arr) {

  }

  // TODO 4: Rotate all elements right by 1 (wrap last element to index 0)
  public static void shiftRight(int[] arr) {

  }

  // TODO 5: Return true if every consecutive pair satisfies arr[i] <= arr[i + 1]
  public static boolean isNonDecreasing(int[] arr) {
    return false;
  }

  // TODO 6: Return true if arr contains any duplicate values
  public static boolean hasDuplicates(int[] arr) {
    return false;
  }

  // Provided helper: formats a 1D int array cleanly using a loop (no extra imports needed)
  public static String arrayToString(int[] arr) {
    String result = "[";
    for (int i = 0; i < arr.length; i++) {
      result += arr[i];
      if (i < arr.length - 1) {
        result += ", ";
      }
    }
    result += "]";
    return result;
  }
}
```

#### Client Verification (`ArrayTransformerRunner.java`)

```java
public class ArrayTransformerRunner {
  public static void main(String[] args) {
    int[] grades = {78, 92, 97, 85, 100};
    ArrayTransformer.scaleAndClamp(grades, 5, 100);
    System.out.println("After scaleAndClamp(+5, cap 100): " + ArrayTransformer.arrayToString(grades));

    int[] nums = {10, 20, 30, 40, 50};
    ArrayTransformer.reverseInPlace(nums);
    System.out.println("After reverseInPlace: " + ArrayTransformer.arrayToString(nums));

    int[] leftTest = {1, 2, 3, 4, 5};
    ArrayTransformer.shiftLeft(leftTest);
    System.out.println("After shiftLeft: " + ArrayTransformer.arrayToString(leftTest));

    int[] rightTest = {1, 2, 3, 4, 5};
    ArrayTransformer.shiftRight(rightTest);
    System.out.println("After shiftRight: " + ArrayTransformer.arrayToString(rightTest));

    int[] sorted = {2, 5, 5, 9, 12};
    int[] unsorted = {2, 8, 5, 9};
    System.out.println("sorted isNonDecreasing: " + ArrayTransformer.isNonDecreasing(sorted));
    System.out.println("unsorted isNonDecreasing: " + ArrayTransformer.isNonDecreasing(unsorted));

    int[] unique = {3, 7, 1, 9, 4};
    System.out.println("sorted hasDuplicates: " + ArrayTransformer.hasDuplicates(sorted));
    System.out.println("unique hasDuplicates: " + ArrayTransformer.hasDuplicates(unique));
  }
}
```

<details markdown="block">
<summary>Expected Output for Task 2</summary>

```text
After scaleAndClamp(+5, cap 100): [83, 97, 100, 90, 100]
After reverseInPlace: [50, 40, 30, 20, 10]
After shiftLeft: [2, 3, 4, 5, 1]
After shiftRight: [5, 1, 2, 3, 4]
sorted isNonDecreasing: true
unsorted isNonDecreasing: false
sorted hasDuplicates: true
unique hasDuplicates: false
```
</details>

---

### Task 3 (Challenge): AP CSA FRQ Practice — Digital Audio Processor (`Sound.java`)
Hard
{: .label .label-red }

This challenge is modeled after the classic **AP CSA 2011 FRQ #1 (`Sound`)** — one of the best tests of 1D array traversal, in-place transformation, and fixed-size array resizing!

Digital sound is stored as a `private int[] samples;` array of amplitudes (positive, negative, or `0` representing silence).

#### Part A: `public int limitAmplitude(int limit)`
* Precondition: `limit >= 0`.
* Changes every value in `samples` that is **greater than `limit`** to `limit`, and every value that is **less than `-limit`** to `-limit`.
* Returns the **total number of values** that were changed.
* *Example:* If `limit` is `2000`, `2532` becomes `2000`, `-2300` becomes `-2000`, and `2000` is **not** changed (it is not strictly greater than `2000`).

#### Part B: `public void trimSilenceFromBeginning()`
* Removes all leading `0`s from the beginning of `samples` (leaving any `0`s that appear *after* the first non-zero sample untouched!).
* Because 1D arrays have a **fixed length**, you cannot shrink `samples` directly. Instead:
  1. Count how many consecutive `0`s appear at the beginning using a `while` loop (`leadingZeros < samples.length && samples[leadingZeros] == 0`).
  2. Allocate a **new** `int[]` of length `samples.length - leadingZeros`.
  3. Copy the remaining elements from `samples[i + leadingZeros]` into `trimmed[i]`.
  4. Reassign `this.samples = trimmed;`!
* *Edge Case:* Make sure your code does **not** throw `ArrayIndexOutOfBoundsException` if every element in `samples` is `0`!

#### Starter Code Skeleton (`Sound.java`)

```java
public class Sound {
  private int[] samples;

  public Sound(int[] samples) {
    this.samples = samples;
  }

  // TODO Part A: Clamp values to [-limit, limit] and return count of changed samples
  public int limitAmplitude(int limit) {
    return 0;
  }

  // TODO Part B: Remove all leading 0s by building and assigning a new trimmed array
  public void trimSilenceFromBeginning() {

  }

  public String toString() {
    String result = "[";
    for (int i = 0; i < samples.length; i++) {
      result += samples[i];
      if (i < samples.length - 1) {
        result += ", ";
      }
    }
    result += "]";
    return result;
  }
}
```

#### Client Verification (`SoundRunner.java`)

```java
public class SoundRunner {
  public static void main(String[] args) {
    // Part A: Test limitAmplitude
    int[] rawAudio = {40, 2532, 17, -2300, -17, -4000, 2000, 1048, -420, 33, 15, -32, 2030, 3223};
    Sound clip1 = new Sound(rawAudio);
    int changed = clip1.limitAmplitude(2000);
    System.out.println("Changed samples: " + changed);
    System.out.println("Clip 1 after limitAmplitude(2000): " + clip1);

    // Part B: Test trimSilenceFromBeginning
    int[] silentStart = {0, 0, 0, 0, -14, 0, -35, -39, 0, -7, 16, 32, 37, 29, 0, 0};
    Sound clip2 = new Sound(silentStart);
    clip2.trimSilenceFromBeginning();
    System.out.println("Clip 2 after trimSilenceFromBeginning: " + clip2);

    // Edge case: all silence
    int[] allSilence = {0, 0, 0};
    Sound clip3 = new Sound(allSilence);
    clip3.trimSilenceFromBeginning();
    System.out.println("Clip 3 (all zeros) after trim: " + clip3);
  }
}
```

<details markdown="block">
<summary>Expected Output & Reference Solution (Task 3)</summary>

**Expected Output:**
```text
Changed samples: 5
Clip 1 after limitAmplitude(2000): [40, 2000, 17, -2000, -17, -2000, 2000, 1048, -420, 33, 15, -32, 2000, 2000]
Clip 2 after trimSilenceFromBeginning: [-14, 0, -35, -39, 0, -7, 16, 32, 37, 29, 0, 0]
Clip 3 (all zeros) after trim: []
```

**Reference Solution:**
```java
public int limitAmplitude(int limit) {
  int numChanged = 0;
  for (int i = 0; i < samples.length; i++) {
    if (samples[i] > limit) {
      samples[i] = limit;
      numChanged++;
    } else if (samples[i] < -limit) {
      samples[i] = -limit;
      numChanged++;
    }
  }
  return numChanged;
}

public void trimSilenceFromBeginning() {
  int leadingZeros = 0;
  while (leadingZeros < samples.length && samples[leadingZeros] == 0) {
    leadingZeros++;
  }

  int[] trimmed = new int[samples.length - leadingZeros];
  for (int i = 0; i < trimmed.length; i++) {
    trimmed[i] = samples[i + leadingZeros];
  }
  samples = trimmed;
}
```
Notice how `leadingZeros < samples.length` comes **first** in the `while` condition! For `clip3` (`{0, 0, 0}`), `leadingZeros` reaches `3`, the short-circuit check stops the loop before reading `samples[3]`, and `new int[3 - 3]` cleanly creates an empty array `[]`.
</details>

---

## Self-Check Questions & AP Exam Tips

1. **What does the following code print?**
   ```java
   int[] nums = {2, 4, 6};
   for (int n : nums) {
     n = n * 2;
   }
   System.out.println(nums[0] + " " + nums[1] + " " + nums[2]);
   ```
   * *Answer:* `2 4 6`. Reassigning the enhanced `for` loop variable `n` modifies only the local copy, never the elements of `nums`.

2. **Spot the bug in this "contains even number" method:**
   ```java
   public static boolean hasEven(int[] arr) {
     for (int x : arr) {
       if (x % 2 == 0) {
         return true;
       } else {
         return false;
       }
     }
     return false;
   }
   ```
   * *Answer:* The `else { return false; }` inside the loop causes the method to exit on the **very first element** (`arr[0]`) if `arr[0]` is odd! For `{3, 4, 5}`, it incorrectly returns `false`. Remove the `else` branch so `return false;` executes only **after** the entire loop finishes without finding an even number.

3. **Why does this `reverse` loop fail to reverse `arr`?**
   ```java
   for (int i = 0; i < arr.length; i++) {
     int temp = arr[i];
     arr[i] = arr[arr.length - 1 - i];
     arr[arr.length - 1 - i] = temp;
   }
   ```
   * *Answer:* It loops through the entire array (`i < arr.length`) instead of stopping halfway (`i < arr.length / 2`). Every pair of elements gets swapped **twice**, restoring the array to its original order!

4. **AP Exam Tip (Choosing the Right Loop on FRQs):**
   * Need **read-only forward traversal** of every element (sum, count, max value, existence check)? An **enhanced `for` loop** is clean, concise, and eliminates off-by-one bugs.
   * Need to **modify elements**, **track an index**, **compare adjacent pairs (`arr[i]` and `arr[i + 1]`)**, or **traverse backwards**? Always use a **standard `for` loop** (or a `while` loop when stopping on a sentinel condition).

---

## Looking Ahead to Unit 4 Lab 3
In this lab, you mastered initializer lists, index bounds, enhanced vs. standard loops, and core 1D array algorithms — and even felt the pain of fixed-size arrays in `trimSilenceFromBeginning()`. In **Unit 4 Lab 3**, you will discover **`ArrayList`**, a dynamically resizable collection that lets you add, insert, and remove elements on the fly!
