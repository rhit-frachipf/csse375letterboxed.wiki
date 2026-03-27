Refactoring summary:

Extracted [user_store.py](vscode-file://vscode-app/c:/Users/frachipf/AppData/Local/Programs/Microsoft%20VS%20Code/cfbea10c5f/resources/app/out/vs/code/electron-browser/workbench/workbench.html) — User dataclass, UserRepository, and AuthService replaced raw dict/db manipulation in [httpserver.py](vscode-file://vscode-app/c:/Users/frachipf/AppData/Local/Programs/Microsoft%20VS%20Code/cfbea10c5f/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Replaced Flask app globals — app.username, app.loggedin, etc. moved to flask.session
Split scripts.js — 325-line monolith split into storage.js, api.js, ui.js, app.js, and a thin scripts.js entrypoint
Extracted shared helpers — bool_response() (Python), postForm() (JS), and renderMovieList() (JS) replace duplicated blocks
Grouped loose data — movie primitives unified into one object; users are User dataclass instances
Rewrote tests — backend tests use session injection; JS tests import and call real module functions

These are all the initial refactorings done by the AI. Before starting on the refactoring, I had the AI give me its plan on what smells it identified and what refactorings it planned on doing. For each of those plans, I read through the code and verified that each of its complaints were valid and its plans would properly fix them. After verifying, I had the AI refactor all of its changes and double checked that the app still worked and that it actually made the changes it said it was going to. Everything looked good and worked well.