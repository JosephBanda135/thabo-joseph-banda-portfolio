# Thabo Joseph Banda | Portfolio

A personal portfolio website for a junior full-stack developer, built with Vue 3 and Vite. It showcases two full-stack case studies and a set of smaller Vue.js exercises.

**Live site:** https://josephbanda135.github.io/thabo-joseph-banda-portfolio/

![Portfolio screenshot](./src/assets/screenshot.png)

## About This Project

This is my first full solo software development life cycle project, built for Module 1A of the Life Choices Academy YouthCode Off-Site programme (Cohort 2). I planned it, designed it, built it, tested it and deployed it myself.

The goal is simple: give recruiters and hiring managers one link that shows what I can build, instead of describing it in an email.

## Sections

1. **Hero:** name, title, tagline and links to my work and GitHub
2. **About:** who I am and the kind of role I am looking for
3. **Skills:** the technologies I work with
4. **Projects:** two full-stack case studies (Faith In Motion and ModernTech HR System), plus six smaller projects
5. **Contact:** email with a copy button, GitHub and LinkedIn

## Tech Stack

- Vue 3 (Composition API, single-file components)
- Vite
- CSS (custom properties, grid and flexbox, no CSS framework)
- Google Fonts: Space Grotesk and Inter
- GitHub Pages with the `gh-pages` package for deployment

## Design

- **Palette:** Slate `#35495E`, Green `#42B883`, Off-white `#F7F9F8`
- **Fonts:** Space Grotesk for headings, Inter for body text
- **Wireframe:** [Figma link goes here]

## Features

- Responsive layout for mobile, tablet and desktop
- Reusable Vue components, one per section
- Project data kept in arrays and rendered with `v-for`
- Copy-to-clipboard button for my email address
- Smooth scrolling from the Hero to the Projects section

## Project Structure

```
src/
├── assets/            hero background image
├── components/
│   ├── HeroSection.vue
│   ├── AboutSection.vue
│   ├── SkillsSection.vue
│   ├── ProjectsSection.vue
│   └── ContactSection.vue
├── App.vue
├── main.js
└── style.css          global styles and colour variables
```

## Run It Locally

You need Node.js installed.

```bash
git clone https://github.com/JosephBanda135/thabo-joseph-banda-portfolio.git
cd thabo-joseph-banda-portfolio
npm install
npm run dev
```

Then open the address shown in the terminal (usually `http://localhost:5173`).

## Deployment

The site is hosted on GitHub Pages. The `base` path in `vite.config.js` matches the repository name exactly, which is required for the site to load correctly.

```bash
npm run deploy
```

This builds the project and publishes the `dist` folder to the `gh-pages` branch.

## Testing

| What I tested                      | Issue found                                              | Fix applied                             | Fixed? |
| ---------------------------------- | -------------------------------------------------------- | --------------------------------------- | ------ |
| Production build (`npm run build`) | None                                                     | N/A                                     | Yes    |
| Mobile, tablet and desktop widths  | None                                                     | N/A                                     | Yes    |
| Second browser                     | None                                                     | N/A                                     | Yes    |
| "More work" links                  | 4 of 6 gave a 404 because the branch names are lowercase | Changed `Week9` to `week9` in the links | Yes    |

## Projects Featured

- [Faith In Motion](https://github.com/JosephBanda135/LCA_C3_Core_Project_Faith_In_Motion): full-stack streetwear store with QR-code gifting
- [ModernTech HR System](https://github.com/JosephBanda135/LCA_C2_Core_Project_ModernTech_HR_System): full-stack HR system with JWT authentication
- [TechVibe](https://github.com/JosephBanda135/LCA-Vue-Node-Integration): Vue 3 and Express product catalogue
- [Vue.js exercises](https://github.com/JosephBanda135/LCA-VueJS-Exercises): five weekly exercises, one per branch

## Author

**Thabo Joseph Banda**, Junior Full-Stack Developer
Life Choices Academy YouthCode Off-Site, Cohort 2

- GitHub: https://github.com/JosephBanda135
- LinkedIn: https://www.linkedin.com/in/thabo-joseph-banda
