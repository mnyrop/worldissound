# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
npx sv@0.17.0 create --template minimal --no-types --add prettier tailwindcss="plugins:none" sveltekit-adapter="adapter:static" --install npm ./
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.

## Sharing a mix

The app now stores the current mix in query parameters (playing tracks, volumes, and timestamps).

- Use the **Share mix** button in the top-right corner to open a share overlay with mix details and a copy-to-clipboard action.
- Use the **?** button under reset to open the help overlay with quick usage instructions.
- Use the **About** link below those controls to open the about overlay.
- When additional drawer rows are offscreen, use the animated **⌃** controls at the top and bottom of the drawer area to move one row up or down.
- Shared links use a `sharedMix` query parameter and show a **Play mix** overlay on first load.
- Opening that URL restores the mix state in the grid view.
