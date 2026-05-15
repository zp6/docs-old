# Documentation Feature: Add Discord Link to Header

## Change
Add a Discord invite link to the documentation site header.

## Implementation

In the header/navigation component:

```tsx
<nav>
  <a href="/docs">Docs</a>
  <a href="/tutorials">Tutorials</a>
  <a href="/packages">Packages</a>
  <a href="https://discord.gg/tscircuit" target="_blank" className="discord-link">
    <svg><!-- Discord icon --></svg>
    Discord
  </a>
  <a href="https://github.com/tscircuit">GitHub</a>
</nav>
```

The Discord link should open in a new tab and be visually distinct (optional Discord icon).

## Benefits
- Direct community engagement channel
- Users can get help quickly
- Standard for developer tooling documentation
