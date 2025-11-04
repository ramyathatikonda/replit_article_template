# Medscape Article - Sweeteners Transform Both Weight Loss and Gut Health

A standalone Vue.js page replicating Medscape's article layout, showcasing medical research content with professional styling.

## Features

- **Header**: Navigation bar matching Medscape's style
- **Article Content**: Professional medical article layout with structured sections
- **Footer**: Comprehensive footer with editions, resources, and account links
- **Responsive Design**: Clean typography using Roboto and Merriweather fonts

## Article Content

This page displays research findings on:
- Effects of sweeteners and sweetness enhancers (S&SEs) on weight loss
- Impact on gut microbiota composition
- Cardiometabolic risk factors
- Study methodology and limitations

## Technology Stack

- **Vue.js 3**: Frontend framework
- **Vite**: Build tool and development server
- **Custom CSS**: Professional styling matching Medscape's design

## Setup

1. Install dependencies:
```bash
npm install
```

2. Run development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Project Structure

```
├── src/
│   ├── components/
│   │   ├── Header.vue      # Navigation header
│   │   ├── Article.vue     # Main article content
│   │   └── Footer.vue      # Footer with links
│   ├── assets/
│   │   └── style.css       # Global styles
│   ├── App.vue             # Root component
│   └── main.js             # Application entry point
├── index.html              # HTML template
├── vite.config.js          # Vite configuration
└── package.json            # Project dependencies
```

## Development

The application runs on `http://0.0.0.0:5000` in development mode.

## License

© 2025 WebMD, LLC. All rights reserved.
