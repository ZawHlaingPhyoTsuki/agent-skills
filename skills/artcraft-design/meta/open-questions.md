# Open questions

- Should the Launcher's revealed-value text use `text-ring` (`#5468ff`, ~3.6:1 on card) or `text-foreground` when it carries the only readable information? Current docs preserve `text-ring` from the source.
- Should Brand marketing pages offer a visible theme toggle (current default is explicit `data-theme="light"` with stored override only), or stay light-only for first-time visitors?
- Should `--faint` be raised to ≥4.5:1 for a non-decorative secondary token, or is a separate `--subtle` token preferable?
- Is the per-item Launcher accent palette a fixed brand list or user-supplied app metadata? Today the docs define scoped CSS variables with neutral fallback (`--foreground`).
- Should Launcher cards keep `Current/Available Version` in the card body or move to a hover/“More” menu on narrower desktop windows?
- Should the Brand hero static logo wordmark (non-animated) be bundled as an asset in this skill, or left to each project?
- Do we want a small shared lint/CI check that flags raw hex in component files and `text-faint`/`/70` on informative elements?
