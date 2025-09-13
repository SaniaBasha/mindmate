# MindMate - Mental Health Support Platform

A comprehensive mental health support platform designed for students, featuring anonymous chat, scheduled sessions, mood tracking, and curated resources.

## Features

### 🔐 Authentication System
- **User Registration & Login**: Support for both students and mentors
- **Role-based Access**: Users, Mentors, and Admins with different permissions
- **Profile Management**: Alias, expertise areas, availability, and detailed profiles
- **No External Dependencies**: Custom JWT-based authentication (Clerk removed)

### 💬 Anonymous Chat
- **Instant Support**: Connect with mental health mentors anonymously
- **Mentor Selection**: Choose specific mentors or get matched automatically
- **Real-time Messaging**: Chat bubble interface with suggested prompts
- **Privacy & Confidentiality**: Complete anonymity with clear privacy policies
- **Session Management**: Track chat sessions and provide feedback

### 📅 Scheduling System
- **Calendar Integration**: Easy date and time selection
- **Mentor Availability**: View real-time availability and book slots
- **Appointment Management**: Track, reschedule, and cancel appointments
- **Meeting Links**: Support for video call integration
- **Reminder System**: Automated appointment reminders

### 📊 Mood Tracker & Wellness Dashboard
- **Emoji-based Mood Logging**: 6-level mood scale with visual feedback
- **Tag System**: Categorize moods (anxious, overwhelmed, content, etc.)
- **Notes & Journaling**: Optional detailed notes for each mood entry
- **Progress Visualization**: Charts showing mood trends and patterns
- **Gamification**: Streaks, badges, and achievement system
- **Analytics**: Mood distribution, tag frequency, and insights

### 📚 Resource Library
- **Curated Content**: Expert-created mental health resources
- **Multiple Formats**: Articles, videos, worksheets, audio, and infographics
- **Category Filtering**: Anxiety, burnout, relationships, mindfulness, etc.
- **Search & Discovery**: Advanced search with filters and sorting
- **Interactive Features**: Like, bookmark, and view tracking
- **Author Information**: Expert credentials and backgrounds

### 🎯 Additional Features
- **Responsive Design**: Mobile-first approach with desktop optimization
- **Accessibility**: WCAG compliant with keyboard navigation
- **Dark Mode Support**: Automatic theme detection
- **Progressive Web App**: Installable with offline capabilities
- **Real-time Updates**: Live data synchronization
- **Data Export**: Privacy-focused data management

## Technology Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **bcryptjs** for password hashing
- **CORS** and **Helmet** for security
- **Rate limiting** for API protection

### Frontend
- **React 19** with functional components
- **React Router** for navigation
- **Bootstrap 5** for UI components
- **Chart.js** with React-ChartJS-2 for data visualization
- **React Calendar** for scheduling
- **Axios** for API communication

### Additional Libraries
- **React Icons** for iconography
- **Lenis** for smooth scrolling
- **Tailwind CSS** for utility styling

## Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or cloud instance)
- npm or yarn package manager

### Backend Setup

1. **Navigate to backend directory**:
   ```bash
   cd hackthon/backend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Environment Configuration**:
   Create a `.env` file in the backend directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/mindmate
   JWT_SECRET=your-super-secret-jwt-key
   PORT=4000
   FRONTEND_URL=http://localhost:3000
   ```

4. **Seed Sample Data**:
   ```bash
   npm run seed
   ```

5. **Start the server**:
   ```bash
   # Development
   npm run dev
   
   # Production
   npm start
   ```

### Frontend Setup

1. **Navigate to frontend directory**:
   ```bash
   cd hackthon/frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm start
   ```

4. **Open in browser**:
   Navigate to `http://localhost:3000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Anonymous Chat
- `POST /api/anonymous-chat/start` - Start chat session
- `POST /api/anonymous-chat/message` - Send message
- `GET /api/anonymous-chat/messages/:sessionId` - Get messages
- `POST /api/anonymous-chat/end` - End session

### Scheduling
- `GET /api/scheduling/availability/:mentorId` - Get mentor availability
- `POST /api/scheduling/book` - Book appointment
- `GET /api/scheduling/my-appointments` - Get user appointments
- `PATCH /api/scheduling/:id/status` - Update appointment status

### Resources
- `GET /api/resources` - Get resources with filtering
- `GET /api/resources/:id` - Get single resource
- `POST /api/resources/:id/like` - Like resource
- `POST /api/resources/:id/bookmark` - Bookmark resource

### Mood Tracking
- `POST /api/moods` - Log mood
- `GET /api/moods` - Get user moods
- `GET /api/moods/stats` - Get mood statistics

## Sample Data

The seed script creates:
- **Admin User**: `admin@mindmate.com` / `admin123`
- **Mentor Users**: Dr. Sarah Johnson and Mike Chen with expertise areas
- **Student User**: `student1@university.edu` / `student123`
- **Sample Resources**: 6 curated mental health resources across different categories

## Usage Guide

### For Students
1. **Register** with your university email
2. **Start Anonymous Chat** for immediate support
3. **Book Sessions** with specific mentors
4. **Track Your Mood** daily for insights
5. **Browse Resources** for self-help materials

### For Mentors
1. **Register** as a mentor with your credentials
2. **Set Availability** and expertise areas
3. **Respond to Chats** and scheduled sessions
4. **Create Resources** for the community
5. **Track Sessions** and provide feedback

### For Administrators
1. **Manage Users** and their roles
2. **Moderate Content** and resources
3. **View Analytics** and platform insights
4. **Configure Settings** and policies

## Development

### Project Structure
```
hackthon/
├── backend/
│   ├── config/          # Database configuration
│   ├── middleware/      # Authentication middleware
│   ├── models/          # MongoDB schemas
│   ├── routes/          # API route handlers
│   ├── scripts/         # Database seeding
│   └── utils/           # Utility functions
├── frontend/
│   ├── public/          # Static assets
│   ├── src/
│   │   ├── components/  # React components
│   │   ├── services/    # API services
│   │   ├── styles/      # CSS styles
│   │   └── hooks/       # Custom React hooks
│   └── package.json
└── README.md
```

### Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## Security Features

- **JWT Authentication** with secure token management
- **Password Hashing** using bcryptjs
- **Rate Limiting** to prevent abuse
- **CORS Protection** for cross-origin requests
- **Input Validation** and sanitization
- **Privacy by Design** for anonymous features

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## Acknowledgments

- Mental health professionals who provided guidance
- Open source community for excellent libraries
- Students who provided feedback during development

---

**Note**: This is a demonstration project. For production use, additional security measures, compliance with healthcare regulations, and professional review would be required.
"# mindmate" 
