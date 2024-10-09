Welcome to the Software-Devops_Assignment1 of Noah wiki!

# Software Requirements & Design Document

## 1. Introduction

Project Name: IE Bank Account Management System
Purpose: This project is aimed at enhancing the current bank account management system for IE Bank Corp by introducing new features such as a homepage with navigation and the ability to add a country field to bank accounts. Additionally, this document outlines the design of the system to address the technical debt, monitoring requirements, and deployment to a User Acceptance Testing (UAT) environment.
Scope: The system will allow users to view a homepage, navigate to an accounts page, create new bank accounts with a country field, and monitor the application’s performance using Azure Application Insights.

## 2. Functional Requirements

FR1: Homepage

The system must display a homepage when the root URL (/) is accessed.
The homepage must include a button that redirects the user to the /accounts page.

FR2: Add Country Field to Accounts

The system must allow the addition of a country field when creating a new bank account.
The user should be able to enter and submit a country when filling out the new account creation form.
The backend must store the country field in the bank account database.

FR3: API Updates

The API must support the following actions:
GET: /accounts – Retrieve all accounts.
POST: /accounts – Create a new account, including the country field.
GET: /accounts/{account_id} – Retrieve a specific account.
PUT: /accounts/{account_id} – Update the account details.
DELETE: /accounts/{account_id} – Delete a specific account.

FR4: Unit and Functional Tests

Unit tests should cover the backend functionality for creating, retrieving, updating, and deleting accounts, including validation for the country field.
Functional tests should ensure the end-to-end functionality, such as filling out forms and submitting them from the frontend to the backend.

## 3. Non-Functional Requirements

NFR1: Performance
The application should handle at least 100 concurrent users without significant degradation in performance.
NFR2: Scalability
The application should be able to scale to accommodate future growth in users and accounts stored.
NFR3: Security
The system must ensure that all sensitive data, including bank account details and country information, is securely transmitted over HTTPS and stored with proper encryption in the database.
Authorization must be implemented to ensure only authenticated users can modify or delete accounts.
NFR4: Monitoring
Azure Application Insights must be used to monitor application performance, track errors, and log system usage metrics.

## 4. Data Management

Database Updates:
A new column, country, must be added to the Accounts table in the database to store the country for each account.
The system must validate that the country field is not empty and follows the required format (e.g., 2- or 3-letter ISO country codes).
Data Retention:
The system must store historical data for all accounts, and all changes must be auditable for compliance purposes.

## 5. System Architecture Design

Overview: The system will follow a client-server architecture with the following components:

Frontend: A web-based user interface built with Node.js for accessing the account management functionalities.
Backend: A Python Flask API that interacts with a SQLite database to manage account data and includes the logic for CRUD operations.
Database: SQLite database for storing account information, including the newly introduced country field.
System Components:

API Endpoints:
/accounts (GET/POST)
/accounts/{account_id} (GET/PUT/DELETE)
Database Schema:
The Accounts table includes fields like account_id, name, balance, and the new country field.

## 6. User Scenarios

Scenario 1: Creating a New Account

A user navigates to the /accounts page and clicks on Create New Account.
The user fills in their account details, including the new country field.
The system submits the form and stores the account information in the database.
Scenario 2: Viewing Account Details

A user navigates to the /accounts/{account_id} endpoint to view the details of a specific bank account.
Scenario 3: Editing Account Information

A user selects an account from the list and updates its details, including the country field, using the form on the frontend.

## 7. Deployment and Testing

Deployment to UAT Environment:
The system will be deployed to a User Acceptance Testing (UAT) environment in Azure, which mirrors the production environment.
Testing Strategy:
Unit tests will be written for the backend API using pytest to validate account creation, updating, and deletion functionalities.
Functional tests will cover frontend interactions with the backend, such as submitting forms and navigating between pages.