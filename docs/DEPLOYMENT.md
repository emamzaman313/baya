# Deployment

## GitHub Pages

The repository includes a self-contained index.html entry point. The entry point expands the bundled compressed BAYA prototype in the browser using the standard DecompressionStream gzip API.

To publish:

1. Open the repository on GitHub.
2. Go to Settings → Pages.
3. Under Build and deployment, choose Deploy from a branch.
4. Select branch main and folder /(root).
5. Save and wait for the Pages deployment to finish.
6. Open the published Pages URL.

Use a modern browser with DecompressionStream support. The interface loads the Vazirmatn font from Google Fonts when online and falls back to local system fonts otherwise.

## Before production use

GitHub Pages is static hosting only. It does not provide user accounts, shared data storage, or trusted authorization. Complete the Supabase integration and security work described in SUPABASE_SETUP.md before using BAYA as a multi-member system.

Do not put service-role keys or other privileged credentials in the repository or frontend.
