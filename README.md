# LLM Collusion Simulation Visualization

This repository hosts large interactive visualizations for the blog.

## Setup

1. Add your 67MB HTML file here as `index.html`
2. Push to GitHub:
```bash
git add index.html
git commit -m "Add visualization"
gh repo create llm-collusion-viz --public --source=. --push
```

3. Enable GitHub Pages:
   - Go to Settings → Pages
   - Source: Deploy from branch
   - Branch: main, / (root)

4. Your URL will be:
   `https://[your-username].github.io/llm-collusion-viz/`

5. Embed in blog post:
```jsx
<iframe 
  src="https://[your-username].github.io/llm-collusion-viz/"
  width="100%" 
  height="800"
  loading="lazy"
  title="LLM Collusion Simulation"
/>
```