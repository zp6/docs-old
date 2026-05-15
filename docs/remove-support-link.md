# Documentation Fix: Remove Support Link

## Change
Remove the "Support" link from the documentation header.

The support link currently points to an invalid/unused destination. Removing it simplifies the navigation.

## Implementation

In the header/navigation component:

```diff
  <nav>
    <a href="/docs">Docs</a>
    <a href="/tutorials">Tutorials</a>
    <a href="/packages">Packages</a>
-   <a href="/support">Support</a>
    <a href="https://github.com/tscircuit">GitHub</a>
  </nav>
```

This reduces nav clutter and removes a dead link.
