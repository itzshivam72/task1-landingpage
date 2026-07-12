# ProjectHub – College Project Development Services Landing Page

A premium, modern, and fully responsive landing page built exclusively with semantic **HTML5** and **CSS3** (no JavaScript, no Tailwind, no Bootstrap).

## Live Showcase features
- **Design Tokens**: Standardized colors, font families, shadows, transitions, and roundings mapped to CSS custom properties (`:root`).
- **Interactive Sticky Header**: Stays pinned at the top of the viewport with styling drop shadows on scroll and smooth link underline hover triggers.
- **Micro-animations**: Interactive button lifts, feature cards that translate vertically on hover with custom box-shadow scaling, and form fields with responsive glow animations.
- **Pure-CSS Mobile Hamburger**: Uses the checkbox hack (`input[type="checkbox"]#menu-toggle`) to show, hide, and slide the vertical navigation drawer on mobile viewports. The hamburger icon itself rotates and collapses into an 'X' icon during checkbox toggle without any JS execution.
- **Responsive Layout**: Designed with a mobile-first approach, restructuring elements dynamically into a two-column tablet grid, and then a full multi-column grid layout on desktop viewports. Works flawlessly down to 320px screen width.

## Folder Structure
```
ProjectHub-Landing-Page/
├── index.html                  # Main semantic HTML structure
├── style.css                   # Core styling rules, utilities, and media queries
├── README.md                   # Project documentation (this file)
└── images/                     # Graphic assets and design elements
    ├── hero.png                # Hero section graphic
    ├── about.png               # About section graphic
    ├── student1.png            # Student profile avatar 1
    ├── student2.png            # Student profile avatar 2
    ├── student3.png            # Student profile avatar 3
    └── feature-icons/          # Vector icons folder
        ├── custom-projects.svg # Vector code laptop icon
        ├── documentation.svg   # Vector paper document icon
        ├── technologies.svg    # Vector stack layers icon
        └── delivery.svg        # Vector launching paper rocket icon
```

## Setup & Local Execution
Since this project uses vanilla HTML and CSS, you can run it directly:
1. Open the folder `ProjectHub-Landing-Page` in your code editor.
2. Double-click the `index.html` file to open it in any web browser.
3. Alternatively, run a simple static file server (like VS Code Live Server or python `http.server` command: `python -m http.server 8000`).
