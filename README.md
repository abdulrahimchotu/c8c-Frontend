# c8c-Frontend

A modern React application built with Vite, TypeScript, and Tailwind CSS.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Node.js** (version 18.x or higher recommended)
- **npm** (comes with Node.js)

## Getting Started

Follow these steps to set up and run the project locally:

### 1. Install Dependencies

First, install all required npm packages:

```bash
npm i
```

or

```bash
npm install
```

This command will download and install all dependencies listed in `package.json`.

### 2. Run Development Server

Start the development server with hot module replacement (HMR):

```bash
npm run dev
```

The application will start and be accessible at:

- **Local**: `http://localhost:5173` (or the next available port)

The development server will automatically reload when you make changes to the code.

## Available Scripts

- **`npm run dev`** - Start the development server
- **`npm run build`** - Build the project for production (TypeScript compilation + Vite build)
- **`npm run lint`** - Run ESLint to check code quality
- **`npm run preview`** - Preview the production build locally

## Tech Stack

- **React 19** - UI library
- **TypeScript** - Type-safe JavaScript
- **Vite** - Fast build tool and development server
- **Tailwind CSS 4** - Utility-first CSS framework
- **ESLint** - Code linting and quality checks

## Project Structure

```text
c8c-F/
├── src/              # Source files
├── public/           # Static assets
├── package.json      # Project dependencies and scripts
├── tsconfig.json     # TypeScript configuration
├── vite.config.ts    # Vite configuration
└── README.md         # This file
```

## Development

To start developing:

1. Make your changes in the `src/` directory
2. The dev server will automatically reload with your changes
3. Run `npm run lint` to check for code issues
4. Run `npm run build` to ensure your changes build successfully

## Building for Production

To create a production build:

```bash
npm run build
```

This will generate optimized files in the `dist/` directory.

To preview the production build:

```bash
npm run preview
```

## License

This project is private and not licensed for public use.
