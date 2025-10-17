**💸 Subscription Tracker: Financial Clarity with Node.js**

**Table of Contents**:

Overview

Features

Technology Stack

Getting Started

Prerequisites

Installation

Configuration

Usage

Future Enhancements

License



**Overview**
The Subscription Tracker is a full-stack web application designed to help users effectively manage their growing list of recurring monthly and annual payments. It solves the problem of "subscription fatigue" by providing a single, clean dashboard to track costs, renewal dates, and total expenditure.

Built using Node.js and Express.js, the application features a robust API backend, secure user authentication, and an automated reminder system to prevent unexpected or forgotten charges.

Features
✅ Centralized Dashboard: A clear, intuitive interface to view and manage all active and inactive subscriptions.

✅ Cost Visualization: Calculates and displays the user's total monthly and annual spending across all services.

✅ Automated Reminders: Uses a cron-job service to send email or in-app alerts a configurable number of days before a subscription is due for renewal.

✅ CRUD Functionality: Allows users to easily Create, Read, Update, and Delete subscription entries, including details like name, cost, billing cycle, and next payment date.

✅ Secure Authentication: Implements JWT (JSON Web Tokens) for protected routes and secure user sessions.


**Technology Stack**
Category,Technology,Purpose
Backend/API,Node.js,The core runtime environment.
Web Framework,Express.js,Used for building the robust and scalable RESTful API.
Database,MongoDB (via Mongoose),Flexible NoSQL data storage for user and subscription records.
Authentication,JWT & Bcrypt,"Secure user login, session management, and password hashing."
Scheduled Tasks,node-cron (or similar),Used to set up the automated renewal reminder service.
Frontend,"[Insert your Frontend here, e.g., React, Vue.js, or EJS]",The client-side interface for user interaction.

**Getting Started**
Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

Prerequisites
You will need the following installed:

Node.js (LTS version)

npm (comes with Node.js)

MongoDB (running locally or a cloud instance like MongoDB Atlas)




**Installation**
Clone the repository:

Bash

git clone https://github.com/masterworkDEV/subscription-tracker-system.git
cd subscription-tracker


Install backend dependencies:

Bash

npm install
Install frontend dependencies (if applicable):

Bash

# If your frontend is in a separate directory (e.g., 'client')
cd client
npm install
cd ..




Configuration
Create a file named .env in the root directory of your project and add the following environment variables:

Ini, TOML

# Server Configuration
PORT=3000

# Database Configuration
MONGO_URI=mongodb+srv://<user>:<password>@<cluster>.mongodb.net/subscription-tracker

# Security Keys
JWT_SECRET=your_very_strong_secret_key_here



sage
Start the API Server:

Bash

npm start
# or using nodemon for development:
npm run dev 
The server should now be running on http://localhost:3000.

Start the Frontend (if applicable):

Bash

cd client
npm start

Access the Application: Open your browser and navigate to the configured frontend address (e.g., http://localhost:5173).

**Future Enhancements**
Integration with a third-party payment gateway (e.g., Stripe) to automatically scan transactions.

Advanced data analytics with charts (e.g., using Chart.js) to visualize spending trends.

Support for SMS reminders in addition to email.

License
