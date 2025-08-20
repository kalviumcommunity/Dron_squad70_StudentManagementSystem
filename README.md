# Student Management System - Java Project

## Steps to Setup, Compile, and Run

### 1. Install JDK

* First, make sure that **Java JDK (17 or latest)** is installed on your system.
* To check, run:

  ```bash
  java -version
  javac -version
  ```

### 2. Project Structure

The project folder structure should look like this:

```
Dron_squad70_studentManagementSystem/
└── src/
    └── com/
        └── school/
            ├── Main.java
```

### 3. Fix Package Declaration

* At the top of `Main.java`, write:

  ```java
  package com.school;
  ```
* Remove the incorrect line (`package src.com.school;`).

### 4. Navigate to the `src` Directory

In VS Code terminal or CMD, go to the `src` folder:

```bash
cd c:\Users\jager\Desktop\Dron_squad70_studentManagementSystem\src
```

### 5. Compile the Program

* Compile with:

  ```bash
  javac com/school/Main.java
  ```

### 6. Run the Program

* Run the program using the package name:

  ```bash
  java com.school.Main
  ```

### 7. Output

If everything is correct, the output will be:

```
Welcome to the School Management System
```

### 8. Troubleshooting

* If you see `NoClassDefFoundError` → it means the package declaration is wrong.
* If you see `file not found` → make sure you are inside the `src` folder when running the commands.

---

✅ Now the project will compile and run successfully without errors.
