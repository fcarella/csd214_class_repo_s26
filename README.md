***

# CSD214: Programming Concepts II - Class Repository

This repository serves as a centralized collection of code examples, lecture materials, and architectural demonstrations for the CSD214 course. It is designed to take students from foundational Java collections through to advanced enterprise design patterns.

## 🚀 Project Structure

The source code is organized into two main learning modules:

### 1. Java Collections Framework (`csd214.collections`)
This package contains demonstrations of how Java manages data in memory and persists it to disk.
*   **`Arrays.java`**: Standard fixed-size arrays and multi-dimensional matrix operations.
*   **`Collections.java`**: A comprehensive guide to `List`, `Set`, and `Map` (HashMap) interfaces.
*   **`TraverseCollection.java`**: Demonstrates the four ways to loop through data:
    1. Standard for-loop (Index)
    2. For-each loop
    3. Iterators (Safe removal)
    4. Streams/Aggregate Operations (Modern Java)
*   **`FindDups.java`**: Logic for using `HashSet` to filter unique values.
*   **`ArrayListObjectPersistence.java`**: Demonstrates how to save and load Java objects using `ObjectOutputStream` and `ObjectInputStream`.

### 2. SOLID Design Principles (`csd214.solid_lecture`)
This module provides "Before and After" code examples to illustrate the SOLID principles of Object-Oriented Design.

#### **S - Single Responsibility Principle (SRP)**
*   **Bad Implementation**: An `Employee` class that handles its own business logic (salary/tax) and its own database persistence.
*   **Good Implementation**: Decoupled architecture where:
    *   `Employee` is a simple POJO (Data).
    *   `EmployeeService` handles calculations (Logic).
    *   `EmployeeDAO` handles database operations (Persistence).

#### **O - Open/Closed Principle (OCP)**
*   **Bad Implementation**: A salary calculator that uses `if/else` checks for employee types. Adding a new type requires modifying existing code, risking regressions.

## 🛠 Prerequisites

*   **Java JDK**: Version 26 (Targeted in `pom.xml`)
*   **Maven**: 3.6+
*   **IDE**: IntelliJ IDEA Ultimate (Recommended for UML and JPA Buddy support)

## 📦 Build Instructions

To compile the project and verify dependencies:

```bash
mvn clean compile
```

## 📚 Educational Path
This repository follows the CSD214 Roadmap:
1.  **Phase 1**: Mastery of POJOs and basic Data Structures.
2.  **Phase 2**: Transition from "Scripts" to "Systems" using SOLID principles.
3.  **Phase 3**: Decoupling UI from Logic via the DTO and Repository patterns.

---
**Course Instructor**: F. Carella  
**Academic Year**: 2025-2026