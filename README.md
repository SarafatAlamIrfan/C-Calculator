# C-Calculator 🧮

A versatile, menu-driven Scientific Calculator written in C. This program provides a wide range of mathematical utilities ranging from standard arithmetic operations to advanced scientific, trigonometric, logarithmic, and combinatorial functions.

---

## 📌 Features

### 1. Basic Arithmetic Operations
- **Addition (`+`)**
- **Subtraction (`-`)**
- **Multiplication (`*`)**
- **Division (`/`)** (Includes division-by-zero checks)
- **Modulus / Remainder (`%`)**

### 2. Trigonometric & Inverse Functions
- **Trigonometric Functions:** Sine ($\sin$), Cosine ($\cos$), Tangent ($	an$) — *(Input in radians)*
- **Inverse Trigonometric Functions:** $ rcsin$, $ rccos$, $ rctan$ — *(Displays output in both radians and degrees with domain range checks)*

### 3. Logarithmic & Exponential Functions
- **Natural Logarithm ($\ln / \log_e$)**
- **Base-10 Logarithm ($\log_{10}$)**
- **Exponential ($e^x$)**

### 4. Advanced Scientific Functions
- **Square Root ($\sqrt{x}$)** & **Cube Root ($\sqrt[3]{x}$)**
- **Power ($x^y$)**
- **Factorial ($n!$)**
- **Absolute Value ($|x|$)**
- **Permutations ($nPr$)** & **Combinations ($nCr$)**

### 5. Utility & State Management
- **Result Chaining / Continuous Calculation:** Stores previous decimal and integer calculation results for chained operations.
- **Memory Clear:** Resets stored results and states to start fresh.
- **Menu-Driven CLI:** Simple and intuitive interactive console menu.

---

## 🛠️ System Design & Architecture

The application adopts a modular function architecture, isolating calculation logic and input handling into dedicated functions:

- **`menu()`**: Displays choices and captures user navigation inputs.
- **Calculation Modules**: Separate functions (`addition()`, `subtraction()`, `sine()`, `npr()`, `ncr()`, etc.) handle user prompts, parameter collection, error validation, and output presentation.
- **`factorialReturn()`**: Auxiliary helper function used internally to evaluate factorials for combinatorial functions ($nPr$ / $nCr$).
- **`clear()`**: Clears global memory registers (`result`, `intResult`, and state flag `k`).

---

## 📋 Prerequisites & Compilation

### Requirements
- A standard C compiler (GCC, Clang, MSVC, MinGW, etc.)
- C Standard Libraries: `<stdio.h>`, `<math.h>`, `<stdlib.h>`, `<conio.h>`

### Compilation

Using GCC on Windows / Linux / macOS:

```bash
gcc -o c_calculator main.c -lm
```

---

## 🚀 Usage Guide

1. **Run the compiled executable:**
   ```bash
   ./c_calculator
   ```
2. **Navigate the Menu:**
   - Enter the number corresponding to your desired operation from the interactive menu.
3. **Continuous Calculation:**
   - Performing an arithmetic operation sets an internal state flag (`k=1`), allowing you to perform subsequent operations on the existing result directly.
   - Select option **22 (Clear)** to clear existing calculations and start a new calculation chain.
4. **Exit:**
   - Choose option **23 (Exit)** to terminate the program.

---

## 👥 Contributors

- **Miftahul Islam Tashfin** [https://github.com/tashfinn]
- **Md Sarafat Alam Mozumder** [https://github.com/SarafatAlamIrfan/] 
- **Sadia Islam Dia** [https://github.com/SadiaIslamDia]

---

## 🔮 Future Enhancements

- **Complex Number Calculations:** Support operations ($+,-,	imes,\div$) on complex numbers in $a+bi$ form.
- **User-Defined Functions:** Allow dynamic formula evaluation based on custom user inputs.
- **Memory Bank:** Implement memory store/recall features ($M+$, $M-$, $MR$).
- **Unit Conversions:** Add built-in conversion utilities (e.g., Temperature, Length, Mass).
- **Symbolic Math & Graphing Integration:** Export data points to terminal-based or external plotting tools.
