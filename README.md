# 🚀 MyStr — Custom C++ String Class (From Scratch)

A fully custom implementation of a dynamic string class in C++ built using low-level memory management (`char*`) instead of STL `std::string`.

Designed to demonstrate deep understanding of:

* Dynamic memory allocation
* Operator overloading
* Data structures & algorithms
* Object-oriented programming
* Standard string manipulation internals

---

## 📌 Overview

`MyStr` is a feature-rich custom string class that mimics and extends many capabilities of `std::string`, while giving full control over memory and performance.

This project is ideal for:

* Students mastering C++ fundamentals
* Developers interested in low-level string handling
* Interview preparation for system-level roles

---

## ✨ Features

### 🔹 Core Functionality

* Dynamic memory handling using `char*`
* Deep copy semantics (copy constructor + assignment operator)
* Destructor for safe memory cleanup

### 🔹 Element Access

* `at()`, `operator[]`
* `front()`, `back()`
* `c_str()`

### 🔹 Capacity Management

* `size()`, `empty()`, `capacity()`
* `resize()`, `reserve()`, `shrink_to_fit()`

### 🔹 Modifiers

* `insert()`, `erase()`
* `append()`, `replace()`
* `push_back()`, `pop_back()`
* `clear()`, `swap()`

### 🔹 Advanced String Operations

* `find()`, `rfind()`
* `find_all()`, `AllSubString()`
* `starts_with()`, `ends_with()`, `contains()`

### 🔹 Case Conversion

* `ToUpper()`, `ToLower()`

### 🔹 Utilities

* `Trim()`
* `Split()` and `tokenize()`
* `stoi()`, `stof()`, `itos()`

### 🔹 Operator Overloading

* `+`, `+=`
* `==`, `!=`, `<`, `>`, `<=`, `>=`
* Stream operators (`<<`, `>>`)

---

## 🛠️ Installation

Clone the repository:

```bash
git clone https://github.com/abdullahXcode/custom-string-class-mystr-in-cpp.git
cd custom-string-class-mystr-in-cpp
```

---

## ⚙️ Usage

### 1. Include the Header

```cpp
#include "MyStr.h"
```

---

### 2. Basic Example

```cpp
#include <iostream>
#include "MyStr.h"
using namespace std;

int main()
{
    MyStr s1("Hello");
    MyStr s2(" World");

    MyStr s3 = s1 + s2;

    cout << s3 << endl;   // Output: Hello World

    s3.push_back('!');
    cout << s3 << endl;   // Output: Hello World!

    return 0;
}
```

---

### 3. Advanced Example

```cpp
MyStr text("  C++ Programming  ");

MyStr trimmed = text.Trim();
cout << trimmed << endl;   // "C++ Programming"

int count;
MyStr* parts = trimmed.Split(' ', count);

for(int i = 0; i < count; i++)
    cout << parts[i] << endl;
```

---

## 🧠 Design Highlights

* **Manual Memory Management**
  Uses `new` and `delete[]` to control allocation and avoid STL dependencies.

* **Deep Copy Safety**
  Prevents shallow copy issues through custom copy constructor and assignment.

* **Operator Overloading**
  Enables natural syntax similar to built-in types.

* **Extensive API Surface**
  Covers most real-world string operations from scratch.

---

## ⚠️ Limitations

* No UTF-8 / Unicode support
* No move semantics (C++11 optimization not included)
* Capacity management is simplified
* Error handling uses console messages instead of exceptions

---

## 📈 Future Improvements

* Add move constructor and move assignment
* Implement exception-safe design
* Improve performance using capacity growth strategies
* Add iterator support
* Unicode compatibility

---

## 📄 License (MIT)

```
MIT License

Copyright (c) 2026

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files, to deal in the Software
without restriction, including without limitation the rights to use, copy,
modify, merge, publish, distribute, sublicense, and/or sell copies.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND.
```

---

## 🤝 Contributing

Contributions are welcome.

* Fork the repo
* Create a feature branch
* Submit a pull request

---

## 💡 Author

**Muhammad Abdullah**
C++ Developer | Systems Programming Enthusiast

---

## ⭐ Final Note

This project reflects strong fundamentals in low-level programming and is a solid demonstration of understanding how high-level abstractions like `std::string` work internally.

If you found this useful, consider giving it a ⭐ on GitHub.
