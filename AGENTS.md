# Bank

A plain Java console banking application (login / signup / open account / money transfer / balance). No build tool, no dependency manager, no automated tests. Sources live in `src/bankApp`; the `Main` class is `bankApp.Main`. Per-bank seed data is in `meli/`, `melat/`, `resalat/`; users are in `userData.txt`.

## Cursor Cloud specific instructions

- Toolchain: the VM ships OpenJDK 21. The project targets Java 8 (`.idea/misc.xml`), but it compiles and runs fine on JDK 21. There is no Maven/Gradle/lint/test setup.
- Build (dev): `javac -d out/production/Bank src/bankApp/*.java`
- Run (dev): `java -cp out/production/Bank bankApp.Main`
- Hardcoded Windows paths (do not "fix" unless asked): the code opens files using Windows-style paths, e.g. `C:\Users\user\IdeaProjects\Bank\userData.txt` in `UserManagement.java` and `<bank>\accountData.txt` in `Bank.java`. On Linux those backslashes are part of the filename, so the app expects literal files named `C:\Users\user\IdeaProjects\Bank\userData.txt`, `meli\accountData.txt`, `melat\accountData.txt`, `resalat\accountData.txt` in the repo root. The startup update script creates these fixtures (copies of the real seed files); without them login/signup/bank-init throw `FileNotFoundException`/`RuntimeException`. These generated files are intentionally untracked — do not commit them.
- Interactive input gotcha: the app creates multiple `Scanner(System.in)` instances, so piping all stdin at once (`printf '...' | java ...`) makes the first scanner swallow the rest and crash with `NoSuchElementException: No line found`. Drive it like a real user, feeding one line at a time (e.g. a PTY, or `tmux send-keys` with short `sleep`s between lines).
- Sample credentials: users are listed in `userData.txt`; most passwords are `123` (e.g. username `ak` / password `123`). Note login reads users from the literal Windows-path file, while signup appends to the repo-root `userData.txt` — a newly signed-up user is not immediately usable for login without refreshing that fixture.
- Running mutates data files (`userData.txt`, `allAccount.txt`, and the literal `*\accountData.txt` fixtures). Restore tracked files with `git checkout -- userData.txt allAccount.txt` when you need a clean tree.
