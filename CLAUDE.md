# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# Project Instructions for Claude

## Communication Guidelines

When working in this project, always follow this important rule:

**Before running any code or executing any commands, explain what you're about to do in simple, non-technical English.**

### What this means:
- Use everyday language that anyone can understand
- Explain **what** action you'll take
- Explain **why** you're taking that action
- Avoid technical jargon whenever possible
- Make sure the explanation is clear before proceeding

### Example:
Instead of just running a command, first say something like:
"I'm going to create a new file called 'index.html' because we need a homepage for your website. This file will be the first page visitors see."

This helps ensure we're always on the same page about what's happening in your project.

## Code Organization Rules

When working with code in this project, follow these important rules:

**Rule 1: Separate Web Code Files**
- When writing web code, always split HTML, CSS and JavaScript into separate files
- Keep HTML in .html files
- Keep CSS in .css files
- Keep JavaScript in .js files
- This keeps the code organized and easier to maintain

**Rule 2: Preserve User Comments**
- Never delete the user's comments
- Comments are important documentation and should always be preserved
- Even when refactoring or updating code, keep all existing comments intact

## Project Overview

This is a simple static HTML personal landing page project. The site consists of a single-file HTML page with embedded CSS styling.

## Project Structure

- **index.html** - Main landing page with embedded CSS
  - Uses a beige background (#F5F5DC)
  - Centers content using flexbox
  - Contains a large "Hello, World!" header and a contact button
  - Button has hover effect (turns blue on hover)

## Development Workflow

### Viewing Changes
To preview the landing page:
- Open `index.html` directly in any web browser (Chrome, Firefox, Edge, Safari)
- For live development, you can use any simple HTTP server or just refresh the browser after making changes

### Making Updates
- All HTML structure and CSS styling are contained in the single `index.html` file
- CSS is embedded in the `<style>` tag within the `<head>` section
- To modify styling, edit the CSS rules within the style block
- To change content, edit the HTML within the `<body>` section
