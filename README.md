# C++ Constant Folding Optimizer IDE

A mini compiler optimization tool built in C++ with a modern web based IDE interface. This project demonstrates core compiler optimization techniques including Lexical Analysis, Constant Folding, Constant Propagation, and Algebraic Simplification.

The optimizer takes simple C++ style assignment statements as input, analyzes them, applies compile time optimizations, and generates optimized code.

## Features

### Lexical Analysis

Generates tokens from source code.

Example:

```cpp
int a = 5 + 10;
```

Tokens:

```text
Keyword : int
Identifier : a
Assignment : =
Number : 5
Operator : +
Number : 10
Semicolon : ;
```

### Constant Folding

Evaluates constant expressions during compilation.

Input:

```cpp
int a = 5 + 10;
```

Output:

```cpp
int a = 15;
```

### Constant Propagation

Replaces variables with known constant values.

Input:

```cpp
int a = 15;
int b = a + 5;
```

Output:

```cpp
int a = 15;
int b = 20;
```

### Algebraic Simplification

Simplifies unnecessary expressions.

Examples:

```cpp
x + 0 → x
x - 0 → x
x * 1 → x
1 * x → x
x / 1 → x
x * 0 → 0
0 * x → 0
```

### Symbol Table Generation

Stores and displays known constant values.

Example:

```text
a = 15
b = 20
```

### Optimization Logs

Displays every optimization performed.

Example:

```text
5 + 10 folded to 15
a propagated as 15
x * 1 simplified to x
```

### Statistics Dashboard

Tracks optimization counts.

Example:

```text
Constant Folding Applied: 3
Constant Propagation Applied: 2
Algebraic Simplification Applied: 4
Total Optimizations: 9
```

### Web IDE Interface

The project includes a modern compiler style web interface featuring:

* Source Code Editor
* Optimized Code Viewer
* Token Viewer
* Optimization Logs
* Symbol Table
* Statistics Panel
* Full Compiler Output

---

## Project Architecture

```text
User Input
     │
     ▼
Lexical Analyzer
     │
     ▼
Constant Propagation
     │
     ▼
Algebraic Simplification
     │
     ▼
Constant Folding
     │
     ▼
Optimized Code Generation
     │
     ▼
Symbol Table + Logs + Statistics
```

---

## Project Structure

```text
cpp-Constant-Folding-Optimizer
│
├── cpp-engine
│   ├── main.cpp
│   ├── lexer.cpp
│   ├── lexer.h
│   ├── optimizer.cpp
│   ├── optimizer.h
│   └── optimizer.exe
│
├── frontend
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── server
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## Technologies Used

### Backend

* C++
* Standard Template Library (STL)

### Frontend

* HTML5
* CSS3
* JavaScript

### Middleware

* Node.js
* Express.js

### Version Control

* Git
* GitHub

---

## Installation

### Clone Repository

```bash
git clone https://github.com/muffin-123/cpp-Constant-Folding-Optimizer.git
```

### Navigate to Project

```bash
cd cpp-Constant-Folding-Optimizer
```

### Compile Optimizer

```bash
cd cpp-engine

g++ main.cpp lexer.cpp optimizer.cpp -o optimizer
```

### Install Node Dependencies

```bash
cd ../server

npm install
```

### Start Server

```bash
npm start
```

### Open Browser

```text
http://localhost:3000
```

---

## Sample Input

```cpp
int a = 5 + 10;
int b = a + 5;
int c = x * 1;
int d = y + 0;
int e = z * 0;
```

---

## Sample Optimized Output

```cpp
int a = 15;
int b = 20;
int c = x;
int d = y;
int e = 0;
```

---

## Learning Outcomes

This project demonstrates:

* Compiler Design Fundamentals
* Lexical Analysis
* Symbol Table Management
* Compile Time Optimization
* Constant Folding
* Constant Propagation
* Algebraic Simplification
* Web Based IDE Development
* C++ and JavaScript Integration

---

## Future Enhancements

* Syntax Analysis (Parser)
* Parse Tree Visualization
* Semantic Analysis
* Dead Code Elimination

https://github.com/user-attachments/assets/0cd8d33c-8211-437e-9452-90153083c989


* Common Subexpression Elimination
* Strength Reduction
* Intermediate Code Generation
* Assembly Code Generation
* Monaco Editor Integration
* File Upload and Download Support

---


