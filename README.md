# Social Feed 👥

A modern, interactive social media feed application built with Vue.js. Display, filter, and engage with posts in a responsive, user-friendly interface.

**[📖 Documentation](#documentation)** | **[💻 GitHub Repo](https://github.com/Sami-7264/social-feed)**

---

## ✨ Features

- **Interactive Post Feed** - Smooth, responsive feed display
- **Vue.js Powered** - Modern frontend framework with reactive components
- **Lightweight** - Minimal bundle size for fast loading
- **Clean Code** - Well-organized, maintainable codebase
- **Mobile Responsive** - Works perfectly on all devices
- **Real-time Updates** - Posts appear instantly for all users
- **Comment System** - Engage with posts and other users
- **User Authentication** - Secure login and registration

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **Frontend Framework** | Vue.js 3 |
| **Backend Framework** | Laravel |
| **Real-time** | Pusher / Laravel Echo |
| **Styling** | Tailwind CSS |
| **Database** | MySQL |
| **Build Tool** | Vite |

---

## 🎯 Project Highlights

- **Full-Stack Architecture** - Complete Laravel + Vue.js implementation
- **Real-Time Broadcasting** - Instant updates without page refreshes
- **Authentication** - Secure user management with Laravel Breeze
- **Scalable Design** - Component-based Vue.js structure
- **Production-Ready** - Error handling and validation

---

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- PHP 8+
- MySQL 5.7+
- Composer

### Installation

```bash
# Clone repository
git clone https://github.com/Sami-7264/social-feed.git
cd social-feed

# Install PHP dependencies
composer install

# Install JavaScript dependencies
npm install

# Configure environment
cp .env.example .env
php artisan key:generate

# Setup database
php artisan migrate

# Build frontend assets
npm run dev

# Start development server
php artisan serve
```

Visit `http://localhost:8000` to view the application.

---

## 📁 Project Structure

```
social-feed/
├── app/
│   ├── Models/          # Eloquent models (Post, Comment, User)
│   ├── Http/
│   │   ├── Controllers/ # Application controllers
│   │   └── Requests/    # Form requests
│   └── Events/          # Broadcasting events
├── resources/
│   ├── js/
│   │   ├── components/  # Vue components
│   │   ├── pages/       # Page components
│   │   └── app.js       # Application entry
│   └── views/           # Blade templates
├── routes/
│   └── web.php          # Web routes
├── database/
│   └── migrations/      # Database migrations
└── package.json         # Dependencies
```

---

## 💡 Key Technical Features

### Real-Time Updates
- Event broadcasting with Pusher
- Laravel Echo for client-side listeners
- Instant UI updates without page refresh

### Component Architecture
- Reusable Vue components
- Composition API usage
- Scoped styling with Tailwind

### Database Design
- Eloquent ORM for models
- Relationships between Post, Comment, and User
- Optimized queries with eager loading

---

## 🤝 Contributing

Contributions welcome! Here's how:

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature"
git push origin feature/your-feature
```

---

## 📊 Learning Outcomes

From this project you can learn:
- Vue.js 3 Composition API
- Laravel real-time event broadcasting
- Inertia.js server-side rendering
- Tailwind CSS for responsive design
- MySQL database relationships
- Authentication and authorization

---

## 📧 Contact

- **GitHub**: [@Sami-7264](https://github.com/Sami-7264)
- **Portfolio**: [View All Projects](https://github.com/Sami-7264)

---

## 📝 License

This project is open source and available under the MIT License.

---

⭐ If helpful, please star the repository!

**Last Updated**: June 2, 2026  
**Status**: Active Development ✨
