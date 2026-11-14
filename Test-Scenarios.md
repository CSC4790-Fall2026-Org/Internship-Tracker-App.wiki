# Test Scenarios

Test data: Company A (Wishlist, deadline in 3 days), Company B (Applied 20 days ago), Company C (Interviewing, technical interview tomorrow).

| # | Scenario | Expected Result | 11/14/2026 |
|---|---|---|---|
| 1 | Build the web app with `npm run build` | Build finishes with no errors | Pass |
| 2 | Check the dashboard stat tiles with the test data | 2 in progress, 1 interviewing, 0 offers, 50% response rate | Pass |
| 3 | Check the dashboard's Needs attention list | Shows the Company C interview, then the Company A deadline, then a follow-up reminder for Company B | Pass |
| 4 | Open the calendar with the test data and one custom event | The Company C interview, the Company A deadline and the custom event each appear on the correct day | Pass |
| 5 | Change Company A' status to Closed | Its deadline is removed from the calendar and from Needs attention | Pass |
| 6 | Check Insights, then move Company B to Interviewing | Rates start at 50% response and 50% interview, then both go to 100% | Pass |
| 7 | Check what the AI coach receives, for a user with data and for an empty account | With data, it includes that user's companies, contacts and follow-ups. The empty account gets 0 applications and none of the other user's data | Pass |
| 8 | Fill the add-application form from a pasted job posting | Company, position, location, pay and deadline fill in, bad dates are dropped, and anything the user already typed is kept | Pass |
