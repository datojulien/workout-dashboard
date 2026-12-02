# Training Room

Mobile-first coaching portal. Public assets only in /docs; all training data is fetched from an authenticated Supabase Edge Function.

## Publish
1. GitHub repository Settings > Pages > Deploy from a branch > coach-portal > /docs > Save.
2. In the health-dashboard Supabase project, Auth > URL Configuration, add exactly https://datojulien.github.io/workout-dashboard/ to the allowed redirect URLs. Set the Site URL to that URL only if the project has no other Auth consumers. Do not change unrelated redirect settings.
3. Open the site and sign in with the owner's approved personal email. Grant the coach's email in Manage; the coach then requests their own magic link. No coach is approved by default.
4. Add a custom domain later if desired; configure both DNS and Pages and the corresponding Auth redirect.

Categories: confirmed Hevy routine IDs (Coach), other Hevy workouts (Independent), Apple Watch cardio; overlapping Watch strength records are excluded. New named push/pull/legs routines need owner approval to enter the Coach category. The tracker starts on 2026-10-05, uses MYT and Monday–Sunday weeks. Reviews are limited to coach workouts. No medical, nutrition or private notes data is exposed. Backend source lives on health-dashboard branch coach-portal-backend.
