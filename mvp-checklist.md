# **Steward MVP Checklist**

https://github.com/projectsteward-io/steward-platform


## **Step 1: Project & Environment Setup**
- [Set up fresh Django project locally](guides/setup-django)
- [Connect PostgreSQL database locally](guides/setup-postgres)
- [Initialize and push project to GitHub](guides/github-setup)

## **Step 2: User Authentication & Profile Validation**
- [Implement Django built-in authentication (Login/Register)](guides/django-authentication)
- [Require users to verify workplace before accessing features](guides/user-verification)
- [Create a user profile model (name, workplace, role)](guides/user-profile)
- [Add Google Maps Autocomplete for workplace address validation](guides/address-validation)
- [Store latitude/longitude from selected workplace address](guides/geolocation)
- [Normalize employer names and store as separate model (with optional autocomplete)](guides/employer-model)

## **Step 3: Interactive Worker Map (Core MVP Feature)**
- [Integrate Leaflet.js for interactive map](guides/map-visualization)
- [Render worker locations on map from stored coordinates](guides/show-locations)
- [Display info popups with user/employer data](guides/map-popups)
- [Allow users to view others by shared workplace or employer](guides/workplace-communities)
- [Enable map-based browsing of feedback, grievances, and recognition](guides/map-feedback)
- [Respect user privacy settings for map visibility](guides/privacy-map-settings)

## **Step 4: Worker Dashboard & Submission System**
- [Build dashboard accessible after login](guides/build-dashboard)
- [Basic form for workers to submit grievances, feedback, and recognition](guides/submission-form)
- [Connect submissions to workplace locations on the map](guides/map-feedback)
- [Display recent submissions in a simple table](guides/display-submissions)

## **Step 5: Steward/Admin View & Election System**
- [Simple admin/steward view for reviewing submissions](guides/admin-dashboard)
- [Mark submissions as "addressed" or "pending"](guides/manage-submissions)
- [Build secure voting functionality for steward election (one vote per user)](guides/voting-system)
- [Ensure anonymous voting](guides/anonymous-voting)

## **Step 6: Security, Privacy & Compliance**
- [Ensure secure authentication and data validation](guides/security)
- [Implement minimal sensitive data collection](guides/data-minimization)
- [Prepare for secure file uploads (local testing, AWS later)](guides/file-uploads)
- [Ensure compliance with data privacy regulations](guides/privacy-compliance)
