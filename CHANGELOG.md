# Changelog

## v0.6.0

Released 2026-12-10.

### New

- **Select the statement** under the cursor, with its `;`: `Space s v` or `:statement`.
- **Save as a query file**: `Space s s` or `:saveas reports/users` saves the selection, or the statement
  under the cursor, to `queries/reports/users.sql`, making the folders. `:saveas!` overwrites.
- **Any database of a connection.** The connection's database is now optional: set, the console starts
  in it; empty, in the server's default. The tree lists the databases; `Space s d`, `:db <name>` or `Enter`
  on a database switches the tab to it, and the status line names it.
  - SQL Server: autocomplete reaches other databases: `select * from [sales].[dbo].[orders]`,
    `[sales]..[orders]`. A `USE` you run is followed.
  - PostgreSQL: switching reconnects. With a transaction open `:db` refuses; `:db!` rolls it back and switches.
- **Search the tree**: `/` in the Connections window finds databases, schemas, tables and columns of the
  selected connection.
- **Schema cache**: what the servers contain is kept on disk, shown at once on connecting and reloaded in the
  background (`syncing metadata…`). A `CREATE`, `ALTER` or `DROP` run in the console reloads it too.
- **Where the files live**: the first start asks for the data directory. `:datadir <path>` or
  `tbd --data-dir <path>` moves everything there later.
- **Command line, without the TUI**, for scripts and AI agents (`tbd --help`, `:help cli`):

  ```sh
  tbd -c -l                          # connections
  tbd -c prod -d -l                  # databases of a connection
  tbd -q -l                          # query files; tbd -q reports/ -l narrows the list
  tbd -p -l --all                    # parameters; tbd -p users/ -l --all narrows the list
  tbd -q reports/users --info        # parameters a query uses and the values they would get
  tbd -c prod -d shop -q reports/users -p users.testUser=222 -j
  ```

  A query is named by its path under `queries/`, without the extension. Parameters take the query's and the
  global saved values; `-p name=value` overrides one for this run only. A parameter left without a value
  stops the run and is named. Results print as a table, or as JSON with `-j`; at most 500 rows
  (`--limit N` for fewer), with a note on stderr when there are more. Exit codes: 0 done, 1 failed,
  2 wrong options or missing values.
