# Student Site

A collaborative platform for students to share their lives, homework, and experiences.

## Features

- 📝 **Life Posts**: Share photos, thoughts, and updates about your daily life
- 📚 **Homework Hub**: Post and organize assignments, due dates, and resources
- 🤝 **Collaboration**: Comment, discuss, and help each other with coursework
- 👥 **Student Profiles**: Showcase your interests, classes, and achievements
- 🔔 **Notifications**: Stay updated on posts and discussions you care about
- 🏷️ **Categories**: Filter posts by subject, type, or tags

## Tech Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Vite
- **Backend**: Node.js, Express, REST API
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT with bcrypt
- **File Storage**: Multer for image uploads

## Getting Started

### Prerequisites
- Node.js (v16+)
- PostgreSQL (v12+)
- npm or yarn

### Installation

1. Clone the repository
```bash
git clone https://github.com/rainyjiny/student-site.git
cd student-site
```

2. Install dependencies
```bash
npm install
cd frontend && npm install && cd ..
cd backend && npm install && cd ..
```

3. Set up environment variables
- Copy `.env.example` files in both frontend and backend
- Configure database connection and API endpoints

4. Run database migrations
```bash
cd backend
npx prisma migrate dev
```

5. Start the application
```bash
# Terminal 1: Backend
cd backend
npm run dev

# Terminal 2: Frontend
cd frontend
npm run dev
```

Visit `http://localhost:5173` to access the site.

## Project Structure

```
student-site/
├── frontend/          # React application
├── backend/           # Express API server
├── docs/             # Documentation
└── README.md
```

## Contributing

Pull requests are welcome! Please follow our contribution guidelines.

## License

MIT
