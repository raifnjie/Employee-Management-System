# Employee-Management-System

A collaborative Java + SQL application that manages employee data with role-based access, CRUD operations, and reporting. This project was co-developed by The Suitcase Serpents as part of CSC3350 Software Development (Spring 2025).

# Overview
The Employee Management System (EMS) provides a structured way for HR administrators and employees to interact with a centralized employee database.
Admins have full CRUD (Create, Read, Update, Delete) control over employee data.
Employees can view their own data but cannot modify records.
The system integrates a Java GUI, SQL database schema, and role-based authentication to ensure secure, efficient operations.

# Purpose
The purpose of this project is to:
Implement a real-world employee management tool with role-based access.
Demonstrate the use of Java, SQL, and GUI integration.
Showcase collaborative software development with design documentation, UML diagrams, and test-driven programming.

# Definitions and Acronyms
EMS – Employee Management System
EmpID – Employee ID (unique identifier for employees)
Schema Diagram – Visual blueprint of database tables and relationships
UML Sequence Diagram – Time-ordered diagram of interactions in the system
UML Use Case Diagram – Static representation of system functionality for different users
GUI – Graphical User Interface (interactive front-end for user actions)

# Database Schema Diagram

# Placeholder for schema diagram (DBeaver export or screenshot).

This schema defines:
Employee records (name, DOB, SSN, salary, etc.)
Role-based access (admin vs. employee)
Relationships between employee data and HR/admin modules

# Java Class Diagrams

# Placeholder for UML class diagrams.
System classes include:
Employee – Represents employee data
Admin – Extends Employee, adds privileged methods (update, delete, generate reports)
DatabaseConnector – Handles SQL interactions
AuthManager – Manages login and role authentication
GUI – Java Swing GUI for login, employee search, and data management

# Programming Tasks
Authentication & Roles
Create a login module for admin vs. employee access.
CRUD Operations (Admin only)
Add, update, and delete employee records.
Search Functionality
Search employees by name, DOB, SSN, or EmpID.
Report Generation
Generate payroll reports by EmpID, job title, or division.
GUI Development
Build interactive Swing forms for login, data entry, and reports.

# Test Cases
Feature	Pass Scenario	Fail Scenario:
- Login	Valid admin login → CRUD access	Invalid credentials → Access denied
- Search	Admin finds employee by EmpID	Employee user attempts restricted search
- Update	Admin updates salary in DB	Unauthorized user tries update
- Delete	Admin deletes employee record	Employee tries delete → Access denied

 # Sequence Diagrams

# Placeholder for UML sequence diagrams.

Figure 1: Admin login and authentication workflow.

Figure 2: Updating employee salary.

Figure 3: Adding a new employee to the database.

# Tech Stack
- Programming Language: Java
Database: SQL (DBeaver for schema visualization)
-Frameworks/Libraries: Java Swing (GUI), JDBC (database connection)
-Design Tools: UML Class & Sequence Diagrams
-Java 17+
-SQL Database (MySQL or PostgreSQL)
- JDBC driver
- DBeaver (for schema design)

# Contributors
-Raif Njie
- Brock Freiberger
- Giada Giacobbe
- Noah Alvarez
- Jay Patel
