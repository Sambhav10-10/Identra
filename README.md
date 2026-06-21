# Identra - AI-Powered eBook Creator

An intelligent web application for creating, editing, and publishing eBooks with AI assistance. Built with the **MERN stack** (MongoDB, Express, React, Node.js), this platform streamlines the eBook creation process with modern tools and automation.

## 🌟 Features

### Core Features
- **AI-Powered Content Generation** - Generate eBook chapters and content using Google Generative AI
- **Rich Book Editor** - Intuitive markdown-based editor with real-time preview
- **Chapter Management** - Organize chapters with drag-and-drop functionality
- **Export Functionality** - Export eBooks to PDF and DOCX formats
- **User Authentication** - Secure JWT-based authentication with bcryptjs encryption
- **User Profiles** - Manage user information and preferences
- **Book Dashboard** - Centralized dashboard for managing all your books
- **Responsive Design** - Mobile-friendly UI built with Tailwind CSS

### Technology Stack

**Frontend:**
- React 19.2 - UI library
- Vite - Build tool and dev server
- Tailwind CSS - Utility-first CSS framework
- React Router - Client-side routing
- Axios - HTTP client
- React MD Editor - Markdown editor component
- DND Kit - Drag and drop library

**Backend:**
- Express.js - Web server framework
- MongoDB + Mongoose - Database and ODM
- Google Generative AI - AI content generation
- JWT - Authentication tokens
- Multer - File upload handling
- PDFKit - PDF generation
- DOCX - Word document generation
- bcryptjs - Password encryption

## 📋 Prerequisites

- **Node.js** >= 18.0.0
- **pnpm** >= 9.0.0 (package manager)
- **MongoDB** database instance
- **Google Generative AI API Key** for AI features

## 🚀 Getting Started

### Installation

1. **Clone the repository:**
```bash
git clone <repository-url>
cd identra-ai-e-book-creator-mern
```

2. **Install dependencies:**
```bash
npm run build
```

This command will install dependencies for both backend and frontend.

### Environment Setup

#### Backend Configuration

Create a `.env` file in the `backend` directory:

```env
# Server Configuration
NODE_ENV=development
PORT=5000

# Database
MONGODB_URI=mongodb://localhost:27017/identra

# JWT
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d

# Google AI
GOOGLE_API_KEY=your_google_generative_ai_key

# Client URL
CLIENT_URL=http://localhost:5173

# File Upload
MAX_FILE_SIZE=10485760
UPLOAD_DIR=./uploads
```

#### Frontend Configuration

The frontend uses environment variables for API endpoints. Update [frontend/src/utils/api-endpoints.js](frontend/src/utils/api-endpoints.js) with your backend URL if needed.

### Running the Application

#### Development Mode

**Backend:**
```bash
cd backend
pnpm dev
```
Backend runs on `http://localhost:5000`

**Frontend (in a new terminal):**
```bash
cd frontend
pnpm dev
```
Frontend runs on `http://localhost:5173`

#### Production Mode

```bash
npm start
```

This will start the backend server which serves the built React frontend.

## 📁 Project Structure

```
identra-ai-e-book-creator-mern/
├── backend/
│   ├── src/
│   │   ├── server.js              # Main Express server
│   │   ├── configs/
│   │   │   ├── db.js              # MongoDB connection
│   │   │   └── env.js             # Environment configuration
│   │   ├── controllers/           # Business logic
│   │   │   ├── ai.controller.js
│   │   │   ├── auth.controller.js
│   │   │   ├── books.controller.js
│   │   │   ├── exports.controller.js
│   │   │   └── profile.controller.js
│   │   ├── models/                # MongoDB schemas
│   │   │   ├── Book.js
│   │   │   └── User.js
│   │   ├── routes/                # API routes
│   │   ├── middlewares/           # Custom middleware
│   │   └── utils/                 # Helper functions
│   ├── uploads/                   # User uploaded files
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── main.jsx               # Entry point
│   │   ├── components/            # React components
│   │   │   ├── BookCard.jsx
│   │   │   ├── CreateBookModal.jsx
│   │   │   ├── ProfileMenu.jsx
│   │   │   ├── book-view/
│   │   │   ├── edit-book/
│   │   │   ├── home/
│   │   │   └── ui/
│   │   ├── contexts/              # React Context API
│   │   │   └── AuthContext.jsx
│   │   ├── pages/                 # Page components
│   │   ├── routes/                # Routing logic
│   │   ├── utils/                 # Helper functions
│   │   ├── lib/                   # Library setup
│   │   └── layouts/               # Layout components
│   ├── public/                    # Static assets
│   └── package.json
│
├── package.json                   # Root package configuration
└── README.md                      # This file
```

## 📚 API Endpoints

### Authentication
- `POST /api/auth/signup` - Register a new user
- `POST /api/auth/signin` - Login user
- `POST /api/auth/logout` - Logout user

### Books
- `GET /api/books` - Get all user's books
- `POST /api/books` - Create a new book
- `GET /api/books/:id` - Get book details
- `PUT /api/books/:id` - Update book
- `DELETE /api/books/:id` - Delete book

### AI Features
- `POST /api/ai/generate-chapter` - Generate chapter content with AI
- `POST /api/ai/generate-content` - Generate custom content

### Exports
- `POST /api/exports/pdf` - Export book as PDF
- `POST /api/exports/docx` - Export book as DOCX

### Profile
- `GET /api/profile` - Get user profile
- `PUT /api/profile` - Update user profile

## 🎨 Screenshots

### Landing Page
![Landing Page](./public/screenshots/landing-page.png)

### Dashboard
![Dashboard](./public/screenshots/dashboard.png)

### Book Editor
![Book Editor](./public/screenshots/editor.png)

### Book Preview
![Book Preview](./public/screenshots/ai-generation.png)

## 🔐 Authentication

The application uses JWT (JSON Web Tokens) for secure authentication:
- Passwords are hashed using bcryptjs
- JWT tokens are issued on login
- Tokens are stored in HttpOnly cookies for security
- Protected routes require valid tokens

## 📤 Export Features

### PDF Export
- Generate professional PDF documents
- Maintains formatting and structure
- Customizable styling

### DOCX Export
- Export to Microsoft Word format
- Compatible with office applications
- Editable after export

## 🛠️ Development

### Available Scripts

**Backend:**
```bash
pnpm start    # Run production server
pnpm dev      # Run development server with auto-reload
```

**Frontend:**
```bash
pnpm dev      # Start development server
pnpm build    # Build for production
pnpm preview  # Preview production build
pnpm lint     # Run ESLint
```

### Code Style

- ESLint is configured for code quality
- Follow the existing code structure and naming conventions
- Use meaningful variable and function names

## 🐛 Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running
- Verify `MONGODB_URI` in `.env` file
- Check network connectivity

### AI Generation Not Working
- Verify `GOOGLE_API_KEY` is set correctly
- Check Google Generative AI API quotas and limits

### Port Already in Use
- Change the port in `.env` or use:
  ```bash
  lsof -ti:5000 | xargs kill -9  # Kill process on port 5000
  ```

### CORS Issues
- Verify `CLIENT_URL` matches frontend URL
- Check `NODE_ENV` setting in `.env`

## 📝 License

This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Sambhav**

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For issues and questions, please open an issue in the repository.

---

**Happy eBook Creating! 🎉**
