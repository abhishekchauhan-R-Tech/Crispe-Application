# 🍔 Crispe – Responsive Food Menu Website

**Fresh Food, Happy Mood!**

Crispe is a modern and responsive food menu website designed to display different food items in an attractive and well-organized layout. The website provides a clean user interface where users can explore food items, view their prices and descriptions, and navigate between different sections smoothly.

This project is developed using **HTML5 and CSS3**, focusing on semantic HTML, CSS Flexbox, CSS Grid, hover effects, and media queries.

---

## 📌 Table of Contents

1. About the Project
2. Project Objectives
3. Technologies Used
4. Project Structure
5. Website Sections
6. Project Workflow
7. HTML Structure
8. CSS Concepts Used
9. Responsive Design
10. Navigation System
11. UI Features
12. Installation and Setup
13. How to Run
14. Current Project Limitations
15. Future Improvements
16. Author

---

## 1. About the Project

Crispe is a responsive food menu website created to present food items in a visually appealing way.

The website includes a navigation bar, hero section, food menu cards, about section, and contact footer.

The main focus of this project is to understand how HTML and CSS work together to create a complete website with a responsive layout.

## 2. Project Objectives

- Create a modern and attractive food menu website.
- Build a structured layout using semantic HTML5.
- Use CSS Flexbox for alignment and navigation.
- Use CSS Grid to display food cards.
- Implement hover effects and smooth transitions.
- Make the website responsive across different screen sizes.
- Understand how anchor links connect different website sections.
- Practice writing clean and organized HTML and CSS code.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Styling and visual design |
| CSS Flexbox | Alignment and layout |
| CSS Grid | Food card layout |
| Media Queries | Responsive design |
| CSS Variables | Reusable colors and values |
| CSS Transitions | Smooth hover animations |
| CSS Positioning | Hero image and sticker placement |

**Note:** This project is built using HTML5 and CSS3. JavaScript, Bootstrap, React, and other frameworks are not used.

## 4. Project Structure

The project follows a simple and organized folder structure.

```text
Crispe-Menu/
│
├── index.html
│
├── assets/
│   │
│   ├── css/
│   │   └── style.css
│   │
│   └── images/
│       └── cutlery.png
│
└── README.md
```

### Folder Explanation

- **index.html:** Contains the complete website structure and content.
- **assets/css/style.css:** Contains all styling, layouts, animations, and responsive media queries.
- **assets/images/:** Stores the website's local image assets, including the favicon.
- **README.md:** Provides project documentation and setup instructions.

Some food and hero images are loaded through external image URLs.

## 5. Website Sections

### 1. Header and Navigation Bar

The header contains the Crispe brand name, navigation links, and an Explore Menu button.

Navigation links:
- Home
- Our Menu
- About
- Contact

**Main CSS concepts:**
- `display: flex`
- `justify-content: space-between`
- `align-items: center`
- `position: sticky`
- `top: 0`
- `z-index`

The sticky header remains visible while users scroll through the website.

### 2. Hero Section

The hero section is the first section users see when they open the website.

It contains:
- Welcome text
- Main heading
- Short description
- Discover Our Menu button
- Food background image
- Decorative freshness sticker

The CTA button takes users directly to the menu section.

**Main CSS concepts:**
- Flexbox
- Positioning
- Background image
- `object-fit`
- `z-index`
- CSS transitions

### 3. Menu Section

The menu section displays six food cards.

Food items included:

| No. | Food Item |
|---|---|
| 1 | Classic Crispe Burger |
| 2 | Margherita Pizza |
| 3 | Creamy White Pasta |
| 4 | Golden French Fries |
| 5 | Double Cheese Burger |
| 6 | Chocolate Brownie |

Each card contains:
- Food image
- Food name
- Price
- Short description
- Rating
- Category information

**Main CSS concepts:**
- CSS Grid
- `grid-template-columns`
- `gap`
- `border-radius`
- `overflow: hidden`
- `transform`
- `box-shadow`
- `transition`

The cards use hover effects to create a more interactive visual experience.

### 4. About Section

The About section introduces the Crispe brand and provides a short description.

It includes:
- Decorative C logo
- About heading
- Brand description
- Explore menu link

CSS Grid is used to arrange its content.

### 5. Footer / Contact Section

The footer appears at the bottom of the website.

It includes:
- Crispe brand name
- Say Hello contact link
- Email address

The footer uses a dark background and Flexbox for alignment.

---

## 6. Project Workflow

The website works through the following process:

**Step 1 – Website Loading**

When users open `index.html`, the browser reads the HTML document and loads the linked CSS file.

**Step 2 – CSS Styling**

The browser applies the styles defined in `assets/css/style.css`, including colors, fonts, spacing, layouts, and backgrounds.

**Step 3 – Header Navigation**

Users can click navigation links to move between the website sections.

**Step 4 – Hero Section**

Users see the main introduction and can click the Discover Our Menu button.

**Step 5 – Food Menu**

Users can explore six food cards containing images, names, prices, descriptions, and ratings.

**Step 6 – About Section**

Users can read about the Crispe brand.

**Step 7 – Contact Section**

Users can reach the contact information displayed in the footer.

**Step 8 – Responsive Layout**

CSS media queries adjust the website layout according to the device's screen width.

---

## 7. HTML Structure

Semantic HTML5 elements are used to organize the website.

| HTML Element | Purpose |
|---|---|
| `<!DOCTYPE html>` | Defines the HTML5 document |
| `<html>` | Root element |
| `<head>` | Metadata and CSS linking |
| `<header>` | Website header |
| `<nav>` | Navigation links |
| `<main>` | Main website content |
| `<section>` | Different website sections |
| `<footer>` | Contact and footer content |
| `<a>` | Navigation and CTA links |
| `<img>` | Displays images |
| `<h1> - <h3>` | Headings |
| `<p>` | Paragraph content |
| `<span>` | Inline content and styling |
| `<div>` | Groups related elements |

Semantic elements make the HTML structure easier to understand and maintain.

---

## 8. CSS Concepts Used

### A. CSS Variables

CSS variables are defined inside `:root` to reuse common values throughout the stylesheet.

Examples:

```css
:root {
    --color-dark: #20251f;
    --color-primary: #e86b35;
    --color-cream: #fbf8f2;
    --color-white: #ffffff;
}
```

This makes it easier to maintain the website's color theme.

### B. Universal Selector

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

It resets default browser spacing and makes element sizing easier to manage.

### C. Flexbox

Flexbox is used for one-dimensional layouts, such as:
- Navigation bar
- Header alignment
- Hero content
- Section headings
- Footer alignment

### D. CSS Grid

CSS Grid is used to arrange food cards in multiple columns.

```css
.menu-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 25px;
}
```

### E. Hover Effects

Hover effects improve the visual experience when users move the mouse over elements.

Example:

```css
.menu-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.06);
}
```

### F. Smooth Scrolling

```css
html {
    scroll-behavior: smooth;
}
```

This makes navigation between sections smoother.

### G. CSS Positioning

Positioning is used to place the hero image and decorative sticker.

### H. Transitions

Transitions make hover effects appear smoother.

---

## 9. Responsive Design

The website is designed to work across desktop, tablet, and mobile screens.

Media queries are used to adjust the layout.

| Screen Width | Responsive Changes |
|---|---|
| Above 900px | Three-column food grid |
| 900px and below | Two-column food grid |
| 840px and below | Container width adjusted |
| 600px and below | Single-column food grid and mobile layout |
| 360px and below | Additional small-screen adjustments |

### Desktop Layout
- Three food cards in each row.
- Horizontal navigation.
- Wider hero section.

### Tablet Layout
- Two food cards in each row.
- Adjusted image sizes and spacing.
- Modified About section layout.

### Mobile Layout
- Single-column food cards.
- Navigation takes a full row.
- Hero content and image are rearranged.
- About section changes to a vertical layout.
- Footer content is arranged vertically.

---

## 10. Navigation System

The website uses HTML anchor links to navigate between sections.

Example:

```html
<a href="#menu">Our Menu</a>

<section id="menu">
    <!-- Menu content -->
</section>
```

The `href="#menu"` link connects to the element having `id="menu"`.

The same method is used for Home, About, and Contact.

Smooth scrolling is enabled through CSS.

---

## 11. UI Features

- Clean and modern food website design.
- Sticky navigation bar.
- Hero section with food imagery.
- Six food menu cards.
- Food prices and descriptions.
- Hover animations.
- Smooth section navigation.
- Responsive layouts.
- Reusable CSS variables.
- Organized HTML and CSS structure.

---

## 12. Installation and Setup

Follow these steps to run the project locally.

**Step 1:** Clone the GitHub repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Open the project folder.

```bash
cd Crispe-Menu
```

**Step 3:** Open the folder in Visual Studio Code.

```bash
code .
```

**Step 4:** Open `index.html` in your browser.

You can also use the Live Server extension in Visual Studio Code.

---

## 13. How to Run

1. Download or clone the project.
2. Open the project folder.
3. Locate `index.html`.
4. Open it in your browser.
5. Explore the website and test the navigation links.

No additional package installation is required.

---

## 14. Current Project Limitations

This version focuses on the frontend design and responsive layout.

- Category labels are displayed on food cards, but functional category filtering is not implemented.
- Food information is static HTML content.
- There is no shopping cart or online ordering functionality.
- There is no backend or database integration.
- Some food images depend on external image URLs.

---

## 15. Future Improvements

Possible improvements for future versions:

- Add functional food category filtering.
- Add JavaScript-based search functionality.
- Add a shopping cart.
- Add an online ordering interface.
- Connect a backend and database.
- Add dynamic food data.

---  

## 16. Author

**Abhishek Chauhan**

B.Sc. IT Student | Full Stack Development Learner

**Interests:** Web Development, JavaScript, React.js, and Frontend Development.

---

## ⭐ Acknowledgement

This project was developed as a learning project to improve my understanding of HTML5, CSS3, Flexbox, Grid, and Responsive Web Design.

Thank you for visiting my project!

**If you like this project, consider giving it a ⭐ on GitHub.**
