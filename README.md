# HealthMate - AI-Powered Health Management System

A comprehensive health management application built with React, Node.js, MongoDB, and Google Gemini AI. Users can manage their medical records, track vitals, and chat with an AI assistant for health-related queries.

## Features

### 🤖 AI Chat Dashboard
- **New Chat Creation**: Start fresh conversations with the AI
- **Chat History**: View all previous chats sorted by newest first
- **Real-time Messaging**: Interactive chat with Google Gemini AI
- **Chat Management**: Delete old chats to keep your dashboard clean

### 📊 Medical Records Management
- **PDF Upload**: Upload and parse medical reports (PDF, JPG, PNG)
- **AI Analysis**: Automatic analysis of medical documents using Gemini AI
- **Report Organization**: Categorize reports by type (Lab Test, X-Ray, etc.)
- **Text Extraction**: Extract text from PDF documents for AI processing

### 💊 Vitals Tracking
- **Comprehensive Tracking**: Blood pressure, blood sugar, weight, temperature, heart rate
- **Historical Data**: View trends and statistics over time
- **Date-based Filtering**: Filter vitals by date ranges

### 🔐 User Management
- **Secure Authentication**: JWT-based authentication system
- **Profile Management**: Store personal health information
- **API Key Management**: Configure your own Gemini API key

## Tech Stack

### Frontend
- **React 18** with TypeScript
- **Vite** for build tooling
- **Tailwind CSS** for styling
- **Lucide React** for icons

### Backend
- **Node.js** with Express
- **MongoDB** with Mongoose
- **JWT** for authentication
- **Multer** for file uploads
- **PDF-Parse** for document processing

### AI Integration
- **Google Gemini AI** for chat and document analysis
- **User-specific API keys** for personalized AI responses

## Prerequisites

Before running this application, make sure you have:

1. **Node.js** (v16 or higher)
2. **MongoDB** (local installation or MongoDB Atlas)
3. **Google Gemini API Key** (get from [Google AI Studio](https://makersuite.google.com/app/apikey))

## Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd project1
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Setup

Create a `.env` file in the root directory:

```env
# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/healthmate

# JWT Secret (generate a strong secret)
JWT_SECRET=your-super-secret-jwt-key-here

# Server Configuration
PORT=5000
NODE_ENV=development

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:5173

# Optional: Default Gemini API Key
GEMINI_API_KEY=your-gemini-api-key-here
```

### 4. Start the Application

#### Option 1: Run Both Frontend and Backend
```bash
npm run dev:full
```

#### Option 2: Run Separately
```bash
# Terminal 1 - Backend
npm run server

# Terminal 2 - Frontend
npm run dev
```

## Usage

### 1. First Time Setup
1. Open your browser and go to `http://localhost:5173`
2. Create a new account with your email and password
3. Complete your profile with health information
4. Go to Settings and add your Gemini API key

### 2. Using the Chat Dashboard
1. **Start a New Chat**: Click "New Chat" to begin a conversation
2. **Ask Health Questions**: Type your health-related questions
3. **View Chat History**: All your chats are listed on the left sidebar
4. **Manage Chats**: Delete old chats using the trash icon

### 3. Managing Medical Records
1. **Upload Reports**: Use the upload functionality to add medical documents
2. **AI Analysis**: Reports are automatically analyzed by Gemini AI
3. **View Results**: Check the AI-generated summaries and key findings

### 4. Tracking Vitals
1. **Add Vitals**: Enter your daily health measurements
2. **View Trends**: See statistics and trends over time
3. **Filter Data**: Use date ranges to view specific periods

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update user profile

### Chats
- `POST /api/chat` - Create new chat
- `GET /api/chat` - Get user's chats
- `GET /api/chat/:id` - Get specific chat
- `POST /api/chat/:id/messages` - Send message
- `DELETE /api/chat/:id` - Delete chat

### Reports
- `POST /api/reports/upload` - Upload medical report
- `GET /api/reports` - Get user's reports
- `GET /api/reports/:id` - Get specific report
- `PUT /api/reports/:id` - Update report
- `DELETE /api/reports/:id` - Delete report

### Vitals
- `POST /api/vitals` - Add vitals
- `GET /api/vitals` - Get user's vitals
- `GET /api/vitals/stats` - Get vitals statistics
- `PUT /api/vitals/:id` - Update vitals
- `DELETE /api/vitals/:id` - Delete vitals

## Database Schema

### Users Collection
```javascript
{
  email: String (unique),
  password: String (hashed),
  fullName: String,
  dateOfBirth: Date,
  bloodGroup: String,
  allergies: [String],
  chronicConditions: [String],
  emergencyContact: String,
  geminiApiKey: String
}
```

### Chats Collection
```javascript
{
  userId: ObjectId,
  title: String,
  messages: [{
    role: String (user/assistant),
    content: String,
    timestamp: Date
  }],
  isActive: Boolean
}
```

### Health Reports Collection
```javascript
{
  userId: ObjectId,
  title: String,
  reportType: String,
  reportDate: Date,
  fileUrl: String,
  fileType: String,
  fileSize: Number,
  aiSummary: String,
  aiSummaryUrdu: String,
  keyFindings: Object,
  extractedText: String
}
```

### Vitals Collection
```javascript
{
  userId: ObjectId,
  vitalDate: Date,
  bloodPressureSystolic: Number,
  bloodPressureDiastolic: Number,
  bloodSugar: Number,
  weight: Number,
  temperature: Number,
  heartRate: Number,
  notes: String
}
```

## Security Features

- **Password Hashing**: Using bcryptjs for secure password storage
- **JWT Authentication**: Secure token-based authentication
- **File Upload Validation**: Type and size validation for uploaded files
- **CORS Protection**: Configured for specific frontend URL
- **Input Validation**: Server-side validation for all inputs

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error**
   - Ensure MongoDB is running
   - Check the MONGODB_URI in your .env file
   - Verify MongoDB credentials if using Atlas

2. **Gemini API Errors**
   - Verify your API key is correct
   - Check if you have sufficient API quota
   - Ensure the API key has proper permissions

3. **File Upload Issues**
   - Check file size (max 10MB)
   - Verify file type (PDF, JPG, PNG only)
   - Ensure uploads directory has write permissions

4. **CORS Errors**
   - Verify FRONTEND_URL in .env matches your frontend URL
   - Check if both frontend and backend are running

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please open an issue in the repository or contact the development team.

---

**Note**: This application is for educational and personal use. Always consult with healthcare professionals for medical advice.
