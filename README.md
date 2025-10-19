# Frontend Mentor - Blog Preview Card Solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Feedback & Contributions](#feedback--contributions)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page
- View the card with responsive design across different screen sizes
- Experience smooth transitions and modern styling

### Screenshots

#### Desktop Version
![Blog Preview Card Desktop](./blog_preview_card_desktop.png)

#### Mobile Version
![Blog Preview Card Mobile](./blog_preview_card_mobile.png)

#### Hover Effect Demonstration
![Blog Preview Card Hover Effect](./blog_preview_card_hover_desktop.png)

*The blog preview card showing responsive design with custom styling and interactive hover effects on the title*

### Links

- Solution URL: [GitHub Repository](https://github.com/jazs790715/Blog-preview-card)
- Live Site URL: [GitHub Pages](https://jazs790715.github.io/Blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (CSS Variables)
- Flexbox for layout
- Mobile-first responsive design
- Local font files (Figtree family)
- Modern CSS features (box-shadow, border-radius, hover states)
- Figma design files (for precise measurements and design tokens)

**Custom Modifications:**
- Custom spacing system using CSS variables
- Professional box-shadow effects
- Responsive breakpoints for multiple screen sizes
- Optimized typography system with preset classes
- Personal branding and attribution

### What I learned

During this project, I reinforced my understanding of several key concepts and implemented advanced CSS techniques:

**CSS Custom Properties for Design System**: I created a comprehensive spacing and color system using CSS variables, making the design more maintainable and consistent.

**Advanced Typography System**: Instead of basic font declarations, I implemented a scalable typography system with preset classes for different text styles.

**Professional Figma Workflow**: This project allowed me to work more professionally with Figma design files, transitioning from static JPG designs to actual Figma files. I learned to:
- Extract precise measurements, spacing, and typography specifications directly from Figma
- Understand and implement the design system tokens (spacing, colors, typography presets)
- Work with Figma's developer handoff features to get exact CSS values
- Analyze component structure and spacing relationships in a professional design tool
- Export assets directly from Figma with the correct specifications
- Better understand the designer-developer workflow in professional environments

**CSS Custom Properties for spacing and colors:**
```css
:root{
  --Yellow:   hsl(47, 88%, 63%);
  --Gray-950: hsl(0, 0%, 7%);
  --Gray-500: hsl(0, 0%, 42%);
  --White:    hsl(0, 0%, 100%);
  
  --space-200: 1.5rem;   /* 24px */
  --space-150: 0.75rem; /* 12px */
  --space-100: 0.5rem;  /* 8px */
  --space-50: 0.25rem;  /* 4px */
}
```

**Typography Preset System:**
```css
.text-preset-1 {
  font-family: 'Figtree', sans-serif;
  font-weight: 800;
  font-size: 1.5rem;
  line-height: 150%;
  letter-spacing: 0;
}
```

**Modern Box Shadow Effects:**
```css
.blog-card{
  border-color: var(--Gray-950);
  border-width: 1px;
  border-style: solid;
  border-radius: 20px;
  box-shadow: 0.5rem 0.5rem 0 0 black;
}
```

**Semantic HTML Structure:**
```html
<article class="blog-card">
  <div class="blog-card-image">
    <img src="./assets/images/illustration-article.svg" alt="blog-preview-image">
  </div>
  <div class="blog-content">
    <div class="category text-preset-3-bold">Learning</div>
    <div class="publish-date text-preset-2">Published 21 Dec 2023</div>
    <div class="title text-preset-1">HTML & CSS foundations</div>
    <div class="description text-preset-2">
      These languages are the backbone of every website, defining structure, content, and presentation.
    </div>
  </div>
  <div class="blog-author">
    <div class="avatar">
      <img src="./assets/images/image-avatar.webp" alt="image-avatar">
    </div>
    <span class="name text-preset-3-bold">Greg Hooper</span>
  </div>
</article>
```

### Continued development

Areas I want to focus on in future projects:

- **Advanced CSS Grid**: Exploring complex layouts with CSS Grid for more sophisticated designs
- **CSS Animations**: Adding subtle transitions and micro-interactions
- **Performance optimization**: Implementing better font loading strategies and image optimization
- **Accessibility improvements**: Adding proper ARIA labels, focus management, and screen reader support
- **JavaScript enhancement**: Adding dynamic content and interactive features
- **Modern CSS features**: Exploring container queries, CSS nesting, and other cutting-edge features

### Useful resources

- [CSS Custom Properties Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - Essential for creating maintainable design systems
- [Figtree Font Family](https://fonts.google.com/specimen/Figtree) - Perfect modern font choice for this project
- [CSS Box Shadow Generator](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow) - Helped me create the distinctive card shadow effect
- [Flexbox Complete Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - Essential for the card layout structure
- [CSS Spacing Systems](https://alistapart.com/article/spacing-systems/) - Inspired the custom spacing variable system
- [Figma for Developers](https://www.figma.com/developers) - Comprehensive guide for working with Figma design files
- [Figma Academy](https://www.figma.com/academy/) - Free courses and tutorials for mastering Figma
- [Design Tokens in Figma](https://help.figma.com/hc/en-us/articles/360040316193-Guide-to-design-tokens) - Understanding design systems and tokens workflow

## Author

- Website - [Johan Zambrano](https://github.com/jazs790715)
- Frontend Mentor - [@jazs790715](https://www.frontendmentor.io/profile/jazs790715)
- GitHub - [@jazs790715](https://github.com/jazs790715)
- Location - Guayaquil, Ecuador

---

## Project Structure

```
Blog-preview-card/
├── assets/
│   ├── fonts/
│   │   ├── static/
│   │   │   ├── Figtree-ExtraBold.ttf
│   │   │   └── Figtree-Medium.ttf
│   │   ├── Figtree-Italic-VariableFont_wght.ttf
│   │   ├── Figtree-VariableFont_wght.ttf
│   │   └── OFL.txt
│   └── images/
│       ├── favicon-32x32.png
│       ├── illustration-article.svg
│       └── image-avatar.webp
├── design/
│   ├── active-states.jpg
│   ├── desktop-design.jpg
│   └── mobile-design.jpg
├── blog_preview_card_desktop.png
├── blog_preview_card_hover_desktop.png
├── blog_preview_card_mobile.png
├── index.html
├── styles.css
├── style-guide.md
├── preview.jpg
└── README.md
```

## Features

- ✨ **Responsive Design**: Optimized for mobile (375px), tablet (768px), and desktop (1440px)
- 🎨 **Modern Design System**: Custom CSS variables for consistent spacing and colors
- 📝 **Typography System**: Scalable font presets for consistent text styling
- 🔲 **Custom Card Design**: Professional box-shadow and border styling
- ⚡ **Hover Effects**: Interactive title hover with smooth color transitions
- 🎯 **Semantic HTML**: Proper use of `<article>`, `<main>`, and semantic elements
- 📱 **Mobile-First**: Responsive design approach starting from mobile
- 🖼️ **Optimized Assets**: Properly formatted images and fonts

## Feedback & Contributions

💬 **I welcome all feedback!** Whether you're a fellow developer, designer, or just someone browsing through my work, your insights are incredibly valuable to me.

I'm particularly interested in feedback about:
- **Code quality and best practices**: Any suggestions for cleaner, more efficient code
- **Design improvements**: Ideas for better UI/UX or visual enhancements  
- **Accessibility**: Ways to make the site more accessible to all users
- **Performance optimizations**: Suggestions for faster loading and better performance
- **Development process**: Tips on workflow, tools, or methodologies
- **CSS techniques**: Advanced CSS methods or modern approaches

Feel free to:
- Open an issue on GitHub
- Leave comments on my Frontend Mentor solution
- Connect with me on social media
- Share your thoughts via email or any platform

**Every piece of feedback helps me grow as a developer!** 🚀

---

Challenge by [Frontend Mentor](https://www.frontendmentor.io?ref=challenge). Coded by [Johan Zambrano](https://github.com/jazs790715).
