# Company Creation — React + TypeScript (UI only)

A faithful, frontend-only recreation of the **Company Creation** screen
(originally a WPF page) as a modern, desktop-style React + TypeScript
application.

> **Scope:** UI only. No validations, no business rules, no API calls, no
> database, no authentication, no backend logic, and no mock services.

## Tech stack

- React 18 + TypeScript
- Vite (dev server + build)
- Plain modular CSS (one stylesheet per component) with CSS design tokens
- Inline SVG icons (no binary assets required)

## Getting started

```bash
npm install
npm run dev      # start the dev server (http://localhost:3000)
npm run build    # type-check + production build to /dist
npm run preview  # preview the production build
```

## Screen overview

A single screen laid out as a desktop business application:

- **Top bar** — round back button + page title ("Create Company").
- **Main details** — GSTIN, Company Name\*, Address (multi-line), Pin Code,
  Country\* (dropdown), State\* (dropdown), City, Financial Year\*.
- **More Details** — collapsible section: Print Name, Short Name, CIN, IT PAN,
  Books FY, Email, Mobile, MSME Type (dropdown), MSME No.
- **Footer** — divider + primary **Create Company** button.

`*` indicates fields shown with a red required asterisk in the original screen
(purely visual here — no validation is performed).

## Project structure

```
company-creation-react/
├─ index.html
├─ package.json
├─ tsconfig.json
├─ tsconfig.node.json
├─ vite.config.ts
└─ src/
   ├─ main.tsx                  # app entry
   ├─ App.tsx                   # app shell (renders the single screen)
   ├─ vite-env.d.ts
   ├─ data/
   │  └─ options.ts             # static dropdown data (countries, states, MSME)
   ├─ styles/
   │  ├─ theme.css              # design tokens (colors, fonts, radius, shadows)
   │  └─ global.css             # resets + app shell layout
   ├─ components/               # clean, reusable UI building blocks
   │  ├─ TopBar.tsx / .css
   │  ├─ FormGrid.tsx / .css
   │  ├─ FieldLabel.tsx
   │  ├─ TextField.tsx
   │  ├─ TextAreaField.tsx
   │  ├─ field.css              # shared field + input styling
   │  ├─ Dropdown.tsx / .css
   │  ├─ ExpanderSection.tsx / .css
   │  ├─ PrimaryButton.tsx / .css
   │  └─ icons.tsx              # inline SVG icons
   └─ pages/
      └─ CreateCompany.tsx / .css   # the screen assembled from components
```

## Importing into Emergent

This is a standard Vite React + TypeScript project. Push the
`company-creation-react/` folder to a GitHub repository and import it; Emergent
will detect the Vite/React setup and use the scripts above.
