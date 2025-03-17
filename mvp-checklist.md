# Steward MVP Checklist (Interactive)

## Step 1: Project & Environment Setup
[ ][Set up fresh Django project locally](guides/setup-django)
[ ] [Connect PostgreSQL database locally](guides/setup-postgres)
✅ [Initialize and push project to GitHub](guides/github-setup)

## Step 2: Basic Authentication & User Profiles
✅ [Implement Django built-in authentication (Login/Register)](guides/django-authentication)
✅ [Create a simple user profile model (name, workplace, role)](guides/user-profile)

## Step 3: Worker Dashboard (Minimal Viable)
✅ [Build dashboard accessible after login](guides/build-dashboard)
✅ [Basic form for workers to submit grievances, feedback, and recognition](guides/submission-form)
✅ [Display recent submissions in a simple table](guides/display-submissions)

## Step 3a: Steward/Admin View
✅ [Simple admin/steward view for reviewing submissions](guides/admin-dashboard)
✅ [Mark submissions as "addressed" or "pending"](guides/manage-submissions)

## Step 4: Steward Election (Voting System)
✅ [Build secure voting functionality (one vote per user)](guides/voting-system)
✅ [Ensure anonymous voting](guides/anonymous-voting)

## Step 5: Security & Privacy Essentials
✅ [Basic data protection & minimal sensitive data collection](guides/security)
✅ [Prepare for secure uploads (local testing, AWS later)](guides/file-uploads)

## Optional Stretch Goal: Simple Map Visualization
✅ [Basic integration of Leaflet.js (optional)](guides/map-visualization)
✅ [Show workplace locations](guides/show-locations)
