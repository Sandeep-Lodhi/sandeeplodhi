# Portfolio Website

The source code of my portfolio site.

**Live site:** https://sandeeplodhi-portfolio.netlify.app/

## Tech stack

Gatsby 5, React, styled-components. Content is written in Markdown. Hosted on Netlify.

## Project structure

```
content/
  hero/ about/ contact/   Text of the main sections
  jobs/                   Work experience
  featured/               Featured projects
  projects/               Other projects
  posts/                  Blog posts
src/
  components/             Layout, navigation and page sections
  pages/                  Home, archive, blog and 404 pages
  config.js               Site settings and social links
```

To change the text of the site, edit the Markdown files in `content/`.

## Run it locally

You need Node.js 20 (see `.nvmrc`).

```
npm install
npm start
```

The site opens on http://localhost:8000. `npm run build` creates the production build and `npm run serve` previews it.
