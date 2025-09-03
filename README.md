# Smart School Website & Portal System

A modern, user-friendly, and fully functional school website with integrated portals for students, parents, and teachers.

## Features

### Public Website (No Login Required)
- Home Page with school overview, news, and events
- About Us (Mission, Vision, History, Administration profiles)
- Admissions page with downloadable forms and online application
- Academics section (Subjects, Curriculum, Timetable)
- Contact Page with map, phone numbers, emails, and contact form
- Photo & Video Gallery for school events
- Announcements & Calendar for holidays, exam dates, and events

### Private Portals (Login Required)

#### Student Portal
- View personal timetable
- Access assignments and submit work online
- Check exam results and progress reports
- Attendance tracking

#### Parent Portal
- View child's performance reports
- Attendance updates
- School fee payment & receipts
- Communication with teachers

#### Teacher Portal
- Upload assignments, grades, and learning materials
- Mark attendance
- Send messages/announcements to students or parents

#### E-Learning Section
- Digital library of learning materials
- Video lectures and notes
- Online quizzes and tests

#### Administration Panel
- Manage website content
- Manage student, parent, and teacher accounts
- Generate reports (academic, financial, attendance)

## Technology Stack

- **Frontend**: React.js with Bootstrap for responsive design
- **Backend**: Node.js with Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **File Upload**: Multer for handling file uploads
- **Real-time Features**: Socket.io for live updates
- **AI Chatbot**: Integration ready for Rasa
- **Security**: bcrypt for password hashing, helmet for security headers

## Project Structure

```
smart-school-website/
├── client/                 # React frontend
│   ├── public/
│   └── src/
│       ├── components/     # Reusable components
│       ├── pages/         # Page components
│       ├── contexts/      # React contexts
│       ├── hooks/         # Custom hooks
│       └── utils/         # Utility functions
├── server/                # Node.js backend
│   ├── controllers/       # Route controllers
│   ├── models/           # Database models
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   └── utils/            # Utility functions
└── docs/                 # Documentation
```

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd smart-school-website
   ```

2. **Install all dependencies**
   ```bash
   npm run install-all
   ```

3. **Set up environment variables**
   - Copy `.env.example` to `.env` in the server directory
   - Update the variables with your configuration

4. **Start the development servers**
   ```bash
   npm run dev
   ```

   This will start both the backend server (port 5000) and frontend development server (port 3000).

## Environment Variables

Create a `.env` file in the server directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/school_website
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
```

## API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `POST /api/auth/logout` - User logout

### Public Routes
- `GET /api/public/news` - Get school news
- `GET /api/public/events` - Get school events
- `GET /api/public/gallery` - Get photo gallery
- `POST /api/public/contact` - Submit contact form

### Student Portal
- `GET /api/student/timetable` - Get student timetable
- `GET /api/student/assignments` - Get assignments
- `POST /api/student/submit-assignment` - Submit assignment
- `GET /api/student/results` - Get exam results

### Parent Portal
- `GET /api/parent/children` - Get children information
- `GET /api/parent/fees` - Get fee information
- `POST /api/parent/pay-fees` - Pay fees

### Teacher Portal
- `POST /api/teacher/upload-assignment` - Upload assignment
- `POST /api/teacher/grade-assignment` - Grade assignment
- `POST /api/teacher/mark-attendance` - Mark attendance

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please contact the IT Department. 