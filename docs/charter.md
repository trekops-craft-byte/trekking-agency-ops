# Project Charter – Trekking Agency Operations System

**Team:** Ishan Bhujel (LC00017003424), Sudip Paudel (LC00017003702), Sandeep Thapa (LC00017003637) · Section H · Team Craft Byte  
**Problem:** "We manage guides, porters, and itineraries across separate spreadsheets and chats. When bookings shift, we risk double-booking licensed staff, missing rest-day or certification rules, and sending outdated plans to clients. Preparing each trek's PDF itinerary, roster, and gear checklist by hand takes hours every week. We need one system to track availability, assign crews safely, and generate departure documents quickly."  
**User roles:**  
- **Operations Manager (Admin):** Manages routes, departures, and staff; approves schedules; views analytics/audit logs; exports PDFs.  
- **Trek Guide:** Views assigned treks and dispatch sheets; updates availability; logs checkpoints (offline sync).  
- **Porter / Field Coordinator:** Views dates, meeting points, and gear checklists; confirms readiness.  
- **Client / Booker:** Views booked itinerary, lead guide summary, PDF dossier, and sandbox payment status.  

**Goals (measurable):**  
1. Create a departure, review crew suggestions, and lock assignments in **under 3 minutes (0 double-bookings)**.  
2. Generate a complete PDF departure pack in **under 10 seconds** per trek.  
3. Send **95%+ of 7-day / 24-hour reminders** automatically via background jobs with audit logging.  

**In scope:** RBAC login (4 roles); route/itinerary catalog; guide & porter directory (certifications, availability); conflict-free scheduling with manager approval; automated PDF export; sandbox payments, maps, weather, and test SMS/email alerts; background reminder jobs; analytics dashboard; append-only audit log. Fixed stack: React, Node.js/Express (OpenAPI), PostgreSQL, Docker, Jest/Supertest/Playwright, ESLint, SonarQube Cloud, CodeQL, Dependabot, Render/Railway free tier.  
**Out of scope:** Real money or live payment gateways; real passport, financial, or personal data (test data only); live government permit filing (TIMS/ACAP); auto-assigning crews without human review; native mobile apps; full payroll or double-entry accounting.  
**Integration:** OpenStreetMap / Leaflet (route maps), Open-Meteo (weather forecasts), payment sandbox (Stripe Test Mode or Khalti/eSewa sandbox), and test-mode SMS/email notifications.  
**Advanced feature:** Constraint-based **resource scheduling algorithm** (checks overlaps, rest buffers, certifications, languages, and guide-to-porter ratios) suggesting ranked crews for mandatory **human review and approval**, plus **automated server-side PDF document generation** and override audit logging.  
**Top risks:**  
1. **Double-booking races:** enforce PostgreSQL overlap/transaction checks and concurrency tests.  
2. **Scope creep:** freeze MVP after Checkpoint 1 (Week 8).  
3. **API/sandbox downtime:** wrap integrations in adapters with cached/mock fallbacks for demos.  

**Approved:** Mr. Saroj Dhital · Pending approval
