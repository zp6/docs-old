# Documentation Fix: Find Packages Link

The "Find Packages" link on the documentation site should be updated:

## Change
- Current: "Find Packages" links to package listing page
- Updated: "Try Online" links to the tscircuit online editor

This makes the call-to-action more action-oriented and directs users to try tscircuit immediately.

## Implementation

In the header navigation component, update the link:

```diff
- <a href="/packages">Find Packages</a>
+ <a href="https://tscircuit.com/editor" target="_blank">Try Online</a>
```

This connects the documentation site directly to the online editor experience.
