# How Everything Works Together

This file explains how Firebase, Firestore, Cloud Functions, and our code fit together.

**Status date: 2026-10-20.** The tables in sections 3 and 11 show what is built and what is not. Update them when something changes.

---

## 1. The big picture, as a restaurant

| Piece | In the restaurant | In our app |
|---|---|---|
| **Firebase Hosting** | The dining room and the menu | Gives the website files to the user |
| **The browser** | The customer | Runs our JavaScript on the user's own computer |
| **Firebase Auth** | The guard who checks your ID | Google sign-in. It knows who you are |
| **Firestore** | The big filing cabinet | Stores categories, items, challenges, matchups, votes |
| **Security rules** | The sign on the cabinet that says who may open which drawer | `firestore.rules` |
| **Cloud Functions** | The chef in the back kitchen | Our own code that runs on Google's computers |
| **Cloud Scheduler** | The kitchen alarm clock | Starts a function at a set time |

How they connect:

```
                 Firebase Hosting
          (sends HTML, CSS and JS files)
                       |
                       v
   +----------------- BROWSER ------------------+
   |  our JavaScript runs on the user's computer |
   +---------+-------------------+---------------+
             |                   |
             v                   v
      Firebase Auth     Firestore  <-- security rules check every request
      (who are you?)    (the data)
                               ^
                               | (Admin SDK: the rules do not block it)
                               |
                        Cloud Functions  <-- Cloud Scheduler (the timer)
                        (NOT BUILT YET)
```

- Today, the browser talks **straight to Firestore**.
- Later, the important jobs (voting and moving winners forward) move to Cloud Functions.

---

## 2. Where does each piece of code run?

| Where | What runs there | Can the user change it? |
|---|---|---|
| **The user's browser** | Everything in `frontend/` (HTML, CSS, JavaScript) | **Yes.** Anyone can open the browser tools and edit it |
| **Google's servers** | Firestore, the security rules, Auth, Cloud Functions | **No** |

The most important rule of this project:

> Never trust the browser. Anything important must be checked on Google's servers.

- Hiding a button only changes what people see.
- The Firestore rules decide what is really allowed.
- Voting must move to a Cloud Function, because a user could change our JavaScript and fake a vote count.

---

## 3. The services in our project

### Firebase Hosting
- Serves the `frontend/` folder.
- The web address is `https://project-cf1e9443-caf0-460e-9ef.web.app`.
- **Status: deployed.**
- The Hosting emulator runs only the website on your computer. Auth, Firestore, and Storage are still the **real** project, so test data you save is real.

### Firebase Auth
- Google sign-in. `auth.js` handles the buttons, the name, and the photo.
- It gives us `user.uid`, the user's unique id.
- **Status: working.**

### Firestore
- The database. It is NoSQL: collections of documents, like folders of JSON files.
- Collections: `categories`, `items`, `challenges`, `matchups`, and later `votes`.
- It has a live feature, `onSnapshot`. The bracket page listens to it and updates without a refresh.
- **Status: working, in test mode.**

### Security rules (`firestore.rules`)
- They check every read and write that comes from a browser.
- **Status: written in the repo. Check whether they are deployed** (see section 10). Until they are, the database is in test mode and anyone with the project id can read and write everything.
- **Deadline:** test mode ends about 30 days after the database was created, in early November. After that, every read and write fails. Check the exact date in Firebase Console → Firestore → Rules.

### Cloud Storage
- For files and images.
- **Status: set up and empty.** Item pictures are links (`https://...`), not uploads.

### Cloud Functions
- Our own backend code, in `backend/functions/`. Written in Node.js.
- They run on Google's servers. A function can be started by a web request, by a button in the app, by a change in Firestore, or by a timer.
- They use the **Admin SDK**, so the Firestore rules do **not** block them. That is why they can do jobs the browser is not allowed to do.
- **Status: not built.** The only function is `helloWorld`. It is a test, and nothing calls it.
- The project is already on the Blaze (pay-as-you-go) plan, which Cloud Functions need.

### Cloud Scheduler
- A timer that starts a function at set times. A scheduled function creates its job on deploy.
- **Status: not used yet.**

---

## 4. Our code and what each file talks to

| File | Talks to | What it does |
|---|---|---|
| `frontend/js/app.js` | Firebase | Starts Firebase one time. Exports `app`, `auth`, `db`, `storage` |
| `frontend/js/auth.js` | Auth | Login, logout, and the navbar profile |
| `frontend/js/categories.js` | Firestore | **Reads** categories and items. **Writes** categories and items |
| `frontend/js/start-challenge.js` | Firestore | **Reads** categories and items. **Writes** one challenge and its matchups, in one batch |
| `frontend/js/bracket.js` | Firestore | **Reads live** one challenge and its matchups. Reads a category name. Finds the newest challenge |
| `firestore.rules` | Firestore | Decides who can read and write |
| `backend/functions/index.js` | Nothing yet | The `helloWorld` test |
| `firebase.json` | Firebase CLI | Says what `firebase deploy` sends |

How the files load:

```
a page loads auth.js  ->  auth.js imports app.js  ->  app.js starts Firebase
a page loads its own file (categories.js, bracket.js...) -> that file imports app.js too
```

- A JavaScript module runs only once, so Firebase starts only once.
- Nobody pastes the Firebase config into another file.
- All Firebase imports use version `10.0.0`.

---

## 5. The data

```
categories/{id}  ->  items/{id}      (each item has a categoryId)
challenges/{id}  ->  matchups/{id}   (each matchup has a challengeId)
```

| Collection | Fields |
|---|---|
| `categories` | `name`, `description` (optional), `createdBy`, `createdAt` |
| `items` | `name`, `categoryId`, `addedBy`, `createdAt`, `imageUrl` (only if there is one) |
| `challenges` | `categoryId`, `bracketSize` (8, 16 or 32), `status` ("open"), `createdBy`, `createdAt`, `roundEndsAt` |
| `matchups` | `challengeId`, `round`, `position`, `itemA`, `itemB`, `votesA`, `votesB`, `winnerId` |
| `votes` (later) | `userId`, `matchupId`, and more. Written by a Cloud Function |

- `createdBy` and `addedBy` are the user's `uid`.
- `createdAt` is `serverTimestamp()`, so the server sets the time, not the browser.
- `itemA` and `itemB` are `{ id, name, imageUrl }`, or `null` when the slot is TBD.
- The item name and picture are saved inside the matchup. The bracket shows them with no extra reads, and removing an item later does not break a running bracket.
- `winnerId` is the id of the winning item, or `null`.

One matchup:

```javascript
{
  challengeId: "abc123",
  round: 1,
  position: 0,
  itemA: { id: "i1", name: "CC's Coffee", imageUrl: "" },
  itemB: { id: "i2", name: "PJ's Coffee", imageUrl: "" },
  votesA: 3,
  votesB: 1,
  winnerId: null
}
```

### Why challenges and matchups are separate

- A challenge is saved once and rarely changes.
- A matchup changes every time someone votes.
- Firestore is slow when one document gets many writes (about one per second).
- Small matchup documents also keep live updates small.
- A challenge has `size - 1` matchups: 7, 15, or 31.

---

## 6. What happens today (built)

### Login
1. The user clicks "Sign in with Google" on `login.html`.
2. `auth.js` opens the Google popup.
3. Firebase Auth remembers the user. `auth.js` shows the photo, name, and Logout.

### Add a category
1. The user types a name on the Categories page.
2. `categories.js` checks the name and the login, then reads all categories to look for a duplicate.
3. `addDoc` saves the category in Firestore. The rules check the data first.

### Add an item
1. The user picks a category, then types a name, and maybe an `https://` image link.
2. `categories.js` saves the item with the category's id.

### Start a challenge
1. The user picks a category and a size (8, 16, or 32).
2. `start-challenge.js` reads that category's items. If there are too few, it shows a message and stops.
3. It shuffles the items (Fisher-Yates) and keeps the first N.
4. It builds one batch: 1 challenge and `size - 1` matchups. Round 1 has the picked items in pairs. Later rounds are empty.
5. `batch.commit()` saves all of it, or none of it.
6. The user goes to `/index.html?challenge=ID`.

### Open the bracket
1. `bracket.js` reads `?challenge=ID` from the address. With no id, it finds the newest challenge.
2. It starts two live listeners: one on the challenge, one on its matchups.
3. Every change in Firestore draws the bracket again, with no refresh.
4. A timer updates the countdown text every second.

---

## 7. What is planned (needs Cloud Functions)

### How the timer works today
- When a challenge starts, the page saves `roundEndsAt` (now plus 24 hours).
- The bracket page subtracts the current time every second and shows the result.
- This is **only text** in the browser. When it reaches zero, the line says "has ended", and nothing else happens.

### Voting
1. The user clicks Vote.
2. The browser calls a Cloud Function and sends only the matchup id and the side (A or B).
3. The function checks: the user is logged in, the round is still open, and the user is under 3 votes per minute (it counts that user's votes from the last 60 seconds).
4. It saves a document in `votes`, and adds 1 to `votesA` or `votesB` in a transaction.
5. `onSnapshot` sends the new count to everyone watching.

Why a function and not the browser:
- Rules cannot count, so they cannot enforce "3 votes per minute".
- Rules cannot stop a user from writing `votesA: 9999`.
- So the `votes` collection and the vote counts are closed to browser writes. Only the function writes them.

### Closing a round and moving winners forward
1. Cloud Scheduler starts a function on a schedule, for example every minute.
2. The function finds challenges whose `roundEndsAt` has passed.
3. For each undecided matchup in the active round, it sets `winnerId` (the item with more votes).
4. It copies the winner into the next round:
   - round `r + 1`, position `floor(p / 2)`
   - `itemA` if `p` is even, `itemB` if `p` is odd
   - the same `{ id, name, imageUrl }` object
5. It sets a new `roundEndsAt` for the next round.
6. After the final, it marks the challenge as finished. The Past Winners page will read these.

### Creating challenges on the server
- Today the browser picks the random items and saves the challenge. A user could change the code to pick their own items, or set `roundEndsAt` to any date.
- Later, a function does the picking and the saving, and uses the server clock.
- Then the browser `create` rules for `challenges` and `matchups` become `if false`.

---

## 8. Security

| Who | Can do |
|---|---|
| Anyone (not logged in) | Read categories, items, challenges, matchups |
| Logged-in user | Create a category, an item, a challenge, and its matchups, with valid data |
| A user's browser | **Nothing else.** No edit and no delete, and nothing in `votes` |
| Cloud Functions | Everything (the rules do not apply) |
| Team members (Editors in the Firebase project) | Everything in Firebase Console, including deleting. Console actions skip the rules |

- The rules check the data, not only the login: lengths, field names, `createdBy` equals the user's `uid`, `createdAt` equals the server time, `bracketSize` is 8, 16, or 32, and counts start at 0.
- Anything not listed in the rules is blocked.
- The Firebase config in `app.js` is **not a secret**. Anyone can see it in the browser. The protection is the rules.
- User-typed text goes into the page with `textContent`, never `innerHTML`, so HTML in a name cannot run.
- Users cannot remove items. The team does it in Firebase Console. Check first that the item is not in a running challenge.
- **Known gap:** a logged-in user can still create matchups alone, and can make many categories or challenges. The server version in section 7 closes most of this.

---

## 9. Costs

Free monthly limits we care about:

| Service | Free limit |
|---|---|
| Firestore reads | 50,000 per day |
| Firestore writes | 20,000 per day |
| Cloud Functions | 2 million calls per month |
| Hosting | 10 GB stored, 360 MB per day transferred |

- We also have a $300 trial credit. It is used only when a free limit is passed.
- A $5 budget alert sends an email. It does not stop anything.
- Check it: Google Cloud Console → Billing → Reports (should be $0), and Firebase Console → Firestore → Usage.

Where the reads come from:

| Page | Reads when it opens |
|---|---|
| Categories | All categories and all items |
| Start Challenge | All categories, then that category's items each time the choice changes, and once more when you click Start |
| Bracket | 1 challenge + `size - 1` matchups + 1 category name |

- **Live updates cost reads.** Every change to a matchup counts as one read for **each person who is watching**. When voting is built, a busy bracket can use many reads. Watch the usage.
- A 32-team challenge is 32 writes. A batch can hold up to 500.

---

## 10. Deploying

| Command | What it deploys |
|---|---|
| `firebase emulators:start --only hosting` | Nothing. It runs the website on `http://localhost:5000` |
| `firebase deploy --only hosting` | The website only |
| `firebase deploy --only firestore:rules` | The security rules only |
| `firebase deploy --only functions` | Cloud Functions only (later) |
| `firebase deploy` | Everything that `firebase.json` lists |

- **`firebase.json` decides what a plain `firebase deploy` sends.** If it has a `firestore` section, the rules go too. If it has a `functions` section, the functions go too. Always use `--only` so you deploy what you mean to.
- To deploy the rules, `firebase.json` needs `"firestore": { "rules": "firestore.rules" }`.
- Only the owner deploys, from `main`, after the pull requests are merged.
- Deploy the rules only when every page that saves data uses the field names in section 5. If not, those saves fail with "Missing or insufficient permissions".
- For functions, `firebase.json` also needs a `functions` section that points to the folder with `package.json`.

---

## 11. Status

| Piece | Status |
|---|---|
| Hosting | Deployed |
| Auth (Google sign-in) | Working |
| Firestore | Working, in test mode |
| Security rules | Written in the repo. Check if deployed |
| Categories page | Built |
| Start Challenge page | Built |
| Bracket page (live) | Built |
| Vote buttons | Disabled |
| Voting Cloud Function | **Not built** |
| Round advancing and the scheduler | **Not built** |
| Past Winners page | **Not built** |
| Cloud Storage | Set up, not used |
| `helloWorld` function | Test only. Not deployed, and nobody calls it |

---

## 12. Decisions we still need to make

- If a matchup ends in a tie, who wins?
- Can a user vote for both items in one matchup? Can they change a vote?
- Is the limit only "3 votes per minute", or also one vote per matchup?
- How do we mark a finished challenge, and what does Past Winners show?
- Should the home page show a list of all challenges? Today it shows only the newest one.

---

## Words to know

| Word | Meaning |
|---|---|
| Collection | A folder of documents in Firestore |
| Document | One record in a collection, with fields |
| Rules | Server-side checks on every browser read and write |
| Admin SDK | The tool Cloud Functions use. It skips the rules |
| `onSnapshot` | A live listener. It runs again every time the data changes |
| Batch | Many writes saved together. All succeed, or none does |
| Transaction | A safe read-then-write that handles two people at the same time |
| Emulator | A copy that runs on your computer. Ours runs only the website |