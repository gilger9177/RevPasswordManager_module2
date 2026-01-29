RevPassword Manager – Module 2

Module Description
Module 2 represents the enhanced authentication layer of the
RevPassword Manager application. This module builds upon the
basic registration and login functionality by introducing
security questions and a complete forgot-password workflow.

The goal of this module is to demonstrate secure user
authentication concepts using Java, JDBC, and Oracle Database
with a layered architecture.


Features Implemented
1. User Registration
   - First name and last name validation (alphabets only)
   - Gmail-only email validation
   - Duplicate email prevention
   - Password creation
   - Security question selection during registration
   - Security answer storage linked to user account

2. User Login
   - Email existence validation
   - Password verification
   - Retry mechanism with maximum attempt limit
   - User-friendly error messages

3. Forgot Password
   - Triggered after failed login attempt
   - Security question verification
   - Password reset with confirmation
   - Secure update of password in database


Technology Stack
- Java (JDK 1.7)
- Oracle Database 10g (XE)
- JDBC (ojdbc6.jar)
- Eclipse IDE
- Git & GitHub
- 

Project Architecture
The project follows a layered architecture:

- Main Layer
  Handles console input/output and application flow

- Controller Layer
  Routes requests between UI and business logic

- Service Layer
  Contains business rules and validations

- DAO Layer
  Handles all database interactions using JDBC

- Model Layer
  Represents application entities (User, SecurityQuestion)


Database Tables Used
1. USERS
   - USER_ID (Primary Key)
   - NAME
   - EMAIL
   - PASSWORD
   - CREATED_AT

2. SECURITY_QUESTIONS
   - QUESTION_ID (Primary Key)
   - USER_ID (Foreign Key)
   - QUESTION_TEXT
   - ANSWER


How to Run
1. Import the project into Eclipse
2. Add ojdbc6.jar to Build Path
3. Ensure Oracle DB is running
4. Configure DB credentials in DBConnection.java
5. Run MainApp.java as Java Application


Security Notes
- Passwords and security answers are stored as plain text
  for learning purposes.
- In production systems, encryption/hashing must be used.


Future Enhancements
- Password Vault (Add/View/Update/Delete account passwords)
- Encryption for stored passwords
- Account lock with timestamp-based unlock
- Logging using Log4J
- Unit testing using JUnit
- Migration to Maven/Spring Boot


Version History
Module 1:
- Basic registration and login

Module 2:
- Security questions
- Forgot-password workflow
- Enhanced authentication flow
