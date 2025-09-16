
# C Programming Collection

A comprehensive collection of **284 C programs** organized by topic and difficulty level. This repository contains well-documented, practical C programming examples covering fundamental concepts to advanced topics.

## 📊 Repository Statistics

- **Total Programs**: 284
- **Categories**: 12
- **Language**: C
- **Last Updated**: September 2025

## 📁 Directory Structure

### 01_Basics (10 programs)
Basic C programming concepts and simple programs
- `hello_ganesh.c` - Basic "Hello World" program
- `character_input.c` - Character input/output examples
- `countdown_loop.c` - Countdown loop implementation
- `hello_loop_dynamic.c` - Dynamic loop examples
- `hello_loop_fixed.c` - Fixed loop implementations
- `hello_numbered_loop.c` - Numbered loop patterns
- `hello_repeat_sequence.c` - Repeat sequence examples
- `number_display_loop.c` - Number display loops
- `number_loop_fixed.c` - Fixed number loops
- `number_repeat_loop.c` - Repeat number loops

### 02_Control_Structures (15 programs)
Control flow statements and conditional logic
- `even_factor_display.c` - Even factor display
- `even_odd_checker.c` - Even/odd number checker
- `even_odd_checker_detailed.c` - Detailed even/odd checker
- `even_odd_checker_optimized.c` - Optimized even/odd checker
- `factor_display_negative_handling.c` - Factor display with negative handling
- `linked_list_sorted_insert_negative.c` - Linked list with negative numbers
- `linked_list_sorted_insert_unique_negative.c` - Unique sorted insert with negatives
- `negative_positive_sequence.c` - Negative/positive sequence handling
- `negative_positive_sequence_optimized.c` - Optimized sequence handling
- `negative_sequence.c` - Negative sequence processing
- `number_sequence_ascending.c` - Ascending number sequences
- `number_sequence_descending.c` - Descending number sequences
- `number_sequence_descending_simple.c` - Simple descending sequences
- `number_sequence_descending_vertical.c` - Vertical descending display
- `number_sequence_loop.c` - Number sequence loops

### 03_Functions_Recursion (21 programs)
Function definitions, calls, and recursive programming
- `addition_loop.c` - Addition using loops
- `addition_recursive.c` - Recursive addition
- `factorial_calculator.c` - Factorial calculation
- `factorial_loop.c` - Factorial using loops
- `factorial_recursive_expression.c` - Recursive factorial with expressions
- `factorial_recursive_parameter.c` - Parameterized recursive factorial
- `factorial_recursive_parameter_optimized.c` - Optimized recursive factorial
- `factorial_recursive_post_decrement.c` - Post-decrement recursive factorial
- `factorial_recursive_pre_decrement.c` - Pre-decrement recursive factorial
- `factorial_recursive_static.c` - Static recursive factorial
- `factorial_reverse_loop.c` - Reverse factorial loop
- `factorial_unsigned_long.c` - Unsigned long factorial
- `factorial_unsigned.c` - Unsigned factorial
- `factorial_while_loop.c` - While loop factorial
- `factorial_with_error_handling.c` - Factorial with error handling
- `function_call_loop.c` - Function call loops
- `recursive_function_basic.c` - Basic recursive functions
- `recursive_function_conditional.c` - Conditional recursive functions
- `recursive_function_conditional_limited.c` - Limited conditional recursion
- `recursive_function_infinite.c` - Infinite recursion examples
- `recursive_function_static.c` - Static recursive functions

### 04_Arrays_Strings (85 programs)
Array operations, string manipulation, and character processing
- Array initialization and traversal
- String length calculation and manipulation
- Character counting and replacement
- String reversal and palindrome checking
- Array sorting and searching algorithms
- String comparison and concatenation
- Pattern matching and string analysis

### 05_Pointers_Memory (9 programs)
Pointer arithmetic, memory management, and dynamic allocation
- Pointer basics and arithmetic
- Memory allocation and deallocation
- Pointer to pointer operations
- Dynamic memory management
- Memory leak prevention

### 06_File_IO (22 programs)
File input/output operations and file handling
- File creation and opening
- Reading and writing files
- File size calculation
- Character-by-character file processing
- File append operations
- Error handling in file operations

### 07_Data_Structures (70 programs)
Implementation of various data structures
- **Linked Lists**: Singly, doubly, and circular linked lists
- **Binary Search Trees**: Insertion, traversal, and searching
- **Stacks and Queues**: Array and linked list implementations
- **Sorting Algorithms**: Bubble, selection, insertion, merge, quick sort
- **Searching Algorithms**: Linear and binary search
- **Tree Traversals**: Inorder, preorder, postorder
- **Graph Algorithms**: Basic graph operations

### 08_Mathematical (11 programs)
Mathematical computations and algorithms
- Prime number checking
- Perfect number identification
- Fibonacci sequence generation
- Mathematical series calculations
- Number theory applications

### 09_Patterns (15 programs)
Pattern printing and visual output
- Star patterns
- Number patterns
- Character patterns
- Pyramid and diamond patterns
- Spiral patterns

### 10_Number_Theory (19 programs)
Advanced number theory concepts
- Armstrong number checking
- Strong number verification
- Magic number identification
- Disarium number checking
- Niven number validation
- Generic root calculation

### 11_Encryption_Security (6 programs)
Encryption, decryption, and security algorithms
- Basic string encryption
- XOR encryption/decryption
- Key-based encryption
- ASCII-based encryption
- Security algorithms

### 12_Utilities (1 program)
Utility functions and helper programs
- General utility functions

## 🚀 Getting Started

### Prerequisites
- C compiler (GCC, Clang, or MSVC)
- Text editor or IDE
- Terminal/Command Prompt

### Compilation
```bash
# Compile a single program
gcc filename.c -o output_name

# Example
gcc 01_Basics/hello_ganesh.c -o hello_ganesh
./hello_ganesh
```

### Running Programs
```bash
# Navigate to the specific folder
cd 01_Basics

# Compile and run
gcc hello_ganesh.c -o hello_ganesh
./hello_ganesh
```

## 📚 Learning Path

### Beginner Level
1. Start with `01_Basics/` - Learn basic C syntax
2. Move to `02_Control_Structures/` - Understand control flow
3. Practice `03_Functions_Recursion/` - Master functions

### Intermediate Level
4. Explore `04_Arrays_Strings/` - Work with data structures
5. Study `05_Pointers_Memory/` - Understand memory management
6. Learn `06_File_IO/` - Handle file operations

### Advanced Level
7. Master `07_Data_Structures/` - Implement complex structures
8. Solve `08_Mathematical/` - Mathematical algorithms
9. Create `09_Patterns/` - Visual programming
10. Analyze `10_Number_Theory/` - Advanced number concepts
11. Secure `11_Encryption_Security/` - Security programming

## 🔧 Features

- **Well-Documented Code**: Each program includes comments explaining the logic
- **Modular Design**: Programs are organized by functionality
- **Progressive Difficulty**: From basic to advanced concepts
- **Practical Examples**: Real-world applicable programs
- **Error Handling**: Many programs include error checking
- **Optimized Solutions**: Multiple approaches to solve problems

## 📖 Code Examples

### Basic Hello World
```c
#include<stdio.h>
int main()
{
    printf("Hello, World!\n");
    return 0;
}
```

### Factorial Calculation
```c
#include<stdio.h>
int factorial(int n)
{
    if(n <= 1)
        return 1;
    return n * factorial(n-1);
}
```

### Linked List Node
```c
typedef struct node
{
    int data;
    struct node *next;
} NODE;
```

## 🤝 Contributing

This is a personal learning collection. Feel free to:
- Study the code
- Use as reference
- Suggest improvements
- Learn from the implementations

## 📝 Notes

- All programs are tested and working
- Code follows C99 standard
- Programs are optimized for learning
- Comments explain complex logic
- Variable names are descriptive

## 🏆 Skills Demonstrated

- **C Programming Fundamentals**
- **Data Structures & Algorithms**
- **Memory Management**
- **File I/O Operations**
- **Mathematical Programming**
- **Pattern Recognition**
- **Security Programming**
- **Problem-Solving Techniques**

## 📅 Last Updated

September 2025 - Complete reorganization and documentation

---

**Happy Coding! 🚀**

*This collection represents a comprehensive journey through C programming, from basic concepts to advanced implementations. Each program is designed to teach specific concepts while building practical programming skills.*