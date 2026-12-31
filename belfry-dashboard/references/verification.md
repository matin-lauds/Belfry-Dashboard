# Verification

1. Open [the static template](../assets/index.html) locally. No external requests should occur. When embedding it, verify the theme and navigation controls outside `.admin-demo` are unchanged.
2. At 1440, 1024, 900, 640 and 375 CSS px, confirm no horizontal overflow except the table/nav containers, cards wrap, no text or action clipped, dialogs fit viewport.
3. Activate **View records**, filter by **Pending** and open REC-002. Back should restore the row and filters. Save it as Active from the list and verify focus moves to search when the row disappears. Repeat from detail and check Back when the edited row is filtered out. Test Cancel, Escape, toast announcements, keyboard access to the overflowed table and reduced motion.
4. Exercise empty list (search impossible text), no-results recovery, long name, unknown usage, overage and unavailable service. Check all labels/units and exact threshold behavior.
5. Test realistic authorized integration separately: loading, error/retry, out-of-order responses, refresh, pagination, permissions, session expiry and failed mutations. Verify the backend enforces authorization, not merely disabled controls.
6. Use automated accessibility and contrast checks in the target application plus manual screen-reader review. Do not claim compliance just from this template.
7. Record actual tests and screenshots, any limitations, and files changed; do not modify unrelated consumer UI.
