# Q-turtle

**A quantum computing blog exploring what quantum computers can actually do — and what's just hype.**

Q-turtle cuts through the noise with real experiments, critical paper reviews, and honest benchmarks. Every claim gets tested. Every result is reproducible.

**Live site:** [https://denny-hwang.github.io/Q-turtle/](https://denny-hwang.github.io/Q-turtle/)

## Tech Stack

- **Static site generator:** [Hugo](https://gohugo.io/) (extended)
- **Theme:** [Blowfish](https://blowfish.page/) (via Hugo Modules)
- **Math rendering:** KaTeX
- **Diagrams:** Mermaid
- **Search:** [Pagefind](https://pagefind.app/)
- **Hosting:** GitHub Pages
- **CI/CD:** GitHub Actions

## Local Development

### Prerequisites

- [Hugo extended](https://gohugo.io/installation/) (v0.141.0+)
- [Go](https://go.dev/dl/) (for Hugo Modules)
- [Node.js](https://nodejs.org/) (v20+)

### Getting Started

```bash
# Clone the repository
git clone https://github.com/Denny-Hwang/Q-turtle.git
cd Q-turtle

# Install Node dependencies (for Pagefind)
npm install

# Start the dev server
hugo server -D
```

### Building for Production

```bash
# Build the site
hugo --gc --minify

# Generate search index
npx pagefind --site public
```

### Creating Content

```bash
# New theory post
hugo new --kind theory posts/my-concept/index.md

# New experiment
hugo new --kind lab posts/my-experiment/index.md

# New paper review
hugo new --kind paper-review posts/my-paper-review/index.md

# New benchmark
hugo new --kind benchmark posts/my-benchmark/index.md
```

## Companion Repository

Experiment code, notebooks, and raw data live in [**Q-turtle-lab**](https://github.com/Denny-Hwang/Q-turtle-lab).

## License

Content is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
Code examples are licensed under the [MIT License](https://opensource.org/licenses/MIT).
