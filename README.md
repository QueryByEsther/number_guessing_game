# Number Guessing Game

A Bash-based number guessing game that uses PostgreSQL
to store player statistics.

## Features

- Randomly generates a number between 1 and 1000.
- Allows players to guess until they find the number.
- Provides higher and lower hints.
- Validates non-integer guesses.
- Recognises returning players.
- Tracks games played and best game scores.

## Technologies Used

- Bash
- PostgreSQL
- Git

## How to Run

1. Create the number_guess database.
2. Create the users table.
3. Ensure PostgreSQL is running.
4. Run:

```bash
./number_guess.sh
## Database Setup

Connect to PostgreSQL and create the database:

```sql
CREATE DATABASE number_guess;
\c number_guess
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(22) UNIQUE NOT NULL,
    games_played INT DEFAULT 0,
    best_game INT
);
