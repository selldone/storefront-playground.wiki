# Storefront Playground

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/storefront-playground/master/_doc/banner-storefront-playground.jpg" alt="Selldone Storefront Playground — Vue 3 + TypeScript + Vite starter for the Storefront SDK" width="100%">
</p>

Storefront Playground is a minimal Vue 3 + TypeScript + Vite project that shows how to use the **Selldone®** [Storefront SDK](https://github.com/selldone/storefront-sdk). It initializes Selldone Core and the Storefront SDK, reads the shop configuration from `<meta>` tags in `index.html`, and fetches products and categories from a live shop with one click.

## Start here

- Run it in two minutes: [Getting Started](Getting-Started).
- Point it at your own shop: [Shop Configuration](Shop-Configuration).
- Understand the code: [Fetching Products](Fetching-Products).

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Install, run, build and preview. |
| [Shop Configuration](Shop-Configuration) | Every meta tag in `index.html` and what reads it. |
| [Fetching Products](Fetching-Products) | Walkthrough of `src/main.ts`, `App.vue` and `FetchProducts.vue`. |
| [Project Structure](Project-Structure) | Files, dependencies, TypeScript and Vite configuration. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

<p align="center">
  <img src="https://raw.githubusercontent.com/selldone/storefront-playground/master/_doc/screenshot.png" alt="Storefront Playground fetching products and categories" width="640">
</p>

## Where it fits

The playground uses the same foundations as a full Selldone storefront: **Selldone Core** (`SelldoneCore.Setup()`) and the **Storefront SDK** (`window.$storefront`). When you need a complete shop UI, continue with [Storefront](https://github.com/selldone/storefront) and [Components](https://github.com/selldone/components), and deploy your Layout with the [Selldone CLI](https://github.com/selldone/cli).

<p align="center">
  <a href="https://github.com/selldone#ecosystem"><img src="https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg" alt="Selldone open-source ecosystem" width="100%"></a>
</p>

## Related projects

- [storefront-sdk](https://github.com/selldone/storefront-sdk) — The SDK demonstrated here ([wiki](https://github.com/selldone/storefront-sdk/wiki)).
- [core](https://github.com/selldone/core) — Shared setup, models and types.
- [storefront](https://github.com/selldone/storefront) — Production-ready Vue 3 storefront ([wiki](https://github.com/selldone/storefront/wiki)).
- [components](https://github.com/selldone/components) — Vue 3 commerce components ([wiki](https://github.com/selldone/components/wiki)).
- [cli](https://github.com/selldone/cli) — Build, zip and deploy a Layout.
- [All Selldone repositories](https://github.com/selldone)

## Next steps

- [Getting Started](Getting-Started)
- [Repository README](https://github.com/selldone/storefront-playground#readme)
