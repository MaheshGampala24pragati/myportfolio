# Mahesh Gampala - Personal Portfolio Website

## Overview
A visually stunning personal portfolio website for Mahesh Gampala, a Computer Science Engineering student at Aditya Polytechnic College. The website features a modern, futuristic dark theme with neon blue and purple accents, built entirely with pure HTML5 and CSS3.

**Live Site**: The portfolio is accessible via the Replit webview on port 5000.

## Project Purpose
This portfolio showcases Mahesh's:
- Educational background and achievements
- Programming skills (C, C++, Python, Java)
- Notable projects (Hotel Management System)
- Professional contact information and resume download

## Current State
**Status**: ✅ Fully functional and deployed
- All sections implemented and styled
- Smooth animations and transitions working
- Fully responsive across all devices
- Resume PDF available for download

## Recent Changes (October 25, 2025)
- Created complete portfolio website with 6 main sections
- Implemented dark theme with neon blue (#00d4ff) and purple (#a855f7) accents
- Added pure CSS animations including:
  - Typing effect for hero subtitle
  - Glowing text effects
  - Hover animations on cards and buttons
  - Progress bar animations
  - Circular skill indicators
  - Fade-in and slide-in effects
- Set up Python HTTP server workflow on port 5000
- Integrated downloadable resume PDF

## Project Architecture

### File Structure
```
/
├── index.html          # Main HTML structure with all sections
├── styles.css          # Complete CSS styling with animations
├── resume.pdf          # Downloadable resume (Mahesh Gampala)
├── attached_assets/    # Original resume file
└── replit.md          # This documentation file
```

### Website Sections
1. **Navigation Bar**: Fixed navbar with smooth scroll links
2. **Hero Section**: Animated introduction with typing effect and CTA buttons
3. **About Me**: Professional background and career goals
4. **Skills**: 
   - Programming languages with animated progress bars
   - Core competencies with circular progress indicators
5. **Projects**: Featured project cards with hover effects
6. **Resume**: Downloadable PDF with detailed education and achievements
7. **Contact**: Social links and contact form layout

### Technology Stack
- **HTML5**: Semantic markup for all content
- **CSS3**: Complete styling including:
  - CSS Grid and Flexbox for responsive layouts
  - CSS Variables for consistent theming
  - CSS Keyframe animations for all effects
  - CSS Transitions for smooth interactions
- **Python HTTP Server**: Serving static files on port 5000

## Design Features

### Color Palette
- Primary: #00d4ff (Neon Blue)
- Secondary: #a855f7 (Purple)
- Background Dark: #0a0a0f
- Background Darker: #050508
- Card Background: #1a1a2e
- Text Primary: #ffffff
- Text Secondary: #b4b4c8

### Animations & Effects
- Typing effect on hero subtitle
- Glowing text with pulsing animation
- Smooth scroll behavior
- Hover transformations on cards and buttons
- Progress bar fill animations (2s duration)
- Circular progress indicators with SVG animations
- Fade-in and slide-in effects for content
- Mouse scroll indicator with bounce animation
- Floating gradient orbs in hero background

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 480px
- Flexible grid layouts that adapt to screen size
- Hidden navigation on mobile devices
- Optimized typography scaling with clamp()

## Personal Information (from Resume)
- **Name**: Mahesh Gampala
- **Email**: maheshgampala11@gmail.com
- **Phone**: +91 8500718549
- **Location**: Kakinada, Andhra Pradesh
- **Education**: Diploma in CSE (2022-2025) from Aditya Polytechnic College
- **Skills**: C, C++, Python, Java, Problem Solving, Adaptability
- **Notable Project**: Hotel Management System (June-October 2024)

## User Preferences
- Pure HTML/CSS only (no JavaScript frameworks)
- Dark theme with futuristic design
- Neon accent colors for modern look
- Smooth animations and transitions
- Professional and elegant aesthetic suitable for CSE student portfolio

## How to Run
The website is automatically served via the Python HTTP server workflow:
```bash
python -m http.server 5000
```
Access the site through the Replit webview or at `http://0.0.0.0:5000/`

## Future Enhancements (Potential)
- Add JavaScript for functional contact form
- Implement additional project showcases
- Create interactive timeline for education/experience
- Add blog section for technical articles
- Integrate analytics for tracking visits

## Notes
- All animations are CSS-only, no JavaScript required
- Resume PDF downloads directly from root directory
- Contact form is non-functional (layout only)
- Social media links use placeholder URLs (LinkedIn: /in/gampalamahesh, GitHub: /gampalamahesh)
- Website fully responsive and tested for all screen sizes
