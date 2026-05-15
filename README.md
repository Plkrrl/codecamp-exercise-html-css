# Codecamp Exercise: HTML & CSS Crash Course

## Learning Objectives

- Write semantic HTML using `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`
- Apply CSS fundamentals: selectors, box model, colors, typography
- Build one-dimensional layouts with CSS Flexbox
- Build two-dimensional layouts with CSS Grid
- Create responsive designs using mobile-first media queries

## Exercise Instructions

### Build a Responsive Card Layout

1. **Fork** this repository and **clone** your fork
2. Open `index.html` — it has the basic HTML structure with TODO comments
3. Complete the following tasks:

#### Step 1: Semantic HTML Structure
- Add a `<header>` with a `<nav>` containing links to each section
- Add a hero `<section>` with your name and tagline
- Add an "About" `<section>` with a paragraph about yourself
- Add a "Skills" `<section>` with a list of skills
- Add a "Projects" `<section>` (you'll style it with Grid)
- Add a `<footer>` with copyright info

#### Step 2: CSS Basics (styles.css)
- Add a CSS reset (`* { margin: 0; padding: 0; box-sizing: border-box; }`)
- Style the header with a dark background and sticky positioning
- Style the hero section with a gradient background
- Add typography: font-family, line-height, color

#### Step 3: Flexbox Layout
- Use Flexbox for the navigation links (`display: flex; gap: 1.5rem`)
- Use Flexbox for the skills list with `flex-wrap: wrap`

#### Step 4: CSS Grid Layout
- Create a responsive project card grid using `display: grid`
- Use `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`
- Add at least 3 project cards with title, description, and a link

#### Step 5: Responsive Design
- Write mobile-first CSS (base styles for mobile)
- Add a `min-width: 768px` media query for tablet adjustments
- Add a `min-width: 1024px` media query for desktop adjustments
- Test at 375px, 768px, and 1440px widths

## Acceptance Criteria

- [ ] Page uses at least 5 different semantic HTML elements
- [ ] CSS reset with `box-sizing: border-box` applied
- [ ] Navigation uses Flexbox
- [ ] Projects section uses CSS Grid with `auto-fit` and `minmax`
- [ ] At least 2 media queries for responsive breakpoints
- [ ] Page looks good at 375px, 768px, and 1440px
- [ ] No inline styles — all CSS in `styles.css`

## File Structure

```
codecamp-exercise-html-css/
├── README.md
├── LICENSE
├── .gitignore
├── index.html      # Complete the HTML structure
└── styles.css      # Write all your CSS here
```

## Tips

- Use Chrome DevTools (F12) to inspect elements and test the box model
- Toggle the device toolbar (Ctrl+Shift+M) to test responsive breakpoints
- Start with mobile styles, then add complexity for larger screens
