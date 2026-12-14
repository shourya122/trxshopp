<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->
- Home animations use the local ambient canvas and equal-width marquee groups with visible fallbacks; the marquee overrides global reduced-motion timing so its loop cannot freeze.
- Storefront purchase availability and admin inventory summaries use the shared product-availability module; edition inventory takes precedence over general stock so stocked variants are not incorrectly blocked.
- Admin product reads use the shared admin product column list so editor fields reopen with their saved values instead of defaults.
- Normalize admin product JSON editions and purchase mode at the query boundary before passing rows to inventory or the editor; avoid unsafe product casts.
