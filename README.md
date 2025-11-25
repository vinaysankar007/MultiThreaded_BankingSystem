
# **MultiThreaded Banking System**

A Java-based console application that simulates a banking system with support for multithreading, admin/customer menus, ATM simulation, and basic account operations.

---

## 🚀 **Features**

### **👤 Customer Features**

* Create new account
* Check balance
* Deposit money
* Withdraw money
* Transfer money
* View account details

### **🛠 Admin Features**

* View all accounts
* Delete account
* Search accounts
* Manage customer data

### **🏧 ATM Simulation**

* Concurrent ATM operations
* Thread-safe database access
* Demonstrates Java multithreading with synchronization

### **📦 Architecture**

* `MainMenu` – entry point
* `Database` – in-memory account store
* `Account` – model class
* `CustomerMenu`, `AdminMenu` – menu handlers
* `AtmSimulation` – multithreading demo

---

## 📁 **Project Structure**

```
src/
 └── com/
      └── bankingSystem/
           ├── MainMenu.java
           ├── Database.java
           ├── TestDatabase.java
           ├── menu/
           │      ├── AdminMenu.java
           │      ├── CustomerMenu.java
           │      └── AtmSimulation.java
           └── model/
                  └── Account.java
```

---

## 🧵 **Multithreading Used**

* Multiple ATM threads accessing the same account
* Synchronization blocks to prevent race conditions
* Thread-safe read/write operations

---

## 🛠 **How to Compile**

Run inside project directory:

```
javac -d bin src/com/bankingSystem/*.java src/com/bankingSystem/menu/*.java src/com/bankingSystem/model/*.java
```

---

## ▶️ **How to Run**

```
java -cp bin com.bankingSystem.MainMenu
```

---

## 📘 **Requirements**

* Java JDK 8+
* Any terminal (VS Code, CMD, PowerShell)

---

## 👨‍💻 **Author**

**Vinay Shankar**





