# Alalfy CV (React)

> [!NOTE]
> This is an older project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

My one-page resume, built with React and laid out to be printed or saved as a PDF from the browser. It covers the professional summary, work experience, technical skills, education and personal information.

## Tech stack
- React 18 with TypeScript, built with Vite 5
- Tailwind CSS 3 with shadcn/ui components
- lucide-react icons

## Features
- Single resume page with a header of contact links and sections for summary, experience, skills and education
- Each role shown as a card with its company, dates and main results
- Print stylesheet (`@media print` in `src/index.css`) that sets font sizes, hides screen-only elements and keeps sections and cards from breaking across pages
- Responsive layout for screen viewing

## Getting started
```sh
npm install
npm run dev
```
To get a PDF, open the page and use the browser's print dialog.
