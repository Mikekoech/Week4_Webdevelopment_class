🌐 CSS Layouts and Responsive Web Design
📘 Overview

This project demonstrates various CSS layout techniques and responsive web design concepts.
It covers the use of block and inline elements, display properties, flexbox, CSS grid, absolute positioning, and media queries for mobile responsiveness.

🧱 Concepts Demonstrated
1. Normal Document Flow

Elements are displayed in their natural flow.

Examples:

<h4>Example of a block element</h4>
<p>This is another block element</p>
<span>This is an inline element</span>


Block elements occupy full width, while inline elements only take as much space as their content.

2. Display Property

Different ways to control how elements are rendered:

display: block — takes full width.

display: inline — flows within text.

display: inline-block — inline but allows width/height.

display: none — hides an element.

display: flex — for one-dimensional layouts.

display: grid — for two-dimensional layouts.

3. Flexbox Layout

Used for flexible, one-dimensional layouts.

.flex-container {
  display: flex;
  flex-direction: row;
  justify-content: space-around;
  align-items: center;
}


💡 Purpose: Easily align and distribute space among items in a container.

4. Grid Layout

Used for structured, two-dimensional page layouts.

.grid-container {
  display: grid;
  grid-template-columns: 200px 1fr;
  grid-template-areas:
      "header header"
      "nav main"
      "footer footer";
}


💡 Purpose: Divide the page into major sections (header, nav, main, footer).

5. Absolute Positioning
.card {
  position: relative;
}
.badge {
  position: absolute;
  top: -10px;
  right: -10px;
}


💡 Purpose: Precisely position an element relative to its parent container.

6. Fluid Layouts & Media Queries

Ensures the design adapts to different screen sizes.

.fluid-container {
  width: 100%;
  background-color: bisque;
}
@media (max-width: 600px) {
  .fluid-container {
    background-color: lightblue;
    font-size: 12px;
  }
}


💡 Purpose: Make layouts responsive for mobile devices.

📂 Project Structure
project/
│
├── index.html          # Main HTML file demonstrating layout concepts
├── Styles/
│   └── styles.css      # External stylesheet with all layout rules
└── README.md           # This file (documentation)

🧩 How to View

Open index.html in any browser.

Resize your browser window to observe how the layout adjusts.

Inspect elements to explore different display and positioning properties.

🧠 Key Learnings

Understanding document flow in HTML.

Applying display properties effectively.

Creating flexible, modern layouts with Flexbox and CSS Grid.

Using positioning for precise element placement.

Implementing responsive design with media queries. 
