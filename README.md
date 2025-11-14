# Utility Saver - Business Portfolio Website

A professional one-page portfolio website for Utility Saver, showcasing gas and electricity supply services along with software development solutions.

## Features

- 🎨 **Modern & Professional Design** - Clean, modern UI with smooth animations
- 📱 **Fully Responsive** - Optimized for mobile, tablet, and desktop devices
- ⚡ **Fast Performance** - Built with Next.js 16 and optimized images
- 📧 **Contact Form** - Functional contact form with validation
- 🖼️ **High-Quality Images** - Professional images from Unsplash
- 🎯 **SEO Optimized** - Proper metadata and semantic HTML

## Services

1. **Gas Supply** - Reliable and cost-effective natural gas supply services
2. **Electricity Supply** - Affordable electricity solutions with flexible plans
3. **Software Development** - Custom software solutions for business operations

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm, yarn, pnpm, or bun package manager

### Installation

1. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
```

2. Run the development server:
```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

```
utilitysaver/
├── app/
│   ├── page.tsx          # Main page component
│   ├── layout.tsx        # Root layout with metadata
│   └── globals.css       # Global styles
├── public/               # Static assets
├── next.config.ts        # Next.js configuration
└── package.json          # Dependencies
```

## Deployment on Vercel

The easiest way to deploy this Next.js app is using the [Vercel Platform](https://vercel.com):

1. **Push to GitHub**: Push your code to a GitHub repository

2. **Import to Vercel**:
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repository
   - Vercel will automatically detect Next.js

3. **Deploy**: Click "Deploy" and your site will be live in minutes!

### Alternative: Vercel CLI

```bash
npm i -g vercel
vercel
```

## Customization

### Update Contact Information

Edit the contact section in `app/page.tsx` to update:
- Email addresses
- Phone numbers
- Business address
- Business hours

### Replace Images

The site uses images from Unsplash. To use your own images:

1. Add images to the `public/` folder
2. Update image paths in `app/page.tsx` from:
   ```tsx
   src="https://images.unsplash.com/..."
   ```
   to:
   ```tsx
   src="/your-image.jpg"
   ```

### Form Submission

Currently, the form uses a simulated submission. To connect to a real backend:

1. Create an API route in `app/api/contact/route.ts`
2. Update the `handleSubmit` function in `app/page.tsx` to call your API endpoint

## Technologies Used

- **Next.js 16** - React framework
- **React 19** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS 4** - Styling
- **Next/Image** - Optimized images

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

This project is private and proprietary.

## Support

For questions or support, please contact:
- Email: info@utilitysaver.com
- Phone: +1 (555) 123-4567
