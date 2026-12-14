# Studio — visual site builder

## Summary

**Studio** (visual site builder at `/site/{slug}/`) is **coming later** — it is not available in current self-host releases. Build and edit your public site with `project/` files, templates, and the client library until Studio ships in the plugin Hub.

## Beginner

Studio is **not** in the admin sidebar yet, and you cannot enable it under **Settings → Plugins**.

For a site today:

1. Put HTML, CSS, and assets in **`project/`** (or host static files elsewhere and point **Settings → Site delivery → Hosting URLs** at them).
2. Use **Content** and templates to wire CMS data — see [Website integration](../04-integration/website-integration.md).

When Studio releases, this doc will return to the sidebar with setup steps.

## Advanced Users

Published Studio pages will be served by the Studio plugin (`/api/studio_view.php`, rewrite rules). Until then, [Production builder](./production-builder.md) and project-file workflows apply. Deactivating Studio (when available) stops `/site/*`; project files remain on disk.

## Related

- [Plugins](../06-extensibility/plugins.md)
- [Website integration](../04-integration/website-integration.md)
- [Production builder](./production-builder.md)