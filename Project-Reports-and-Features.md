# Future Features:
1) When searching, display first available options for what has already been typed in the search bar, and allow those options to be selected
2) When viewing a movie, you can see other users ratings of the movie
3) View other users watchlists and rated movies
4) Allow for written reviews along with the star reviews

# Bad Code Smells and Prioritized Refactorings Identified from Original Project (With Help From AI):

The biggest problems are structural, not stylistic. Both the backend and frontend rely too heavily on shared global state, which makes the code fragile and spreads changes across too many places.

Main issues

Backend state is stored on the Flask app
Fowler smells: Temporary Field, Inappropriate Intimacy, Primitive Obsession
This mixes login state, user data, and request handling in one shared object, which is risky and will not scale to multiple users. Fix: move user/session logic out of [httpserver.py](vscode-file://vscode-app/c:/Users/frachipf/AppData/Local/Programs/Microsoft%20VS%20Code/cfbea10c5f/resources/app/out/vs/code/electron-browser/workbench/workbench.html) into a repository/service layer and use proper session storage.

The frontend script does too much
Fowler smells: Large Class, Divergent Change
scripts.js acts as state manager, API client, and UI controller all at once. Fix: split it into smaller modules like auth, movie API, storage, and page-specific UI logic.

Too much duplicated logic
Fowler smells: Duplicated Code, Shotgun Surgery
Similar rendering, POST requests, and JSON response code appear in multiple places in both scripts.js and [httpserver.py](vscode-file://vscode-app/c:/Users/frachipf/AppData/Local/Programs/Microsoft%20VS%20Code/cfbea10c5f/resources/app/out/vs/code/electron-browser/workbench/workbench.html). Fix: extract shared helper functions so each page/function only handles coordination.

User and movie data are just loose primitive fields
Fowler smells: Data Clumps, Primitive Obsession, Data Class
Movie info is spread across many separate variables, and user records are plain dictionaries. Fix: group related data into proper User and Movie objects and store them as single units.

Backend code is too tied to raw database structure
Fowler smells: Feature Envy, Inappropriate Intimacy
Functions in [httpserver.py](vscode-file://vscode-app/c:/Users/frachipf/AppData/Local/Programs/Microsoft%20VS%20Code/cfbea10c5f/resources/app/out/vs/code/electron-browser/workbench/workbench.html) directly manipulate nested storage data instead of using clear abstractions. Fix: add repository methods like find user, create user, update watchlist, and set rating.

JS tests are weak
Fowler smells: Speculative Generality, Duplicated Code
testScripts.test.js mostly recreates behavior instead of testing the real code in scripts.js. Fix: refactor the JS into importable functions and update tests to call the real implementation.

Best refactoring order

Move backend auth/session logic out of [httpserver.py](vscode-file://vscode-app/c:/Users/frachipf/AppData/Local/Programs/Microsoft%20VS%20Code/cfbea10c5f/resources/app/out/vs/code/electron-browser/workbench/workbench.html)
Split scripts.js into smaller modules
Replace scattered globals with real User and Movie objects
Extract repeated request/render helpers
Rewrite JS tests to test actual code
Bottom line — If you only do three things, do these first:

Remove Flask app globals for user/session state (Temporary Field, Inappropriate Intimacy)
Break up scripts.js (Large Class, Divergent Change)
Replace repeated primitive fields with proper objects and shared helpers (Data Clumps, Duplicated Code)