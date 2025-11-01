# Web Development Agency Landing Page

A modern, responsive landing page for a web development agency built with Next.js, TypeScript, and Tailwind CSS.

## Features

- 🎨 Modern, beautiful design with smooth animations
- 📱 Fully responsive for all devices
- ⚡ Fast performance with Next.js optimization
- 🎯 SEO-friendly structure
- 💼 Complete sections: Hero, Services, Features, Portfolio, Testimonials, Contact, Footer




- 🔄 Smooth scrolling navigation
- ✨ Interactive components with hover effects

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
├── app/
│   ├── layout.tsx       # Root layout with metadata
│   ├── page.tsx         # Main landing page
│   └── globals.css      # Global styles with Tailwind
├── components/
│   ├── Navbar.tsx       # Navigation bar
│   ├── Hero.tsx         # Hero section
│   ├── Services.tsx     # Services section
│   ├── Features.tsx     # Features section
│   ├── Portfolio.tsx    # Portfolio section
│   ├── Testimonials.tsx # Testimonials section
│   ├── Contact.tsx      # Contact form section
│   └── Footer.tsx       # Footer section
└── public/              # Static assets
```

## Customization

- Update company information in the components
- Modify colors in `tailwind.config.js`
- Replace placeholder content with your actual services, projects, and testimonials
- Update contact information in the Contact component
- Customize metadata in `app/layout.tsx`

## Build for Production

```bash
npm run build
npm start
```

## Technologies Used

- **Next.js 14** - React framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **React 18** - UI library

## License

This project is open source and available under the MIT License.
