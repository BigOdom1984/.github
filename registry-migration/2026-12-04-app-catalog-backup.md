# Central app-catalog backup

- Migration ID: CD-APP-CATALOG-2026-12-04-github
- Source repository: BigOdom1984/ai2ai_sync
- Source file: `catalog/apps.sql`
- Source commit: 39754156d2a2803fca93c01ed28c27ac99a70f0c
- Source blob SHA: 58456701002efe09878c83084c7b5640b6a4efc0
- Source table: `apps`
- Destination repository: BigOdom1984/.github
- Copy status: VERIFIED — all 26 catalog fields independently read back and matched on 2026-12-04

This file preserves the exact structured app-catalog values formerly held centrally. It is a migration backup, not a claim that the repository's complete requirements, feature history, manuals, or changelog have been migrated. The central SQL record must remain until the destination copy is read back and reconciled.

```json
{
  "source": {
    "repository": "BigOdom1984/ai2ai_sync",
    "file": "catalog/apps.sql",
    "commit": "39754156d2a2803fca93c01ed28c27ac99a70f0c",
    "blob_sha": "58456701002efe09878c83084c7b5640b6a4efc0",
    "table": "apps"
  },
  "records": [
    {
      "slug": "github",
      "display_name": "House templates",
      "repo": ".github",
      "version": null,
      "build_number": null,
      "status": "Standing record",
      "description": "One starting point for every repo's paperwork. These house templates hold the default issue forms and pull request template for all BigOdom1984 repositories: a Founder Directive form, a work-order form, and a bug-report form, plus a pull request checklist covering what changed, what was tested, and the change log. Any repo without its own templates uses these; a repo's own files always win.",
      "platforms": null,
      "category": "Development Only",
      "price_model": null,
      "price": null,
      "trial_length": null,
      "updates_feed_slug": null,
      "notes": null,
      "modules": null,
      "creation_date": "2026-11-20",
      "first_code_at": "2026-11-20T13:10:01Z",
      "last_code_at": "2026-11-25T10:51:43Z",
      "icon": null,
      "tagline": "Default issue and pull request templates for BigOdom1984 repositories",
      "get_links": "{\"web_store\": \"https://bigodom1984-github-io.pages.dev/store/app.html?app=github\"}",
      "whats_new": null,
      "form_factors": null,
      "subcategories": "templates",
      "families": null,
      "input_methods": null
    }
  ]
}
```
