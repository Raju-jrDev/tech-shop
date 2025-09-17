# TechStore - React E-commerce Website

A modern e-commerce website built with React and Vite, featuring a responsive design and interactive shopping cart functionality.

## Features

- **Modern Design**: Clean and responsive layout with smooth animations
- **Product Catalog**: Display of sample tech products with images and descriptions
- **Shopping Cart**: Add/remove items, update quantities, and view total
- **Responsive**: Mobile-friendly design that works on all devices
- **Fast Performance**: Built with Vite for optimal development and build speed

## Components

- **Header**: Navigation bar with cart indicator
- **ProductList**: Grid layout displaying all products
- **ProductCard**: Individual product display with "Add to Cart" functionality
- **Cart**: Sliding cart sidebar with item management

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation

1. Clone or download this repository
2. Navigate to the project directory
3. Install dependencies:
   ```bash
   npm install
   ```

### Development

Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173/` (or the next available port).

### Build for Production

Create a production build:
```bash
npm run build
```

Preview the production build:
```bash
npm run preview
```

## Project Structure

```
src/
├── components/
│   ├── Header.jsx & Header.css
│   ├── ProductList.jsx & ProductList.css
│   ├── ProductCard.jsx & ProductCard.css
│   └── Cart.jsx & Cart.css
├── App.jsx
├── App.css
├── index.css
└── main.jsx
```

## Technologies Used

- **React**: Frontend framework
- **Vite**: Build tool and development server
- **CSS3**: Styling with modern features
- **JavaScript ES6+**: Modern JavaScript features

## Sample Data

The application includes sample product data for:
- Premium Wireless Headphones
- Smart Watch Pro
- Laptop Stand
- Wireless Mouse
- USB-C Hub
- Portable SSD

All product images are sourced from Unsplash for demonstration purposes.

## Next Steps

This is a sample e-commerce website that can be extended with:
- User authentication
- Payment processing
- Product search and filtering
- User reviews and ratings
- Backend API integration
- Product categories
- Checkout process
- Order history

## Original Vite + React Template

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## License

This project is for educational and demonstration purposes.
