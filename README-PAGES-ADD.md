# GitHub Pages Deployment

No workflow publishes this project. Build it with `npm run build`, then publish the `dist/` directory yourself.

## Local Development

To run the application locally:

```bash
# Install dependencies
npm install --force

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Notes

- The `.nojekyll` file prevents GitHub Pages from processing the site with Jekyll
- The production build outputs to the `./dist` directory by default
