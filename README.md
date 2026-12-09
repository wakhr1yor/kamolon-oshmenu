# Kamolon Osh — QR Table Bill Viewer

A lightweight, mobile-friendly static web interface for viewing live restaurant table bills via QR codes. Built in Uzbek for **Kamolon Osh** and powered by a companion Node.js/Express backend integrated with the **iiko POS** API.

**Live site (GitHub Pages):** https://wakhr1yor.github.io/kamolon-osh-menu/

## How It Works

1. A guest scans a table QR code pointing to `?table=<table_id>`.
2. `index.html` reads the `table` URL query parameter and requests active order items from the backend API (`GET /get-bill/:tableNum`).
3. The page renders an itemized digital receipt showing:
   - Dish name, quantity, and line total
   - Subtotal (`Taomlar`)
   - 15% service fee (`Xizmat (15%)`)
   - Final total (`JAMI`)

## Repository Structure

- `index.html` — Responsive single-page receipt UI (HTML, CSS, vanilla JavaScript)
- `logo.png` — Header logo image
- `SECURITY.md` — Security policy
- `LICENSE` — MIT License

## Companion Backend

The API consumed by this frontend lives in [`wakhr1yor/kamolon-backend`](https://github.com/wakhr1yor/kamolon-backend), which connects to the iiko API and generates table QR codes.

## Local Preview

Serve the repository directory using any static file server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/?table=1` in your browser.

## License

This project is licensed under the [MIT License](LICENSE).