**Stack.** React (frontend), Firebase (backend), OpenAI (AI Coach): a common, well-documented combination with strong community support and free tiers suited to a semester project.

**Frontend (React)**. Handles our card/dashboard-heavy UI well. Key libraries: react-router-dom (navigation), recharts (Analytics, Release 2+), Firebase SDK for Firestore/Auth.

**Backend (Firebase)**. Firestore covers our data model (Applications, Contacts, Events) naturally; Firebase Auth handles accounts; Cloud Functions handle server-side logic, including proxying OpenAI calls. Free tier sufficient for development/demo use.

**AI Coach (OpenAI)**. Main risk is key security and cost control. We route requests through a Cloud Function so the OpenAI key never reaches the client.