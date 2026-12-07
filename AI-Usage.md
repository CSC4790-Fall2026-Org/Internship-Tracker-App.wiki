Release 1: 
We used Figma's AI tools to help design wireframes for our main Release 1 screens: the dashboard, the applications list, the application detail page, and the add application form. We went screen by screen, writing a prompt for each one that described what we wanted it to show and do. This helped us actually see what our app could look like and made our goals feel a lot more concrete. It also helped us check whether our user stories made sense as real pages. Once we were happy with the designs, we used Figma to generate some starter code from the wireframes. It's not perfect, so we're using it as a starting point and editing it ourselves to fit our React and Supabase setup.

Release 2: 

During Release 2, our team used Claude as a development assistant. We mainly used it to help structure and format our GitHub wiki pages, including the Testing Evidence page, so our documentation was clear and consistent. We also used Claude to generate realistic mock data, such as sample applications and contacts, and insert it into our Supabase database. This let us test and demo features like the dashboard and application tracking with meaningful data instead of empty screens. We also had Claude update our README.md with clear, step-by-step instructions for setting up, building, and running the application. A team member reviewed all AI-generated content before it was committed or published. We kept API keys and other credentials out of every AI prompt.

Release 3:

During Release 3, our team used Claude as a development assistant, primarily to support the development of our mobile app. Claude was particularly helpful in analyzing the existing codebase for our web application and generating corresponding code for the mobile version. We also used Claude to update our README.md file with clear, step-by-step instructions for setting up, building, and running the application. To ensure quality and accuracy, a team member reviewed all AI-generated content before it was committed or published. Additionally, we made sure to exclude all API keys, passwords, and other sensitive credentials from AI prompts.

## 8.1 Project Functionality
 
### How AI provides functionality in the app
 
Pipeline uses a large language model for four features, on both the web app and the mobile app:
 
1. **Resume parsing (Profile tab).** A student uploads a resume PDF. The server extracts the text and the model turns it into a structured profile (skills, education, interests, preferred locations, job type), which is saved to `resume_profiles`.
2. **AI job recommendations (Jobs page).** The model reads the student's profile and plans up to 5 keyword searches on the Adzuna job board. It then ranks the results and writes a short reason for each match. The top 10 are saved to `job_recommendations`.
3. **Import from posting (Add application form).** The student pastes a job description or a URL. The model pulls out the company, title, location, deadline, salary, work mode and requirements and pre-fills the form. Nothing is saved until the student reviews it.
4. **Career coach chat.** A chat assistant answers questions using the student's own data (applications, deadlines, interviews, tasks, contacts and recent career-log entries). It can prioritize the student's week or help them prepare for an interview.
 
### How it is accessed technically
 
All AI calls run server-side in **Supabase Edge Functions** (Deno). API keys are stored as Supabase secrets and never reach the browser or the phone. The clients call the functions with `supabase.functions.invoke(...)`. Paths below are relative to `Web App Wireframe Design/` unless they start with `MobileApp/`.
 
| Piece | File : lines |
| --- | --- |
| Shared LLM client (provider list, fallback logic) | `supabase/functions/_shared/llm.ts` : 21–36 (`LLM_TARGETS`), 50–78 (`chatCompletion`) |
| Career coach system prompt | `supabase/functions/career-coach/index.ts` : 28–39 |
| Career coach model call | `supabase/functions/career-coach/index.ts` : 79–92 |
| Resume parsing schema and system prompt | `supabase/functions/parse-resume/index.ts` : 21 (`PROFILE_SCHEMA`), 82–90 (`SYSTEM_PROMPT`) |
| Resume parsing model call | `supabase/functions/parse-resume/index.ts` : 135–145 |
| Job posting extraction prompt | `supabase/functions/_shared/jobPosting.ts` : 31–51 (`EXTRACTION_SYSTEM_PROMPT`) |
| Job posting request body and call | `supabase/functions/_shared/jobPosting.ts` : 69–77; `supabase/functions/extract-job-posting/index.ts` : 112 |
| Jobs: shared JSON LLM helper | `supabase/functions/jobs/index.ts` : 217–240 (`llmJson`) |
| Jobs: search-plan prompt and call | `supabase/functions/jobs/index.ts` : 242 (schema), 282 (`searchPlanPrompt`), 440–445 (call) |
| Jobs: ranking prompt and call | `supabase/functions/jobs/index.ts` : 315 (schema), 344 (`rankingPrompt`), 488–493 (call) |
| Web client callers | `src/data/resume.ts` : 111; `src/data/jobs.ts` : 96; `src/data/jobPosting.ts` : 22; `src/data/coach.ts` : 164 |
| Mobile client callers | `MobileApp/src/data/resume-upload.ts` : 33; `MobileApp/src/app/(tabs)/coach/index.tsx` |
 
Safeguards: requests time out (the coach after 45 s). The coach prompt is capped at about 14k characters of user data plus the last 12 messages. User data is wrapped in `<user_data>` tags, and the extraction prompt tells the model to treat the posting as data and ignore any instructions inside it. Rate limits (429) become a friendly "try again in N seconds" message.
 
### Response format
 
- **Resume parsing and Jobs (search plan and ranking):** strict JSON, enforced with `response_format: { type: "json_schema", strict: true }` and a JSON Schema per task. Temperature is 0 for parsing and 0.2 for jobs.
- **Import from posting:** a JSON object (`response_format: { type: "json_object" }`) at temperature 0. The server then validates and cleans it (dates, salary, enums) in `cleanPosting`.
- **Career coach:** plain text (light Markdown: bullets and bold) at temperature 0.4, kept under about 250 words.
 
### Models, cost, gateway
 
- **Primary:** `openai/gpt-oss-120b` (open-weight) on **Groq**, about 1 second per call.
- **Fallback:** Google **`gemini-3.5-flash`** (thinking off), about 3 seconds per call. The request moves to Gemini automatically if Groq returns 413 (over the token cap), 429 (rate limited) or 5xx, or can't be reached.
- **Free vs. paid:** both run on **free tiers**. Groq's free tier has a per-minute token cap, and Gemini's allows about 20 requests a day for this model, so Gemini is a backup rather than a second full quota.
- **Gateway:** **no gateway** (no OpenRouter). Both providers are called **directly** through their OpenAI-compatible chat-completions endpoints (`api.groq.com/openai/v1/...` and `generativelanguage.googleapis.com/v1beta/openai/...`), so one request body works for both.
 
## 8.2 Software Engineering
 
### Tasks AI was used for
 
- **Coding:** writing and refactoring features across the React + Vite web app, the Expo / React Native mobile app, and the Supabase Edge Functions. This includes the AI features themselves: the shared `llm.ts` client with Groq-to-Gemini fallback, the prompts and JSON schemas, and the Adzuna jobs integration.
- **Design:** turning the wireframes into working UI and keeping the web and mobile screens consistent, for example the mobile logo update and the coach tab.
- **Debugging:** tracking down Supabase errors (RLS policies, Edge Function deploys, rate limits), Expo SDK API changes, and bad model output such as malformed JSON or wrong dates.
- **Testing:** writing Vitest tests (`tests/jobPosting.test.ts`, `tests/jobPostingForm.test.ts`, `tests/extractFixtures.test.ts` with real posting fixtures, `tests/scenarios.test.ts`) and a manual test plan (`test-scenarios.md`).
- **Sample data:** generating demo seed data (`supabase/seed_demo_willdcat.sql`, `supabase/demo/`) and a script that shifts demo dates so the demo always looks current (`supabase/shift_demo_dates.sql`).
- **Documentation:** the README sections on each feature, plus `CLAUDE.md` / `AGENTS.md` files that give the AI agent project rules (for example, "Expo has changed, do not trust your training data").
 
### Models, free vs. paid, IDEs
 
- **Tool:** **Claude Code** (Anthropic's coding agent), used inside **VS Code** through the Claude Code extension, plus the Claude app for planning and writing.
- **Model:** **Claude Opus 5.5**. Commits it helped write are marked `Co-Authored-By: Claude Opus 5.5`.
- **Cost:** **paid**, through a Claude subscription. (The models the *app itself* calls, Groq and Gemini, are free tiers; see 8.1.)
 
### How it helped
 
- **Speed:** whole features (Edge Function + client hook + UI + tests) went from idea to working in one session instead of several days. That let a small team ship both a web app and a mobile app in one semester.
- **Unfamiliar territory:** it explained Supabase Edge Functions, Deno, RLS and Expo Router as we used them, instead of us reading docs cold.
- **Edge cases:** it suggested things we might have missed: provider fallback on 413/429, prompt-size caps, timeouts, treating pasted job postings as untrusted data (prompt injection), and keeping API keys out of the frontend bundle.
- **Tedious work:** test fixtures, seed data and README updates got done instead of skipped.
 
### How it hindered
 
- **Outdated knowledge:** it sometimes wrote code for older Expo / React Native APIs. We added an `AGENTS.md` rule telling it to check current docs first.
- **Confident mistakes:** some code looked right but failed at runtime (wrong field names, schema mismatches with the database), so every change still had to be run and reviewed.
- **Over-building:** it occasionally produced more code or abstraction than we asked for, which took time to review or trim.
- **Understanding gap:** when it wrote a large change at once, it took real effort to understand that code well enough to explain and maintain it.
 
### Deskilling and new skills
 
- **Deskilling:** some, mostly in writing boilerplate and looking up syntax from memory. It became tempting to ask the agent before reasoning through a bug ourselves. We pushed back on this by reading every diff and making sure we could explain the code before merging.
- **New skills gained:**
  - **Prompt and context engineering:** writing clear specs and project rule files (`CLAUDE.md`, `AGENTS.md`) so the agent produces what we want.
  - **Code review:** reading and judging code we didn't type is now a much bigger part of the job.
  - **LLM integration:** structured JSON output with schemas, provider fallback, rate limits, timeouts and prompt-injection defenses.
  - **Full-stack breadth:** serverless functions, Postgres row-level security and cross-platform mobile development, areas we hadn't worked in before.