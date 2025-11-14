# Agent Guidelines for Sailor Moon Volume Monitor

## Project Overview

Single-file HTML/CSS/JavaScript web application for audio volume monitoring. No build system or dependencies.

## Running the Project

- Open index.html directly in a web browser
- Requires microphone permissions to function
- No build, lint, or test commands (pure HTML/CSS/JS)

## GitHub Pages Deployment

- **Live URL**: <https://dyllan-to-you.github.io/sailor-moon-volume-monitor/>
- **Main file**: index.html (required naming convention for GitHub Pages)
- **Deployment**: Automatically served from the main branch
- **No build step required**: Direct deployment of the HTML file

### Enabling GitHub Pages (One-time setup)

1. Go to repository Settings > Pages
2. Under "Source", select "Deploy from a branch"
3. Select the main branch and / (root) folder
4. Click Save
5. The site will be live at the URL above within a few minutes

## Code Style Guidelines

### Structure

- Self-contained single HTML file with inline <style> and <script> tags
- Keep all code in index.html

### JavaScript

- Use const/let (no ar)
- camelCase for variables/functions (e.g., udioContext, monitorVolume()
- Add descriptive comments for complex logic
- Use async/await for asynchronous operations (e.g., getUserMedia)

### Error Handling

- Use try/catch blocks for async operations
- Provide user-friendly error messages in UI (e.g., "Microphone access denied!")
- Log errors to console for debugging

### Naming Conventions

- DOM elements: descriptive IDs in camelCase (e.g., statusText, olumeBar)
- CSS classes: kebab-case (e.g., status-text, olume-bar)
- Functions: descriptive verbs (e.g., createStars(), monitorVolume())

## Documentation Workflow

When making significant changes to the project, follow this workflow:

1. **Update AGENTS.md**
   - Add new coding guidelines or conventions
   - Document new features or architectural decisions
   - Update project overview if scope changes
   - Keep running/testing instructions current

2. **Create/Update README.md**
   - Provide user-facing documentation
   - Include project description and features
   - Add setup/usage instructions
   - Document browser compatibility and requirements
   - Add screenshots or demo links if applicable

3. **Create/Update TODO.md**
   - Track planned features and enhancements
   - Document known bugs or issues
   - List optimization opportunities
   - Organize by priority (high/medium/low)
