# blood-table

A local SQLite and CSV browser in one native binary, written in [Blood](https://github.com/anomalyco/blood).

![blood-table showing the orders table filtered to "shipped", sorted by total, next to a top-products SQL query](docs/screenshot.png)

```sh
./blood-table examples/store.db
# blood-table: http://127.0.0.1:8080
```

Open the URL and you get:

- **Tables:** every table in the sidebar with its row count.
- **Browse:** click a column to sort it, and type to filter rows as you go.
- **SQL:** a read-only SQL box with preset queries. Results show the query time measured by the server.
- **CSV files:** a `.csv` file opens as one table, and SQL works on it too.

There is no Node, no npm, no CDN and no web fonts. The HTML, CSS and JS are compiled into the binary, so it works fully offline.

## Quickstart

You need Blood v0.0.20 and Clang 16 or newer. Blood uses Clang to build native binaries; set `BLOOD_CC=/path/to/clang` if it is not on `PATH`.

```sh
git clone <this repo> && cd blood-table
blood build -o blood-table
./blood-table examples/store.db             # SQLite: categories, products, customers, orders
./blood-table examples/launches.csv --port 8081
```

The server binds to `127.0.0.1` only. The default port is `8080`.

## How it works

| Part | Uses |
|---|---|
| HTTP server and routes | Blood's first-party `http` package |
| SQLite reading and queries | `bsqlite`, Blood's SQLite-compatible engine |
| CSV import (into an in-memory table) | `csv` |
| Responses | hand-built JSON |

API:

- `GET /api/meta` returns the file and its tables, with row counts.
- `GET /api/rows?table=NAME` returns a table, up to 1,000 rows.
- `POST /api/query` takes SQL text and returns columns, rows and `ms`.

Errors come back as JSON with a 4xx status and the server keeps running:

- `400` for bad SQL
- `403` for writes such as `DELETE`
- `404` for an unknown table
- `413` for an oversized body

Source layout:

| File | Lines | What |
|---|---:|---|
| `src/main.blood` | 59 | arguments, startup, server |
| `src/api.blood` | 113 | routes, JSON errors, page |
| `src/store.blood` | 189 | opening files, queries, JSON |
| `src/import.blood` | 129 | CSV into an in-memory table |
| `src/ui.blood` | 353 | embedded web UI: 348 lines of HTML/CSS/JS, plus 5 lines of Blood |
| `src/blood_table_tests.blood` | 154 | 12 tests |

## Tests

```sh
blood check && blood test && blood lint src
```

The tests drive the request handler in-process, with no sockets. They cover:

- loading `store.db` and `launches.csv`
- the rows and query endpoints
- SQL on a CSV file
- the 1,000-row cap
- errors for bad SQL, unknown tables and write statements
- missing files

## Numbers

Measured once on one Linux x86-64 machine with the sample files. Treat these as rough figures, not benchmarks.

| Measure | Value |
|---|---|
| Binary size | 6,261,072 bytes (about 6.3 MB), dynamically linked against libc |
| Memory while serving `store.db` | about 8.5 MB (`VmRSS`) |
| Startup | about 2 ms until the port accepts connections |
| Sample `GROUP BY` | about 0.05 ms, as reported by the server over 50 runs |

## Status

Blood is pre-alpha (v0.0.20), and so is this app. It is meant for browsing local files, not for production use, and it is read-only by design. `bsqlite` supports a subset of SQLite's SQL; for example, `WITH RECURSIVE` and `RIGHT`/`FULL` joins are not supported. The sample data in `examples/` is fictional.

## How it was built

Claude Code (Opus 5.6) wrote the Blood code and the web UI, using the agent skill that ships with Blood (`share/skill` in the release archive). It took two prompts: the first built the app, and the second fixed the layout after a browser check. The result was reviewed and tested before release.

## License

MIT. See [LICENSE](LICENSE).
