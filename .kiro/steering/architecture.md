# Engineering & Steering Constraints
1. **Strict Zero-Dependency Rule:** Do not introduce external NPM packages, UI frameworks, or external audio/image CDNs. All logic, physics, and audio must run natively in the browser.
2. **Offline-First Resilience:** Every static asset must be versioned and cached in `sw.js` so the PWA functions seamlessly without internet connectivity.
3. **60fps UI Performance:** Use `requestAnimationFrame` for Canvas animations and CSS transforms for state transitions to avoid layout thrashing on mobile devices.
