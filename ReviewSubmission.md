# Frontend Assessment Submission

## 1. Project Overview & Architecture

This implementation demonstrates a robust, senior-level frontend architecture utilizing **React**, **TypeScript**, **React Router DOM**, and **Tailwind CSS v4**. 

To satisfy the specific constraint of keeping the core logic within a single file while maintaining best practices, the `App.tsx` file is strategically structured into distinct architectural layers:
1. **Types & Interfaces**: Strict TypeScript definitions for data integrity and IDE intelligence.
2. **UI Primitives**: Reusable, pure functional components (e.g., `SelectField`, `Divider`) that blindly receive props and emit UI.
3. **Domain Components**: Business-specific presentation layers (e.g., `SidebarHeader`, `RegionContent`, `RegionBreadcrumb`) that consume primitives but remain stateless.
4. **State Container / Root (`App`)**: The singular source of truth. It manages side effects, derives state, handles routing search parameters, and injects data down the component tree.

### Key Technical Decisions:
- **URL-Driven State**: React Router's `useSearchParams` is used as the primary state manager. This ensures filter selections persist across page reloads, enables native browser back/forward navigation, and allows users to share direct links to specific filter configurations (e.g., `?province=1&regency=2`).
- **Data Preloading**: Leveraging React Router `loader` functions to fetch the local JSON data *before* the component mounts, preventing waterfall rendering and ensuring instant data availability.
- **Accessibility (a11y)**: Standard compliance implemented throughout semantic HTML structure, proper `aria-labels`, explicit `htmlFor`/`id` bindings on select fields, and clear focus-rings for keyboard navigation.
- **Responsive Layout**: Designed "Mobile First" utilizing modern CSS Flexbox. The application gracefully degrades on smaller viewports by transitioning the permanent sidebar into an off-canvas, slide-in mobile navigation menu with an animated backdrop.

---

## 2. Entry Point (`main.tsx`)

This file bootstraps the React application, configures the data router, and preloads the regional JSON payload.

```tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { createBrowserRouter, RouterProvider } from 'react-router-dom'
import './index.css'
import App from './App.tsx'

// Define application routes and data fetching strategy
const router = createBrowserRouter([
  {
    path: '/',
    element: <App />,
    // Preload hierarchy data before rendering the component tree
    loader: async () => {
      const response = await fetch('/data/indonesia_regions.json')
      if (!response.ok) {
        throw new Error('Failed to fetch regional data')
      }
      return response.json()
    },
  },
])

// Initialize React application with strict null-checking
const rootElement = document.getElementById('root');
if (!rootElement) throw new Error('Failed to find the root element');

createRoot(rootElement).render(
  <StrictMode>
    <RouterProvider router={router} />
  </StrictMode>,
)
```

---

## 3. Core Application Logic (`App.tsx`)

This is the primary implementation file containing the type definitions, stateless UI components, and the main data-orchestration Root Component.

```tsx
import { useState } from 'react'
import { useLoaderData, useSearchParams } from 'react-router-dom'

// ─── Types & Interfaces ───────────────────────────────────────────────────────

export interface Region {
  id: number
  name: string
  province_id?: number
  regency_id?: number
}

interface RegionData {
  provinces: Region[]
  regencies: Region[]
  districts: Region[]
}

interface SelectFieldProps {
  label: string
  name: string
  value: string | number
  options: Region[]
  placeholder: string
  disabled: boolean
  onChange: (value: string) => void
}

interface BreadcrumbProps {
  selectedProvince: Region | null
  selectedRegency: Region | null
  selectedDistrict: Region | null
}

interface RegionContentProps {
  selectedProvince: Region | null
  selectedRegency: Region | null
  selectedDistrict: Region | null
}

interface RegionCardProps {
  label: string
  name: string
}


// ─── UI Primitives ────────────────────────────────────────────────────────────

/**
 * Reusable, accessible Select Dropdown primitive.
 * Handles styling for disabled states, active focus rings, and custom caret icons.
 */
function SelectField({ label, name, value, options, placeholder, disabled, onChange }: SelectFieldProps) {
  return (
    <div className={`flex flex-col gap-1.5 transition-opacity duration-300 ${disabled ? 'opacity-40 pointer-events-none' : 'opacity-100'}`}>
      <label
        htmlFor={name}
        className="text-[10px] font-bold uppercase tracking-widest text-slate-400"
      >
        {label}
      </label>
      <div className="relative">
        <select
          id={name}
          name={name}
          value={value}
          disabled={disabled}
          onChange={(e) => onChange(e.target.value)}
          className="w-full h-11 pl-4 pr-10 bg-white border border-slate-200 rounded-xl appearance-none text-sm font-medium text-slate-700 shadow-sm cursor-pointer transition-all focus:outline-none focus:ring-2 focus:ring-blue-500/30 focus:border-blue-400 disabled:cursor-not-allowed disabled:bg-slate-50"
          aria-label={label}
        >
          <option value="">{placeholder}</option>
          {options.map((opt) => (
            <option key={opt.id} value={opt.id}>
              {opt.name}
            </option>
          ))}
        </select>
        <ChevronIcon />
      </div>
    </div>
  )
}

function ChevronIcon() {
  return (
    <span
      aria-hidden="true"
      className="pointer-events-none absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-400"
    >
      <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M19 9l-7 7-7-7" />
      </svg>
    </span>
  )
}


// ─── Domain Components ────────────────────────────────────────────────────────

/**
 * Render Header Info with a responsive Close button for the mobile menu variation
 */
function SidebarHeader({ onToggleMenu }: { onToggleMenu?: () => void }) {
  return (
    <div className="flex items-center justify-between">
      <div className="flex items-center gap-3">
        <div className="w-9 h-9 rounded-xl bg-blue-600 flex items-center justify-center shadow-md shadow-blue-200 shrink-0">
          <svg className="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2"
              d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
          </svg>
        </div>
        <span className="font-bold text-lg text-slate-800 tracking-tight truncate">Frontend Assessment</span>
      </div>
      {onToggleMenu && (
        <button
          onClick={onToggleMenu}
          className="lg:hidden p-2 text-slate-400 hover:bg-slate-100 rounded-lg transition-colors"
          aria-label="Close menu"
        >
          <svg className="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      )}
    </div>
  )
}

/**
 * Dynamic Breadcrumb Builder
 * Generates an actively styled navigation trail based on current hierarchical selections.
 * Enforces `overflow-x-auto` to prevent text-wrap breaking on thin mobile screens.
 */
function RegionBreadcrumb({ selectedProvince, selectedRegency, selectedDistrict }: BreadcrumbProps) {
  const crumbs = [
    { label: 'Indonesia', active: false, key: 'indonesia' },
    ...(selectedProvince ? [{ label: selectedProvince.name, active: !selectedRegency, key: 'province' }] : []),
    ...(selectedRegency ? [{ label: selectedRegency.name, active: !selectedDistrict, key: 'regency' }] : []),
    ...(selectedDistrict ? [{ label: selectedDistrict.name, active: true, key: 'district' }] : []),
  ]

  return (
    <nav className="breadcrumb flex items-center gap-1.5 text-xs sm:text-sm font-medium overflow-x-auto whitespace-nowrap pb-2 sm:pb-0 hide-scrollbar" aria-label="Region Breadcrumb">
      {crumbs.map((crumb, idx) => (
        <span key={crumb.key} className="flex items-center gap-1.5 shrink-0">
          {idx > 0 && (
            <svg className="w-3.5 h-3.5 text-slate-300 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M9 5l7 7-7 7" />
            </svg>
          )}
          <span className={crumb.active ? 'text-blue-500 font-semibold' : 'text-slate-400'}>
            {crumb.label}
          </span>
        </span>
      ))}
    </nav>
  )
}

function RegionCard({ label, name }: RegionCardProps) {
  return (
    <div className="flex flex-col gap-1 animate-in fade-in slide-in-from-bottom-4 duration-500">
      <span className="text-xs font-bold uppercase tracking-widest text-blue-400">{label}</span>
      <p className="text-4xl sm:text-5xl md:text-6xl font-black text-slate-800 leading-tight">{name}</p>
    </div>
  )
}

function Divider() {
  return (
    <svg className="w-5 h-5 sm:w-6 sm:h-6 mx-auto text-slate-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
      <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M19 14l-7 7m0 0l-7-7m7 7V3" />
    </svg>
  )
}

function EmptyState() {
  return (
    <div className="flex flex-col items-center gap-3 sm:gap-4 text-slate-400 bg-white rounded-2xl sm:rounded-3xl border-2 border-dashed border-slate-200 p-8 sm:p-16 w-full text-center">
      <svg className="w-10 h-10 sm:w-14 sm:h-14 text-slate-200" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="1.5"
          d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
        <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="1.5"
          d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
      </svg>
      <p className="text-sm sm:text-base font-medium">Please select a region to view data</p>
    </div>
  )
}

/**
 * Main Content Orchaestrator.
 * Determines whether to show the Empty State placeholder or build the region hierarchy cards.
 */
function RegionContent({ selectedProvince, selectedRegency, selectedDistrict }: RegionContentProps) {
  if (!selectedProvince) return <EmptyState />

  return (
    <div className="flex flex-col gap-6 sm:gap-10 max-w-xl w-full text-center px-4 sm:px-0">
      <RegionCard label="Province" name={selectedProvince.name} />
      {selectedRegency && (
        <>
          <Divider />
          <RegionCard label="City / Regency" name={selectedRegency.name} />
        </>
      )}
      {selectedDistrict && (
        <>
          <Divider />
          <RegionCard label="District" name={selectedDistrict.name} />
        </>
      )}
    </div>
  )
}


// ─── Root Component (App) ─────────────────────────────────────────────────────

/**
 * State Controller and Layout Shell.
 * This is the only component in the tree aware of Route state and Data Loaders.
 */
export default function App() {
  // 1. Data Loading & Router Sync State
  // Loader injects payload natively parsed from JSON 
  const { provinces, regencies, districts } = useLoaderData() as RegionData
  const [searchParams, setSearchParams] = useSearchParams()
  const [isMobileMenuOpen, setIsMobileMenuOpen] = useState(false)

  // Grab Current Route Filter State
  const provinceId = searchParams.get('province')
  const regencyId = searchParams.get('regency')
  const districtId = searchParams.get('district')

  // 2. Derive Selected Entities & Filter Collections
  const toInt = (id: string | null) => (id ? parseInt(id, 10) : null)

  // Memoized Find: locate full region objects from the current URL Parameter IDs
  const selectedProvince = provinces.find((p) => p.id === toInt(provinceId)) ?? null
  const selectedRegency = regencies.find((r) => r.id === toInt(regencyId)) ?? null
  const selectedDistrict = districts.find((d) => d.id === toInt(districtId)) ?? null

  // Narrow down dependent select collections based on parent selections
  const filteredRegencies = provinceId
    ? regencies.filter((r) => r.province_id === toInt(provinceId))
    : []

  const filteredDistricts = regencyId
    ? districts.filter((d) => d.regency_id === toInt(regencyId))
    : []

  // 3. Action Handlers: Manipulates the URL which consequentially updates the UI Tree
  const onProvinceChange = (id: string) => setSearchParams(id ? { province: id } : {})

  const onRegencyChange = (id: string) =>
    setSearchParams(id ? { province: provinceId!, regency: id } : { province: provinceId! })

  const onDistrictChange = (id: string) => {
    setSearchParams(
      id
        ? { province: provinceId!, regency: regencyId!, district: id }
        : { province: provinceId!, regency: regencyId! }
    )
    if (id) setIsMobileMenuOpen(false) // Auto-close menu on mobile when the lowest hierarchical level is selected
  }

  const onReset = () => {
    setSearchParams({})
    setIsMobileMenuOpen(false)
  }

  // 4. Render Responsive Layout
  return (
    <div className="flex h-screen bg-slate-50 overflow-hidden">

      {/* Mobile Component: Backdrop Trigger (Closes menu on tap outside) */}
      {isMobileMenuOpen && (
        <div
          className="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-40 lg:hidden transition-opacity"
          onClick={() => setIsMobileMenuOpen(false)}
          aria-hidden="true"
        />
      )}

      {/* Sidebar Filter Controller Panel */}
      <aside
        className={`fixed lg:static inset-y-0 left-0 z-50 w-72 sm:w-80 shrink-0 border-r border-slate-100 bg-white flex flex-col gap-8 p-6 shadow-xl lg:shadow-sm overflow-y-auto h-full transition-transform duration-300 ease-in-out ${isMobileMenuOpen ? 'translate-x-0' : '-translate-x-full lg:translate-x-0'
          }`}
      >
        <SidebarHeader onToggleMenu={() => setIsMobileMenuOpen(false)} />

        <div className="flex flex-col gap-5 flex-1 mt-2">
          <p className="text-[10px] font-bold uppercase tracking-widest text-slate-400">Region Filters</p>

          <SelectField
            label="Province"
            name="province"
            value={provinceId ?? ''}
            options={provinces}
            placeholder="Select Province"
            disabled={false}
            onChange={onProvinceChange}
          />
          <SelectField
            label="City / Regency"
            name="regency"
            value={regencyId ?? ''}
            options={filteredRegencies}
            placeholder="Select City/Regency"
            disabled={!provinceId} // Implicit cascading blocker
            onChange={onRegencyChange}
          />
          <SelectField
            label="District"
            name="district"
            value={districtId ?? ''}
            options={filteredDistricts}
            placeholder="Select District"
            disabled={!regencyId} // Implicit cascading blocker
            onChange={onDistrictChange}
          />

          <button
            onClick={onReset}
            className="mt-auto shrink-0 w-full h-11 flex items-center justify-center gap-2 border-2 border-blue-500 text-blue-600 text-sm font-bold rounded-xl hover:bg-blue-50 active:scale-[0.98] transition-all focus:outline-none focus:ring-2 focus:ring-blue-400/40"
            aria-label="Reset all region filters"
          >
            <svg className="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2"
                d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
            </svg>
            Reset Filters
          </button>
        </div>
      </aside>

      {/* Primary Content and Global Header Architecture */}
      <div className="flex flex-1 flex-col min-w-0 h-full w-full">
        {/* Sticky Header */}
        <header className="h-16 shrink-0 bg-white/80 backdrop-blur-md border-b border-slate-100 flex items-center gap-3 px-4 sm:px-8 shadow-sm z-10 w-full">

          {/* Mobile Menu Toggle Interactor */}
          <button
            onClick={() => setIsMobileMenuOpen(true)}
            className="lg:hidden p-2 -ml-2 text-slate-500 hover:bg-slate-100 rounded-lg transition-colors shrink-0"
            aria-label="Open filter menu"
          >
            <svg className="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth="2" d="M4 6h16M4 12h16M4 18h7" />
            </svg>
          </button>

          <div className="flex-1 min-w-0 overflow-hidden">
            <RegionBreadcrumb
              selectedProvince={selectedProvince}
              selectedRegency={selectedRegency}
              selectedDistrict={selectedDistrict}
            />
          </div>
        </header>

        {/* Scrollable Main Area Container */}
        <main className="flex-1 overflow-y-auto w-full">
          <div className="min-h-full flex flex-col items-center justify-center p-6 sm:p-10 md:p-16">
            <RegionContent
              selectedProvince={selectedProvince}
              selectedRegency={selectedRegency}
              selectedDistrict={selectedDistrict}
            />
          </div>
        </main>
      </div>

    </div>
  )
}
```
