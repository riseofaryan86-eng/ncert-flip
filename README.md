# NCERT Flip

Interactive CBSE Class 10 flashcard revision web app designed for fast, chapter-wise active recall with Google sign-in and cloud progress synchronization via Supabase.

## Subjects & Packs
- **Science:** Physics, Chemistry, and Biology (including Science Pack)
- **Mathematics:** Chapter-wise revision flashcards
- **Social Science:** History, Political Science, Geography, and Economics (including Social Science Pack)
- **Information Technology (Code 402)**
- **Complete Bundle:** All-in-one access across subjects and packs

## Key Features
- **Chapter-Wise Flashcards:** Flip cards and track mastered items across subjects.
- **Google Authentication:** Sign in with Google via Supabase Auth to save progress across sessions.
- **Cloud Sync:** Mastered flashcards (`user_progress`) and unlocked items (`user_purchases`) persist in Supabase with Row Level Security (RLS).
- **Unlock & Checkout Flow:** Supports subject/pack unlocks and Cashfree payment integration.

## Tech Stack
- **Frontend:** HTML, CSS, JavaScript (`index.html`)
- **Authentication & Database:** Supabase (Auth + PostgreSQL with RLS)
- **Hosting:** GitHub Pages

## Running Locally
Start a local static server from the project root:

```bash
python3 -m http.server 8000
