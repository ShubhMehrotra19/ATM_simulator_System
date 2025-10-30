# ATM Simulator System

A comprehensive Java-based ATM (Automated Teller Machine) Simulator System that emulates real-world banking operations with an intuitive graphical user interface. This project demonstrates core banking functionalities including account management, secure authentication, and various financial transactions.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Database Configuration](#database-configuration)
- [Key Functionalities](#key-functionalities)
- [Screenshots](#screenshots)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

The ATM Simulator System provides an interactive platform for users to simulate banking transactions in a controlled environment. Built entirely in Java, this application leverages the Swing and AWT GUI libraries to deliver a seamless user experience that mirrors real ATM operations. The system demonstrates the complete flow of an ATM application, from user authentication to transaction completion.

This project is designed to showcase:
- Secure PIN-based authentication
- Real-time transaction processing
- Account balance management
- User-friendly interface design
- Object-oriented programming principles

## ✨ Features

### Account Management
- **New Account Creation**: Seamless signup process with personal and contact information
- **Account Details**: Comprehensive capture of user information including religion, category, income, and education
- **PIN Management**: Secure PIN change functionality for enhanced security
- **Account Information Display**: View card number, account type, and other vital details

### Transaction Operations
- **Cash Deposit**: Add funds to your account with instant balance updates
- **Cash Withdrawal**: Withdraw money with balance validation
- **Fast Cash**: Quick withdrawal options for preset amounts
- **Balance Inquiry**: Real-time account balance checking
- **Mini Statement**: View recent transaction history

### Security Features
- **PIN Authentication**: Secure login with Personal Identification Number
- **Account Validation**: Verification of account details before transactions
- **Transaction Logging**: Maintain chronological records of all operations

### User Interface
- **Intuitive GUI**: Clean and user-friendly graphical interface
- **Error Handling**: Clear error messages and validation prompts
- **Responsive Design**: Smooth navigation between different operations

## 🛠️ Technology Stack

**Programming Language:**
- Java (Core Java)

**GUI Framework:**
- Java Swing
- Java AWT (Abstract Window Toolkit)

**Development Tools:**
- JDK (Java Development Kit) 8 or higher
- Any Java IDE (Eclipse, IntelliJ IDEA, NetBeans, or VS Code)

**Database:**
- MySQL (Optional - for persistent data storage)
- JDBC (Java Database Connectivity) for database operations

## 💻 System Requirements

### Software Requirements
- **Operating System**: Windows 7/8/10/11, macOS, or Linux
- **Java Runtime Environment**: JRE 8 or higher
- **Java Development Kit**: JDK 8 or higher
- **IDE**: Eclipse, IntelliJ IDEA, NetBeans, or VS Code (Optional)
- **Database**: MySQL Server 5.7+ (if using database)

### Hardware Requirements
- **Processor**: Dual Core or higher
- **RAM**: Minimum 1 GB (2 GB recommended)
- **Hard Disk**: Minimum 2 GB free space
- **Display**: 1024x768 resolution or higher

## 📥 Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/ShubhMehrotra19/ATM_simulator_System.git
cd ATM_simulator_System
```

### Step 2: Install Java Development Kit
Ensure you have JDK 8 or higher installed on your system. Verify installation:
```bash
java -version
javac -version
```

### Step 3: Database Setup (If Applicable)
If the project uses MySQL database:

1. Install MySQL Server
2. Create a new database:
```sql
CREATE DATABASE atm_simulator;
USE atm_simulator;
```

3. Import the database schema (if provided)
4. Update database credentials in the connection class

### Step 4: Compile the Project
Navigate to the project directory and compile all Java files:
```bash
javac *.java
```

Or compile specific files:
```bash
javac -d bin src/*.java
```

### Step 5: Run the Application
Execute the main class (typically `Login.java` or `Main.java`):
```bash
java Login
```

Or if using a package structure:
```bash
java -cp bin com.atm.Login
```

## 🚀 Usage

### First Time User

1. **Launch Application**: Run the main class to open the ATM interface
2. **Sign Up**: Click on "Sign Up" or "New Account" button
3. **Fill Details**: Enter required personal information:
   - Full Name
   - Date of Birth
   - Address
   - Contact Number
   - Email Address
   - Additional details (religion, category, income, education)
4. **Generate Card**: System generates a unique card number and PIN
5. **Login**: Use the generated credentials to access your account

### Existing User

1. **Insert Card**: Enter your card number
2. **Enter PIN**: Input your 4-digit PIN
3. **Select Transaction**: Choose from available options:
   - Deposit
   - Withdrawal
   - Fast Cash
   - Balance Inquiry
   - Mini Statement
   - Change PIN
4. **Complete Transaction**: Follow on-screen prompts
5. **Exit**: Click "Exit" to end your session

### Transaction Flow

**Deposit Money:**
1. Select "Deposit" from main menu
2. Enter deposit amount
3. Confirm transaction
4. View updated balance

**Withdraw Money:**
1. Select "Withdrawal" from main menu
2. Enter withdrawal amount
3. System checks available balance
4. If sufficient, cash is dispensed
5. View updated balance

**Check Balance:**
1. Select "Balance Inquiry"
2. View current account balance
3. Return to main menu

**Change PIN:**
1. Select "Change PIN"
2. Enter current PIN
3. Enter new PIN
4. Confirm new PIN
5. PIN updated successfully

## 📁 Project Structure

```
ATM_simulator_System/
│
├── src/
│   ├── Login.java              # Login interface and authentication
│   ├── Signup.java             # New account creation
│   ├── SignupTwo.java          # Additional account details
│   ├── SignupThree.java        # Account type and card generation
│   ├── Transactions.java       # Main transaction interface
│   ├── Deposit.java           # Deposit functionality
│   ├── Withdrawal.java        # Withdrawal functionality
│   ├── FastCash.java          # Quick withdrawal options
│   ├── BalanceEnquiry.java    # Balance checking
│   ├── MiniStatement.java     # Transaction history
│   ├── Pin.java               # PIN change functionality
│   └── Conn.java              # Database connection (if applicable)
│
├── resources/
│   └── icons/                 # Image assets and icons
│
├── database/
│   └── schema.sql             # Database schema (if applicable)
│
├── README.md                  # Project documentation
└── .gitignore                 # Git ignore file
```

## 🗄️ Database Configuration

If using MySQL database, configure the connection in `Conn.java`:

```java
class Conn {
    Connection c;
    Statement s;
    
    public Conn() {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            c = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/atm_simulator",
                "your_username",
                "your_password"
            );
            s = c.createStatement();
        } catch(Exception e) {
            System.out.println(e);
        }
    }
}
```

### Database Tables

**Users Table:**
```sql
CREATE TABLE users (
    card_number VARCHAR(25) PRIMARY KEY,
    pin VARCHAR(10) NOT NULL,
    name VARCHAR(100),
    dob DATE,
    gender VARCHAR(10),
    email VARCHAR(100),
    phone VARCHAR(15),
    address TEXT
);
```

**Transactions Table:**
```sql
CREATE TABLE transactions (
    transaction_id INT AUTO_INCREMENT PRIMARY KEY,
    card_number VARCHAR(25),
    transaction_type VARCHAR(20),
    amount DECIMAL(10,2),
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (card_number) REFERENCES users(card_number)
);
```

## 🔑 Key Functionalities

### Authentication Module
- Validates card number and PIN against database
- Provides error messages for invalid credentials
- Implements account lockout after multiple failed attempts
- Secure password handling

### Transaction Module
- Processes deposits and withdrawals
- Updates account balance in real-time
- Validates transaction amounts
- Maintains transaction logs
- Prevents overdraft with balance checking

### User Management
- Creates new user accounts
- Generates unique card numbers
- Assigns secure PINs
- Stores user information securely
- Allows PIN modification

### Interface Module
- Responsive GUI with Swing components
- Clear navigation between screens
- Consistent design pattern
- Error and success notifications
- User-friendly prompts

## 📸 Screenshots

*Add screenshots of your application here to showcase the interface and features*

## 🚧 Future Enhancements

- **Multi-Account Support**: Allow users to manage multiple accounts
- **Fund Transfer**: Enable money transfer between accounts
- **Bill Payments**: Add utility bill payment functionality
- **Mobile Integration**: Develop companion mobile application
- **Receipt Printing**: Generate printable transaction receipts
- **Account Statements**: Download monthly/yearly statements
- **Currency Exchange**: Support for multiple currencies
- **ATM Locator**: Find nearby ATM locations
- **Card Management**: Block/unblock cards
- **Biometric Authentication**: Add fingerprint/face recognition
- **Email Notifications**: Send transaction alerts via email
- **Loan Services**: Apply for loans through ATM
- **Cheque Book Request**: Order new cheque books
- **Enhanced Security**: Two-factor authentication

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the Repository**
   ```bash
   git clone https://github.com/ShubhMehrotra19/ATM_simulator_System.git
   ```

2. **Create a Feature Branch**
   ```bash
   git checkout -b feature/YourFeatureName
   ```

3. **Make Your Changes**
   - Write clean, documented code
   - Follow Java coding conventions
   - Test your changes thoroughly

4. **Commit Your Changes**
   ```bash
   git commit -m "Add: Description of your changes"
   ```

5. **Push to Branch**
   ```bash
   git push origin feature/YourFeatureName
   ```

6. **Open a Pull Request**
   - Provide detailed description of changes
   - Reference any related issues

### Contribution Guidelines
- Follow Java naming conventions
- Add comments for complex logic
- Update documentation for new features
- Write unit tests when applicable
- Ensure code compiles without errors

## 📄 License

This project is open source and available for educational purposes. Feel free to use, modify, and distribute as needed for learning and development.

## 👨‍💻 Author

**Shubh Mehrotra**
- GitHub: [@ShubhMehrotra19](https://github.com/ShubhMehrotra19)
- Project Link: [ATM Simulator System](https://github.com/ShubhMehrotra19/ATM_simulator_System)

## 🙏 Acknowledgments

- Thanks to all contributors who help improve this project
- Inspired by real-world ATM systems and banking operations
- Built as a learning project to demonstrate Java GUI programming and database integration

## 📞 Support

For questions, suggestions, or issues:
- Open an issue on GitHub
- Contact via GitHub profile

---

**Note**: This is a simulation project for educational purposes. It is not intended for production use in real banking systems.

⭐ If you find this project helpful, please consider giving it a star on GitHub!