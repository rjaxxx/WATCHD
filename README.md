# Watchd

Watchd is a website for logging, rating, and tracking movies and TV shows in a personal watchlist. Search for titles, add them to your list, and rate what you've watched.

## Features

- Search movies and TV shows using the TMDB database
- Add titles to a personal watchlist
- Log and rate what you've watched
- Responsive, mobile-friendly design
- Built with accessibility in mind

## Built With

- [Flask](https://flask.palletsprojects.com/) for the web framework
- [SQLAlchemy](https://www.sqlalchemy.org/) and [WTForms](https://wtforms.readthedocs.io/) for the database and forms
- [TMDB API](https://developer.themoviedb.org/docs/getting-started) for movie and TV data

## Getting Started

### Prerequisites

- Python 3.x
- A free [TMDB API key](https://developer.themoviedb.org/docs/getting-started)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/rjaxxx/WATCHD.git
   cd WATCHD
   ```

2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root with the following:
   ```
   SECRET_KEY=your-long-random-secret-key
   TMDB_API_KEY=your-tmdb-api-key
   ```

   - `SECRET_KEY` can be any long string of letters and numbers. A longer key is more secure.
   - `TMDB_API_KEY` must be a valid key from TMDB. See the [getting started guide](https://developer.themoviedb.org/docs/getting-started) to get one.

4. Initialise the database:
   ```bash
   python init_db.py
   ```

5. Run the app:
   ```bash
   python app.py
   ```

6. Open your browser at `http://127.0.0.1:5000`.

## Project Structure

```
WATCHD/
├── app.py            # Main Flask application and routes
├── init_db.py        # Creates the database
├── requirements.txt  # Python dependencies
├── static/           # CSS, JavaScript, and images
└── templates/        # HTML templates
```

## Design Goals

Watchd is designed mainly for teenagers aged 13 to 18, who often use phones and expect fast, visually engaging pages. The site is built to be responsive and mobile-friendly, and to remain usable for people with disabilities or different accessibility needs.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
