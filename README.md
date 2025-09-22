# Reverse a Linked List using Stack in Java

This repository contains a simple Java program that demonstrates how to **reverse a singly linked list** using a **stack**.

---

## 📖 Description
The program:
- Implements a custom `Node` class for linked list elements.
- Supports insertion of nodes at the back of the list.
- Prints the linked list before and after reversal.
- Reverses the linked list by pushing nodes onto a stack and then re-linking them in reverse order.

---

## 🚀 Features
- Insert nodes into the linked list.
- Display the linked list.
- Reverse the linked list using a stack.
- Simple and clean implementation.

---

## 📝 Code Overview
- **`Node` class**: Represents each element in the linked list with `data` and `next`.
- **`insert_back(int value)`**: Adds a new node at the end of the linked list.
- **`printlist(Node temp)`**: Prints the linked list starting from a given node.
- **`reverseLL()`**: Reverses the linked list using a stack.
- **`main` method**: Demonstrates the insertion, printing, and reversing.

---

## 📂 Example Execution

### Input
    ```markdown
    Given linked list
    1 2 3 4
    Reversed linked list
    4 3 2 1
    
---

# Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git

# Navigate to the project directory
cd `<your-repo-name>`

# Compile the program
javac GFG.java

# Run the program
java GFG

---

- This approach uses an extra stack for reversal.
- The time complexity is O(n).
- The space complexity is also O(n) due to stack usage.

---

License 📜

This project is open source under the MIT License.

---

This code was created by Kristijan Jordanovski.
