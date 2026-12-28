# contact_us

A responsive contact section built with plain HTML and CSS: address and support details at the top, then a contact form with labelled fields and a submit button.

Written as part of my front-end practice during the DEPI training programme (2026).

## What is in here

- `index.html` - the page
- `style.css` - the styles

## What it does

- Flexbox layout: three columns on desktop, one column on a phone
- Every input has a real `label` bound to it, and the name and email fields use HTML5 validation
- Focus styles on the fields, so the form can be filled with a keyboard
- No framework and no build step

## Running it

Open `index.html` in a browser, or use the live version at https://5ameramostafa.github.io/contact_us/

Or serve the folder:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000/index.html

## Note

The form has no backend yet. It does not send anywhere; the next step is wiring it to a form service or an endpoint.

The font is Lato from Google Fonts, and the icon comes from Font Awesome, both over CDN.
