# Downloaded fonts

Reference artwork and typography studies are also kept here: `references/`
contains the source images, [`samples/`](samples/README.md) contains one grouped
SVG per reference, and [`non-background-samples/`](non-background-samples/README.md)
contains matching sheets of isolated lettering. The 32 original PNG crops are
archived unchanged in [`samples/original-pngs/`](samples/original-pngs/README.md).
These are raster typography studies embedded in SVGs, rather than font files.

The nine font files from `/home/grace-rose/Fonts/` have been extracted for use
in this project. Original archives are preserved in that folder.

| Font family (also the Inkscape menu name) | Styles | Project location |
| --- | --- | --- |
| IM FELL English | Regular, Italic | `static/fonts/im-fell-english/` |
| IM FELL English SC | Regular (small caps) | `static/fonts/im-fell-english/` |
| Bourdeway Professional Victorian | Regular | `fonts/local/bourdeway-professional-victorian/` |
| Goudy Mediaeval | Regular, Bold | `fonts/local/goudy/` |
| Goudy Medieval Alternate | Regular | `fonts/local/goudy/` |
| Orange Avenue DEMO | Regular | `fonts/local/orange-avenue-demo/` |
| Orange Avenue Outline DEMO | Regular | `fonts/local/orange-avenue-demo/` |

`GoudyMediaeval-DemiBold.ttf` identifies itself as **Bold** in its font metadata.
Use the family names above, including their different spellings of Mediaeval
and Medieval.

## Website use

`layouts/baseof.html` loads `static/css/fonts.css`, which declares the three
IM FELL faces. To apply them, edit `static/css/main.css`, for example:

```css
body {
  font-family: "IM FELL English", Georgia, serif;
}

h1, h2 {
  font-family: "IM FELL English SC", Georgia, serif;
}
```

The current website typography has not been changed. The font files are served
by Hugo, so visitors can use IM FELL without installing anything.

The other installed families can be used in local browser previews via their
family names, for example `font-family: "Goudy Mediaeval", serif;`. These rely
on fonts installed on the viewing computer; remote visitors will use the
fallback font. Browser privacy settings may also restrict local font access.

## Desktop use

All nine font files are installed for this Linux user under
`~/.local/share/fonts/website-imports/`. Restart Inkscape if it was open during
installation, then select text and choose a family in **Text → Text and Font**.
Other desktop applications can use these same fonts.

## Bundled licenses

Each extracted family retains the license/readme included in its archive:

- IM FELL English includes the SIL Open Font License, allowing redistribution
  and embedding. Its files and license are included in the website assets.
- Bourdeway's bundled license specifies personal use and restricts publishing
  and distribution.
- Goudy's bundled license allows personal and commercial use, but separately
  restricts publishing and distribution of the font files.
- Orange Avenue's bundled readme specifies personal use only and requires a
  license for promotional or commercial use.

The latter three downloads are kept in `fonts/local/`, which is ignored by Git
and outside Hugo's published assets. A fresh clone will not contain those
files. Keep them local unless you obtain the needed permissions for sharing
or web embedding. Review the supplied license files for the full terms.
