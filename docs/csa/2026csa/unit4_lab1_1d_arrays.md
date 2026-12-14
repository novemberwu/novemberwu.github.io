---
title: Unit 4 Lab 1 - One-Dimensional (1D) Arrays
layout: page
nav_order: 19
parent: 2026csa
math: mathjax
---

# Unit 4 Lab 1: One-Dimensional (1D) Arrays
{: .no_toc }

## Goals
{: .no_toc }
* Understand what a **one-dimensional (1D) array** is in Java: a fixed-size, indexed data structure that stores multiple values of a single data type.
* Master the syntax for declaring and creating 1D arrays with the `new` keyword (`type[] name = new type[size];`).
* Diagnose and fix common compile-time type mismatch errors when instantiating arrays.
* Retrieve an array's size using the public `final` field `arrayName.length` (and contrast it with `String.length()`).
* Understand Java's automatic **default element values** when an array is created with `new`.
* Encapsulate a 1D array as a `private` **instance variable** inside a class (`ArrayManager`) and initialize it via overloaded constructors (by size or by referencing an existing array).
* Understand **array reference aliasing** when passing an existing array into a constructor.

## Task Summary
{: .no_toc .text-delta }
1. TOC
{:toc}

---

## Part 1: Concepts — What is a One-Dimensional (1D) Array?

In **Units 1–3**, every variable you declared held a single value—one `int`, one `double`, one `String`, or a reference to one object. In **Unit 4 (Data Collection)**, you will learn how to store and manipulate **collections** of related values together.

The most fundamental collection in Java is the **one-dimensional (1D) array**.

### 1. Declaring and Creating a 1D Array
To create a 1D array of a specific size using the `new` keyword:

```java
int[] firstValues = new int[10];
```

Let's dissect each piece of this statement:
* `int[]` — The **data type** of the variable: *"an array of `int`s"*. All elements stored inside this array must be `int` values.
* `firstValues` — The **reference variable** name (follows standard `lowerCamelCase` naming).
* `new` — Allocates a new array object on the **heap** in memory.
* `int[10]` — Allocates space for exactly **10 contiguous `int` elements**, indexed from `0` to `9`.

```
Stack (Variable)           Heap (1D Array Object)
----------------           -------------------------------------------------------------
                           length: 10
firstValues ───────────►   +-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                           |  0  |  0  |  0  |  0  |  0  |  0  |  0  |  0  |  0  |  0  |
                           +-----+-----+-----+-----+-----+-----+-----+-----+-----+-----+
                      Index:  0     1     2     3     4     5     6     7     8     9
```

### 2. Automatic Default Values
When you create an array with `new type[size]`, Java automatically initializes every slot to a **default value** based on the element type:

| Array Type | Default Element Value | Example |
| :--- | :--- | :--- |
| `int[]` | `0` | `new int[5]` → `{0, 0, 0, 0, 0}` |
| `double[]` | `0.0` | `new double[3]` → `{0.0, 0.0, 0.0}` |
| `boolean[]` | `false` | `new boolean[2]` → `{false, false}` |
| Reference types (`String[]`, `Painting[]`, etc.) | `null` | `new String[3]` → `{null, null, null}` |

### 3. Array Length (`arrayName.length`)
Every array object has a built-in `public final int` field named `length` that stores the total number of elements the array can hold.

```java
int count = firstValues.length; // Evaluates to 10
```

{: .important }
> **Classic AP CSA Syntax Trap: `.length` vs. `.length()`**
> * For a **1D Array**, `length` is a **field** — **NO parentheses**: `firstValues.length`
> * For a **`String`**, `length()` is a **method** — **WITH parentheses**: `word.length()`
>
> Writing `firstValues.length()` is a **compile-time error**!

{: .note }
> **Fixed Size Guarantee:** Once a 1D array is created with `new int[10]`, its `length` is **immutable** (`final`). You cannot resize an existing array or reassign `firstValues.length = 20;`. To hold a different number of elements, you must create a new array.

---

## Part 2: Starter Project Setup & Predict and Run

Create two Java files in your workspace (or open them in your IDE):
1. `ArrayRunner.java` — The driver class containing `main`.
2. `ArrayManager.java` — A class that encapsulates a 1D array as an instance variable.

### Starter Code: `ArrayRunner.java`

```java
public class ArrayRunner {
  public static void main(String[] args) {

    int[] firstValues = new int[10];
    System.out.println("Number of Integers in firstValues: " + firstValues.length);

    /* ---- ADD YOUR CODE BELOW THIS LINE ---- */

  }
}
```

### Starter Code: `ArrayManager.java`

```java
/*
 * Manages a one-dimensional (1D) array of integers
 */
public class ArrayManager {

  private int[] arrayValues;   // The 1D array of integers

  /*
   * Initializes arrayValues to contain a specified number of integers
   */
  public ArrayManager(int numValues) {
    arrayValues = new int[numValues];
  }

  /*
   * Initializes arrayValues to reference an existing 1D array of integers
   */
  public ArrayManager(int[] arrayValues) {
    this.arrayValues = arrayValues;
  }

  /*
   * Returns the number of integers stored in the 1D array arrayValues
   */
  public int getNumValues() {
    return arrayValues.length;
  }

}
```

---

### Predict and Run
Easy
{: .label .label-green }

**Before running `ArrayRunner.java`**, read lines 1–15 carefully and write down your prediction:
* **What do you think this program will do when you run it?**
* **What value will `firstValues.length` evaluate to?**

Now compile and run `ArrayRunner.java` to verify your prediction.

<details markdown="block">
<summary>Expected Output & Explanation (Predict and Run)</summary>

```text
Number of Integers in firstValues: 10
```

* `int[] firstValues = new int[10];` allocates a 1D array object on the heap capable of holding `10` integers (all initialized to `0`).
* `firstValues.length` reads the array's `length` attribute, which returns `10`.
</details>

---

## Part 3: Investigate and Modify — Creating 1D Arrays

Experiment with `ArrayRunner.java` by making each modification below **one step at a time**, running the program after each step, and recording what you observe.

### TO DO #1: Assigning a Primitive to an Array Variable
Easy
{: .label .label-green }

In `ArrayRunner.java`, below the comment `/* ---- ADD YOUR CODE BELOW THIS LINE ---- */`, add the following code segment:

```java
int[] secondValues = 5;
System.out.println("Number of Integers in secondValues: " + secondValues.length);
```

Compile and run the program, then answer:
1. **What happens when you run the program?**
2. **Why do you think this happened?**

<details markdown="block">
<summary>Observation & Explanation (TO DO #1)</summary>

**Result:** **Compile-time error!**
```text
error: incompatible types: int cannot be converted to int[]
    int[] secondValues = 5;
                         ^
```

**Why:** Even though `int[]` holds integers, the variable `secondValues` is an **array reference** (`int[]`), NOT a single primitive `int`. Writing `= 5` attempts to store the integer literal `5` into an array reference variable. In Java, you must use the `new` keyword (or an initializer list) to create an array object.
</details>

---

### TO DO #2: Mismatched Array Element Types
Easy
{: .label .label-green }

In `ArrayRunner.java`, change the line `int[] secondValues = 5;` to:

```java
int[] secondValues = new double[5];
```

Compile and run the program, then answer:
1. **What happens now?**
2. **What do you think needs to be changed so the program compiles?**

<details markdown="block">
<summary>Observation & Explanation (TO DO #2)</summary>

**Result:** **Compile-time error!**
```text
error: incompatible types: double[] cannot be converted to int[]
    int[] secondValues = new double[5];
                         ^
```

**Why:** The declared variable type on the left (`int[]`) promises a reference to an array of `int`s, while the right side (`new double[5]`) creates an array of `double`s. Array element types must match on both sides: either change `new double[5]` to `new int[5]`, or change `int[]` to `double[]`.
</details>

---

### TO DO #3: Correct 1D Array Instantiation
Easy
{: .label .label-green }

Change the line `int[] secondValues = new double[5];` to:

```java
int[] secondValues = new int[5];
```

Compile and run the program, then answer:
1. **What does the program output?**
2. **What can you conclude about the syntax for creating a one-dimensional (1D) array?**

<details markdown="block">
<summary>Expected Output & Key Conclusion (TO DO #3)</summary>

```text
Number of Integers in firstValues: 10
Number of Integers in secondValues: 5
```

**Conclusion:** To create a 1D array of a specified size in Java:
```java
dataType[] arrayName = new dataType[length];
```
* Square brackets `[]` identify the variable as a 1D array.
* The `new` keyword is required to allocate the array object on the heap.
* The `dataType` on both sides must match.
* The integer inside `[length]` sets the fixed number of elements in the array.
</details>

---

## Part 4: Investigate and Modify — 1D Arrays as Instance Variables

Just like primitives (`int`, `double`) and objects (`String`), a **1D array can be declared as a `private` instance variable** inside a class!

Open `ArrayManager.java` and study its structure:

```java
public class ArrayManager {

  private int[] arrayValues;   // 1D array declared as a private instance variable

  // Constructor 1: creates a brand-new array of length numValues
  public ArrayManager(int numValues) {
    arrayValues = new int[numValues];
  }

  // Constructor 2: stores a reference to an existing 1D array
  public ArrayManager(int[] arrayValues) {
    this.arrayValues = arrayValues;
  }

  // Accessor: returns the length of the encapsulated array
  public int getNumValues() {
    return arrayValues.length;
  }

}
```

### TO DO #4: Overloaded Constructors & Creating `firstManager`
Easy
{: .label .label-green }

1. Look closely at `ArrayManager.java`. **What do you notice about the constructors?**
2. Now add the following code segment to `ArrayRunner.java` (below your `secondValues` code):

```java
ArrayManager firstManager = new ArrayManager(10);
System.out.println("Number of Integers for firstManager: " + firstManager.getNumValues());
```

Compile and run the program, then answer:
* **What happens when you run the program? Why do you think this happened?**

<details markdown="block">
<summary>Expected Output & Explanation (TO DO #4)</summary>

```text
Number of Integers in firstValues: 10
Number of Integers in secondValues: 5
Number of Integers for firstManager: 10
```

**Explanation:**
* `ArrayManager` uses **constructor overloading** (from Unit 3 Lab 2): it provides two constructors with different parameter types — one accepting an `int` (`int numValues`) and another accepting an `int[]` (`int[] arrayValues`).
* Calling `new ArrayManager(10)` passes an `int`, so Java invokes `public ArrayManager(int numValues)`, which executes `arrayValues = new int[10];`.
* Calling `firstManager.getNumValues()` returns `arrayValues.length`, which is `10`.
</details>

---

### TO DO #5: Passing an Existing 1D Array (`secondManager`)
Medium
{: .label .label-yellow }

Add the following code segment to `ArrayRunner.java` (below your `firstManager` code):

```java
int[] thirdValues = new int[20];

ArrayManager secondManager = new ArrayManager(thirdValues);
System.out.println("Number of Integers for secondManager: " + secondManager.getNumValues());
```

Compile and run the program, then answer:
1. **What happens when you run the program?**
2. **What can you conclude about using one-dimensional (1D) arrays as instance variables?**

<details markdown="block">
<summary>Expected Output & Explanation (TO DO #5)</summary>

```text
Number of Integers in firstValues: 10
Number of Integers in secondValues: 5
Number of Integers for firstManager: 10
Number of Integers for secondManager: 20
```

**Conclusion:**
* A class can declare a `private` 1D array instance variable (`private int[] arrayValues;`) without immediately allocating its size.
* A constructor can either **instantiate a new array** (`arrayValues = new int[numValues];`) or **receive an existing array as a parameter** (`this.arrayValues = arrayValues;`).
* Passing `thirdValues` invokes the second constructor `public ArrayManager(int[] arrayValues)`. Notice how `this.arrayValues = arrayValues;` resolves variable shadowing (Unit 3 Lab 1).
</details>

### Crucial Memory Concept: Reference Aliasing

Look at what actually happens in memory when `ArrayManager secondManager = new ArrayManager(thirdValues);` executes:

```
Stack (main)                               Heap
-------------------------                  ------------------------------------------
thirdValues ──────────────────────────────► [ 0 | 0 | 0 | ... | 0 ]  (length = 20)
                                              ▲
secondManager ──► [ ArrayManager object ]     │
                  [ arrayValues ──────────────┘ ]
```

{: .warning }
> **AP Exam Warning — Reference Aliasing:**
> Assigning `this.arrayValues = arrayValues;` does **NOT** create a copy of the 20 integers! Instead, it copies the **memory reference** (address). Both `thirdValues` in `main` and `arrayValues` inside `secondManager` now point to the **exact same array** on the heap. Modifying an element through `thirdValues[0] = 99;` will also change what `secondManager` sees!

---

## Part 5: Hands-On Practice Tasks

Now apply what you observed in Parts 2–4 to write your own code!

### Task 1: Exploring Different Array Types & Default Values
Easy
{: .label .label-green }

Create a new file `ArrayTypesLab.java` (or add a section to `ArrayRunner.java`) that declares and instantiates **four** 1D arrays:
1. `prices`: a `double[]` of length `4`
2. `attendance`: a `boolean[]` of length `3`
3. `students`: a `String[]` of length `6`
4. `scores`: an `int[]` of length `8`

For each array, print:
* Its length using `.length`.
* Its default value at index `0` (e.g., `prices[0]`, `attendance[0]`, `students[0]`, `scores[0]`).

#### Starter Code Skeleton

```java
public class ArrayTypesLab {
  public static void main(String[] args) {
    // TODO 1: Declare and instantiate prices (double[], length 4)

    // TODO 2: Declare and instantiate attendance (boolean[], length 3)

    // TODO 3: Declare and instantiate students (String[], length 6)

    // TODO 4: Declare and instantiate scores (int[], length 8)

    // TODO 5: Print each array's length and element at index 0

  }
}
```

<details markdown="block">
<summary>Expected Output for Task 1</summary>

```text
prices length: 4, default element[0]: 0.0
attendance length: 3, default element[0]: false
students length: 6, default element[0]: null
scores length: 8, default element[0]: 0
```
</details>

---

### Task 2: Designing an Array-Backed Class (`ScoreBoard.java`)
Medium
{: .label .label-yellow }

Combining **Unit 3 (Creating Classes)** with **Unit 4 (1D Arrays)**, build a class `ScoreBoard` that tracks integer scores for a fixed number of players.

#### Requirements
1. **Private Instance Variable:**
   * `private int[] scores;`
2. **Overloaded Constructors:**
   * `public ScoreBoard(int numPlayers)` — Initializes `scores` to a new `int[]` of length `numPlayers`. *(Defensive check: if `numPlayers < 0`, throw `new IllegalArgumentException("Number of players cannot be negative.");`)*
   * `public ScoreBoard(int[] existingScores)` — Initializes `this.scores` to reference `existingScores`.
3. **Accessor & Mutator Methods:**
   * `public int getNumPlayers()` — Returns the number of players (`scores.length`).
   * `public int getScore(int index)` — Returns the score at `index`.
   * `public void setScore(int index, int newScore)` — Updates `scores[index]` to `newScore` **only if** `index` is within valid bounds (`index >= 0 && index < scores.length`).

#### Starter Code Skeleton (`ScoreBoard.java`)

```java
public class ScoreBoard {

  // TODO 1: Declare private int[] scores;


  // TODO 2: Constructor taking int numPlayers (with negative-size validation)


  // TODO 3: Overloaded constructor taking int[] existingScores


  // TODO 4: Write getNumPlayers()


  // TODO 5: Write getScore(int index)


  // TODO 6: Write setScore(int index, int newScore) with bounds validation

}
```

#### Client Verification (`ScoreBoardRunner.java`)

```java
public class ScoreBoardRunner {
  public static void main(String[] args) {
    // Test Constructor 1 (by size)
    ScoreBoard game1 = new ScoreBoard(4);
    System.out.println("Game 1 players: " + game1.getNumPlayers());
    System.out.println("Player 0 initial score: " + game1.getScore(0));

    game1.setScore(0, 150);
    game1.setScore(3, 275);
    game1.setScore(4, 999); // Out of bounds — should be safely ignored!
    System.out.println("Player 0 updated score: " + game1.getScore(0));
    System.out.println("Player 3 updated score: " + game1.getScore(3));

    // Test Constructor 2 (existing array)
    int[] tournamentScores = new int[6];
    tournamentScores[2] = 420;

    ScoreBoard game2 = new ScoreBoard(tournamentScores);
    System.out.println("Game 2 players: " + game2.getNumPlayers());
    System.out.println("Game 2 Player 2 score: " + game2.getScore(2));
  }
}
```

<details markdown="block">
<summary>Expected Output for Task 2</summary>

```text
Game 1 players: 4
Player 0 initial score: 0
Player 0 updated score: 150
Player 3 updated score: 275
Game 2 players: 6
Game 2 Player 2 score: 420
```
</details>

---

### Task 3 (Challenge): Aliasing Detective Experiment
Hard
{: .label .label-red }

Add the following lines to the bottom of `ScoreBoardRunner.java`:

```java
tournamentScores[2] = 999;
System.out.println("After mutating tournamentScores[2], Game 2 Player 2 score: " + game2.getScore(2));
```

1. **Predict** what will be printed before running the program.
2. Run the program and explain **why** `game2.getScore(2)` changed even though you never called `game2.setScore(...)`.
3. **Bonus Design Question:** How could you modify the constructor `public ScoreBoard(int[] existingScores)` (using a `for` loop from Unit 2) so that `ScoreBoard` creates its own independent **defensive copy** of the array instead of aliasing `existingScores`?

<details markdown="block">
<summary>Explanation & Defensive Copy Solution (Task 3)</summary>

**Output:**
```text
After mutating tournamentScores[2], Game 2 Player 2 score: 999
```

**Why:** `this.scores = existingScores;` stores a reference to the **same** array object in memory. Mutating `tournamentScores[2]` mutates the shared array on the heap.

**Defensive Copy Constructor:**
```java
public ScoreBoard(int[] existingScores) {
  this.scores = new int[existingScores.length];
  for (int i = 0; i < existingScores.length; i++) {
    this.scores[i] = existingScores[i];
  }
}
```
With a defensive copy, `game2` owns its own separate array on the heap, so mutating `tournamentScores` later will **not** affect `game2`!
</details>

---

## Self-Check Questions & AP Exam Tips

1. **Which of the following statements will compile without error?**
   * A. `int[] nums = 10;`
   * B. `int[] nums = new double[10];`
   * C. `double[] nums = new double[10];`
   * D. `int[] nums = new int[10.0];`
   * *Answer:* Only **C** compiles. (A assigns a primitive `int` to an array reference; B has mismatched element types `int[]` vs `double[]`; D passes a `double` instead of an `int` for the array size.)

2. **What is the difference between `arr.length` and `str.length()`?**
   * *Answer:* `arr.length` is a `public final` instance variable (no parentheses) on an array object. `str.length()` is a method call (with parentheses) on a `String` object.

3. **If `String[] words = new String[5];`, what are the valid indices and what is the value of `words[4]`?**
   * *Answer:* Valid indices are `0, 1, 2, 3, 4` (`0` through `words.length - 1`). Because `String` is a reference type, every slot defaults to `null`, so `words[4]` is `null`. Accessing `words[5]` throws an `ArrayIndexOutOfBoundsException` at runtime.

4. **AP Exam Tip (Arrays as Instance Variables):**
   * Declaring `private int[] data;` inside a class initializes `data` to `null` until a constructor assigns it a real array (`new int[size]` or an existing array parameter). Calling `data.length` before instantiating `data` throws a `NullPointerException`!

---

## Looking Ahead to Unit 4 Lab 2
In this lab, you learned how to declare, instantiate, and encapsulate 1D arrays and read their `.length`. In **[Unit 4 Lab 2: Initializer Lists, Traversals & 1D Array Algorithms](unit4_lab2_array_traversals.html)**, you will use **initializer lists**, **index access**, and **loops** to traverse and transform 1D arrays!
