# Hex to Pantone: Colour Trends data

`trends.json` is the trend data the **Hex to Pantone** desktop app shows on its **Trends** screen.
The app downloads this file each time it opens (and when you click **Update**), so editing it here
updates every copy of the app.

App update address:

```
https://raw.githubusercontent.com/rvakhil/hex-to-pantone-trends/main/trends.json
```

## Adding a new season

1. Open `trends.json` on GitHub and click the pencil (Edit) icon.
2. Copy an existing theme block (from `{` to `},`) and change its details.
3. Change `"updated"` at the top to today's date (`YYYY-MM-DD`). The app uses this to tell a newer file
   from the one it has.
4. Click **Commit changes**. The app picks it up the next time it opens (GitHub can take a few minutes
   to serve the new version).

## Theme format

```json
{
  "id": "pantone-nyfw-ss28",                      // unique, no spaces
  "source": "Pantone",                             // shown as a filter
  "title": "Fashion Color Trend Report - NYFW",
  "season": "SS28",
  "category": "textile",                           // textile | home | all
  "published": "2027-09-10",
  "url": "https://www.pantone.com/...",            // "Source" link in the app
  "note": "Short description shown under the title.",
  "colors": [
    {"name": "Aqua Splash", "system": "TCX", "code": "14-4812"},   // exact Pantone code
    {"name": "Luminous Blue", "coloro": "125-28-38"},              // Coloro code (converted, approx.)
    {"name": "Sampled colour", "hex": "85CED1"}                    // hex (matched to nearest Pantone)
  ]
}
```

(JSON doesn't allow comments: the `//` notes above are only for explanation.)

`system` can be `TCX`, `TPG`, `TSX`, `TN`, `SOLID_C` or `CMYK_C`. A theme with an empty `colors` list
is shown as a placeholder the user can fill by importing a palette.

The app checks the file before using it: entries it can't understand are skipped, and if the whole
file is invalid the app keeps its last good copy.

## Sources and trademarks

Colour selections belong to the organisations that publish them (Pantone, WGSN/Coloro, Heimtextil,
Colourhouse). Each theme links to its source. PANTONE® is a trademark of Pantone LLC; this data is
not affiliated with or endorsed by Pantone. Only add palettes you are allowed to share: this
repository is public.
