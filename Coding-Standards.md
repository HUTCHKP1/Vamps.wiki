# HTML/CSS

## HTML

### Structure

- Use [Semantic HTML](https://developer.mozilla.org/en-US/curriculum/core/semantic-html)

## CSS

### Applying Styles to the DOM

- Prefer referencing external stylesheets.

- **Do not use the !important rule.**
- **Do not use inline styles.**

### CSS Nesting

Use CSS nesting e.g.

```css
header {
  font-family: monospace;

  h1 {
    color: green;
  }
}
```

Instead of...

```css
header {
  font-family: monospace;
}

header h1 {
  color: green;
}
```

- Use 2 space indentation.

- Do not use inline styling.

- Do not leave empty rulesets.

# JavaScript

## Identifier names (variables, functions etc.)

- camelCase for variables and functions.
- Global variables in UPPERCASE.
- Constant variables in UPPERCASE.

## Code Indentation

- Use 2 space indentation for code blocks.

## Importing

- Reference any needed .js script files in the document head and defer.

# Table Format
 
- Add '|' before each part (e.g. Student or descriptor), to add it to the table.