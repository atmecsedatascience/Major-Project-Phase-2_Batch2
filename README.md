# AI Student Assistant

An intelligent learning platform that helps students interact with their study materials through AI-powered conversations, automated quiz generation, and personalized study planning.

## Features

- **AI Chat Assistant**: Ask questions about uploaded documents
- **Smart Quiz Generator**: Auto-generate quizzes from study materials
- **Study Plan Creator**: Personalized learning schedules
- **Document Processing**: Support for PDF, DOCX, PPT, TXT files
- **Admin Dashboard**: Content management for educators
- **Real-time Chat**: Socket.IO powered messaging
- **Semester Management**: Organized content by academic semester

## Tech Stack

**Backend:**
- Node.js + Express
- MongoDB + Mongoose
- Socket.IO (real-time chat)
- LangChain (RAG implementation)
- AWS S3 (file storage)
- JWT Authentication

**Frontend:**
- React 18
- React Router
- Axios
- Lucide Icons
- CSS3 with animations

**AI/ML:**
- Hugging Face API
- Vector embeddings
- Semantic search
- Document processing

## Quick Start

### Prerequisites
- Node.js 16+
- MongoDB
- AWS Account (S3 bucket)

### Installation

1. **Clone repository**
```bash
git clone <repository-url>
cd MAJOR_PROJECT/intership
```

2. **Backend setup**
```bash
cd backend
npm install
cp .env.example .env
# Configure environment variables
npm start
```

3. **Frontend setup**
```bash
cd ../frontend
npm install
npm start
```

### Environment Variables

**Backend (.env):**
```env
MONGODB_URI=mongodb://localhost:27017/ai-student-assistant
JWT_SECRET=your-jwt-secret
AWS_ACCESS_KEY_ID=your-aws-key
AWS_SECRET_ACCESS_KEY=your-aws-secret
AWS_REGION=us-east-1
S3_BUCKET_NAME=your-s3-bucket
HUGGINGFACE_API_KEY=your-hf-key
PORT=5001
```

**Frontend (.env):**
```env
REACT_APP_API_URL=http://localhost:5001/api
```

## Usage

### For Students
1. Register/Login to your account
2. Upload study documents (PDF, DOCX, PPT, TXT)
3. Start AI chat sessions about your materials
4. Generate practice quizzes
5. Create personalized study plans

### For Admins
1. Access admin panel at `/admin`
2. Upload semester-specific content
3. Create MCQ tests
4. Manage timetables and announcements
5. Monitor student progress

## API Endpoints

### Authentication
- `POST /api/auth/signup` - User registration
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Chat & AI
- `POST /api/chat/session` - Create chat session
- `POST /api/chat/message` - Send message
- `POST /api/chat/quiz` - Generate quiz
- `POST /api/chat/study-plan` - Create study plan

### Documents
- `POST /api/documents/upload` - Upload document
- `GET /api/documents/:userId` - Get user documents
- `DELETE /api/documents/:id` - Delete document

### Admin
- `POST /api/admin/notes` - Upload study notes
- `POST /api/admin/timetable` - Upload timetable
- `POST /api/admin/mcq` - Create MCQ test
- `POST /api/admin/important-notes` - Add announcements

## Project Structure

```
intership/
├── backend/
│   ├── src/
│   │   ├── controllers/     # Request handlers
│   │   ├── models/         # Database schemas
│   │   ├── routes/         # API routes
│   │   ├── services/       # External services
│   │   ├── langchain/      # RAG implementation
│   │   ├── middleware/     # Auth middleware
│   │   └── app.js         # Main server file
│   ├── uploads/           # File storage
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/        # Page components
│   │   ├── services/     # API services
│   │   ├── context/      # React context
│   │   └── App.js       # Main app component
│   └── package.json
└── README.md
```

## Development Scripts

**Backend:**
```bash
npm start          # Start server
npm run dev        # Development with nodemon
npm test           # Run tests
```

**Frontend:**
```bash
npm start          # Start development server
npm run build      # Build for production
npm test           # Run tests
```

## Key Features Implementation

### RAG (Retrieval Augmented Generation)
- Document text extraction and chunking
- Vector embeddings for semantic search
- Context-aware AI responses
- Source citation in answers

### Quiz Generation
- Automatic question creation from content
- Multiple choice format with explanations
- Configurable difficulty levels
- Interactive quiz interface

### Study Planning
- Document-based topic extraction
- Personalized scheduling
- Progress tracking
- Goal-oriented learning paths

## Deployment

### Backend Deployment
1. Set up MongoDB Atlas
2. Configure AWS S3 bucket
3. Deploy to Heroku/AWS/DigitalOcean
4. Set production environment variables

### Frontend Deployment
1. Build production bundle: `npm run build`
2. Deploy to Netlify/Vercel/AWS S3
3. Configure API URL for production

## Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature-name`
3. Commit changes: `git commit -m 'Add feature'`
4. Push to branch: `git push origin feature-name`
5. Submit pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions:
- Create an issue on GitHub
- Contact: [your-email@example.com]

## Acknowledgments

- LangChain for RAG implementation
- Hugging Face for AI models
- AWS for cloud services
- React community for frontend tools