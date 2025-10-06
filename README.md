# 💰 Expense Tracker (MVC Architecture)

This is a comprehensive **expense tracker application** built with a classic **Model-View-Controller (MVC)** architectural pattern. It's a full-stack project designed to help you organize and manage your personal expenses.

-----

## 🚀 Features

  * **MVC Architecture**: A clear separation of concerns with dedicated folders for Models, Views, and Controllers.
  * **RESTful API**: The backend provides a well-structured RESTful API for handling CRUD operations on expenses.
  * **Database Integration**: Utilizes a database (specified in the `expense.sql` file) to ensure data persistence.
  * **Component-based UI**: The frontend is built with React components for a modular and reusable user interface.

-----

## 🛠️ Tech Stack

  * **Architecture**: MVC
  * **Backend**: Node.js, Express
  * **Database**: SQL (specific database not specified in structure, but `expense.sql` suggests a SQL-based one)
  * **Frontend**: React
  * **Dependencies**: `react-scripts`, `express`

-----

## 📂 Project Structure

```
MVC_EXPENSE_TRACKER/
│
├── controllers/          # Controller logic for handling requests and responses
│   └── index.js
├── models/               # Data models and database interactions
│   ├── database.js       # Database connection
│   └── expense.sql       # SQL schema for the 'expenses' table
├── routes/               # API routes
│   └── expense.js        # Routes for expense-related endpoints
├── utils/                # Utility functions and helpers
│   └── index.js
├── view/                 # View-related files (EJS, Pug, etc., but seems to be a placeholder for a separate frontend)
│   └── ...
├── node_modules/
├── public/               # Static assets
├── src/                  # Frontend source code (React)
│   ├── components/       # Reusable React components
│   ├── utils/            # Frontend utility functions
│   ├── index.js          # React application entry point
│   ├── App.js            # Main application component
│   ├── App.css
│   ├── index.css
│   ├── setupProxy.js     # Proxy setup for API requests
│   └── reportWebVitals.js
├── .env                  # Environment variables
├── .eslintrc.json
├── .gitignore
├── package-lock.json
├── package.json
├── README.md
├── server.js             # Backend server entry point
└── LICENSE
```

-----

## ⚙️ Installation & Setup

### 1\. Clone the repository

```bash
git clone https://github.com/your-username/MVC_EXPENSE_TRACKER.git
cd MVC_EXPENSE_TRACKER
```

### 2\. Backend Setup

  * Install dependencies:
    ```bash
    npm install
    ```
  * Create a `.env` file in the root directory and add your database connection details and any other environment variables.
  * Set up your database using the schema provided in `models/expense.sql`.
  * Start the backend server:
    ```bash
    node server.js
    ```

### 3\. Frontend Setup

  * Navigate to the `src` directory to install frontend dependencies if needed. The `package.json` at the root will handle both.
  * Run the frontend application:
    ```bash
    npm start
    ```

The application should now be running, with the backend serving the API and the React frontend available for user interaction.