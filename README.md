# CheckerApp

CheckerApp is a client–server application that helps professors distribute programming homeworks and automatically evaluate student submissions. The project includes a Qt desktop client for students and professors, plus a C++ server that handles authentication, assignment management, compilation, and similarity checks backed by a SQL Server database.

## Repository Structure
- `1_SRD/` – software requirements documentation and examples.
- `2_TP/` – test plan materials and examples.
- `3_Solution/` – source code for the product:
  - `CheckerAppClient/` – Qt application used by students, professors, and admins.
  - `SERVER/` – C++ server that exposes the homework management protocol over TCP and connects to SQL Server.
  - `Project Readme.md` – placeholder for solution-level notes.

## Features
- **Account management** – registration and login flows for students, professors, and admins via TCP commands.
- **Homework distribution** – professors can upload assignments and templates that students download inside the client.
- **Submission and compilation** – students submit solutions; the server compiles and executes them, returning diagnostics to the client.
- **Similarity and plagiarism checks** – server-side utilities compare outputs and highlight common code sections.
- **Statistics and review** – professors can browse student submissions, compare multiple solutions side by side, and view aggregated performance statistics.

## Architecture
- **Client** – Qt Widgets application (`CheckerAppClient/`) that handles UI, local code editing, and TCP communication through `ClientConnection`. UI entry point is `main.cpp`, which creates `MainWindow` for authentication and opens feature pages (`HomeWindowB`) based on the user role.
- **Server** – Windows C++ service (`SERVER/`) that listens on a TCP socket (`Connection`) and orchestrates requests using actions such as login/register, homework retrieval, template download/upload, result viewing, and plagiarism checks. Business logic is backed by:
  - `DB` – ODBC-based connector to SQL Server (see `DB.cpp` for the connection string and queries).
  - `Compiler` – compiles submitted code and returns build output.
  - `Logger` – lightweight logging to text files on the server and client.

## Prerequisites
- **Operating system:** Windows (server uses WinSock and SQL Server ODBC APIs).
- **Server:**
  - Visual Studio with C++ desktop development workload.
  - Microsoft SQL Server reachable from the server host.
- **Client:**
  - Qt 5+ with qmake or Qt Creator.
  - C++17 toolchain compatible with Qt.

## Configuration
1. **Database** – update the connection string in `3_Solution/SERVER/DB.cpp` if your SQL Server host, port, or database name differ from the defaults (`SERVER=localhost\\ANTONI0,55555;DATABASE=CheckerApp;Trusted_Connection=yes`).
2. **Network** – the client currently connects to `172.20.10.2:12345` (see `MainWindow` constructor). Change the IP/port to your server address before building the client.
3. **Logging** – client and server log to `logClient.txt` and `logServer.txt` in their respective build directories.

## Building and Running
1. **Start the server**
   - Open `3_Solution/SERVER/server.sln` in Visual Studio on Windows.
   - Build the solution; the entry point is `main.cpp`, which starts the TCP listener on port `12345` by default.
   - Ensure the SQL Server instance is running and reachable before starting the server.
2. **Launch the client**
   - Open `3_Solution/CheckerAppClient/CheckerApp.pro` in Qt Creator (or run `qmake`/`nmake` from the command line).
   - Build and run the Qt application. On launch it connects to the configured server address and prompts for login or registration.

## Usage
1. **Authentication** – sign up or sign in with your email and password.
2. **Students** – browse available homeworks, download templates, edit solutions, compile locally, and submit. Compilation results and similarity metrics are displayed in the UI.
3. **Professors/Admins** – upload new assignments and templates, review and compare student submissions, record grades or percentages, and remove accounts when needed.

## Development Notes
- The server and client both use singleton helpers (`Connection`, `DB`, `ClientConnection`, `Logger`). Avoid creating additional global state to keep lifecycle predictable.
- All protocol messages are sent over TCP with simple `$`-delimited payloads; update both client and server if you change the command format.
- Keep database schema in sync with the SQL queries defined in `DB.cpp` to avoid runtime errors.
