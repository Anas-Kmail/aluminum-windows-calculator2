# حاسبة نوافذ الألمنيوم

A clean and lightweight aluminum windows calculator built with React, Vite, and TypeScript.

## Features

- 🪟 Calculate aluminum window frame and sash dimensions
- 📱 Responsive Arabic interface (RTL)
- 📊 Dynamic input fields based on number of windows
- 📄 PDF export functionality
- ⚡ Fast Vite build system
- 🚀 Ready for Netlify deployment

## Getting Started

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install dependencies:
   \`\`\`bash
   npm install
   \`\`\`

3. Start the development server:
   \`\`\`bash
   npm run dev
   \`\`\`

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

\`\`\`bash
npm run build
\`\`\`

The built files will be in the `dist` directory.

### Deployment on Netlify

1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy!

The `netlify.toml` file is already configured for proper routing.

## Calculations

- **Frame Length**: Same as input length
- **Frame Width**: Input width - 2.6 cm
- **Sash Length**: Input length - 6 cm  
- **Sash Width**: (Input width - 2.6) / 2 cm

## Technologies Used

- React 18
- TypeScript
- Vite
- Tailwind CSS
- jsPDF for PDF generation
- Lucide React for icons
