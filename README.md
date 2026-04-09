# React + TypeScript + Tailwind CSS + TanStack Query Boilerplate

A modern, production-ready React boilerplate with TypeScript, Tailwind CSS, and TanStack Query. Built with Vite for lightning-fast development experience.

[![React](https://img.shields.io/badge/React-19.2-61dafb?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7.2-646cff?logo=vite)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.1-38bdf8?logo=tailwindcss)](https://tailwindcss.com/)

## ✨ Features

This repository is 🔋 battery packed with:

- ⚡️ **[Vite](https://vitejs.dev/)** - Next generation frontend tooling
- ⚛️ **[React 19](https://react.dev/)** - Latest React with modern features
- ✨ **[TypeScript](https://www.typescriptlang.org/)** - Type safety and better DX
- 💨 **[Tailwind CSS 4](https://tailwindcss.com/)** - Utility-first CSS framework
- 🦀 **[TanStack Query](https://tanstack.com/query)** - Powerful data synchronization
- 🌐 **[Axios](https://axios-http.com/)** - HTTP client with interceptors
- 🛣️ **[React Router](https://reactrouter.com/)** - Client-side routing
- 📁 **Well-organized folder structure** - Scalable and maintainable architecture
- 🔐 **Authentication ready** - JWT token injection setup
- 🎯 **Path aliases** - Clean imports with `@/` prefix
- 🔧 **Strict TypeScript config** - `verbatimModuleSyntax` enabled

## 📁 Project Structure

```
src/
├── assets/          # Static assets (images, icons, etc.)
├── components/      # Reusable UI components
│   ├── header/
│   ├── footer/
│   └── hero/
├── constants/       # App constants and endpoints
├── hooks/           # Custom React hooks and Query context
├── layout/          # Layout components
├── pages/           # Page components
├── router/          # Route configuration
├── styles/          # Global styles and CSS
└── utils/           # Utility functions and HTTP client
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/prasathmani/react-ts-tailwind-tanstack-query.git
cd react-ts-tailwind-tanstack-query
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```env
VITE_API_BASE_URL=http://localhost/api
```

### Development

Start the development server:
```bash
npm start
```

The app will be available at `http://localhost:3000`

### Build

Build for production:
```bash
npm run build
```

### Preview

Preview the production build:
```bash
npm run preview
```

## 🛠️ Configuration

### Environment Variables

Create a `.env` file in the root directory with the following variables:

| Variable | Description | Example |
|----------|-------------|---------|
| `VITE_API_BASE_URL` | Base URL for API requests | `http://localhost/api` |

### Path Aliases

The project is configured with path aliases for cleaner imports:

```typescript
// Instead of
import { http } from '../../../utils/http';

// You can use
import { http } from '@/utils/http';
```

### HTTP Client

The project includes a pre-configured Axios instance with:
- JWT token injection via interceptors
- Global error handling
- TypeScript support
- Base URL configuration

Example usage:
```typescript
import { http } from '@/utils/http';

// GET request
const response = await http.get('/users');

// POST request
const response = await http.post('/users', { name: 'John' });
```

## 📦 Tech Stack Details

| Technology | Version | Purpose |
|------------|---------|---------|
| React | 19.2.0 | UI library |
| TypeScript | 5.9.3 | Type safety |
| Vite | 7.2.2 | Build tool |
| Tailwind CSS | 4.1.17 | Styling |
| TanStack Query | 5.90.7 | Data fetching |
| Axios | 1.13.2 | HTTP client |
| React Router | 7.9.5 | Routing |

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

**Prasath Mani**

- GitHub: [@prasathmani](https://github.com/prasathmani)

## ⭐ Show your support

Give a ⭐️ if this project helped you!
