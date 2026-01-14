# Adi Automations - Landing Page PRD

## Original Problem Statement
Create a premium, high-converting landing page for an AI Automation Agency named 'Adi Automations' with:
- Dark mode theme with deep charcoal background and electric blue/emerald green neon accents
- Modern Bento Grid layout with subtle glow effects
- Interactive 3D Spline visuals (neon balls)
- Sections: Hero, Process (3-step), Services Bento Grid, Tech Stack, Social Proof, Contact Form
- Professional, technical, results-oriented tone
- Contact form submissions stored in MongoDB database

## User Choices & Inputs
1. **Development Approach**: Frontend-only (mock) first, then backend
2. **Visual Elements**: Abstract 3D tech visuals using Spline integration (neon balls)
3. **Form Storage**: MongoDB database for contact submissions
4. **Design Theme**: Dark theme with cyan-green (#00FFD1) neon accents

## Architecture & Tech Stack
- **Frontend**: React, Tailwind CSS, Shadcn UI components, Spline (@splinetool/react-spline)
- **Backend**: FastAPI, Python (to be implemented)
- **Database**: MongoDB (to be implemented)
- **Design System**: Green-dark-theme with sharp-edged components

## What's Been Implemented (Phase 1 - Frontend Only)

### Date: January 13, 2025

#### Components Created:
1. **HeroSection.jsx** - Hero with Spline 3D integration, split screen layout
2. **ProcessSection.jsx** - 3-step workflow (Audit, Build, Scale)
3. **ServicesGrid.jsx** - Bento grid with 4 services
4. **TechStack.jsx** - Tech showcase (n8n, Supabase, OpenAI, AWS)
5. **ContactForm.jsx** - Lead capture form (MOCK - frontend only)
6. **LandingPage.jsx** - Main page with header & footer
7. **mock.js** - Mock data and submission handler

#### Styling:
- App.css updated with complete dark theme system
- Sharp-edged buttons (border-radius: 0px)
- Cyan-green (#00FFD1) brand color
- Hover effects and transitions
- Responsive design for mobile/tablet/desktop

#### Features Working:
✅ Fixed header with navigation
✅ Spline 3D neon ball animation
✅ Hero section with CTA buttons
✅ 3-step process visualization
✅ Services bento grid with hover effects
✅ Tech stack showcase
✅ Contact form with mock submission (frontend-only)
✅ Success message after form submission
✅ Responsive design
✅ Footer with links

## API Contracts (To Be Implemented)

### Contact Form Submission
**Endpoint**: `POST /api/contact`
**Request Body**:
```json
{
  "name": "string",
  "email": "string",
  "company": "string",
  "message": "string"
}
```
**Response**:
```json
{
  "success": true,
  "message": "Your automation audit request has been received!",
  "data": {
    "id": "string",
    "timestamp": "ISO8601",
    "name": "string",
    "email": "string",
    "company": "string",
    "message": "string"
  }
}
```

## Backend Implementation Plan (Phase 2)

### Models:
1. **ContactSubmission**
   - id: ObjectId
   - name: str
   - email: str
   - company: str
   - message: str
   - timestamp: datetime
   - status: str (new/contacted/completed)

### Endpoints:
1. `POST /api/contact` - Create contact submission
2. `GET /api/contact` - List all submissions (admin)
3. `GET /api/contact/{id}` - Get single submission (admin)

### Integration Steps:
1. Create MongoDB model for contact submissions
2. Implement POST endpoint in backend
3. Update ContactForm.jsx to use real API instead of mock.js
4. Add error handling and validation
5. Test end-to-end flow

## Prioritized Backlog

### P0 Features (Must Have - Next Phase):
- [ ] Backend API for contact form submissions
- [ ] MongoDB integration for storing leads
- [ ] Email notifications on form submission
- [ ] Form validation (backend)

### P1 Features (Should Have):
- [ ] Admin dashboard to view submissions
- [ ] Email automation (welcome email to leads)
- [ ] Analytics tracking (form submissions, page views)
- [ ] Mobile menu for responsive navigation

### P2 Features (Nice to Have):
- [ ] Case studies section
- [ ] Blog integration
- [ ] Testimonials section
- [ ] Live chat widget
- [ ] Newsletter signup

## Next Tasks
1. Build backend API for contact form
2. Create MongoDB model for ContactSubmission
3. Integrate frontend form with backend API
4. Test full-stack functionality
5. Add email notifications

## Notes
- Frontend uses MOCK data currently (mock.js)
- All form submissions are console-logged but not stored
- Spline 3D integration working perfectly
- Design follows green-dark-theme guidelines with 90/10 color rule (black backgrounds, minimal colored accents)
