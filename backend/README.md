# Secure File Hosting Web Application

A full-stack secure file hosting application that allows users to register, login, upload, download, and manage files with privacy controls.

## Features

- User registration and authentication with JWT tokens
- Secure password hashing using bcrypt
- File upload with size and type validation (PDF and MP4 only, max 20MB)
- Public and private file sharing
- File management dashboard
- Download public files
- Delete own files
- MongoDB database integration

## Technology Stack

**Backend:**
- Node.js
- Express.js
- MongoDB (Mongoose)
- JWT for authentication
- Bcrypt for password hashing
- Multer for file uploads

**Frontend:**
- HTML5
- CSS3
- Vanilla JavaScript
- Fetch API for HTTP requests

## Prerequisites

Before running this application, make sure you have the following installed:

1. **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
2. **MongoDB Account** - Already configured in the project

## Installation & Setup Instructions

### Step 1: Download/Clone the Project

Download or clone this project to your computer.

### Step 2: Open Project in VS Code

1. Open Visual Studio Code
2. Click on **File** → **Open Folder**
3. Select the `WEB APPLICATION` folder
4. Click **Select Folder**

### Step 3: Install Backend Dependencies

1. Open Terminal in VS Code (**View** → **Terminal** or press `Ctrl + ~`)
2. Navigate to backend folder:
```bash
   cd backend
```
3. Install all dependencies:
```bash
   npm install
```

### Step 4: Configure Environment Variables

The `.env` file is already configured with MongoDB connection. No changes needed.

### Step 5: Start the Server

In the terminal (make sure you are inside the `backend` folder and run: