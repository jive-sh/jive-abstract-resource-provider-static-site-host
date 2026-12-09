# jive-abstract-resource-provider-static-site-host

The Jive resource provider for static site hosts. It defines what every static site host looks like to Jive: its
resource type (the sites it serves), the fields a site takes and returns, the permissions a grant can give on it, and the
functions a connector exposes for it. A connector for a real system, such as `jive-connector-github` for GitHub Pages,
implements it, so a deploy job publishes a site the same way on every host, and the Jive app shows the same name for
sites on every static site host connector's page.

This package is a library with no sign-in and no CLI. Signing in, the gate that checks every call, and the
`jive-connector` CLI that builds a connector belong to
[jive-abstract-connector](https://github.com/jive-sh/jive-abstract-connector), which defines `defineProvider` and
`defineConnector`.

## Resource types

| Type | Label | Module | Is | Permissions |
| --- | --- | --- | --- | --- |
| `site` | Sites | `sites` | A static site the host serves from a repository's built files | `publish` (get, `publish`, `publication`), `administer` (create, list, update, remove) |

A site belongs to its repository, so its id is `<owner>/<name>`. `publish` takes the gzipped tar a deploy job built,
at `archiveUrl`, and the connector writes it to the host, so a job never holds a credential that writes to the host.
`publication` says whether a published revision is being served yet.

The definition is in `src/internal/public/static-site-host.ts`.

## Implementing it

A connector lists this provider with every other provider its account offers, under one sign-in:

```ts
import { defineConnector } from "jive-abstract-connector";
import { staticSiteHost } from "jive-abstract-resource-provider-static-site-host";

export const connector = defineConnector({ providers: [staticSiteHost], system });
```

Its component then exposes `StaticSiteHostComponentApi`, and the connector's build fails when the component's
functions differ from it.
