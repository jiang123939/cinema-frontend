# Cinema.International Frontend Project

Frontend for an online cinema ticket booking web app built with HTML5, CSS3, and Vanilla JavaScript.

## Features

- Homepage movie list with posters, titles, and release dates
- Movie detail page with mock data and missing-poster fallback
- Shared responsive navigation menu
- Interactive seat selection grid with a visible selected-seat summary
- Checkout form with empty-field validation and an order summary showing the selected seats
- Responsive desktop and mobile layout

## Project Structure

- `home.html` — homepage movie list
- `detail.html` — movie detail page
- `navigation.html` — shared navigation menu
- `ticket.html` — seat selection page
- `checkout.html` — order checkout form
- `README.md` — project setup and documentation entry point

## Run Locally

1. Clone the repository:

```bash
git clone https://github.com/jiang123939/cinema-frontend
```

2. Open the project folder.
3. Start the app:
   - Option A: Open `home.html` directly in a browser.
   - Option B: In VS Code, right-click `home.html` and choose **Open with Live Server**.
   - Option C: Run a local server:

```bash
python -m http.server 5500
```


```text
http://127.0.0.1:5500/home.html
```

## Verification

1. Open `home.html` — movie cards should render.
2. Click a movie — should navigate to `detail.html` with mock data.
3. Open `ticket.html` — seat grid should render, clicking seats toggles selection, and the summary lists the chosen seat numbers.
4. Confirming tickets navigates to `checkout.html` with the selected seats shown in the order summary.
5. Opening `checkout.html` without seats shows a no-seats warning; submitting an empty form shows `Please fill in all fields`.

## Documentation

Kreo PM Knowledge Base articles:

- `01 Project overview`
- `02 Architecture and data model`
- `03 API contract`
- `04 Local setup and troubleshooting`
- `05 Verification and release checklist`
- `06 Decision record`

## Branching Workflow

- `main` — checked release
- `develop` — ongoing integration
- `feature/...` — individual feature or documentation changes

## Related PM Tasks

JIANG1-3, JIANG1-4, JIANG1-6, JIANG1-7, JIANG1-8, JIANG1-9, JIANG1-10.
