# Example Brainstorming Session

## User Request
> "I want to add a dark mode toggle to my app"

## Agent Response Flow

### 1. Context Exploration
Agent checks: existing CSS/theme setup, component library in use, current color system.

### 2. Clarifying Questions (one at a time)

**Q1:** "How is your app styled currently?"
- Tailwind CSS
- CSS Modules
- Styled Components
- Plain CSS

**Q2:** "Should dark mode persist across sessions?"
- Yes, save to localStorage
- Yes, save to user profile (server-side)
- No, reset on page reload

### 3. Proposed Approaches

**Option A (Recommended): CSS custom properties + Tailwind `dark:` variant**
- Pros: native Tailwind support, minimal code, performant
- Cons: requires Tailwind dark mode config

**Option B: Theme context provider**
- Pros: full control, works with any CSS approach
- Cons: more boilerplate, re-renders on toggle

### 4. Design Presented
Architecture, component placement, persistence strategy — each section reviewed and approved.

### 5. Design Doc Written
Saved to `docs/plans/2024-01-15-dark-mode-design.md`
