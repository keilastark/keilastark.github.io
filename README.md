# keilastark.github.io

## Where to edit

| To change | Edit |
|---|---|
| Home text | `index.md` |
| Research | `research.md` |
| Consulting | `consulting.md` |
| CV file | Put the new PDF in `files/`, then update the file name and date in `cv.md` |
| Contact | `contact.md` |
| Google Scholar and Bluesky addresses | `_config.yml` |
| Tab names, order and colours | `_data/navigation.yml` |
| Fonts, sizes and other colours | `assets/css/style.css` |
| Headshot | Replace `images/headshot.jpg` (keep the same name) |

Keep the lines between the two `---` marks at the top of each page.

## Add a theme

Start a heading with `##`, then write under it:

    ## Name of the theme

    First paragraph.

    Second paragraph.

## Add an image next to the text

Put the image file in `images/`. Under the theme heading, before the text, add:

    ![Short description of the image](/images/my-photo.jpg)
    *Optional caption, directly on the next line.*

    The text of the theme starts here, after a blank line.

The part in square brackets is read aloud to people who can't see the image.
Images look best at 700 to 1200 pixels wide and under about 500 KB.

## Add a link

    Read the [paper in Ecology Letters](https://doi.org/...).

Start web addresses with `https://`. To link to one of your own pages: `[my research](/research/)`.
To link to a PDF, put it in `files/`: `[the report](/files/report.pdf)`.
