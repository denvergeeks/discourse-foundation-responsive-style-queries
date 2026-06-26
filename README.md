# Foundation Responsive Style Queries

A CSS-only Discourse theme component that makes Foundation respond using container queries and CSS custom properties.

## Files

- `about.json`
- `settings.yml`
- `common/common.scss`

## What it does

- Adapts layout density by container width.
- Uses Discourse core variables for compatibility.
- Works without injected UI components or deprecated connector files.

## Settings

- `enabled`: Master on/off switch.
- `responsive_mode`: Reserved for future behavior modes.
- `compact_width`: Compact breakpoint.
- `relaxed_width`: Relaxed breakpoint.
- `density_mode`: Controls compact or relaxed density behavior.

## QA checklist

- Confirm the theme loads without errors.
- Confirm the CSS applies on the homepage, category list, topic list, and topic view.
- Confirm compact behavior activates below `56rem`.
- Confirm relaxed behavior activates above `78rem`.
- Confirm spacing, borders, and excerpt visibility look correct in Foundation.
- Confirm the theme still works after a Discourse core update.
