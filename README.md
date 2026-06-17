# Bank Application

A simple console-based Bank Application developed using **Java, JDBC, and MySQL**. This project allows users to create bank accounts, deposit money, withdraw money, and check account details through a menu-driven interface.

## Features

* Create a new bank account
* View account details
* Deposit money
* Withdraw money
* Check current balance
* Store account information in MySQL database
* Exception handling for invalid operations

## Technologies Used

* Java
* JDBC (Java Database Connectivity)
* MySQL
* SQL
* Object-Oriented Programming (OOP)

## Database Schema

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    username VARCHAR(20),
    amount DECIMAL(10,2)
);
```

## Project Structure

```
BankApplication/
│
├── BankApplication.java
├── Account.java
└── README.md
```

## Functionality

### Create Account

Creates a new account with:

* Account ID
* Account Holder Name
* Initial Balance = 0

### Deposit Money

Allows users to deposit money into an existing account and updates the balance in the database.

### Withdraw Money

Allows users to withdraw money if sufficient balance is available.

### Check Account Details

Displays:

* Account ID
* Account Holder Name
* Current Balance

## JDBC Connection

```java
Class.forName("com.mysql.cj.jdbc.Driver");

String url = "jdbc:mysql://localhost:3306/bankApplication";
String username = "root";
String password = "your_password";

Connection con = DriverManager.getConnection(url, username, password);
```

## Sample Menu

```
1. Create Account
2. Check Account Details
3. Deposit Amount
4. Withdraw Amount
5. Exit
```

## Learning Outcomes

This project helped in understanding:

* JDBC Connectivity
* PreparedStatement
* SQL CRUD Operations
* Exception Handling
* Java OOP Concepts
* MySQL Database Integration

## Future Enhancements

* User Login Authentication
* Money Transfer Between Accounts
* Transaction History
* Interest Calculation
* GUI using Java Swing/JavaFX
* Spring Boot REST API Version

## Author

Sathish V

Java Developer | JDBC | MySQL | Backend Development
