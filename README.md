# User Registration Form

A modern, responsive web application for user registration with SQLite database storage. Built with Express.js, HTML5, CSS3, and vanilla JavaScript.

## 🌟 Features

- **Responsive Design** - Works seamlessly on desktop and mobile devices
- **Real-time Validation** - Instant feedback on form inputs
- **SQLite Database** - Persistent data storage with automatic table creation
- **Duplicate Prevention** - Email uniqueness validation
- **Live User List** - View all registered users in real-time
- **Modern UI** - Beautiful gradient design with smooth animations
- **REST API** - Clean API endpoints for data operations

## 📋 Form Fields

- **Full Name** - Text input with character validation
- **Gender** - Dropdown selection (Male, Female, Other, Prefer not to say)
- **Email Address** - Email validation with duplicate checking
- **Country** - Dropdown with 20+ country options including Thailand

## 🚀 Quick Start

### Prerequisites

- Node.js (v14 or higher)
- npm package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Universeisu/mybasicweb.git
   cd mybasicweb
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the server**
   ```bash
   npm start
   ```

4. **Open your browser**
   ```
   http://localhost:3000
   ```

## 📁 Project Structure

```
basicweb/
├── server.js          # Express.js backend server
├── database.js        # SQLite database operations
├── package.json       # Project dependencies
├── public/
│   ├── index.html     # Registration form
│   ├── styles.css     # CSS styling
│   └── script.js      # Frontend JavaScript
└── registration.db    # SQLite database (auto-created)
```

## 🔧 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serve registration form |
| `POST` | `/api/register` | Register new user |
| `GET` | `/api/users` | Get all registered users |
| `GET` | `/api/check-email/:email` | Check email availability |

### Register User
```bash
POST /api/register
Content-Type: application/json

{
  "name": "John Doe",
  "gender": "male",
  "email": "john@example.com",
  "country": "Thailand"
}
```

### Response
```json
{
  "success": true,
  "message": "User registered successfully",
  "user": {
    "id": 1,
    "name": "John Doe",
    "gender": "male",
    "email": "john@example.com",
    "country": "Thailand"
  }
}
```

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    gender TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    country TEXT NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

## 🎨 Features in Detail

### Frontend Validation
- **Name**: Minimum 2 characters, letters and spaces only
- **Email**: Valid email format, real-time duplicate checking
- **Gender**: Required selection from dropdown
- **Country**: Required selection from predefined list

### Backend Security
- Input sanitization and validation
- SQL injection prevention with prepared statements
- CORS enabled for cross-origin requests
- Proper error handling and status codes

### User Experience
- Loading states during form submission
- Success/error message display
- Form shake animation on validation errors
- Auto-refresh user list after registration

## 🌍 Supported Countries

Thailand, United States, United Kingdom, Canada, Australia, Germany, France, Japan, South Korea, China, India, Singapore, Malaysia, Indonesia, Philippines, Vietnam, Myanmar, Laos, Cambodia, Brunei

## 🛠️ Technology Stack

- **Backend**: Node.js, Express.js
- **Database**: SQLite3
- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Styling**: CSS Grid, Flexbox, CSS Animations
- **Middleware**: body-parser, cors

## 📦 Dependencies

```json
{
  "express": "^4.18.2",
  "sqlite3": "^5.1.6",
  "body-parser": "^1.20.2",
  "cors": "^2.8.5"
}
```

## 🔍 Development

### Running in Development Mode
```bash
npm start
```

### Testing the API
```bash
# Test server health
curl http://localhost:3000

# Register a user
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","gender":"male","email":"test@example.com","country":"Thailand"}'

# Get all users
curl http://localhost:3000/api/users
```

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Universeisu**
- GitHub: [@Universeisu](https://github.com/Universeisu)

## 🙏 Acknowledgments

- Built with modern web technologies
- Responsive design inspiration from modern UI trends
- SQLite for lightweight database solution

---

⭐ **Star this repository if you found it helpful!**