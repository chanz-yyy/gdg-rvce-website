
# Beyond the Syntax — GDG RVCE

> Learn together. Build beyond.

A community-first website designed for Google Developer Groups on Campus, RV College of Engineering.

Beyond the Syntax reimagines the digital presence of GDG RVCE through a modern, accessible and developer-centric interface that connects students with events, learning opportunities and the people behind the community.

## Live Demo

[Explore the Website](gdg-rvce-website-ten.vercel.app)

## Project Overview

The website is built around three key pages:

- **Home:** An introduction to the community, featured learning paths and upcoming opportunities.
- **Events:** A centralized platform to discover workshops, explore past events and access learning resources.
- **Team:** An interactive introduction to the Core and Junior Core teams, organized by technical verticals.

The project goes beyond a conventional event-listing website by creating a continuous learning experience.

## Key Features

### Home

- Google-inspired visual identity
- Featured upcoming workshop series
- Responsive navigation with hover dropdowns
- Light and dark mode
- Scroll-triggered animations

### Events

- Upcoming and past event discovery
- Event search and interest-based filtering
- Direct registration links
- Google Calendar integration
- Downloadable calendar (.ics) files
- Interactive chronological event timeline
- Shareable event links
- Workshop difficulty levels and prerequisites

### Learning Paths

- Connected multi-session workshop series
- Visual series progress indicators
- Previous and next session navigation
- Completed and upcoming session states
- Access to related learning materials

### Event Archive

- Speaker information
- Event highlights and winners
- Interactive photo gallery
- Gallery lightbox with keyboard navigation
- Filterable presentations, GitHub repositories and video resources

### Team

- Dedicated chapter Head profile
- Core and Junior Core team tabs
- Members grouped by technical vertical
- Custom illustrated avatars
- Animated profile modals

## Design Philosophy

The design combines bold editorial typography, minimal layouts and Google's recognizable colour palette to create a distinctive identity for the developer community.

Every interaction is designed with a purpose. Decorative elements remain stationary, while animations provide feedback, guide attention and improve navigation.

The central idea behind the project is:

**Learning doesn't end when the event does.**

By connecting workshops, resources and event archives, the website encourages students to discover, participate, learn and revisit.

## Screenshots

### Homepage

![Homepage](screenshots/home.png)

### Upcoming Events

![Upcoming Events](screenshots/upcoming-events.png)

### Past Events and Timeline

![Past Events](screenshots/past-events.png)

### Interactive Learning Paths

![Learning Paths](screenshots/learning-paths.png)

### Team Page

![Team Page](screenshots/team.png)

### Dark Mode

![Dark Mode](screenshots/dark-mode.png)

### Mobile Experience

![Mobile Experience](screenshots/mobile.jpeg)

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Next.js | Frontend framework |
| React | Component-based user interface |
| JavaScript | Interactive functionality |
| CSS3 | Styling, animations and responsive layouts |
| SVG | Custom illustrations and visual assets |
| Git | Version control |
| GitHub | Source code hosting |
| Vercel | Website deployment |

## Project Structure

```text
gdg-rvce-website/
├── app/
│   ├── page.jsx
│   ├── archive.jsx
│   ├── visuals.jsx
│   ├── style.css
│   └── layout.jsx
├── public/
├── screenshots/
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js 20 or later
- npm
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/chanz-yyy/gdg-rvce-website.git
```

Navigate to the project directory:

```bash
cd gdg-rvce-website
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

### Production Build

```bash
npm run build
npm run start
```

## Accessibility and Responsiveness

The website incorporates:

- Responsive layouts for desktop, tablet and mobile
- Keyboard-accessible navigation
- Reduced-motion support
- Visible focus indicators
- Light and dark colour themes
- Labelled interactive controls

## Future Scope

- Integration with official GDG event data
- Dynamic event and resource management
- Real-time registration updates
- Official team profiles
- Personalized learning recommendations

## Disclaimer

This project is a website design concept created for the GDG RVCE website design challenge.

Event information, team profiles, registration links and learning resources are demonstration content. Fictional profiles and original illustrations are used for presentation purposes.

The project is not an official Google or GDG website.

---

Designed for curious minds.

Built for the developer community.

**Beyond the Syntax.**
