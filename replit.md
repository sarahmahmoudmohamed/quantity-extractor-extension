# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── quantity-extractor/ # React frontend (RTL Arabic)
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (single workspace package)
│   └── src/                # Individual .ts scripts
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package
```

## Application: Quantity Extractor (مستخلصات الكميات)

A full-stack Arabic RTL application for extracting quantities from Excel and PDF files.

### Features
- Upload Excel (.xlsx, .xls) and PDF files
- Automatic quantity extraction from uploaded files
- View extraction results with all quantity items (code, description, unit, quantity, unit price, total)
- Export to Excel (Arabic formatted with summary sheet)
- Dashboard with statistics and recent activity
- Reports & analytics page

### Key Routes
- `GET /` - Dashboard
- `/files` - File management (upload/delete)
- `/extractions` - List of all extractions
- `/extractions/:id` - Extraction detail with quantity table
- `/reports` - Summary reports

### API Endpoints
- `GET /api/healthz` - Health check
- `POST /api/files/upload` - Upload file (multipart: `file` + `fileType`)
- `GET /api/files` - List uploaded files
- `DELETE /api/files/:id` - Delete file
- `POST /api/extractions` - Extract quantities from file
- `GET /api/extractions` - List extractions
- `GET /api/extractions/:id` - Get extraction with items
- `GET /api/extractions/:id/export` - Download Excel export
- `GET /api/reports/summary` - Summary statistics

### DB Schema
- `uploaded_files` - Uploaded file records
- `extractions` - Extraction operations
- `quantity_items` - Individual extracted quantity rows

### Server-side Libraries
- `multer` - File upload handling
- `xlsx` - Excel read/write
- `pdf-parse` - PDF text extraction

### Frontend Libraries
- `framer-motion` - Animations
- `recharts` - Charts
- `react-dropzone` - Drag & drop upload
- `@tanstack/react-table` - Data tables
- `date-fns` - Date formatting
