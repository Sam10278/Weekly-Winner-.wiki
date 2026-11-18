# Category Voting: What Changed

People now vote for the **next category** on their own page. On Monday at 9:00 AM, auto-start picks the category with the most votes.

## How it works

- The Category Vote page lists open categories with **8 or more items**.
- A user can vote for **many** categories, once for each, and can click again to **remove** a vote.
- Monday 9:00 AM: auto-start picks the category with the most votes. A tie is broken at random. Zero votes picks at random.
- The picked category is closed, and **all category votes are deleted**. The new week starts at zero.
- It is separate from bracket voting (different page, function, and data).

## Files

| File | Change |
|---|---|
| `backend/functions/categoryVote.js` | **New.** `toggleCategoryVote`: adds or removes a vote |
| `backend/functions/startChallenge.js` | `pickCategory` uses votes. New `clearCategoryVotes` |
| `backend/functions/index.js` | Exports the new function. Clears votes after a challenge starts |
| `firestore.rules` | New `categoryVotes` block: logged-in users read, only the function writes |
| `frontend/pages/category-vote.html` | **New.** The page |
| `frontend/js/category-vote.js` | **New.** Loads categories, shows totals, sends votes |
| `frontend/css/category-vote.css` | **New.** Styles |
| Every navbar | New "Category Vote" link |

## Data

`categoryVotes/{categoryId}_{userId}` with `categoryId`, `userId`, `createdAt`. One document for each user and category, so a double vote is impossible. Totals come from counting these documents.

## Key code

- **`toggleCategoryVote`:** checks login, the category exists, is not closed, and has 8+ items to **add** a vote. If your vote exists it deletes it, otherwise it creates it. Runs in a transaction.
- **`pickCategory`:** counts votes for each eligible category, keeps the highest, picks one at random among ties, then chooses a size it can fill (8, or random 8 or 16 with 16+ items).
- **`clearCategoryVotes`:** deletes all votes in batches of 500, after the challenge is saved. A failure is only logged.

## Known limits

- Anyone logged in can see who voted for which category.
- Many Google accounts can vote many times.
- If cleanup fails, old votes carry into next week. Check the logs each Monday.