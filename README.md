# Interactive Profile Card

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

A responsive, interactive developer profile card that combines modern UI design, 3D animations, dynamic content and practical project experience into a lightweight, single-page web application.

[**Live Demo ↗**](https://siddhi-1105.github.io/interactive-profile-card/) · [**View Source Code ↗**](https://github.com/SIDDHI-1105/interactive-profile-card)

---

## Overview

The Interactive Profile Card is a personalised digital portfolio designed to showcase my professional identity, technical skills, coding achievements and development experience through an interactive and intuitive interface.

Instead of presenting technical skills as static labels, the application allows visitors to explore how those skills have been applied in real-world projects through an interactive, two-sided profile card.

The project is built entirely using HTML, CSS and vanilla JavaScript, without relying on external frameworks or additional dependencies.

The primary focus was to create an experience that balances visual creativity, functionality, responsiveness and usability while maintaining a lightweight implementation.

---

## Features

### Interactive Profile Card

- Personalised developer profile with professional information.
- Interactive 3D monogram featuring my initials.
- Cursor-responsive card tilt and illumination effects.
- Smooth transitions and subtle micro-interactions.
- Responsive layouts for desktop and mobile devices.

### Light and Dark Mode

- Interactive theme switching.
- Persistent theme preferences using browser storage.
- Theme-aware colours, typography and visual effects.
- Optimised contrast for readability across both themes.

### Animated Aurora Background

- Flowing ribbon-inspired background animations.
- Subtle visual depth and dynamic illumination.
- Cursor-responsive interactions.
- Responsive behaviour across different screen sizes.

### 3D Flip Card

- Interactive two-sided profile card.
- Smooth 3D rotation between the profile and technical experience sections.
- Dynamic content based on the selected skill.
- Seamless navigation between skill categories.
- Adaptive card height based on visible content.

### Contact and Portfolio Integration

- One-click email copying using the Clipboard API.
- Visual feedback for clipboard interactions.
- Direct access to GitHub repositories.
- Integrated coding platform profiles.
- Clickable project references with external navigation.

---

## Skills in Action

The reverse side of the profile card showcases practical technical experience rather than relying on arbitrary proficiency percentages.

Visitors can select a technical skill to explore the associated achievements, applications and projects.

### C++ — Problem Solving

**250+ Data Structures and Algorithms problems solved.**

Focused on strengthening logical thinking, algorithmic problem-solving and programming fundamentals through consistent practice.

| Platform | Profile |
|---|---|
| LeetCode | [View Profile ↗](https://leetcode.com/u/siddhi2005/) |
| GeeksforGeeks | [View Profile ↗](https://www.geeksforgeeks.org/profile/siddhitripndkg?tab=activity) |

### JavaScript — Frontend Development

| Skill | Practical Application | Project |
|---|---|---|
| Interactive Study Rooms | Room-based chat and shared whiteboard functionality | [ÉtudeSync ↗](https://github.com/SIDDHI-1105/etudesync) |
| REST API Integration | Submitting URLs and handling server responses | [URL Shortener ↗](https://github.com/SIDDHI-1105/url-shortener-with-analytics) |
| Interactive Dashboards | Displaying searchable logs and dynamic charts | [Log Analyzer ↗](https://github.com/SIDDHI-1105/log-analyzer) |

### SQL — Database Management and Analytics

| Skill | Practical Application | Project |
|---|---|---|
| Data Filtering | Filtering application logs by severity and time range | [Log Analyzer ↗](https://github.com/SIDDHI-1105/log-analyzer) |
| Data Aggregation | Calculating total clicks and daily statistics | [URL Shortener ↗](https://github.com/SIDDHI-1105/url-shortener-with-analytics) |
| Relational Modelling | Establishing relationships between shortened URLs and their click records | [URL Shortener ↗](https://github.com/SIDDHI-1105/url-shortener-with-analytics) |

---

## Featured Projects

### 01. ÉtudeSync

A collaborative learning platform that brings study rooms, communication and academic productivity tools together in one place.

**Key features:**

- Interactive study rooms.
- Real-time chat interfaces.
- Shared whiteboard.
- Study planning and task management.
- Collaborative learning tools.

**Technologies:** HTML, CSS, JavaScript, PHP, MySQL

[View Repository ↗](https://github.com/SIDDHI-1105/etudesync)

### 02. URL Shortener with Analytics

A URL shortening application that generates compact links and provides insights into their usage through analytics and click tracking.

**Key features:**

- URL shortening and redirection.
- Click tracking.
- Unique visitor statistics.
- Daily click analytics.
- REST API integration.
- Clipboard functionality.

**Technologies:** JavaScript, Python, SQLite, SQLAlchemy

[View Repository ↗](https://github.com/SIDDHI-1105/url-shortener-with-analytics)

### 03. Log Analyzer

A full-stack log monitoring and analysis application designed to simplify searching, filtering and visualising application logs.

**Key features:**

- Interactive analytics dashboards.
- Searchable log explorer.
- Severity-based filtering.
- Time-range filtering.
- Data visualisation.
- Live log monitoring.

**Technologies:** React, JavaScript, Python, PostgreSQL, WebSockets

[View Repository ↗](https://github.com/SIDDHI-1105/log-analyzer)

---

## Technology Stack

The profile card itself uses the following technologies:

| Technology | Purpose |
|---|---|
| HTML5 | Semantic structure and content organisation |
| CSS3 | Styling, responsive layouts and visual effects |
| Vanilla JavaScript | Application logic, event handling and dynamic interactions |
| CSS 3D Transforms | Card rotation, tilt and perspective effects |
| CSS Media Queries | Responsive layouts across screen sizes |
| Clipboard API | Copy-to-clipboard functionality |
| Web Storage API | Theme preference persistence |
| Git and GitHub | Version control and repository management |
| GitHub Pages | Static website deployment |
| OpenAI Codex | AI-assisted development, debugging and iterative refinement |

> The technologies presented in the Skills in Action section represent my broader technical experience. The profile card itself does not require a backend, database or external JavaScript framework.

---

## Technical Implementation

### 1. Theme Management

The application supports light and dark themes through dynamic styling and JavaScript-based theme switching.

The selected theme is stored in the browser's local storage, allowing the application to restore the user's preference when the webpage is reopened or refreshed.

### 2. Interactive 3D Transformations

CSS perspective and 3D transformations create the card's rotation and depth effects.

The profile card uses two distinct faces:

- **Front:** Professional profile, technical skills and contact actions.
- **Back:** Coding achievements, practical technical experience and project references.

JavaScript manages the active face and coordinates user interactions with the visual transitions.

### 3. Dynamic Skill Navigation

Each technical skill acts as an interactive control.

When a skill is selected:

1. The application identifies the selected skill.
2. The profile card transitions to its reverse face.
3. The corresponding achievement content becomes visible.
4. The active skill receives visual feedback.
5. Visitors can switch between skills without returning to the front face.

This approach allows multiple categories of information to be presented without requiring additional pages.

### 4. Adaptive Card Height

Different skill sections contain different amounts of information.

The application adapts the card's height according to its visible content rather than permanently reserving space for the tallest section.

This helps minimise unnecessary whitespace, prevent content clipping and maintain a balanced layout across devices.

### 5. Clipboard Integration

The Copy Email feature allows visitors to copy my contact email directly to their clipboard.

Visual feedback communicates the result of the interaction without requiring a separate page or contact form.

### 6. Responsive Design

The application adapts its layout using responsive CSS techniques, flexible spacing and viewport-specific adjustments.

Desktop interactions are complemented by touch-friendly controls on mobile devices, ensuring important functionality does not depend exclusively on hover behaviour.

---

## Design Philosophy

The visual identity follows a neo-minimal design approach that combines a clean professional layout with subtle interactive elements.

### Visual Design

- Deep charcoal surfaces for dark mode.
- Clean, neutral surfaces for light mode.
- Electric lime-green accents.
- High-contrast typography.
- Consistent spacing and rounded corners.
- Subtle shadows and dynamic illumination.
- Animated Aurora-inspired background ribbons.

### User Experience

The interface was designed around three principles:

**Clarity**  
Essential professional information is immediately accessible without overwhelming the visitor.

**Interactivity**  
Additional technical information is revealed through meaningful interactions rather than static content or unnecessary navigation.

**Consistency**  
Both card faces, themes and responsive layouts maintain a cohesive visual identity.

---

## Development Process

The project was developed incrementally using OpenAI Codex, beginning with a basic personal profile card and progressively introducing additional functionality and design improvements.

The development process involved:

1. Translating the initial requirements into a functional webpage.
2. Personalising the profile information and technical skills.
3. Establishing a consistent visual identity.
4. Implementing theme switching and preference persistence.
5. Adding interactive contact functionality.
6. Introducing animated backgrounds and 3D transformations.
7. Developing the interactive skill exploration interface.
8. Refining responsive layouts and dynamic content.
9. Testing functionality and troubleshooting identified issues.
10. Deploying the completed application using GitHub Pages.

Each iteration was reviewed to ensure that new functionality did not negatively affect existing features.

---

## Challenges and Solutions

Several practical frontend challenges were encountered during development.

| Challenge | Solution | Outcome |
|---|---|---|
| Low accent-colour visibility in light mode | Adjusted theme-specific colours and contrast | Improved readability |
| Desktop interactions not translating to mobile | Introduced touch-friendly interactions and responsive behaviour | Improved mobile usability |
| Background animations appearing less visible on mobile | Refined ribbon positioning, visibility and animation behaviour | More consistent visual experience |
| Coordinating card tilt and flip effects | Managed the transformations and interaction states separately | Smoother card transitions |
| Overlapping bullet points and project links | Replaced inline lists with structured, responsive achievement rows | Cleaner content presentation |
| Excessive whitespace inside the card | Introduced content-driven adaptive height | More balanced card dimensions |
| Long project descriptions on smaller screens | Implemented responsive stacking and natural text wrapping | Reduced layout overflow |
| Theme preferences resetting after refresh | Persisted the selected theme using browser storage | Consistent user preferences |
| Presenting multiple projects without overcrowding the profile | Organised technical experience on the reverse face | Improved information hierarchy |

---

## Testing and Quality Assurance

The application underwent iterative testing and refinement throughout development.

Testing included source-code inspection, simulated functionality checks and manual browser testing.

### Manual Functional Testing

| Test Case | Expected Behaviour | Status |
|---|---|:---:|
| Profile rendering | Personal and professional information displays correctly | ✅ Passed |
| Light mode | Appropriate colours and readable content | ✅ Passed |
| Dark mode | Consistent styling and contrast | ✅ Passed |
| Theme persistence | Selected theme remains after refreshing | ✅ Passed |
| Copy Email | Correct email address is copied | ✅ Passed |
| GitHub navigation | GitHub repositories open correctly | ✅ Passed |
| Card flipping | Smooth transition between card faces | ✅ Passed |
| C++ selection | Coding achievements and profiles are displayed | ✅ Passed |
| JavaScript selection | Relevant practical skills and projects are displayed | ✅ Passed |
| SQL selection | Database operations and project references are displayed | ✅ Passed |
| External links | Links navigate to their intended destinations | ✅ Passed |
| Adaptive height | Card adjusts according to visible content | ✅ Passed |
| Desktop responsiveness | Layout remains balanced on larger screens | ✅ Passed |
| Mobile responsiveness | Content remains readable and accessible | ✅ Passed |
| Background animations | Visual effects render as intended | ✅ Passed |
| Layout integrity | No observed overlapping or clipped content | ✅ Passed |

### Additional Review

- HTML structure and nesting.
- JavaScript syntax.
- Internal and external references.
- Theme management logic.
- Skill selection and navigation logic.
- Clipboard handling.
- Keyboard accessibility considerations.
- Reduced-motion support.
- Unintended placeholder content.
- External dependency requirements.

The results above reflect manual testing of the local application and implementation review. They do not represent an automated cross-browser testing suite or formal accessibility certification.

---

## Accessibility and Performance

The application incorporates several considerations to improve usability and maintain a lightweight experience.

### Accessibility

- Keyboard-accessible interactive controls.
- Visible focus feedback.
- Theme-aware text contrast.
- Touch-friendly buttons.
- Responsive text wrapping.
- Reduced-motion preferences.
- Descriptive navigation and external links.

### Performance

- Lightweight single-file architecture.
- No external frontend frameworks.
- No package installation or build process.
- CSS-based visual transitions.
- Client-side interaction handling.
- No backend or database requirements.

---

## Project Structure

```text
interactive-profile-card/
│
├── index.html       # HTML structure, CSS styling and JavaScript logic
└── README.md        # Project documentation
```

The application is implemented as a self-contained HTML file, making it straightforward to run, inspect and deploy.

---

## Getting Started

### Prerequisites

- A modern web browser.
- Git, if cloning the repository.

No additional packages or dependencies are required.

### 1. Clone the Repository

```bash
git clone https://github.com/SIDDHI-1105/interactive-profile-card.git
```

### 2. Navigate to the Project Directory

```bash
cd interactive-profile-card
```

### 3. Run the Application

Open `index.html` directly in your preferred web browser.

Alternatively, download the repository as a ZIP file, extract its contents and open `index.html`.

> Some browser capabilities, such as clipboard access, may depend on browser permissions and secure-context requirements. The deployed HTTPS version is recommended for testing these interactions.

---

## Deployment

The application is deployed using **GitHub Pages**.

GitHub Pages provides static hosting directly from the repository without requiring a separate application server or backend infrastructure.

### Live Website

**[https://siddhi-1105.github.io/interactive-profile-card/](https://siddhi-1105.github.io/interactive-profile-card/)**

### Deployment Workflow

```text
Local Development
        ↓
Testing and Refinement
        ↓
GitHub Repository
        ↓
GitHub Pages
        ↓
Live Website
```

The project can be updated by committing and pushing changes to the configured publishing branch.

---

## Learning Outcomes

Building this project strengthened my understanding of:

- Responsive web development.
- Semantic HTML and CSS layout techniques.
- JavaScript DOM manipulation.
- Event-driven programming.
- CSS transitions and 3D transformations.
- Dynamic content and UI state management.
- Browser APIs and client-side storage.
- Adaptive component sizing.
- Cross-device interaction design.
- Debugging and iterative problem-solving.
- AI-assisted software development.
- Version control and static website deployment.

The project also reinforced the importance of translating requirements into functional features, validating implementation through testing and continuously refining the user experience.

---

## Author

### Siddhi Tripathi

**Software Engineer | AI & Full-Stack Developer**

I enjoy building full-stack applications, exploring artificial intelligence and solving problems through code.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SIDDHI-1105)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/siddhi2005/)
[![GeeksforGeeks](https://img.shields.io/badge
