# Preview and release with the Shopletzy CLI

Run theme commands from the theme package directory. Install `@shopletzy/cli` from npm if needed. Use the same environment for sign-in, preview, and release. Testing examples follow.

```sh
SLZ_API_ENV=testing shopletzy login
SLZ_API_ENV=testing shopletzy theme dev --store https://YOUR_STORE.testing.myshopletzy.com
```

Use an authorized store. The developer completes browser sign-in. Use the URL printed by the CLI. Keep secrets out of theme files because hosted workspace previews are URL-addressed. Stop the watcher after review to trigger workspace cleanup.

Once the user has authorized release of the reviewed package, run strict validation. Use `theme list` to find an existing theme ID. Create a theme once for a new private listing, then use the returned ID for upload and publication.

```sh
shopletzy theme validate --strict
SLZ_API_ENV=testing shopletzy theme list
SLZ_API_ENV=testing shopletzy theme create --name my-theme --title "My theme" --private
SLZ_API_ENV=testing shopletzy theme upload --id THEME_ID -v 1.0.0
SLZ_API_ENV=testing shopletzy theme publish --id THEME_ID -v 1.0.0
```

Substitute the actual ID and version. Use `-v` for the release version with CLI 1.3.3. Upload builds from the current source. Versions are immutable, including versions reserved by failed uploads. Use a higher version after correcting a failed upload. Report the environment, theme ID, version, and publication result. Installation and activation require a separate merchant action.

See [validation, previews, and publishing](https://www.shopletzy.com/docs/documentation/html-themes/release/) for the release checks and troubleshooting.
