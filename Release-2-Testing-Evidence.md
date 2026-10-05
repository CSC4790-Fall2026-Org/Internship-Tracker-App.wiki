# Release 2: Evidence of Progress

**Branch:** `main` · **Tag:** `release2` · **Stack:** React + Supabase

Screenshots and sample output showing working, connected features for our shallow-trench user stories.

---

## 1. Dashboard
<img width="1509" height="825" alt="image" src="https://github.com/user-attachments/assets/2ae6a920-7ace-4f63-ae12-80ea0303e45c" />
*User story #2: Dashboard shows application totals, counts by status, and upcoming deadlines, loaded live from Supabase.*

## 2. Applications list
<img width="1495" height="774" alt="image" src="https://github.com/user-attachments/assets/9f91e289-ad4a-42fe-be73-9a84cd5060d0" />*User story #_12: All of the user's applications (company, position, status, deadline) are pulled from the `applications` table.*

## 3. Add a new application
<img width="1512" height="822" alt="image" src="https://github.com/user-attachments/assets/3c6e259a-5682-409b-b2dd-1e63f4fde013" />
<img width="355" height="681" alt="image" src="https://github.com/user-attachments/assets/5d735cc5-a26b-4471-b399-949c1bf2c8cf" />

*User story #11: A new application is submitted through the form and appears in the list immediately after saving.*

## 4. Saved in the database (front-end ↔ back-end connection)
<img width="1221" height="166" alt="image" src="https://github.com/user-attachments/assets/5050d8b8-3350-4a77-9be5-8ed26a7e7e6b" />
*The record added in #3 appears in the Supabase `applications` table, confirming the React frontend writes to the database.*

## 5. Sample API output
`GET /rest/v1/applications` → `200 OK` (copied from browser DevTools → Network → Response):

<img width="646" height="643" alt="image" src="https://github.com/user-attachments/assets/7ab2ba0f-e3c8-4082-8216-2f3226d4263f" />
---
