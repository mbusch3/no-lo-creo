# no-lo-creo
I Can't Believe It's Not JavaScript! Proof of Concept

## Ideas for Testing Out

- [It's Time for Modern CSS to Kill the SPA](https://www.jonoalderson.com/conjecture/its-time-for-modern-css-to-kill-the-spa/)
- [View Transitions](https://vtbag.dev/fwvt/enabling/): Cross-document transitions
- [Modern CSS in Real Life](https://chriscoyier.net/2023/06/06/modern-css-in-real-life/)
- CSS-only toggle switch? Like for dark mode?
```
body:has(.dark-mode-checkbox:checked) {
  background-color: var(--primary-bg-light); /* Applies dark mode background */
  color: var(--text-color-light); /* Applies dark mode text color */
}
```