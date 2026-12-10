# URL Shortener

A URL shortener built with Flask, PostgreSQL and Redis, running in Docker Compose. I'm building it to understand how URL shorteners work under the hood: ID generation, base62 encoding and read-through caching.

**Status:** in progress. The Docker Compose setup (with health checks), the database schema and the connections to Postgres and Redis are done. The `/shorten` and redirect endpoints are next.

## Design
**Shortening a URL**
1. Save the long URL in Postgres and get back its auto-incrementing ID.
2. Encode the ID in base62 (`0-9a-zA-Z`) to get the short code. Base62 keeps codes short: six base62 characters cover about 56 billion IDs.
3. Cache the short code and long URL in Redis.
4. Return the short URL.

**Following a short URL**
1. Look up the short code in Redis.
2. On a cache miss, decode the code back to the ID, read the long URL from Postgres and cache it.
3. Redirect to the long URL.

## Tech stack
- **Python and Flask** for the API
- **PostgreSQL** for permanent storage. The data is highly structured, and I wanted ACID transactions, so a relational database fits better than NoSQL here.
- **Redis** as a cache in front of Postgres, since redirects are read-heavy
- **Docker Compose** to run all three services, with health checks so the app only starts once Postgres and Redis are ready

## Running locally
```bash
git clone https://github.com/anuragcodesdev/url-shortener.git
cd url-shortener
docker compose up --build
```
The API runs on `http://localhost:5000`.

## Next steps
- [ ] `POST /shorten` endpoint with base62 encoding
- [ ] `GET /<code>` redirect with read-through caching
- [ ] Tests
- [ ] Load test to compare redirect latency with and without the cache
