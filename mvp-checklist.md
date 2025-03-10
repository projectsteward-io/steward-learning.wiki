## Simplified Steward MVP Checklist (Local-First)

### Step 1: Project & Environment Setup
- [ ] Set up fresh Django project locally
- [ ] Connect PostgreSQL database locally
- [ ] Initialize and push project to GitHub

### Step 2: Basic Authentication & User Profiles
- [ ] Implement Django built-in authentication (Login/Register)
- [ ] Create simple user profile model (name, workplace, role)

### Step 3: Worker Dashboard (Minimal Viable)
- [ ] Build dashboard accessible after login
  - [ ] Basic form for workers to submit:
    - [ ] Grievances (anonymous optional)
    - [ ] Feedback
    - [ ] Recognition
- [ ] Display recent submissions in a simple table

### Step 3a: Steward/Admin View
- [ ] Simple admin/steward view for reviewing submissions
- [ ] Steward can mark submissions as "addressed" or "pending"

### Step 4: Steward Election (Simplified Voting System)
- [ ] Basic, secure poll functionality (one vote per user)
- [ ] Ensure anonymous voting

### Step 4a: Basic Authentication System (Review)
- [ ] Simple login/logout using Django authentication
- [ ] Consider basic profile management (minimal MVP)

### Step 5: Security & Privacy Essentials
- [ ] Basic data protection (minimal sensitive data collection)
- [ ] Prepare for secure uploads (implement locally first, test AWS integration later)

### Optional Stretch Goal: Simple Map Visualization
- [ ] Basic integration of Leaflet.js (optional)
- [ ] Minimal functionality showing workplace location only
