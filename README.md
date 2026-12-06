# MTW

A web app for discovering popular movies and managing a personal watchlist.

## Features

- Browse popular movies (data from the TMDB API)
- Create an account and log in
- Add movies to a personal watchlist and remove them
- View your profile
- Delete your account

## Tech Stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Frontend:** HTML templates served by Flask
- **External API:** [The Movie Database (TMDB)](https://www.themoviedb.org/)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/meriemalabouhroud-eng/mtw.git
   cd mtw
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Get a free API key from TMDB, then create a `.env` file:
   ```
   TMDB_API_KEY=your_key_here
   ```
4. Create the database (see `schema.sql`):
   ```bash
   sqlite3 movie.db < schema.sql
   ```
5. Start the app:
   ```bash
   python app.py
   ```
6. Open http://127.0.0.1:5000

## API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/movies` | Popular movies from TMDB |
| POST | `/register` | Create an account |
| POST | `/login` | Log in |
| GET | `/profile/<user_id>` | User profile |
| POST | `/watchlist` | Add a movie to the watchlist |
| GET | `/watchlist/<user_id>` | Get a user's watchlist |
| DELETE | `/watchlist/<id>` | Remove a movie |
| DELETE | `/account/<user_id>` | Delete an account |

## Roadmap

- Movie ratings and reviews
- Search and genre filters
- Password hashing and proper authentication

## Contributing

Contributions are welcome. Open an issue to report a bug or suggest a feature, or submit a pull request.

## License

This project is licensed under the MIT License.
