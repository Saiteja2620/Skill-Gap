Enhanced Skill Gap Platform
A professional AI-driven skill-match and development platform for students and college administrators, built with modern technologies and MongoDB integration.

Features
For Students: Your Career Launchpad
Simple Onboarding: Secure, hassle-free registration and login using JWT technology.
Smart Resume Analysis: Just upload your PDF or Word doc. Our AI reads between the lines to extract your true skill set.
Close the Gap: Instantly see how your current skills stack up against your dream job.
Personalized Growth: Stop wondering what to learn next. Get a custom roadmap of learning resources and projects tailored just for you.
ATS Mastery: Understand how "robot-friendly" your resume is with a dedicated score and actionable tips to improve it.

Opportunity Matching: See a real-time percentage match for open positions in our database.

For Administrators
Ready-to-Go Jobs: Comes pre-loaded with 5 major companies and 25 distinct job profiles to get you started immediately.
Bird’s-Eye Analytics: Get a clear view of the talent pool across the entire college. Identify which skills are trending and where the gaps lie.
Automated Guidance: Let the AI suggest workshops and events based on what the student body actually needs.
Direct Connection: Send encouraging, targeted notifications to students who need that extra nudge to close a specific skill gap.

Technology Stack
The Engine (Backend)
FastAPI: Powering a lightning-fast, modern Python backbone.
MongoDB & Motor: A flexible NoSQL database setup that scales as your student body grows.
AI/ML Suite: Using Sentence Transformers and Semantic Similarity to understand skills as concepts, not just keywords.

The Interface (Frontend)
React & Tailwind CSS: A clean, professional, and fully responsive UI that looks great on a desktop or a phone.
Axios: Ensuring smooth, reliable communication between the front end and the server.

AI/ML Features
- NLP Models: Skill extraction using sentence transformers
- Semantic Similarity: Advanced skill matching
- ATS Scoring: Resume optimization suggestions
- Recommendation Engine: Personalized learning paths

Quick Start
Prerequisites
- Python 3.8+
- Node.js 14+
- MongoDB
- Homebrew (for macOS)

1. Install MongoDB
bash
nstall MongoDB
brew install mongodb-community
Start MongoDB
brew services start mongodb-community


2. Start the Platform
bash
Make the script executable
chmod +x start_platform_final.sh

Start the platform
start_platform_final.sh

3. Access the Platform
Student Portal: http://localhost:3000
Admin Portal: http://localhost:3000/admin
API Documentation: http://localhost:8000/docs

Authentication

Admin Login
Email: admin@college.edu
Password: admin123

Sample Student Logins
Email: john.doe@student.edu | Password: password123
Email: jane.smith@student.edu | Password: password123
Email: mike.johnson@student.edu | Password: password123

Student Registration
Students can register with any email/password combination.

 Pre-populated Data

The platform comes with comprehensive sample data:

Companies (5)
TechCorp Solutions: Technology company in San Francisco
DataFlow Analytics: Data science company in New York
CloudScale Technologies: Cloud computing in Seattle
StartupXYZ: Fintech startup in Austin
AI Innovations Inc: AI research company in Boston

Job Profiles (5)
Software Engineer: Mid-level position at TechCorp
Data Scientist: ML/AI role at DataFlow Analytics
DevOps Engineer: Senior cloud infrastructure role
Frontend Developer: Junior to mid-level at StartupXYZ
Backend Developer: Python/FastAPI role at AI Innovations

Skills Database
Technical Skills: Python, JavaScript, React, AWS, Docker, etc.
Soft Skills: Leadership, Communication, Teamwork, etc.
Project Skills: Machine Learning, Web Development, etc.

UI/UX Features

Professional Design
Modern Interface: Clean, responsive design
Tailwind CSS: Professional styling framework
Mobile Responsive: Works on all devices
Intuitive Navigation: Easy-to-use interface

Student Dashboard
Skill Visualization: Interactive skill charts
Job Matching: Real-time job compatibility
Progress Tracking: Learning path progress
Recommendations: Personalized suggestions

Admin Dashboard
Analytics Overview: Comprehensive insights
Job Management: Pre-populated job profiles
Student Analytics: Skill distribution and gaps
Company Profiles: Detailed company information

 Manual Setup (Alternative)

If you prefer to run components separately:

 Backend
bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000


 Frontend
bash
cd frontend
npm install
npm start


Seed Database
bash
After backend is running
curl -X POST http://localhost:8000/seed


API Endpoints

Authentication
POST /api/auth/register - Student registration
POST /api/auth/login - User login
GET /api/auth/me - Get current user

Student Features
POST /api/upload_resume - Upload and analyze resume
GET /api/student/profile - Get student profile

Admin Features
GET /api/admin/analytics/skill_distribution - Skill analytics
GET /api/admin/analytics/ats_scores - ATS score analytics
POST /api/admin/job/{job_id}/send_notifications- Send notifications

Job Management
GET /api/jobs/jobs- Get all job profiles
GET /api/jobs/companies - Get all companies
GET /api/jobs/jobs/{job_id}/analyses - Get job analyses

 Troubleshooting

Common Issues

1.MongoDB not running
   bash
   brew services start mongodb-community
  

2.Port conflicts
   bash
   lsof -ti:3000 | xargs kill
   lsof -ti:8000 | xargs kill
   

3.Dependencies issues
   bash
   cd backend && pip install -r requirements.txt
   cd frontend && npm install
   

4.Database connection issues
Ensure MongoDB is running
Check connection string in database service
Verify MongoDB is accessible on localhost:27017

Health Checks
Backend: http://localhost:8000/health
Database: Check MongoDB status
Frontend: http://localhost:3000

Key Improvements Made
Authentication System
JWT-based authentication
Secure password hashing
Role-based access control
Session management

Database Integration
MongoDB with Motor async driver
Pre-populated sample data
Proper data models
Database seeding

Professional UI
Tailwind CSS integration
Modern, responsive design
Professional color scheme
Intuitive navigation

Enhanced Features
Pre-populated job database
Advanced analytics
Skill gap analysis
Company management
argeted notifications

Code Quality
Proper error handling
Type hints and documentation
Modular architecture
Clean separation of concerns

Next Steps
The platform is now ready for production use with:
Professional authentication
MongoDB integration
Pre-populated data
Modern UI/UX
Comprehensive analytics
AI-powered features


If you encounter any issues:
1. Check the troubleshooting section
2. Verify all prerequisites are installed
3. Ensure MongoDB is running
4. Check the console logs for errors


