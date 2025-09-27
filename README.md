# Abetka Landing Page - Card Reveal Animation

A sophisticated landing page featuring an animated card reveal system built with GSAP animations. This component demonstrates advanced CSS 3D transforms and JavaScript animation orchestration.

## 🎯 Overview

This is a modern web application that showcases a portfolio or digital folio through an interactive card-based animation system. The application features a complex sequence where cards are arranged in a circle, scale up with staggered timing, and then transform into a horizontal spread layout.

## ✨ Features

- **Circular Card Arrangement**: 8 intro cards positioned in a perfect circle
- **3D Transformations**: Advanced CSS 3D effects with perspective and rotation
- **Staggered Animations**: Smooth, sequential card reveals using GSAP
- **Responsive Design**: Mobile-optimized with adaptive sizing
- **Custom Easing**: Smooth "hop" animation curves
- **Interactive Timeline**: Complex animation orchestration

## 🛠️ Technology Stack

- **Frontend**: Vanilla HTML5, CSS3, JavaScript ES6
- **Animation**: GSAP (GreenSock Animation Platform) v3.13.0
- **Build Tool**: Vite v7.1.5
- **Typography**: Google Fonts (Barlow Condensed)
- **Styling**: Custom CSS with modern properties

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. Clone or download the project
2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to the provided local URL (typically `http://localhost:5173`)

## 📱 Responsive Design

The application is fully responsive with:
- **Desktop**: Full-size cards (100px × 138px) with larger radius (225px)
- **Mobile** (< 1000px): Smaller cards (60px × 83px) with reduced radius (150px)
- **Adaptive positioning**: Dynamic calculations for different screen sizes

## 🎨 Visual Design

- **Color Palette**: 
  - Background: Teal (#6c9a8b)
  - Cards: Cream (#fbf7f4)
  - Text: Dark (#0e0e0e)
- **Typography**: Barlow Condensed font family
- **Layout**: Full-screen viewport with fixed navigation

## 🎬 Animation Sequence

1. **Initial State**: Cards positioned in circle, scaled to 0
2. **Reveal Phase**: Cards scale up with staggered timing (0.1s delay)
3. **Transition**: Intro cards scale down while outro cards appear
4. **Final Layout**: Cards spread horizontally across screen
5. **Navigation**: Slides in from top with smooth easing

## 📁 Project Structure

```
component-36/
├── index.html          # Main HTML structure
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript animation logic
├── package.json        # Dependencies and scripts
├── public/             # Static assets
│   ├── card-1.jpg      # Card images (1-8)
│   ├── ...
│   ├── card-8.jpg
│   └── logo.svg        # Logo asset
└── README.md           # This file
```

## 🔧 Customization

### Card Content
Edit the card content in `index.html`:
```html
<div class="card-front">
  <p>YOUR_TEXT</p>
  <p>YOUR_NUMBER</p>
</div>
```

### Animation Timing
Modify timing in `script.js`:
```javascript
tl.to(introCards, {
  scale: 1,
  duration: 1,        // Animation duration
  stagger: 0.1,      // Delay between cards
  ease: "hop",
});
```

### Colors
Update the color scheme in `styles.css`:
```css
.container {
  background-color: #6c9a8b; /* Background color */
}

.card-front {
  background-color: #fbf7f4; /* Card color */
  color: #0e0e0e;            /* Text color */
}
```

## 📦 Dependencies

- **gsap**: ^3.13.0 - Animation library
- **vite**: ^7.1.5 - Development server

## 🌐 Browser Support

- Modern browsers with ES6 support
- CSS 3D transforms support required
- GSAP compatibility

## 📄 License

ISC License

## 🤝 Contributing

This is a component from a design system. For modifications or improvements, please follow the established patterns and maintain the animation performance.

---

**Note**: This component is part of a larger design system and demonstrates advanced web animation techniques using GSAP and modern CSS properties.
