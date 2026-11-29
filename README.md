# Enderle Cattle Company

> This project is to showcase the enderle cattle co - products, cattle, awards and  employees<br/>
> [Live - Enderle Cattle Company](https://enderle-cattle-co.ryan-brock.com/)

<!-- ![preview](/screenshots/main.png) -->

---

## Table of Contents

- [What's My Purpose?](#whats-my-purpose)
- [How to Use](#how-to-use)
- [Technologies](#technologies)
- [Getting Started (Local Setup)](#getting-started-local-setup)
  - [Run Locally](#run-locally)
  - [Test](#test)
  - [GitHub Actions](#github-actions)
  - [Build](#build)
  - [Deploy](#deploy)
- [How to Contribute](#how-to-contribute)

---

## What's My Purpose?

This is a client side single-page Angular frontend created to showcase enderle cattle co, specifically their products, cattle, awards and  employees. <br/>

My niece (and family) win awards for showing cattle and I wanted a way for her to keep track and show everybody all of her (and family) accomplishments 

---

## How to Use

TODO

Screenshots:
<!-- ![preview](/screenshots/main.png) -->

---

## Technologies

- Framework: `Angular 22`
- Language: `TypeScript 6`
- Styles: `Tailwind CSS 4`
- Testing: `Karma 6`
- Runtime: `Node 24`
- Deployment: `GitHub Pages`

---

## Getting Started (Local Setup)

- Install [Node](https://nodejs.org/en) 24 (the version CI uses)
- Clone the [repo](https://github.com/rbrock44/enderle-cattle-company)

### Run Locally

```
npm install
npm start
```

Opens at `http://localhost:4200`.

### Test

```
npm test
```

Unit tests run with Karma. CI does not run them yet.

### GitHub Actions

- `deploy.yml`
    - Trigger: push to `master`
    - Steps: installs dependencies, builds with `npm run deploy`, adds the `CNAME`, publishes `dist/enderle-cattle-company/browser` to GitHub Pages

### Build

```
npm run build
```

Output goes to `dist/enderle-cattle-company/`.

### Deploy

Pushing to `master` deploys through GitHub Actions. `npm run prod` builds and publishes from your machine with `gh-pages`, but CI is the normal path.

---

## How to Contribute

Found a typo or a small, obvious fix? Open a PR directly.
Want to change behavior or add something bigger? Open an issue first so we can talk it through before you put in the work.
