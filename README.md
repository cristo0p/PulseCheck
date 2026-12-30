# PulseCheck

An open-source web tool built with **Semantic HTML5** and **Vanilla JavaScript** to measure API latency in milliseconds and monitor HTTP status codes in real time.

## Features:

- **Accessible API Form:** Built with native HTML5 validation (`required`, `type="url"`, numeric range limits) and explicit `<label>` bindings.
- **Latency & Status Table:** Structured data table using `<caption>`, `<thead>`, `<tbody>`, and `scope="col"` for screen reader compatibility.
- **Keyboard-First Accessibility (A11y):** Includes a skip-to-content link, logical heading hierarchy, and descriptive `aria-label` attributes.
- **Clean Engineering Workflow:** Developed using GitHub Flow and Conventional Commits.

## Tech Stack:

- **Structure:** Semantic HTML5 & WAI-ARIA
- **Styling:** CSS3 *(Coming in Week 2)*
- **Logic:** Vanilla JavaScript (`fetch()`, `performance.now()`, `AbortController`) *(Coming in Week 2)*
- **Version Control:** Git & GitHub Flow

## Getting Started:

1. Clone this repository to your local machine:

```bash
git clone git@github.com:<your-username>/pulsecheck.git
```

2. Navigate into the project folder:

```bash
cd pulsecheck
```

3. Open `index.html` directly in your browser or run it with a local development server (such as VS Code **Live Server**).

## Roadmap:

- [x] Project architecture, `.gitignore`, and GitHub Flow setup
- [x] Semantic HTML5 layout and technical SEO metadata
- [x] Accessible API input form with native HTML5 validation
- [x] Accessible latency results table
- [x] A11y audit (skip link, heading hierarchy, `aria-label`)
- [ ] Modern CSS styling (Flexbox / Grid)
- [ ] Asynchronous latency measurement with `fetch()`, `performance.now()`, and `AbortController`

## License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).
