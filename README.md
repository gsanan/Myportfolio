# Duy An's Portfolio

A modern, responsive portfolio website built with React, TypeScript, and Tailwind CSS.

## Features

- **Fixed Navigation Sidebar** - Always accessible with smooth scroll navigation
- **Sticky Headers** - Section titles and tabs remain visible while scrolling
- **Tab-based Content** - Toggle between different content views (Education, Experience, Extracurricular)
- **Responsive Design** - Beautiful layout that works on all devices
- **Open Sans Typography** - Professional, clean font throughout
- **Image Integration** - High-quality images from Pexels

## Tech Stack

- **React 18** - UI framework
- **TypeScript** - Type-safe code
- **Tailwind CSS** - Utility-first styling
- **Vite** - Fast build tool
- **Lucide React** - Icon library

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
git clone https://github.com/yourusername/portfolio.git
cd portfolio
npm install
```

### Development

```bash
npm run dev
```

The site will be available at `http://localhost:5173`

### Building

```bash
npm run build
```

Production files will be in the `dist/` directory.

### Linting

```bash
npm run lint
```

### Type Checking

```bash
npm run typecheck
```

## Project Structure

```
src/
├── App.tsx              # Main application component
├── components/
│   ├── Sidebar.tsx      # Navigation sidebar
│   ├── SectionHeader.tsx # Sticky section headers
│   ├── TabNavigation.tsx # Tab navigation component
│   └── sections/        # Content sections
│       ├── Biography.tsx
│       ├── Education.tsx
│       ├── Experience.tsx
│       ├── ExtracurricularActivities.tsx
│       ├── Hobbies.tsx
│       └── GoalsAndMission.tsx
├── index.css           # Global styles
└── main.tsx            # Application entry point
```

## Sections

- **Biography** - Introduction and background
- **Education** - Academic achievements and certifications
- **Experience** - Research and internship experience
- **Extracurricular Activities** - Clubs, organizations, and volunteering
- **Hobbies** - Sports, music, and academic interests
- **Goals & Mission** - Long-term career goals

## Contributing

See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for guidelines.

## License

This project is open source and available under the MIT License.

## Contact

For questions or suggestions, please open an issue on GitHub.
