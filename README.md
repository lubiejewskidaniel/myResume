# MyResume — Interactive Personal CV

**Early web development project · Bilingual interface · Vanilla JavaScript**

An earlier iteration of my personal website, built without a frontend framework to practise responsive layout, localisation and interactive browser features.

[Visit my current professional portfolio](https://www.daniellubiejewski.com/)

> This repository preserves the original CV implementation. The link above leads to my newer portfolio, not a live demonstration of this historical version.

## Engineering highlights

| Feature | Implementation |
| --- | --- |
| Bilingual content | English and Polish JSON resources |
| Language selection | JavaScript DOM updates and localStorage preference |
| Knowledge quiz | Browser-based questions and feedback |
| CV access | Link to a downloadable PDF |
| Responsive layout | Custom CSS and media queries |

## Architecture

The application is served as static files. Language and quiz resources are fetched by JavaScript; no application backend is required.

![Architecture of the original MyResume website](architecture.svg)

## Source organisation

| Path | Responsibility |
| --- | --- |
| [index.html](index.html) | Page structure |
| [styles/](styles/) | Responsive styles and quiz presentation |
| [js/language.js](js/language.js) | Language selection and translation loading |
| [js/quiz.js](js/quiz.js) | Quiz behaviour |
| [lang/](lang/) | Localised content |
| [img/](img/) and [files/](files/) | Media and downloadable assets |

## Local development

```bash
git clone https://github.com/lubiejewskidaniel/myResume.git
cd myResume
python -m http.server 8000
```

Open `http://localhost:8000/`. Serve from the repository root because the application uses root-relative asset and translation paths.

## Status and limitations

This is a historical portfolio artefact, not the current production website. Its CV content and assets may be outdated. Before republishing, review personal information, analytics/consent, accessibility and content accuracy. No new runtime or accessibility test results are claimed.

**Daniel Lubiejewski** · [GitHub](https://github.com/lubiejewskidaniel) · [Current portfolio](https://www.daniellubiejewski.com/)
