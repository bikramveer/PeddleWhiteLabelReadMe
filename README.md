# Pokémon Gym Battle Scheduler (Demo)

A full-stack **white-label demonstration** showcasing a modular booking and calendar management system.  
This implementation features Pokémon-themed content, but the underlying architecture is designed to be adaptable to any service-based booking scenario (fitness classes, salon appointments, facility reservations, etc.).

This project demonstrates the **customer-facing user flow** of a larger white-label platform, focusing on:
- **Real-time booking system** with conflict detection
- **Interactive calendar views** for scheduling
- **Resource management** (Pokémon party as a proxy for user selections/preferences)
- **Responsive, mobile-first UI** suitable for consumer applications

Built as a **technical portfolio piece** showcasing production-ready frontend architecture, state management, and serverless backend integration.

---

## 🔗 Live Demo

**Live Site:** [peddlewl.netlify.app](https://peddlewl.netlify.app){:target="_blank"}

### Demo Login
> This is a demo environment with mock data.

- **Username:** `demoTrainer`  
- **Password:** `DemoPassword123`  

> ⚠️ All data resets automatically after a session expires (30 minutes of inactivity).

---

## 🎯 Project Context

### White-Label Architecture
This application is a **themed implementation** of a flexible booking platform architecture. While it uses Pokémon as the content layer, the core booking system is designed to be white-labeled for various industries:

- **Fitness Studios** - Class scheduling and membership management
- **Salons & Spas** - Appointment booking with service selection
- **Event Venues** - Facility reservations with time-slot management
- **Healthcare** - Patient appointment scheduling
- **Service Providers** – Client booking platforms with provider selection and availability-based scheduling

### Customer-Facing User Flow
This demo specifically showcases the **end-user experience**, representing one user type in a multi-role system. In a complete platform, there would be additional interfaces for:
- Service providers (gym leaders/instructors/staff)
- Administrators (platform management)
- Analytics dashboards

### Core System Functionality
The primary technical focus areas are:

1. **Booking Engine**
   - Time-slot availability management
   - Real-time conflict detection
   - Multi-constraint validation (no overlaps, no past bookings, resource availability)
   - Booking confirmation workflows

2. **Calendar System**
   - Multi-view scheduling interface
   - Past and upcoming event tracking
   - Time-based filtering and display
   - Integration with booking data

3. **Resource Management**
   - User preference/selection system (Pokémon party)
   - State persistence across sessions
   - Undo/redo functionality
   - Real-time validation and feedback

---

## ✨ Core Features

### 🎮 Pokémon Party Management
- Filter Pokémon by **type, generation, or name**
- View detailed Pokémon stats (HP, Attack, Defense, etc.)
- Add up to 6 Pokémon to your party
- Remove Pokémon with **single-step undo** support
- Party reset with confirmation and undo functionality
- Persistent party storage across sessions

### 🏛️ Gym Exploration
- Browse gyms with an **accordion-style layout**
- View gym leaders, types, and Pokémon rosters
- Fully responsive gym cards optimized for mobile
- Direct routing to gym-specific booking pages

### 📅 Gym Battle Booking
- Book gym battles using **date + time slot selection** (30-minute slots)
- Enforced booking rules:
  - ❌ No overlapping battles
  - ❌ No booking in the past
  - ✅ Real-time availability updates
- Confirmation modals with success and error states
- View upcoming and past battles in an interactive calendar

### 📱 Responsive & Mobile-First Design
- Sidebar → hamburger menu transition on mobile
- Slide-out navigation with smooth animations
- Full-screen stat modals optimized for small screens
- Touch-friendly UI with accessible controls throughout

---

## 🚀 How to Use the App

### 1. Log In
Use the demo credentials above.  
A welcome modal appears on first visit explaining the demo environment.

### 2. Build Your Pokémon Party
- Navigate to **Find a Pokémon**
- Use filters: type/generation or search by name
- Click a Pokémon tile to view detailed stats
- Add Pokémon to your party (max 6)
- Remove Pokémon with instant undo support

### 3. Explore Gyms
- Visit the **Gyms** page
- Expand gym cards to see leader info and Pokémon rosters
- Click "Book Battle" to schedule a gym challenge

### 4. Book a Gym Battle
- Select a date and available 30-minute time slot
- Filter by gym type if desired
- Confirm booking via modal dialog
- View all bookings in the **Calendar** page
- Conflicting time slots are automatically disabled with explanatory tooltips

---

## 🛠️ Technical Highlights

### White-Label System Design
- **Separation of content and logic** - Business logic independent of Pokémon theming
- **Modular component architecture** - Reusable booking/calendar components
- **Configurable data models** - Easy adaptation to different service types
- **Flexible validation rules** - Customizable booking constraints

### Frontend Architecture
- **React 18** with functional components and Hooks
- **React Router v6** for client-side routing
- Centralized state management via **Context API** (AuthProvider)
- Clean component architecture with separation of concerns
- Reusable UI components (tiles, modals, stats panels)
- Custom CSS with mobile-first responsive design

### Advanced Features

#### Undo System (Party Management)
- Single-step undo using state snapshots
- Captured before destructive actions (remove, reset)
- Interactive toast notifications with undo buttons
- 10-second undo window

#### Booking System
- **Time-window conflict detection algorithm** - Prevents double-booking
- **Server-side validation** for data integrity
- **Client-side pre-checks** for improved UX
- **Real-time availability filtering** based on existing bookings
- **Past booking history tracking** for user reference
- **Scalable to multiple resource types** (gyms → instructors, rooms, equipment, etc.)

#### Session Management
- JWT-based authentication with secure token handling
- Client-side activity tracking (30-minute timeout)
- Automatic session renewal on user activity
- Graceful session expiration with data cleanup
- Persistent party storage independent of auth state

### Serverless Backend
- **Netlify Functions** for serverless deployment
- Express app wrapped with `serverless-http`
- JWT authentication middleware
- MongoDB Atlas for data persistence
- Automatic demo data seeding for new sessions
- RESTful API design

### UX & Accessibility
- Clear success/error feedback states
- Disabled actions with contextual explanations
- Keyboard-accessible navigation
- ARIA labels for screen readers
- Mobile-optimized touch targets
- Smooth animations and transitions

---

## 🧰 Tech Stack

### Frontend
- **React** - UI framework
- **React Router** - Client-side routing
- **Context API** - Global state management
- **Lucide React** - Icon library
- **React Toastify** - Toast notifications
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication tokens
- **bcrypt** - Password hashing
- **serverless-http** - Netlify Functions adapter

### Deployment & Hosting
- **Netlify** - Frontend hosting + Serverless Functions
- **MongoDB Atlas** - Cloud database
- **Git** - Version control

---

## 📐 Architecture Overview

```text
React App
 ├── AuthProvider (Context API)
 │    ├── User authentication state
 │    ├── Pokémon party management
 │    ├── Gym availability tracking
 │    └── Session timeout handling
 ├── Router (React Router)
 ├── Layout
 │    ├── SidePanel (desktop navigation)
 │    ├── Header (mobile hamburger menu)
 │    └── Floating info button
 ├── Pages
 │    ├── Dashboard (party preview, quick stats)
 │    ├── Find Pokémon (search & filter)
 │    ├── Party (manage team)
 │    ├── Gyms (browse & explore)
 │    ├── Battles (book gym battles)
 │    └── Calendar (view bookings)
 └── Netlify Functions
      └── Express API
           ├── /api/auth (login, logout)
           ├── /api/bookings (CRUD operations)
           └── /api/bookings/seed-past-demo (data seeding)
```

---

## ⚠️ Demo Notes & Limitations

**This is a white-label demonstration focusing on the customer-facing experience:**

- ✅ Fully functional booking and calendar management systems
- ✅ Real authentication with JWT tokens
- ✅ Persistent data storage in MongoDB
- ✅ Production-ready conflict detection and validation
- ⚠️ **Single user role** - End-user/customer perspective only
- ⚠️ **No provider/admin interfaces** - Focus is on booking flow
- ⚠️ User data resets after 30 minutes of inactivity (demo environment)
- ⚠️ Gym availability randomly seeded per session
- ⚠️ Pokémon theme as content layer (system designed for any service type)

### What This Demonstrates
- ✅ **Booking engine architecture** - Applicable to any appointment-based business
- ✅ **Calendar integration** - Schedule management and visualization
- ✅ **Real-time validation** - Conflict detection and availability management
- ✅ **Mobile-responsive design** - Consumer-focused UI/UX
- ✅ **Session management** - Secure authentication and state persistence

### Not Included (Full Platform Features)
- ❌ Service provider dashboard
- ❌ Administrative management tools
- ❌ Analytics and reporting
- ❌ Payment processing integration
- ❌ Multi-tenant architecture
- ❌ Email/SMS notifications

---

## 🔮 Future Enhancements

Potential features for future development:

- [ ] Multi-step undo/redo history
- [ ] Real Pokémon battle simulation with outcomes
- [ ] User profiles with persistent progression tracking
- [ ] Admin panel for gym management
- [ ] Pokémon evolution tracking
- [ ] Achievement system and badges
- [ ] Battle replays and statistics
- [ ] Social features (friend battles, leaderboards)
- [ ] Animated transitions for party changes
- [ ] Email notifications for upcoming battles

---
<!-- 
## 📸 Screenshots

[Add screenshots of key features here]

- Dashboard view
- Pokémon search and filtering
- Party management
- Gym exploration
- Battle booking interface
- Calendar view

--- -->

## 👨‍💻 Author

**Bikramveer Gill**  
Full-Stack Developer  

📧 bikramveergill@gmail.com
💼 [\[LinkedIn Profile\]  ](https://www.linkedin.com/in/bikramveer-gill/){:target="_blank"}
<!-- 🌐 [Portfolio Website] -->

---

## 📄 License

This project is for demonstration and portfolio purposes.

---

## 🙏 Acknowledgments

- Inspired by the Pokémon game series
- Built as a technical showcase project

---


**Note:** This is a demonstration applicatinon built for educational and portfolio purposes. It is not affiliated with or endorsed by Nintendo, Game Freak, or The Pokémon Company.

