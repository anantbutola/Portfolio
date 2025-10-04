# vCard Personal Portfolio - AI Coding Instructions

## Project Overview
A fully responsive personal portfolio website built with vanilla HTML, CSS, and JavaScript. Single-page application (SPA) with client-side navigation between sections (About, Resume, Portfolio, Blog, Contact). No build process or framework dependencies—direct file serving.

## Architecture & Structure

### Layout Pattern: Sidebar + Main Content
- **Sidebar** (`aside.sidebar`): Sticky navigation with personal info, contact details, social links
- **Main Content** (`div.main-content`): Contains navbar and all page articles
- **Articles** (`article[data-page]`): Individual sections (about, resume, portfolio, blog, contact)

Navigation toggles `.active` class on articles and navbar links. Only one article visible at a time.

### File Organization
```
vcard-personal-portfolio/
├── index.html              # Single HTML file containing all content
├── assets/
│   ├── css/style.css       # All styles in one file (~2080 lines)
│   ├── js/script.js        # All JavaScript (~166 lines)
│   ├── images/             # All visual assets
│   └── resume (2).pdf      # Downloadable resume PDF
```

## CSS Architecture

### Design System via CSS Custom Properties
All theme values defined in `:root` (line 18-119 in `style.css`):
- **Colors**: Dark theme with `--onyx`, `--jet`, `--eerie-black-*` variants
- **Gradients**: `--bg-gradient-onyx`, `--text-gradient-yellow` for consistent visual effects
- **Typography**: `--ff-poppins` (single font family), `--fs-1` through `--fs-8` for font sizes
- **Spacing/Effects**: `--shadow-*` (5 levels), `--transition-*` (2 speeds)

**Always use CSS variables, not hardcoded values.** Example: `color: var(--orange-yellow-crayola);`

### Responsive Breakpoints Strategy
Mobile-first approach with 3 main breakpoints:
1. **Mobile**: Base styles (default)
2. **Tablet**: `@media (min-width: 580px)` - Two-column layouts begin
3. **Desktop**: `@media (min-width: 1024px)` - Navbar becomes horizontal
4. **Large Desktop**: `@media (min-width: 1250px)` - Sidebar becomes sticky, flexbox main layout

### Component Patterns
- **Cards**: Use `.content-card` class with shadow and border-radius
- **Lists**: Semantic `<ul>` with utility classes (`.service-list`, `.skills-list`, `.project-list`)
- **Grid Layouts**: CSS Grid for services, skills, projects (e.g., `grid-template-columns: 1fr 1fr;`)

## JavaScript Patterns

### Data Attribute Selectors
All interactive elements use `data-*` attributes, NOT classes:
```javascript
// Good - current pattern
const sidebar = document.querySelector("[data-sidebar]");
const navLinks = document.querySelectorAll("[data-nav-link]");

// Bad - avoid class-based selection for interactive elements
const sidebar = document.querySelector(".sidebar");
```

### Key Interactive Features

1. **SPA Navigation** (lines 151-166): 
   - Uses `data-nav-target` attribute to identify target page
   - Toggles `.active` class on both navbar links and article elements
   - Always includes `window.scrollTo(0, 0)` to reset scroll position

2. **Portfolio Filtering** (lines 69-123):
   - Dual interface: button list (desktop) + custom select (mobile)
   - Filter by `data-category` attribute on project items
   - "All" category shows everything, specific categories filter matches

3. **Contact Form Validation** (lines 128-143):
   - Uses native `form.checkValidity()` - no custom validation
   - Submit button disabled until all required fields valid
   - Form submits to Formspree (`action="https://formspree.io/f/mblzyrgo"`)

4. **Sidebar Toggle** (lines 15-17): Mobile-only collapsible sidebar via button

### Defensive Coding Pattern
Check element existence before adding listeners (testimonials modal example, lines 38-58):
```javascript
if (modalContainer && modalCloseBtn && overlay && modalImg && modalTitle && modalText && testimonialsItem && testimonialsItem.length > 0) {
  // Initialize feature
}
```

## Content Conventions

### Icons
- **Ionicons 5.5.2**: Used throughout (`<ion-icon name="mail-outline"></ion-icon>`)
- **Devicons**: For tech stack logos in skills section via CDN classes (`devicon-java-plain colored`)

### Images
- Use `loading="lazy"` on all images below the fold
- Alt text required for accessibility
- Profile avatar: `anant.jpg` (80px width)

### Forms
- Formspree integration for contact form (no backend needed)
- Include hidden field: `<input type="hidden" name="_subject" value="..." />`
- Form inputs require `data-form-input` attribute for validation

## Development Workflow

### Local Development
No build step required—open `index.html` directly in browser or use any static server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js (if http-server installed)
npx http-server -p 8000
```

### Making Changes
1. **Adding new sections**: Create `<article data-page="section-name">` in `.main-content`
2. **New navbar item**: Add `<button data-nav-link data-nav-target="section-name">` to `.navbar-list`
3. **Styling**: Add to `style.css` following existing naming pattern (BEM-ish: `.component-element-modifier`)
4. **Images**: Place in `assets/images/`, reference with relative path `./assets/images/filename.ext`

### Personal Content Updates
This portfolio is customized for "Anant Butola". To adapt for different person:
- **Sidebar**: Lines 48-146 in `index.html` (name, title, contact info, social links)
- **About**: Lines 220-234 (biography text)
- **Resume**: Lines 303-473 (education, skills with devicon classes)
- **Portfolio**: Lines 542-685 (project items)
- **Blog**: Lines 711-809 (embedded YouTube playlists)

## External Dependencies
- **Google Fonts**: Poppins (300, 400, 500, 600 weights)
- **Ionicons**: 5.5.2 via unpkg CDN
- **Devicons**: v2.15.1 via jsDelivr CDN
- **Formspree**: Contact form submission service

## Common Tasks

### Add a new portfolio project
```html
<li class="project-item active" data-filter-item data-category="web development">
  <a href="#">
    <figure class="project-img">
      <div class="project-item-icon-box">
        <ion-icon name="eye-outline"></ion-icon>
      </div>
      <img src="./assets/images/project-X.jpg" alt="project name" loading="lazy">
    </figure>
    <h3 class="project-title">Project Name</h3>
    <p class="project-category">Web development</p>
  </a>
</li>
```

### Add a new skill icon
Find icon at [devicon.dev](https://devicon.dev/), use pattern:
```html
<li class="skills-item">
  <i class="devicon-{technology}-{variant} colored" style="font-size: 48px;"></i>
  <span>Technology Name</span>
</li>
```
Variants: `plain`, `original`, `line` (append `-wordmark` for text logos)
