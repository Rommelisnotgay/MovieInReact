# 🎬 Movie App

A modern React application for searching and managing your favorite movies using the TMDB API.

## 🚀 Features

- **Search Movies**: Search for movies by title
- **Popular Movies**: Browse popular movies by default
- **Movie Details**: View detailed information about any movie in a modal
- **Favorites**: Add/remove movies to your favorites list
- **Local Storage**: Your favorites are saved to browser storage
- **Pagination**: Navigate through search results with easy pagination
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Loading & Error States**: User-friendly loading spinners and error messages

## 🛠️ Tech Stack

- **React 19** - UI library
- **Vite 7** - Build tool & dev server
- **Tailwind CSS 4** - Styling with utility-first CSS
- **DaisyUI 5** - Component library built on Tailwind CSS
- **TMDB API** - Movie database API

## 📋 Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager
- TMDB API Key (Get it from [themoviedb.org](https://www.themoviedb.org/settings/api))

## 🔧 Installation

1. Clone the repository:

```bash
git clone <repository-url>
cd movie
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env.local` file in the root directory and add your TMDB API key:

```env
VITE_TMDB_API_KEY=your_api_key_here
```

## 📱 Available Scripts

- **`npm run dev`** - Start the development server (http://localhost:5173)
- **`npm run build`** - Build for production
- **`npm run preview`** - Preview the production build locally
- **`npm run lint`** - Run ESLint to check code quality

## 📂 Project Structure

```
src/
├── components/
│   ├── ErrorMessage.jsx      # Error message display component
│   ├── MovieCard.jsx         # Movie card component
│   ├── MovieDetailsModal.jsx # Movie details modal component
│   ├── Pagination.jsx        # Pagination controls
│   ├── SearchBar.jsx         # Search input component
│   └── Spinner.jsx           # Loading spinner component
├── App.jsx                   # Main application component
├── main.jsx                  # React entry point
└── index.css                 # Global styles
```

## 🎯 How to Use

1. **Search**: Use the search bar to find movies by title
2. **Browse**: View popular movies on the home page
3. **View Details**: Click on any movie card to see full details
4. **Add to Favorites**: Click the heart icon to save movies to your favorites
5. **Manage Favorites**: Switch to the "Favorites" tab to see your saved movies
6. **Pagination**: Use pagination controls to browse through pages of results

## 🌐 Environment Variables

| Variable            | Description                                        |
| ------------------- | -------------------------------------------------- |
| `VITE_TMDB_API_KEY` | Your TMDB API key for accessing the movie database |

## 📄 License

This project is open source and available for personal and educational use.
