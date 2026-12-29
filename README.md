# CVCraft – Smart ATS Resume Builder

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser, or serve the folder with VS Code Live Server for best results.
3. Register a demo profile, create a resume, save it, then explore ATS analysis and job matching.

## Features
- Responsive multi-page SaaS-style UI
- Resume editor with live preview and localStorage persistence
- Seven template choices and design customisation controls
- Local demo writing assistant, ATS heuristic and keyword matching
- PDF export through browser Print → Save as PDF
- DOCX export using the docx browser library loaded from a CDN

## Important implementation notes
- AI writing actions are deterministic frontend demonstrations, not live generative AI. Connect an AI provider through a secure backend endpoint; never put API secrets in browser JavaScript.
- ATS score and job match score are educational heuristics, not employer ATS predictions.
- Demo login is not authentication. Credentials are not securely verified or stored; only the demo profile name/email are saved locally.
- PDF export uses the browser print dialog. For best output, select Save as PDF and enable background graphics if desired.
- DOCX export depends on the docx library CDN. The project itself contains no backend and does not bundle third-party libraries.
- PDF/DOCX text extraction depends on PDF.js and Mammoth CDN libraries. Scanned PDFs require OCR, not included here.
- Contact form prepares an email using the visitor's default mail app; change the demo address in `about.html` before production.

## Project structure
- HTML pages: `index.html`, `login.html`, `register.html`, `dashboard.html`, `resume-builder.html`, `ats-analyzer.html`, `job-matcher.html`, `templates.html`, `about.html`
- CSS: `css/style.css`, `css/responsive.css`
- JavaScript: `js/main.js`, `js/resume-builder.js`, `js/ats-analyzer.js`, `js/job-matcher.js`
- Assets folders: `assets/images`, `assets/icons`, `assets/fonts`
