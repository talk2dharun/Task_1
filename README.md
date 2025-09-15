# **Workshop Booking**

> This website is for coordinators to book a workshop(s), they can book a workshop based on instructors posts or can propose a workshop date based on their convenience.


### Features
* Statistics
    1. Instructors Only
        * Monthly Workshop Count
        * Instructor/Coordinator Profile stats
        * Upcoming Workshops
        * View/Post comments on Coordinator's Profile
    2. Open to All
        * Workshops taken over Map of India
        * Pie chart based on Total Workshops taken to Type of Workshops.

* Workshop Related Features
    > Instructors can Accept, Reject or Delete workshops based on their preference, also they can postpone a workshop based on coordinators request.

__NOTE__: Check docs/Getting_Started.md for more info.

## UI/UX Enhancements (Mobile-first)

- Added Bootstrap 5 CDN (CSS and JS) to base templates for responsive layout and components.
- Wrapped main content in a Bootstrap `container` and applied spacing utilities.
- Implemented a responsive navbar with a collapsible toggler for small screens.
- Introduced `custom.css` with improved typography (readable font, line-height) and image responsiveness.
- Normalized button spacing and used Bootstrap button variants for clarity.
- Updated modals/alerts to Bootstrap 5 data attributes and close buttons.

### Design Principles
- Mobile-first: single-column on small screens, progressive enhancement for larger screens.
- Readability: better font stack, spacing, contrast, and hierarchy.
- Accessibility: ARIA attributes on nav elements and buttons; improved focus affordances via Bootstrap.

### Responsiveness
- Bootstrap grid and utility classes used across key pages (`workshop_type_list.html`, etc.).
- Navbar collapses on small screens; content is wrapped in `container` with consistent gutters.

### Trade-offs
- Adds Bootstrap CDN (~40–50KB gzipped) but accelerates development and improves UX significantly.

### Screenshots
Place screenshots in `screenshots/` and reference here:

Before:
![Before - Home](screenshots/before-home.png)

After:
![After - Home (Mobile)](screenshots/after-home-mobile.png)
![After - Home (Desktop)](screenshots/after-home-desktop.png)
