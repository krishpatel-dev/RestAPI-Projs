# 🌐 REST API Development

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

A collection of projects exploring REST API development with Node.js and Express, including server creation, routing, middleware, and API integration.

## 📋 Table of Contents
- [Projects Overview](#-projects-overview)
  - [DIY API](#-diy-api)
  - [Blog API Project](#-blog-api-project)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Project Structure](#-project-structure)
- [Key Learning Points](#-key-learning-points)

## 🚀 Projects Overview

### 🔧 DIY API
A hands-on project building a custom REST API from scratch using Node.js and Express. Learn to create endpoints, handle HTTP requests, and manage data.

### 📝 Blog API Project
A complete blog application demonstrating API integration. Features a frontend built with EJS templates that communicates with a REST API using Axios.

## 🛠 Getting Started

### Prerequisites
- Node.js installed (v14 or higher recommended)
- npm (comes with Node.js)
- Basic understanding of JavaScript
- Code editor (VS Code, etc.)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   ```

2. **Install dependencies for DIY API**
   ```bash
   cd "1 DIY API"
   npm install
   ```

3. **Install dependencies for Blog API Project**
   ```bash
   cd "2 Blog API Project"
   npm install
   ```

4. **Run the servers**
   ```bash
   # For DIY API
   node index.js
   
   # For Blog API Project
   npm start
   # or
   node server.js
   ```

## 📁 Project Structure

```
Section 30/
├── 1 DIY API/                   # Custom REST API
│   ├── index.js                 # Main server file
│   ├── package.json
│   └── package-lock.json
│
└── 2 Blog API Project/          # Blog with API integration
    ├── index.js
    ├── server.js                # Server entry point
    ├── package.json
    ├── package-lock.json
    ├── public/                  # Static assets
    │   └── styles/
    └── views/                   # EJS templates
        ├── index.ejs
        └── modify.ejs
```

## 🎯 Key Learning Points

### Core API Concepts
- **REST Architecture**: Understanding RESTful principles and API design
- **HTTP Methods**: GET, POST, PUT, PATCH, DELETE operations
- **Routing**: Creating and organizing API endpoints
- **Middleware**: Using body-parser and custom middleware
- **JSON Data**: Parsing and sending JSON responses

### Backend Development Skills
- Express.js server setup and configuration
- Handling incoming requests and sending responses
- Working with query parameters and request bodies
- API error handling and status codes
- Server-side rendering with EJS templates

### API Integration
- Using Axios for HTTP requests
- Connecting frontend to backend API
- CRUD operations through API calls
- Managing API data flow

## 💻 How to Use

1. **For Learning**:
   - Start the server with `node index.js` or `npm start`
   - Test API endpoints using browser, curl, or Postman
   - Study the code to understand request/response flow
   - Modify endpoints and observe changes

2. **For DIY API**:
   - Access endpoints at `http://localhost:3000` (or configured port)
   - Test different HTTP methods
   - Experiment with request data

3. **For Blog API Project**:
   - Open `http://localhost:3000` in browser
   - Interact with the blog interface
   - Observe how frontend communicates with API

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>
