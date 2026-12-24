# Stack Application Using C++ Templates

## Project Overview

This project implements a menu-driven Stack Application using **C++ Class Templates**. It demonstrates how a single generic stack class can handle multiple data types without writing separate stack implementations for each type.

The application supports Integer, Character, Float, Double, and String stacks using a fixed-size array.

## Features

- **Template-Based Implementation:** A single class template supports multiple data types.
- **Push Operation:** Inserts an element into the stack.
- **Pop Operation:** Removes the top element from the stack.
- **Display Operation:** Displays all elements currently stored in the stack.
- **Stack Overflow Handling:** Prevents insertion when the stack reaches its maximum capacity.
- **Stack Underflow Handling:** Prevents deletion when the stack is empty.
- **Multiple Stack Management:** Maintains independent stacks for five different data types.
- **Continue Existing Stack:** Allows users to retain previously stored elements.
- **Create New Stack:** Resets the selected stack and discards its previous elements.
- **Main Menu Navigation:** Allows users to return to the main menu from the submenu.

## Supported Data Types

| Option | Data Type |
|---|---|
| 1 | Integer (`int`) |
| 2 | Character (`char`) |
| 3 | Float (`float`) |
| 4 | Double (`double`) |
| 5 | String (`string`) |

## Stack Operations

The application follows the **LIFO (Last In, First Out)** principle.

1. **Push:** Adds a new element to the top of the stack.
2. **Pop:** Removes the most recently inserted element.
3. **Display:** Displays the elements stored in the stack.
4. **Main Menu:** Returns to the data-type selection menu.

## Technologies Used

- Programming Language: C++
- Concept: Class Templates
- Data Structure: Stack
- Memory Storage: Fixed-Size Array
- Compiler: GCC
- IDE: Visual Studio Code

## Implementation Details

- Uses a class template to implement a generic stack.
- Uses an array of size 5 to store stack elements.
- Maintains a `TOP` variable to track the topmost element.
- Initializes `TOP = -1` to represent an empty stack.
- Uses Boolean tracking variables to identify previously opened stacks.
- Implements a `clear()` function to reset the selected stack.

## Sample Output

```text
--------STACK APPLICATION--------

1. Integer stack
2. Character stack
3. Float stack
4. Double stack
5. String stack
6. Exit

Enter your choice: 1

1. Push
2. Pop
3. Display Stack
4. Main menu

Enter your choice: 1

Enter value to push:
100
```

## Learning Outcomes

Through this project, I gained practical knowledge of:

- C++ Class Templates and Generic Programming.
- Stack Data Structure and LIFO principle.
- Array-based stack implementation.
- Template-based code reusability.
- Overflow and underflow conditions.
- Managing multiple objects of different data types.
- Menu-driven programming and function implementation.

## How to Compile and Run

Using GCC:

**Compile:**

```bash
c++ "menu_based stack" -o stack
```

**Run (Windows):**

```bash
.\stack.exe
```

## Author

**Santhosh Rajendran**

GitHub: [raj-santhosh](https://github.com/raj-santhosh)

## Repository

[IMPLEMENT-STACK-APPLICATION-USING-TEMPLATES](https://github.com/raj-santhosh/IMPLEMENT-STACK-APPLICATION-USING-TEMPLATES)
