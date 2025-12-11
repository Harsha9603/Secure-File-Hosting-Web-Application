My final project submission
# Secure File Hosting Web Application

**Student Name:** Harsha Nallella  
**Course:** COSC2956 - Internet Tools  
**Project:** Final Project - Secure File Hosting

## Features
- User registration and authentication
- Secure password hashing
- File upload (PDF and MP4, max 20MB)
- Public and private file sharing
- File management (view, download, delete)

## Technologies
- **Backend:** Node.js, Express, MongoDB, JWT, Bcrypt, Multer
- **Frontend:** HTML, CSS, JavaScript

## Setup Instructions

### Prerequisites
- Node.js installed
- MongoDB Atlas account

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Harsha9603/Secure-File-Hosting-Web-Application.git
cd Secure-File-Hosting-Web-Application
```

2. Install dependencies:
```bash
npm install
```

3. Create `.env` file in root:
```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

4. Start the server:
```bash
cd backend
node server.js
```

5. Open browser:
```
http://localhost:5000
```

## API Endpoints
- `POST /api/register` - Register user
- `POST /api/login` - User login
- `POST /api/upload` - Upload file
- `GET /api/public-files` - Get public files
- `GET /api/my-files` - Get user files
- `GET /api/files/:id/download` - Download file
- `DELETE /api/files/:id` - Delete file

## Security Features
- Password hashing with bcrypt
- JWT token authentication
- File type and size validation
- Ownership verification for operations

## Demo Video
[Link to demo video]

## License
Educational Project - COSC2956
