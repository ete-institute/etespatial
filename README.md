# etespatial.com

Static site for GitHub Pages. Upload this folder's contents to the repository root (keep `media/` and `files/`).

## Fellowship applications
Applications go by email to partnership@etespatial.com, pre-filled from the form.
To use Tally instead, create a Tally form with these hidden fields: `track`, `bring`, `link`, `place`,
then paste its link into `index.html`:

    const TALLY_URL='https://tally.so/r/XXXXXX';

## Register interest
Every "Register interest", "Request a demo/pilot" and the main video open the same form. It sends a prefilled email to
partnership@etespatial.com. To collect into Tally instead, add hidden fields `name`, `email`, `org`, `role`, `what`, `msg`
to a Tally form and paste its link into `const TALLY_INTEREST_URL=''` in `index.html`.

## What works on GitHub Pages
Everything except the shared parts that need a backend: the Calls board shows only the visitor's own record
(kept in their browser), and sign-in is not available.

## Before going public
- Add the registered office address to the footer (UK requirement); company name and number are in.
- Add a privacy notice for applications.
