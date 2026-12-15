# Kloof & Clay Gardens — code-first concept

This is the same fictional landscaping business used in the Day 3 Framer exercise. It is a static HTML/CSS implementation with no build step, JavaScript, database, or paid dependency. The prominent concept label and footer prevent the demo from being mistaken for a real client project.

## Files

- `index.html`: the content and semantic structure.
- `styles.css`: colours, spacing, typography, desktop and phone layouts.
- `assets/cape-town-garden.jpg`: AI-generated illustrative hero image. It does not depict a completed client project.

## Try it locally

Open `index.html` in a browser, or from this folder run `python3 -m http.server 8000` and visit `http://localhost:8000`.

The page has a single working action: **Explore our services** scrolls to the services cards. There is intentionally no fake contact form, phone number, testimonial, or project claim.

## Deploy

For a durable Git-based workflow, create a GitHub repository and connect it to Cloudflare Pages. Use `main` as the production branch. There is no framework preset or actual build step; if Cloudflare requires a build command, use `exit 0`. Set the build output directory to the repository root containing `index.html` (`.`). Cloudflare's current static HTML guide gives the exact dashboard options. A project then receives a `pages.dev` address. Do not add a custom domain for this exercise.

Alternatively, Cloudflare Pages Direct Upload accepts this folder or a zip of its contents, but a Direct Upload project cannot later switch to Git integration. Create a new project if you decide to change workflows.

## What this exercise teaches

Framer stores editable layout in its hosted project. Here the files are yours and can be hosted wherever static files are served. The tradeoff is that you write and maintain the markup, CSS, deployment and any future form service yourself.
