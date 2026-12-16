# 4. Frontend

**Goal:** build a usable, accessible, typed UI for your API. Even if you see yourself as a backend engineer, you need to be able to do this.

[Back to the roadmap](../README.md) · Previous: [Testing and code quality](03-testing-and-quality.md) · Next: [Shipping and running it](05-shipping.md)

## Learn, in this order

1. **HTML and CSS properly.** Semantic HTML (use a `<button>`, not a clickable `<div>`), forms, the box model, Flexbox and Grid. Most frontend bugs I see are CSS that was fought rather than understood.
2. **JavaScript.** The language itself before any framework: scope and closures, `this`, promises and `async`/`await`, modules, array methods, `fetch`.
3. **TypeScript.** Types, interfaces, unions and narrowing, generics. Turn on `strict` from day one.
4. **React.** Components and props, state, rendering lists, forms, and effects. Then read "You might not need an effect"; overusing `useEffect` is the most common React mistake.
5. **Tooling.** Vite for dev and build, npm scripts, ESLint. Know what the build actually outputs.
6. **Talking to your API.** Use TanStack Query for server state (caching, loading and error states, refetching) instead of hand-rolling it in `useEffect`. Generate TypeScript types from your OpenAPI document so the frontend and backend can't drift.
7. **Routing and auth on the client.** React Router, protected routes, and where tokens should and shouldn't be stored.
8. **Accessibility.** Keyboard navigation, labels, colour contrast, focus management. Test with a screen reader once; it changes how you build.
9. **Frontend testing.** Vitest with React Testing Library for components, Playwright for a few end-to-end journeys.

## Build

A React + TypeScript frontend for your API, built with Vite:

- List, detail, create and edit pages, with loading, empty and error states
- Login, and UI that respects what the user is allowed to do
- Types generated from your OpenAPI document
- Works with a keyboard alone, and passes an automated accessibility check (Lighthouse or axe)
- One Playwright test for the main user journey

## Checkpoint

You can build a new page that reads and writes data through your API, with proper loading and error handling, without copying from a previous one.

## Resources

**Fundamentals**
- [MDN: Learn web development](https://developer.mozilla.org/en-US/docs/Learn_web_development) — HTML, CSS and JS from the source
- [web.dev: Learn CSS](https://web.dev/learn/css)
- [javascript.info](https://javascript.info/) — the most thorough free JavaScript guide
- [TypeScript handbook](https://www.typescriptlang.org/docs/handbook/intro.html)

**React and tooling**
- [react.dev: Learn](https://react.dev/learn) — the official docs are excellent; do the whole "Learn" section
- [You might not need an effect](https://react.dev/learn/you-might-not-need-an-effect)
- [Vite guide](https://vite.dev/guide/)
- [TanStack Query](https://tanstack.com/query/latest/docs/framework/react/overview)
- [openapi-typescript](https://openapi-ts.dev/) — generate types from your OpenAPI document
- [React Router](https://reactrouter.com/)

**Accessibility and testing**
- [W3C: Introduction to web accessibility](https://www.w3.org/WAI/fundamentals/accessibility-intro/)
- [web.dev: Learn accessibility](https://web.dev/learn/accessibility)
- [Vitest](https://vitest.dev/guide/) and [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Playwright](https://playwright.dev/docs/intro)
