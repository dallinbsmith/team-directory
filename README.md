# Team Directory

A full-stack employee management application built with React and Express.

## Features

- **Employee List** - View all employees with search, department filtering, and status filtering
- **Create/Edit/Delete** - Full CRUD operations for employee records
- **Avatar Upload** - Drag-and-drop image upload support
- **Department Grouping** - Organize employees by department
- **Grid/List Views** - Toggle between view modes
- **Sorting & Pagination** - Sort by name, email, department, start date, or status
- **Filter Chips** - Visual indicators for active filters
- **Responsive Design** - Works on mobile, tablet, and desktop

## Tech Stack

**Frontend:**
- React 19 + TypeScript
- React Router 7
- TanStack React Query
- Tailwind CSS
- Zod validation
- Vite

**Backend:**
- Node.js + Express
- File-based JSON storage
- Multer for file uploads

**Testing:**
- Vitest
- React Testing Library

## Getting Started

### Prerequisites

- Node.js 18+
- npm

### Installation

```bash
npm install
```

### Development

Start both the frontend and backend:

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:3001

### Running Tests

```bash
npm test
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /employees | List employees (supports filtering, sorting, pagination) |
| GET | /employees/:id | Get single employee |
| POST | /employees | Create employee |
| PUT | /employees/:id | Update employee |
| DELETE | /employees/:id | Delete employee |
| GET | /departments | List all departments |
| POST | /upload | Upload avatar image |

### Query Parameters for GET /employees

- `search` - Filter by name or email
- `department` - Filter by department
- `status` - Filter by active/inactive
- `sort` - Sort field (firstName, lastName, email, department, dateStarted, status)
- `order` - Sort order (asc, desc)
- `page` - Page number
- `limit` - Items per page (6, 9, 12, 24)

## Project Structure

```
src/
├── features/
│   └── employees/        # Employee-related components and logic
│       ├── components/   # UI components
│       ├── hooks/        # Custom hooks
│       └── pages/        # Route pages
├── shared/
│   ├── api/              # API client
│   ├── components/       # Reusable components
│   ├── hooks/            # Shared hooks
│   ├── types/            # TypeScript types
│   └── utils/            # Utility functions
server/
├── index.ts              # Express server
├── data.json             # Employee data storage
└── uploads/              # Avatar uploads directory
```
