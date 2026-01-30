# Responsible Products Calculator - Design Document

## Overview

The **Responsible Products Calculator** is a web-based decision-support tool that helps building professionals evaluate whether building products meet standards defined by the **Green Star Responsible Products Framework**. It calculates tier achievements, tracks costs across building components, and scores projects using a credit-based system.

---

## 1. Project Purpose

### Goals
- Enable users to assess whether products achieve "Good Practice" or "Best Practice" tiers
- Track product costs across four major building component categories
- Calculate scores and credit achievements based on Green Star Framework benchmarks
- Provide Excel import/export for integration with building design workflows

### Target Users
- Building professionals
- Sustainability consultants
- Green Star assessors
- Architects and construction managers

---

## 2. Architecture

### Technology Stack

| Technology | Purpose | Version | Delivery |
|-----------|---------|---------|----------|
| React | UI framework | 18.2.0 | CDN |
| React-DOM | DOM rendering | 18.2.0 | CDN |
| Babel | JSX transformation | 7.23.5 | Standalone/CDN |
| Tailwind CSS | Styling | Latest | CDN |
| XLSX (SheetJS) | Excel import/export | 0.18.5 | CDN |

### Current Structure
```
Responsible-products-calculator/
├── index.html          # Single-file React SPA (all code embedded)
└── DESIGN_DOC.md       # This document
```

### External Data Sources (Local CSVs)
- `initiative_list.csv` - List of recognized sustainability initiatives
- `RPV_combinations_data.csv` - Lookup table mapping initiative combinations to tiers

**Note:** These files must be served via a web server (e.g., `npx serve .` or `python -m http.server`). Opening `index.html` directly as a file will fail due to browser CORS restrictions.

### Architecture Pattern
- **Single-Page Application (SPA)** with client-side rendering
- **No build process required** - runs directly in browser
- **No backend** - all processing happens client-side
- **Ephemeral state** - data persists only via Excel export/import

---

## 3. Data Models

### Category Configuration
Each of the 4 building categories has specific benchmark thresholds:

```javascript
const CATEGORY_CONFIG = {
  structure: {
    name: "Responsible Structure",
    creditAchievement: { threshold: 30, points: 2 },      // ≥30% good practice
    exceptionalA: { threshold: 10, points: 2 },           // ≥10% best practice
    exceptionalB: { threshold: 60, points: 2 },           // ≥60% good practice
    leadershipChallenge: { points: 1 }                    // Both EP A & B achieved
  },
  envelope: {
    name: "Responsible Envelope",
    creditAchievement: { threshold: 30, points: 2 },
    exceptionalA: { threshold: 10, points: 2 },
    exceptionalB: { threshold: 60, points: 2 },
    leadershipChallenge: { points: 1 }
  },
  systems: {
    name: "Responsible Systems",
    creditAchievement: { threshold: 40, points: 1 },
    exceptionalA: { threshold: 10, points: 1 },
    exceptionalB: { threshold: 60, points: 1 },
    leadershipChallenge: { points: 1 }
  },
  finishes: {
    name: "Responsible Finishes",
    creditAchievement: { threshold: 50, points: 3 },
    exceptionalA: { threshold: 10, points: 2 },
    exceptionalB: { threshold: 80, points: 2 },
    leadershipChallenge: { points: 1 }
  }
}
```

### Product Data Structure
```javascript
{
  id: string,                    // Unique identifier (UUID or incrementing)
  manufacturer: string,          // Product manufacturer name
  productName: string,           // Product name/model
  cost: number,                  // Product cost in dollars
  initiative1: string | null,    // First selected initiative
  initiative2: string | null,    // Second selected initiative (optional)
  tier: string                   // Calculated: "Best practice" | "Good practice" | "Tier not met" | "Not recognised"
}
```

### Category State Structure
```javascript
{
  products: Product[],           // Array of products in this category
  totalCost: number,             // Total component cost for category
  includesLabor: boolean         // Whether costs include labor
}
```

---

## 4. Core Features

### 4.1 Product Management
- Add/remove products per category
- Edit product details (manufacturer, name, cost)
- Select 1 or 2 sustainability initiatives per product
- Auto-calculate tier based on selected initiatives

### 4.2 Tier Lookup Algorithm
```
INPUT: initiative1, initiative2, categoryColumn
OUTPUT: tier string

1. If only initiative1 selected:
   → Return lookup[initiative1][categoryColumn]

2. If both initiatives selected:
   a. Try lookup["initiative1 + initiative2"][categoryColumn]
   b. If not found: try lookup["initiative2 + initiative1"][categoryColumn]
   c. If not found: return "Not recognised"

3. If initiative not in database:
   → Return "Not recognised"
```

### 4.3 Scoring System

#### Credit Achievement (Base Credit)
- Good practice products ≥ category threshold percentage
- Awards 1-3 points depending on category

#### Exceptional Performance A
- Best practice products ≥ 10% of total cost
- Awards 1-2 points depending on category

#### Exceptional Performance B
- Good practice products ≥ higher threshold (60-80%)
- Awards 1-2 points depending on category

#### Leadership Challenge
- Both Exceptional A AND B achieved
- Awards 1 bonus point

### 4.4 Excel Import/Export
- Export all category data to formatted Excel workbook
- Import Excel files to restore previous calculations
- Supports multiple sheet naming conventions for compatibility

---

## 5. Data Flow

```
┌─────────────────┐
│  GitHub CSVs    │
│  (initiatives,  │
│   combinations) │
└────────┬────────┘
         │ fetch on load
         ▼
┌─────────────────┐
│  Parse CSV to   │
│  Global Objects │
│  INITIATIVES[]  │
│  COMBINATIONS{} │
└────────┬────────┘
         │
         ▼
┌─────────────────┐     ┌─────────────────┐
│  User selects   │────▶│  lookupTier()   │
│  initiatives    │     │  searches data  │
└─────────────────┘     └────────┬────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  Display tier   │
                        │  in ProductRow  │
                        └────────┬────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  ResultsPanel   │
                        │  calculates:    │
                        │  - % by tier    │
                        │  - Points       │
                        │  - Credits      │
                        └────────┬────────┘
                                 │
                    ┌────────────┴────────────┐
                    ▼                         ▼
           ┌─────────────┐           ┌─────────────┐
           │  Display    │           │  Export to  │
           │  to user    │           │  Excel      │
           └─────────────┘           └─────────────┘
```

---

## 6. UI Components

### Component Hierarchy
```
App
├── Header (title, subtitle)
├── TabNavigation (4 category tabs)
├── CategoryPanel (active tab content)
│   ├── CostInputs (total cost, labor checkbox)
│   ├── ProductTable
│   │   └── ProductRow (per product)
│   │       ├── ManufacturerInput
│   │       ├── ProductNameInput
│   │       ├── CostInput
│   │       ├── Initiative1Dropdown
│   │       ├── Initiative2Dropdown
│   │       ├── TierDisplay (color-coded badge)
│   │       └── DeleteButton
│   └── AddProductButton
├── ResultsPanel
│   ├── CostSummary
│   ├── PercentageBreakdown
│   ├── CreditAchievements
│   └── TotalPoints
└── ImportExportButtons
```

### Color Coding
| Tier | Background | Text |
|------|------------|------|
| Best Practice | Green (`bg-green-100`) | Green (`text-green-800`) |
| Good Practice | Blue (`bg-blue-100`) | Blue (`text-blue-800`) |
| Tier not met | Yellow (`bg-yellow-100`) | Yellow (`text-yellow-800`) |
| Not recognised | Red (`bg-red-100`) | Red (`text-red-800`) |

---

## 7. State Management

### React Hooks Used
```javascript
const [activeTab, setActiveTab] = useState('structure');
const [dataLoaded, setDataLoaded] = useState(false);
const [loadError, setLoadError] = useState(null);
const [categoryData, setCategoryData] = useState({
  structure: { products: [], totalCost: 0, includesLabor: false },
  envelope: { products: [], totalCost: 0, includesLabor: false },
  systems: { products: [], totalCost: 0, includesLabor: false },
  finishes: { products: [], totalCost: 0, includesLabor: false }
});
```

### State Update Pattern
```javascript
// Update product in category
setCategoryData(prev => ({
  ...prev,
  [category]: {
    ...prev[category],
    products: prev[category].products.map(p =>
      p.id === productId ? { ...p, ...updates } : p
    )
  }
}));
```

---

## 8. Future Considerations / Technical Debt

### Current Limitations
1. **No persistence** - Data lost on page reload without export
2. **Hard-coded benchmarks** - Should be configurable
3. **Single file** - Should be modularized for maintainability
4. **No input validation** - Costs accept any numeric value
5. **No error boundaries** - React errors crash the entire app
6. **No tests** - No unit or integration tests
7. **No build process** - Cannot use modern tooling benefits

### Recommended Improvements

#### Short-term
- [ ] Add localStorage persistence for auto-save
- [ ] Add input validation (positive numbers, required fields)
- [ ] Add loading states for Excel operations
- [ ] Remove placeholder text ("It is really, really cool")

#### Medium-term
- [ ] Migrate to proper React project structure (Vite or Create React App)
- [ ] Split into separate component files
- [ ] Add TypeScript for type safety
- [ ] Add unit tests (Jest + React Testing Library)
- [ ] Make benchmarks configurable via admin UI or config file

#### Long-term
- [ ] Add backend for data persistence
- [ ] Add user authentication
- [ ] Add multi-project support
- [ ] Add PDF report generation
- [ ] Add comparison between project versions
- [ ] Internationalization (i18n)

---

## 9. Development Guidelines

### Running the Application
**Important:** The app must be served via a web server to load local CSV files.

```bash
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:3000` (or `:8000` for Python) in your browser.

### Modifying Initiative Data
1. Edit the local CSV files (`initiative_list.csv` and `RPV_combinations_data.csv`)
2. Files are fetched fresh on each page load
3. Refresh the browser to see changes

### Adding a New Category
1. Add category config to `CATEGORY_CONFIG` object
2. Add initial state in `categoryData` useState
3. Add tab button in `TabNavigation` component
4. Add sheet mapping in Excel import/export functions

### Testing Tier Lookups
```javascript
// In browser console:
console.log(lookupTier('Initiative Name', null, 'column_name'));
console.log(lookupTier('Init A', 'Init B', 'column_name'));
```

---

## 10. CSV Data Format

### initiative_list.csv
```csv
Initiative Name
EPD - Product Specific
EPD - Industry Average
Health Product Declaration
...
```

### RPV_combinations_data.csv
```csv
Initiative,structure,envelope,systems,finishes
EPD - Product Specific,Good practice,Good practice,Good practice,Good practice
EPD - Product Specific + Declare Label,Best practice,Best practice,Best practice,Best practice
...
```

**Note:** Combination lookups check both "A + B" and "B + A" orderings.

---

## 11. Points Summary by Category

| Category | Credit Achievement | Exceptional A | Exceptional B | Leadership | Max Total |
|----------|-------------------|---------------|---------------|------------|-----------|
| Structure | 2 pts (≥30%) | 2 pts (≥10%) | 2 pts (≥60%) | 1 pt | **7** |
| Envelope | 2 pts (≥30%) | 2 pts (≥10%) | 2 pts (≥60%) | 1 pt | **7** |
| Systems | 1 pt (≥40%) | 1 pt (≥10%) | 1 pt (≥60%) | 1 pt | **4** |
| Finishes | 3 pts (≥50%) | 2 pts (≥10%) | 2 pts (≥80%) | 1 pt | **8** |
| **Total** | | | | | **26** |

---

## Appendix: Key Code Locations

| Feature | Location in index.html |
|---------|----------------------|
| Data URLs | Lines ~15-20 |
| Category config | Lines ~25-70 |
| CSV parsing | Lines ~75-120 |
| Tier lookup function | Lines ~125-160 |
| ProductRow component | Lines ~200-350 |
| ResultsPanel component | Lines ~400-550 |
| Excel export | Lines ~600-700 |
| Excel import | Lines ~700-800 |
| Main App component | Lines ~800-866 |

---

*Document created: January 2026*
*Version: 1.0*
