---
description: Learn how to deploy your static site to Cloudflare Workers.
---

# ▶️ Cloudflare Workers

[Cloudflare Workers](https://developers.cloudflare.com/workers/) lets you deploy [static sites](https://developers.cloudflare.com/workers/static-assets/) directly to Cloudflare's global network with a generous free tier, automatic HTTPS, custom domains, and Git-connected builds.

While Cloudflare Workers supports both static sites and full-stack applications, only the Webstudio static export is currently supported for self-hosting.

{% hint style="info" %}
See [export types](./#export-types) for more information about JavaScript applications vs. static sites.
{% endhint %}

## Static site

Cloudflare Workers serves generated directory index pages (such as `about/index.html`) with a trailing slash by default, and supports configuring slashless URLs in [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/). Review the [static site URL behavior](./#static-site-url-behavior) before deployment.

### Prerequisites

* The latest patch of a supported Node.js LTS release
* Export your project as a static site using the [Download button in the Builder](./download.md) or the [Webstudio CLI](../cli.md) (`npx webstudio build --template ssg`)
* Install the [`cf` CLI](https://developers.cloudflare.com/cf/):

```bash
npm install --global cf@latest
```

### Deploy with the `cf` CLI

#### Option 1: From a Builder static download

If you downloaded a static site zip from the Builder:

1. Unzip the archive and navigate into the extracted folder.
2. Run automatic configuration to set up the folder for Cloudflare Workers:

```bash
cf init .
```

`cf init .` detects the static site and generates `cloudflare.config.ts`, `.assetsignore`, and a `deploy` script in `package.json`. Keep the generated `.assetsignore` so that local dependencies and configuration files stay out of the published site.

3. Check the static files without uploading them:

```bash
cf deploy . --dry-run
```

4. Sign in to Cloudflare (first time only) and deploy:

```bash
cf auth login
cf deploy .
```

#### Option 2: From a Webstudio CLI SSG export

If you exported your project with the [Webstudio CLI](../cli.md) using the `ssg` template, build the static output first (`npm run build` outputs prerendered files to `./dist/client`) and deploy that directory directly:

```bash
# 1. Link the project (first time only), sync and scaffold the SSG project
npx webstudio link
npx webstudio sync
npx webstudio build --template ssg

# 2. Install dependencies and build static files into ./dist/client
npm install
npm run build

# 3. Sign in to Cloudflare (first time only)
cf auth login

# 4. Deploy the built static site
cf deploy ./dist/client
```

To redeploy after making changes in Webstudio:

```bash
npx webstudio sync
npx webstudio build --template ssg
npm run build
cf deploy ./dist/client
```

### Deploy from Git with Workers Builds

You can deploy automatically on every push using [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/):

1. Push your exported static site (or `ssg` project) to a GitHub or GitLab repository. For a Builder download, include the generated `.assetsignore`, `cloudflare.config.ts`, `package.json`, and lockfile.
2. In the Cloudflare dashboard, go to **Workers & Pages** > **Create application** and select **GitHub** or **GitLab**.
3. Select your repository. If your repository does not have a configuration file yet, Workers Builds can automatically detect and configure static projects.
4. Configure the build and deploy commands:
   * **Builder download configured with `cf init .`:** Leave the build command empty and set the deploy command to `npx cf deploy .` (and preview command to `npx cf previews deploy .`).
   * **Webstudio CLI `--template ssg`:** Set the build command to `npm run build` and the deploy command to `npx cf@latest deploy ./dist/client` (and preview command to `npx cf@latest previews deploy ./dist/client`).
5. Select **Save and Deploy**.

### Optional: Customize URL trailing slashes and 404 pages

By default, Cloudflare Workers redirects `/about` to `/about/` for generated `about/index.html` files. To match Webstudio's slashless URL convention (`/about`) or serve a custom `404.html` page, configure `worker.assets` in `cloudflare.config.ts`:

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
  worker: {
    name: "my-webstudio-site",
    compatibilityDate: "2026-11-27",
    assets: {
      htmlHandling: "drop-trailing-slash",
      notFoundHandling: "404-page",
    },
  },
});
```

If you are adding `cloudflare.config.ts` to a `--template ssg` project (without running `cf init .`), install `cf` as a devDependency (`npm install --save-dev cf@latest`) so `cf/config` resolves. `cf deploy ./dist/client` reads `worker.name` and `worker.assets` from `cloudflare.config.ts` automatically.

See [Cloudflare Workers Static Assets routing](https://developers.cloudflare.com/workers/static-assets/routing/) and the [`cf` CLI documentation](https://developers.cloudflare.com/cf/) for all available options.

## Related

- [Download](./download.md) – Export a static site directly from the Builder
- [CLI](../cli.md) – Export and build your project using the command line
- [Cloudflare Pages](./cloudflare-pages.md) – Deploy static sites to Cloudflare Pages
- [GitHub Pages](./github-pages.md) – Another platform for static site hosting
- [Netlify](./netlify.md) – Deploy static sites or JavaScript apps to Netlify
- [Publishing and custom domains](../foundations/publishing-and-custom-domains.md) – Set up custom domains for your site
