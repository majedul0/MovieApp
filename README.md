# 🎬 MovieApp

A modern, responsive React-based movie discovery application that lets users search for movies, view details, and manage their favorite selections. Built with Vite for fast development and optimized performance.

## ✨ Features

- **Movie Search**: Search for movies by title with real-time results
- **Movie Details**: View comprehensive movie information including ratings and release dates
- **Favorites Management**: Add/remove movies from your personal favorites list
- **Responsive Design**: Fully responsive UI that works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, dark-themed interface with smooth animations and transitions
- **Context API**: State management using React Context for favorites
- **Client-side Routing**: Navigation between Home and Favorites pages using React Router

## 🛠️ Tech Stack

- **Frontend Framework**: React 18.3+
- **Build Tool**: Vite 5.4+
- **Styling**: Modern CSS3 with CSS variables
- **Routing**: React Router v6
- **State Management**: React Context API
- **Linting**: ESLint with React plugins
- **Package Manager**: npm

## 📦 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/majedul0/MovieApp.git
   cd MovieApp
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to `http://localhost:5173`

## 📝 Available Scripts

- `npm run dev` - Start the development server with HMR
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check code quality

## 📂 Project Structure

```
src/
├── components/          # Reusable React components
│   ├── MovieCard.jsx   # Individual movie card component
│   └── NavBar.jsx      # Navigation bar component
├── pages/              # Page components
│   ├── Home.jsx        # Movie search and browse page
│   └── Favorites.jsx   # Favorites management page
├── contexts/           # React Context providers
│   └── MovieContext.jsx # Movie state management
├── services/           # API services
│   └── api.js          # Movie API integration
├── css/                # Stylesheets
│   ├── index.css       # Global styles
│   ├── App.css         # App component styles
│   ├── Home.css        # Home page styles
│   ├── MovieCard.css   # Movie card styles
│   ├── Navbar.css      # Navigation bar styles
│   └── Favorites.css   # Favorites page styles
├── App.jsx             # Main App component
└── main.jsx            # Application entry point
```

## 🎨 Design Features

- **Color Scheme**: Dark theme with Netflix-inspired red accent (#e50914)
- **Smooth Animations**: Hover effects and transitions for better UX
- **Flexible Grid Layout**: Responsive grid that adapts to different screen sizes
- **Card-based UI**: Elegant movie cards with overlay information on hover
- **Accessibility**: Proper focus states and semantic HTML

## 🔗 API Integration

The app integrates with The Movie Database (TMDb) API to fetch movie data. API calls are handled through the `services/api.js` module.

## 🚀 Performance

- **Vite Optimization**: Fast build times and optimized bundle size
- **Code Splitting**: Automatic route-based code splitting with React Router
- **CSS Variables**: Efficient styling with CSS custom properties
- **Image Optimization**: Proper image handling for movie posters

## 📱 Responsive Breakpoints

- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: > 1024px

## 🤝 Contributing

Contributions are welcome! Feel free to fork this project and submit pull requests for improvements.

## 📄 License

This project is open source and available under the MIT License.

## 📧 Contact

For questions or suggestions, please feel free to reach out via GitHub issues.

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react/README.md) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh
# MovieApp
