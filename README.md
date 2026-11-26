# etespatial.com

Static site for GitHub Pages. Upload this folder's contents to the repository root (keep `media/` and `files/`).

## Fellowship applications
Applications go by email to partnership@etespatial.com, pre-filled from the form.
To use Tally instead, create a Tally form with these hidden fields: `track`, `bring`, `link`, `place`,
then paste its link into `index.html`:

    const TALLY_URL='https://tally.so/r/XXXXXX';

## What works on GitHub Pages
Everything except the shared parts that need a backend: the Calls board shows only the visitor's own record
(kept in their browser), and sign-in is not available. The studio download (`files/ete-studio-offline.html`)
runs fully offline.

## Before going public
- Add the registered office address to the footer (UK requirement); company name and number are in.
- Add a privacy notice for applications.
