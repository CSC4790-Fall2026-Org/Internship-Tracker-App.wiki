# Pipeline – Final Report
**CSC 4790 – Senior Projects, Fall 2026**
**Team:** Christian Marinas, Peter Breingan, Wade Weston
---
 
## 1. Final Artifact Links
| Artifact | Link |
| --- | --- |
| 1.1 Final Abstract (title + team members) | [Final abstract](https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/abstract/Pipeline_Abstract.txt) |
| 1.2 Final Poster | [Poster](https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/poster/Pipeline.jpg) |
| 1.3 Lightning Talk | [Lightning talk slides](https://github.com/CSC4790-Fall2026-Org/final-presentation-2026/blob/main/lightning-talk/Pipeline%20Lightning%20Talk.pptx) |
| 1.4 Project Management | [GitHub Project board](https://github.com/orgs/CSC4790-Fall2026-Org/projects/11) |
| 1.5 Final Demo Video | [OneDrive folder](https://villanova-my.sharepoint.com/:v:/g/personal/koberm01_villanova_edu/IQAYkZJd7kzpRLH5w5Wm3POBARBXydOLeWDpE110LcxoLMU?e=calpts) | 
---
 
## 2. Requirements

### 2.1 Key User Stories
Status is Completed, Deferred or Removed. Stories marked **\*Shallow trench** made up our Release 1 scope: application tracking and the dashboard. Links go to the matching item on our [project board](https://github.com/orgs/CSC4790-Fall2026-Org/projects/11).

| User Story | Status |
| --- | --- |
| As a student, I want a dashboard to view my applications, so that I can stay organized with upcoming things to do. ([#2](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/2)) | Completed<br>**\*Shallow trench** |
| As a user, I can add a new job/internship application with company, position, and status, so that it's saved in the system. ([#11](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/11)) | Completed<br>**\*Shallow trench** |
| As a user, I can see a list of all applications I've added, so that I know what I'm tracking. ([#12](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/12)) | Completed<br>**\*Shallow trench** |
| As a user, I can click into an application to see its full details, so that I can review it later. ([#13](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/13)) | Completed<br>**\*Shallow trench** |
| As a user, I can change an application's status (e.g., Applied → Interviewing), so that my tracker reflects reality. ([#14](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/14)) | Completed<br>**\*Shallow trench** |
| As a student, I want to sign in with email or Google, so that my applications are private and saved to my account. ([#6](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/6), [#37](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/37)) | Completed |
| As a student, I want a place to view the deadlines of my applications, so that I can stay on top of deadline dates. ([#1](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/1)) | Completed |
| As a student, I want my Pipeline deadlines and interviews to show up in Google Calendar, so that I see them next to the rest of my schedule. ([#47](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/47), [PR #60](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/60)) | Completed |
| As a student, I want to drag applications between status columns on a Kanban board, including on my phone, so that updating status is quick. ([#43](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/43), [#56](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/56)) | Completed |
| As a student, I want to import my existing tracking spreadsheet as a CSV, so that I don't have to re-enter past applications. ([#45](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/45)) | Completed |
| As a student, I want to keep a list of my networking contacts at each company, so that I know who to follow up with. ([#22](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/22)) | Completed |
| As a student, I want to upload my resume and get job and internship recommendations that match it, so that I find openings I'd be a good fit for. ([#32](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/32), [#41](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/41), [#42](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/42)) | Completed |
| As a graduating senior, I want to say what kind of role and field I'm looking for, so that I get full-time matches in my field instead of internships. ([#54](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/54), [PR #58](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/58), [PR #59](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/59)) | Completed |
| As a student, I want to ask an AI career coach questions about my own applications, so that I get advice specific to my search. ([#38](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/38)) | Completed |
| As a student, I want to paste a job posting and have the application form filled in, so that adding an application takes seconds. ([#62](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/62), [PR #64](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/64)) | Completed |
| As a working professional, I want to log what I accomplished in a role and build a brag doc, so that Pipeline stays useful after I land a job. ([Release 1 feedback](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Feedback), [PR #57](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/57)) | Completed |
| As a student, I want a mobile app that uses the same account as the web app, so that I can check and update my applications on my phone. ([#48](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/48), [PR #65](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/65)) | Completed |
| As a student, I want to use the web app at a public URL, so that I don't have to run it locally. ([#55](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/55)) | Completed |
| As a student, I want my career coach conversations to be saved, so that I can come back to earlier advice. ([#88](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/88)) | Deferred |
| As a student, I want the career coach to give feedback on my resume using my Brag Doc, so that I can improve it. ([Alpha test feedback](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Alpha-Test-Results)) | Deferred |
| As a student, I want suggestions for networking opportunities and help drafting outreach messages, so that I can build connections at companies I'm applying to. ([Alpha test feedback](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Alpha-Test-Results)) | Deferred |
 
### 2.2 Requirements Analysis Artifact
[Release 1 requirements engineering artifact (wireframe)](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Wireframe)
 
---
 
## 3. Scope Adjustments 
Our scope started as a straightforward internship tracker for organizing applications. The first plan used Firebase, but within the first few weeks we moved to Supabase so we could use Postgres with row-level security and Edge Functions that keep AI keys on the server. We also gave the app a broader brand name, Pipeline, while keeping the repo name Internship-Tracker-App. The core requirements came first: application tracking with a drag-and-drop Kanban board, calendar, networking contacts, search, and CSV import/export. Two AI features followed: resume parsing and Adzuna job recommendations. From user feedback, the biggest pivot was widening the scope beyond internships. Onboarding now asks for career stage and field, so seniors get new-grad and full-time matches instead of internships, and jobs are matched from those answers until a resume is uploaded. We also added features we hadn't planned at the start: a career log and brag doc, an AI career coach, Google Calendar sync, and pre-filling an application from a pasted job posting. The LLM setup changed too. After hitting Groq's free-tier rate limits, we briefly switched to Gemini and then settled on Groq first with Gemini as the fallback. Finally, a companion Expo mobile app went from a stretch goal to a full deliverable that shares the same Supabase backend.

 
---
 
## 4. Risks
[Risks and mitigations](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Risk-identification-and-Mitigation)
 
---
 
## 5. Design
 
### 5.1 Design Narrative 
Pipeline is a web app (React 19, TypeScript, Vite, Tailwind) and a mobile app (React Native, Expo) that both run on a single Supabase project. Supabase Auth handles sign-in with email/password or Google OAuth and issues JWTs. Postgres stores all user data, and Row-Level Security keeps each user's rows private. Uploaded resumes go in a private Storage bucket. Anything involving third-party APIs runs in Deno Edge Functions: job search through Adzuna, an AI career coach, job-posting extraction, and resume parsing. All of the AI features share one LLM wrapper that calls Groq and falls back to Gemini when Groq errors. A separate token-authenticated endpoint serves an .ics calendar feed that external calendar apps subscribe to. API keys are stored only as server-side secrets and never ship to clients. In the data model, each user owns their applications, and each application has its own interview stages, tasks, calendar events, career log entries, and linked contacts.
 
### 5.2 Design Diagram
[Final design diagram](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Modelstorming)
 
---
 
## 6. Implementation
 
### 6.1 Development Environment
- [Tech stack](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Tech-Stack)
- Development tools: VS Code, Claude Code
 
### 6.2 Implementation Challenges
- **API rate limits:** Adzuna's and Groq's free tiers hit their limits when job searches ran too often ([#53](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/53)). We now save recommendations, limit how often they refresh, and fall back to Google Gemini when Groq is rate-limited ([#61](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/61), [PR #63](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/63)).
- **Poorly fitting recommendations:** every user was shown internships, including seniors ([Release 1 Retrospective](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Release-1-Retrospective)). Onboarding now asks for career stage and field, and job matches use those answers ([#54](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/54), [PR #58](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/58), [PR #59](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/59)).
- **Mobile bugs:** Kanban drag-and-drop didn't work on phones ([#56](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/56)), and Google sign-in on mobile redirected to the website ([#66](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/66)). We added touch drag support and fixed the sign-in redirect.
- **Job boards block scraping:** most large job boards block servers from fetching their pages, so "Import from posting" works mainly from pasted text ([#62](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/62), [PR #64](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/pull/64)).
- **Outdated AI-generated code:** our AI coding agent used old Expo APIs, so we added a project rule file telling it to check current docs first ([AI Usage](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/AI-Usage)).
- **Team skills and schedule:** we chose a well-documented stack, paired members on early stories, and did the riskier work before midterms ([Risk Identification and Mitigation](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Risk-identification-and-Mitigation)). 

### 6.3 Code Samples
**1. Groq → Gemini fallback** (resolves the API rate-limit challenge in 6.2). Every AI feature calls this one wrapper. If Groq is rate-limited (429), the prompt is over its token cap (413) or the server errors, the same request is sent to Gemini.
[`supabase/functions/_shared/llm.ts` lines 46–77](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/blob/79e906cf2c95e2285be54ef23415dbb9fd0619c1/Web%20App%20Wireframe%20Design/supabase/functions/_shared/llm.ts#L46-L77)
```ts
const shouldFallBack = (status: number) => status === 413 || status === 429 || status >= 500;

export async function chatCompletion(body: Record<string, unknown>, signal?: AbortSignal): Promise<Response> {
  const targets = LLM_TARGETS.filter((t) => Deno.env.get(t.keyEnv));
  let res: Response | undefined;
  for (const [i, target] of targets.entries()) {
    const last = i === targets.length - 1;
    res = await fetch(target.url, { /* same OpenAI-style body, with this provider's model */ });
    if (last || !shouldFallBack(res.status)) return res;
    console.warn(`${target.name} returned ${res.status}; trying ${targets[i + 1].name}`);
    await res.body?.cancel();
  }
  ...
}
```

**2. Refresh cooldown for saved recommendations** (also for the rate-limit challenge). Recommendations are saved in `job_recommendations`. Running the same search again within 10 minutes returns an error instead of calling Adzuna and the LLM again.
[`supabase/functions/jobs/index.ts` lines 420–435](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/blob/79e906cf2c95e2285be54ef23415dbb9fd0619c1/Web%20App%20Wireframe%20Design/supabase/functions/jobs/index.ts#L420-L435)
```ts
if (existing) {
  // A new job type, new fields or edited searches is a new question, so it gets the short cooldown.
  const sameFields = [...(existing.career_fields ?? [])].sort().join() === [...profile.career_fields].sort().join();
  const repeat = existing.job_type === jobType && sameFields && (!customSearches || sameSearches(customSearches, existing.searches as Search[]));
  const cooldown = repeat ? REFRESH_COOLDOWN_MINUTES : CHANGED_COOLDOWN_MINUTES;
  const minutesAgo = (Date.now() - new Date(existing.generated_at as string).getTime()) / 60_000;
  if (minutesAgo < cooldown) {
    throw new HttpError(429, /* "Refresh again in N minutes..." */);
  }
}
```

**3. Matching the kind of role the user wants** (resolves the poorly fitting recommendations challenge in 6.2). Adzuna can't filter by internship or experience level, so the job type chosen in onboarding is applied in two places: a rule in the LLM prompt that plans the searches, and a title check on each result.
[`supabase/functions/jobs/index.ts` lines 61–77](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/blob/79e906cf2c95e2285be54ef23415dbb9fd0619c1/Web%20App%20Wireframe%20Design/supabase/functions/jobs/index.ts#L61-L77) and [lines 263–271](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/blob/79e906cf2c95e2285be54ef23415dbb9fd0619c1/Web%20App%20Wireframe%20Design/supabase/functions/jobs/index.ts#L263-L271)
```ts
const INTERN_WORDS = /\b(intern|interns|internship|internships|co-?op)\b/i;
const SENIOR_WORDS = /\b(senior|sr|lead|principal|staff|manager|director|head|vp|architect)\b|\b(ii|iii|iv)\b/i;

function fitsJobType(jobType: JobType, title: string) {
  if (jobType === "auto" || jobType === "internship") return true;
  if (INTERN_WORDS.test(title)) return false;
  return jobType !== "new_grad" || !SENIOR_WORDS.test(title);
}

const JOB_TYPE_RULE: Record<JobType, string> = {
  // New grad hiring runs 9-12 months ahead, so a senior recruiting in the fall wants full-time roles, not internships.
  auto: `- Decide between internships and full-time roles from the graduation date and today's date: ...`,
  internship: `- The student wants internships. Include "intern" in every "what".`,
  new_grad: `- The student wants full-time new grad / entry-level roles. Never include "intern". ...`,
  ...
};
```

### 6.3 Code Samples
- [Sample 1 – description](LINK to file#L10-L40 or commit)
- [Sample 2 – description](LINK)
 
### 6.4 User Interface
- [Screenshot – Dashboard](LINK)
- [Screenshot – Applications](LINK)
- [Screenshot – AI Career Coach](LINK)
 
---
 
## 7. Testing
 
### 7.1 Test Scenarios
[Test scenarios with pass/fail history](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Test-Scenarios). 
 
### 7.2 Alpha Test Results
[Alpha test report](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Alpha-Test-Results)
 
### 7.3 Known Issues

- [#84 – Scanned (image-only) resume PDFs can't be parsed](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/84)
- [#85 – Importing a job posting from a URL fails on most large job boards](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/85)
- [#86 – AI features and job recommendations fail when Adzuna/Groq free-tier limits are hit](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/86)
- [#87 – Gemini fallback is capped at ~20 requests/day](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/87)
- [#88 – Career coach chat history is lost when leaving the page](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/88)

 
---
 
## 8. AI Usage
[AI Usage page](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/AI-Usage)
 
---
 
## 9. Future Plans
We plan to keep developing Pipeline as a hobby project after the semester ends. We built it to solve a problem we face ourselves, managing internship and job applications, and we want to keep improving it as we go through our own job searches. Our first priority is to fix the remaining bugs, starting with the known issues listed above, and to improve the UI and overall experience of the mobile app. Once the app is stable, we plan to publish it on the App Store so students can start using it, and to deploy the web app publicly on Vercel ([#55](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/issues/55)) so users can switch between their phone and computer with the same account and data. After launch, we want to build on the feedback from our alpha testers at the Villanova Career Center. That means expanding the AI Career Coach to give personalized resume feedback using the user's resume and Brag Doc, adding networking features that suggest opportunities and help users draft outreach messages, and continuing to improve the relevance of job recommendations. In the long run, we want Pipeline to be useful beyond the student job search, as a place to keep track of applications, accomplishments and career growth over time. Because this is a hobby project, we will add features gradually as our schedules allow, and we will let real user feedback after the App Store release decide what we build next.
 
---
 
## 10. Project Retrospective 
 
### 10.1 Reflection

We believe our app turned out well, and we were able to successfully implement many of the features we originally envisioned. We received positive feedback from alpha testers at the Career Center and were able to develop both a web and mobile application connected through a shared backend database. Some areas for further improvement include incorporating additional AI-powered features and implementing a more advanced AI model to generate higher-quality outputs. Our three original adjectives were meaningful, creative, and organized. We believe our app successfully reflects all three by providing value to users through organizing their job applications and simplifying the overall application process. One of the biggest lessons we learned throughout this project was the importance of staying on track and consistently dedicating time to development. Even small contributions can add up over time and make a significant difference in the overall progress and quality of a project. 

### 10.2 Curriculum

Starting with our Database course, the material covered was extremely helpful throughout this project. Since our app uses Supabase, the course provided us with a strong foundation in understanding databases and how they integrate with our application. CSC 2053 also gave us valuable experience in frontend design and developing features that create a positive user experience. Finally, CSC 4700 provided us with a solid understanding of the software development process, particularly how to collaborate effectively as a team and work through development sprints using an Agile methodology. Overall, each of these courses contributed important skills and knowledge that helped us successfully develop our project.
 
### 10.3 Advice

One piece of advice we would give future groups is to choose a project that every team member is genuinely interested in. This makes brainstorming new ideas easier and helps keep everyone motivated throughout the development process. Another important piece of advice is to divide responsibilities evenly among team members. This ensures that everyone contributes fairly and prevents one person from becoming overwhelmed with too much work. Having a shared interest in the project and maintaining an equal distribution of responsibilities can make the overall experience much more productive and enjoyable. 

---
 
## Prior Instructor Feedback
All feedback from Releases 1, 2 and 3 and how it was addressed: [Feedback tracking page](https://github.com/CSC4790-Fall2026-Org/Internship-Tracker-App/wiki/Feedback)
 