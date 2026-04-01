# aws-cost-diff Landing Page

Landing page for [aws-cost-diff](https://github.com/neha/aws-cost-diff) — a CLI tool that estimates AWS cost impact from Terraform plans before merge or deploy.

## Structure

```
├── landingPage.html   # Main HTML page
├── styles.css         # Production CSS (external stylesheet)
├── .gitignore
└── README.md
```

## Development

Open `landingPage.html` in a browser. No build step required.

For live reload during development:

```bash
npx serve .
```

## Features

- Dark/light theme toggle with `localStorage` persistence
- Scroll-triggered fade-in animations via `IntersectionObserver`
- Responsive layout (mobile-first breakpoints at 380px, 640px, 900px)
- `prefers-reduced-motion` support
- Print stylesheet
- Accessible focus indicators on all interactive elements

## License

MIT
