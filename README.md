# JavaScript Async Flow Exercises

This repository contains exercises to understand JavaScript's asynchronous execution model, including synchronous code, setTimeout (macrotasks), Promises (microtasks), and async/await.

## Prerequisites

- Node.js installed on your machine
- Basic understanding of JavaScript

## How to Run

Run the exercises using Node.js:

```bash
node async-flow-exercises.js
```

## Exercise Breakdown

### Step 1: Understanding Synchronous Execution
**Concept:** JavaScript executes code line by line in order.

**Expected Output:**
```
A
B
C
```

### Step 2: Introduction to setTimeout (Macrotask)
**Concept:** `setTimeout` schedules a callback to run after the specified delay. Even with 0ms delay, it's added to the macrotask queue and runs after the current call stack is empty.

**Expected Output:**
```
Start
End
Timeout
```

### Step 3: Introduction to Promises (Microtask)
**Concept:** Promises use the microtask queue. Microtasks have higher priority than macrotasks and run after the current call stack but before the next macrotask.

**Expected Output:**
```
Start
End
Promise
```

### Step 4: Microtask vs Macrotask Comparison
**Concept:** When both microtasks and macrotasks are scheduled, microtasks always execute before macrotasks.

**Expected Output:**
```
Start
End
Promise
Timeout
```

### Step 5: Async/Await Flow
**Concept:** `async` functions return Promises. `await` pauses function execution until the Promise resolves, but the rest of the code continues to run.

**Expected Output:**
```
3
1
4
2
```

### Step 6: Advanced Flow Challenge
**Concept:** Combining synchronous code, macrotasks (setTimeout), and microtasks (Promises) to test understanding of the Event Loop.

**Code:**
```javascript
console.log("A");

setTimeout(() => {
  console.log("B");
}, 0);

Promise.resolve().then(() => {
  console.log("C");
});

console.log("D");
```

**Expected Output:**
```
A
D
C
B
```

**Explanation:**
1. `"A"` - Synchronous, executes immediately
2. `"D"` - Synchronous, executes immediately after `"A"`
3. `"C"` - Microtask (Promise), runs after synchronous code but before macrotasks
4. `"B"` - Macrotask (setTimeout), runs after microtasks complete

## Event Loop Priority Order

1. **Synchronous code** - Runs first, line by line
2. **Microtasks** - Promises, queueMicrotask - Run after each synchronous operation
3. **Macrotasks** - setTimeout, setInterval, setImmediate - Run after microtasks are empty

## Key Concepts

- **Call Stack:** Where synchronous code executes
- **Microtask Queue:** High-priority queue for Promises
- **Macrotask Queue:** Lower-priority queue for setTimeout, etc.
- **Event Loop:** Continuously checks if call stack is empty, then processes microtasks, then macrotasks

## Submission Guidelines

To submit your work:
1. Fork this repository or create your own
2. Add your solutions if modified
3. Push to GitHub
4. Share the repository link
