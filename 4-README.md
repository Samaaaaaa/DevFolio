# DevFolio

A personal portfolio site: a single scrolling page that introduces me, shows my skills and services, and links my work and contact details.

Live: https://samaaaaaa.github.io/DevFolio/

![Screenshot](screenshot.png)

## Stack

- HTML5 and CSS3, hand-written in `css/style.css`
- Bootstrap 5 (grid, navbar, progress bars, carousel)
- Bootstrap Icons and Google Fonts
- A little vanilla JavaScript in `js/main.js` for the scroll effects and the animated skill bars

## Sections

Home, About, Services, Work (progress bars), Blog cards and Contact.

## Run it locally

It is a static page, so opening `index.html` in a browser works. To serve it the way GitHub Pages does:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Notes

The contact form is markup only. It does not send anywhere, because a static page has no backend; wire it to a form service such as Formspree, or to an API, before treating it as a working contact form.
