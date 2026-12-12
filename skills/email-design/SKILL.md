---
name: Email (React Email and MJML) design rules
description: Email (React Email and MJML) design edit rules. Use when editing Email source from Design Mode or for design changes in that stack.
trigger: manual
---
# Email (React Email and MJML): Design Mode edit rules

Email clients ignore most CSS: use inline styles (React Email style props, MJML attributes), tables for layout, no flex or grid, no web fonts without a fallback stack, images with width and alt. Keep the preview text.
