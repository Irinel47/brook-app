# brook

Test and explore your data where it already lives: CSV, Excel, Parquet and JSON files, DuckDB and MotherDuck, Postgres and Neon, Microsoft Fabric, and JSON APIs. Write a test once ("order_id is unique", "status is one of paid, pending, refunded", "every customer_id exists in customers"), run it whenever you like, and see the exact rows that break it.

brook is a Windows app. It runs on your computer: your data and passwords never go anywhere else.

![overview](screenshots/overview.png)

## Download

1. Download **brook.exe** from the [latest release](https://github.com/Irinel47/brook-app/releases/latest).
2. Run it. Windows may say **"Windows protected your PC"**, because brook isn't signed with a paid certificate: click **More info → Run anyway**. You see this once per version.
3. Pick a folder for your **workspace**: your connections, tests and saved queries are kept there. An empty folder starts a new one.

No installation, no account. Windows 10 or 11. For Microsoft Fabric, also install Microsoft's [ODBC Driver 18 for SQL Server](https://learn.microsoft.com/sql/connect/odbc/download-odbc-driver-for-sql-server).

To check your download is the one published here: next to `brook.exe` on the release is `brook.exe.sha256`. In PowerShell, `Get-FileHash brook.exe` must show the same value.

## A 5-minute tour

**Connect.** Under **connections**, add a database or an API: pick the type, fill in the form, **Test connection**, save. Files need no connection: put them in your workspace's `data` folder, or use **files → add a file**.

**Explore.** The **CATALOG** in the sidebar lists everything brook can read. Click a table to see its columns, a profile of its values and its first rows. **Query it** opens it in the query editor: read-only SQL, with names completed as you type, templates (row counts, nulls per column, duplicates…) and tabs.

![query](screenshots/query.png)

**Test.** On a table's **tests** tab, add tests from the list, or press **Suggest tests**: brook reads the table once and proposes the rules its data already follows. A failing test shows the rows that break it, and the SQL behind it. Already have your own checks? Keep them as **snippets** (queries that use `{{table}}`): pick one on any table, fill in the column, and turn it into a test with **Use as test**.

![tests](screenshots/tests.png)

**Run.** **Run all tests** on the overview, any time. brook keeps the history of every run.

**Keep a result.** **Keep as snapshot** stores a query's result on your computer, so you can join a Postgres result with a Fabric one and a CSV in a single query, or compare today's data with last week's.

**Type commands.** Press **Ctrl+K** to find anything, or type `>` (or press **Ctrl+Shift+P**) for commands: `run tests orders`, `new query on warehouse`, `keep the result as a snapshot`… Press **?** for every shortcut.

![commands](screenshots/commands.png)

## Your data and passwords

- **brook only reads.** It refuses any query that would change data, and on Postgres and Neon the database itself is told the session is read-only. On Fabric, use a read-only login to be sure.
- **Passwords and tokens** are kept in the Windows Credential Manager, encrypted by Windows and tied to your Windows login. They're never written in your workspace folder or in brook's log.
- **Nothing leaves your computer.** brook talks only to the databases and APIs you connect. There is no account, no telemetry, no cloud.
- **Tests run in your database.** Only the failing rows you ask to see, and results you keep as snapshots, come to your computer. Snapshots are stored in your workspace (`.brook\snapshots.duckdb`), unencrypted: don't share that folder.
- **Workspaces from someone else** ask before opening, since their tests would run on your connections.

## Something went wrong?

brook keeps a log of what it did and every error at `%APPDATA%\brook\logs\brook.log` (never passwords, data or SQL). **settings → log** has **Open log folder** and **Copy last 200 lines**: paste those when you report a problem.

## Uninstall

1. In brook, **settings → Remove brook from this computer**: deletes its log, its list of recent folders and every password it kept. Your workspace folders stay.
2. Delete `brook.exe`.
3. Delete your workspace folders too, if you don't need them anymore.

## License

brook is free to use. See [LICENSE.txt](LICENSE.txt), and [THIRD-PARTY-NOTICES.txt](https://github.com/Irinel47/brook-app/releases/latest) on each release for the open-source software inside it.
