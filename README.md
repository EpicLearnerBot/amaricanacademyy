# American Academy - Computer Institute Management System

A comprehensive web application for managing a computer institute with separate Admin and Student dashboards.

## 🚀 Features

### 👨‍💼 Admin Panel
- **Dashboard**: Overview with analytics, charts, and key metrics
- **Student Management**: Add, edit, delete, and view student profiles
- **Admission Management**: Online admission form approval system
- **Course Management**: Create, edit courses with syllabus and materials
- **Fee Management**: Record payments and generate receipts
- **Attendance Management**: Mark and track attendance
- **Timetable Management**: Create and manage class schedules
- **Certificate Management**: Generate and manage certificates
- **Content Management**: Update website content, logos, and images

### 🎓 Student Dashboard
- View enrolled courses and progress
- Check attendance records
- Access fee receipts and payment history
- View recorded lectures and materials
- Download certificates
- Update profile information

### 🌐 Public Website
- Home page with institute information
- Course listings and details
- Online admission form
- Contact information
- Privacy policy

## 💻 Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Shadcn/UI** - UI components
- **Lucide React** - Icons

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **Bcrypt** - Password hashing

## 🛠️ Installation

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or cloud)
- Git

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd american-academy
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   
   Update the `.env.local` file with your configuration:
   ```env
   MONGODB_URI=mongodb://localhost:27017/american_academy
   JWT_SECRET=your_jwt_secret_key_here
   NEXT_PUBLIC_API_URL=http://localhost:5000/api
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   UPLOAD_PATH=./uploads
   ```

4. **Start MongoDB**
   
   Make sure MongoDB is running on your system.

5. **Run the application**
   
   Start the backend server:
   ```bash
   npm run server
   ```
   
   In a new terminal, start the frontend:
   ```bash
   npm run dev
   ```

6. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## 🔐 Default Accounts

### Admin Account
- **Email**: admin@americanacademy.com
- **Password**: admin123

### Student Account
- **Email**: student@americanacademy.com
- **Password**: student123

## 📁 Project Structure

```
american-academy/
├── app/                    # Next.js app directory
│   ├── admin/             # Admin dashboard pages
│   ├── student/           # Student dashboard pages
│   ├── login/             # Authentication pages
│   └── globals.css        # Global styles
├── components/            # Reusable UI components
│   └── ui/               # Shadcn/UI components
├── lib/                  # Utility functions
├── server/               # Backend Express server
│   ├── models/           # MongoDB models
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   └── index.js          # Server entry point
├── public/               # Static assets
└── uploads/              # File uploads directory
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration
- `GET /api/auth/profile` - Get user profile
- `PUT /api/auth/profile` - Update profile

### Admin Routes
- `GET /api/admin/dashboard/stats` - Dashboard statistics
- `GET /api/admin/students` - Get all students
- `GET /api/admin/admissions` - Get admission applications
- `PUT /api/admin/admissions/:id/review` - Review admission
- `GET /api/admin/courses` - Get all courses
- `POST /api/admin/courses` - Create new course

### Student Routes
- `GET /api/students/dashboard` - Student dashboard data
- `GET /api/students/courses` - Enrolled courses
- `GET /api/students/attendance` - Attendance records
- `GET /api/students/fees` - Fee information

## 🎨 Design System

The application uses a modern, clean design with:
- **Primary Colors**: Blue (#2563eb), White, Silver
- **Typography**: Inter font family
- **Layout**: Card-based design with responsive grid
- **Components**: Consistent UI components from Shadcn/UI
- **Icons**: Lucide React icon library

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcrypt
- Role-based access control
- Input validation and sanitization
- CORS protection
- Environment variable protection

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop computers
- Tablets
- Mobile phones

## 🚀 Deployment

### Frontend (Vercel)
1. Connect your GitHub repository to Vercel
2. Set environment variables in Vercel dashboard
3. Deploy automatically on push to main branch

### Backend (Railway/Heroku)
1. Create a new app on Railway or Heroku
2. Connect your GitHub repository
3. Set environment variables
4. Deploy the server directory

### Database (MongoDB Atlas)
1. Create a MongoDB Atlas cluster
2. Update MONGODB_URI in environment variables
3. Configure network access and database users

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support and questions:
- Email: support@americanacademy.com
- Documentation: [Link to docs]
- Issues: [GitHub Issues]

## 🔄 Version History

- **v1.0.0** - Initial release with core features
- Admin and Student dashboards
- Authentication system
- Course and student management
- Responsive design

---

**American Academy** - Empowering the next generation of tech professionals! 🎓💻
