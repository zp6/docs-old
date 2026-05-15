# Documentation Feature: Edit on GitHub Link

## Change
Add an "Edit this page on GitHub" link to every documentation page.

## Implementation

Each documentation page should include a footer link:

```tsx
function DocPage({ markdownFilePath }: { markdownFilePath: string }) {
  const githubEditUrl = `https://github.com/tscircuit/docs-old/edit/main/${markdownFilePath}`;
  
  return (
    <article>
      {/* Doc content */}
      <MDXContent />
      
      <footer className="edit-on-github">
        <a href={githubEditUrl} target="_blank" rel="noopener noreferrer">
          ✏️ Edit this page on GitHub
        </a>
      </footer>
    </article>
  );
}
```

This encourages community contributions by making it easy for readers to suggest improvements.

## Benefits
- Lower barrier to documentation contributions
- Direct link to the correct file for editing
- Standard practice for open-source documentation sites
