# NanoWatchApps

A static directory of Joel Hawksley's Apple Watch apps. Edit `index.html` to update the catalog. Keep NanoCodes first and NanoNVR second, then the other apps alphabetically, with open-source apps (those with a GitHub link) last. Use the app's own icon from its asset catalog, resized to 160 × 160 and saved as WebP in `icons/`. For the screenshot, run the app repo's `bin/screenshot` to produce `docs/screenshot.png`, then run `bin/frame <App> <path-to-screenshot.png>` here to write `screenshots/<App>.webp` in Apple's Apple Watch Ultra bezel; pass a third argument such as `"Natural + Trail Loop Sand"` to pick a different frame and band so neighbouring apps vary. Set each row's `--c1`/`--c2` to the app icon's gradient colours. Label each app with a badge next to its name: `data-status="soon"` (Coming soon) for apps headed to release, `data-status="poc"` (Proof of concept) for experiments. Add download links only after verifying the public listing.

GitHub Pages publishes from the root of `main`. There are no dependencies or build commands. Run `python3 -m http.server` from the repository and open `http://localhost:8000` to preview the page.

## Custom domain

1. In [GitHub account settings](https://github.com/settings/pages), start verifying `nanowatchapps.com`. Add the TXT record GitHub provides to Cloudflare DNS, then finish verification in GitHub. Keep the TXT record in place.
2. Set `nanowatchapps.com` as the custom domain under this repository's **Settings → Pages**.
3. In Cloudflare, add four **DNS only** A records at `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`. Add a **DNS only** CNAME at `www` pointing to `joelhawksley.github.io`.
4. Once GitHub issues a certificate, turn on **Enforce HTTPS** and verify that `www.nanowatchapps.com` redirects to `https://nanowatchapps.com`.
