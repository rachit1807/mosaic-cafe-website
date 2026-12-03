# Mosaic Café

[![Live Website](https://img.shields.io/badge/Live_on_Vercel-Open_Mosaic_Café-183928?style=for-the-badge&logo=vercel&logoColor=white)](https://mosaic-cafe-website.vercel.app/)


An immersive café website that combines animated drink showcases, realistic menu photography, custom drink options, and a searchable 76-item food and beverage catalogue.

## Technology

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## Highlights

- Six animated drink experiences with pointer tilt, floating motion, and keyboard navigation
- Drink customisation for size, milk, ice, sweetness, add-ons, and quantity
- Searchable 76-item menu across coffee, tea, juices, burgers, quick bites, pasta, mains, pizza, and desserts
- A distinct product image for every menu item
- Category filters and responsive menu cards
- Shopping bag, itemized checkout bill, reference number, and print / save as PDF
- Responsive layouts for desktop, tablet, and mobile
- Lightweight static frontend with no build step

## Project structure

```text
dist/
├── index.html       # Website structure
├── styles.css       # Layout, motion, and responsive design
├── app.js           # Menu data and interactions
└── assets/          # Drink and food imagery
```

## Run locally

From the project root:

```bash
python3 -m http.server 4173 --directory dist
```

Then open [http://127.0.0.1:4173](http://127.0.0.1:4173) in a browser.

## Deployment

The production frontend is hosted on Vercel and automatically deploys from the `main` branch.

**Live website:** [https://mosaic-cafe-website.vercel.app/](https://mosaic-cafe-website.vercel.app/)

For a new Vercel project, import this repository, select **Other** as the framework, and use **dist** as the output directory. No build command or environment variables are required. The included `vercel.json` configures the output directory.

## Checkout

Add menu items or customised drinks to the bag, then select **Checkout · view bill**. The receipt displays invoice details, item quantities, unit prices, line totals, subtotal, CGST, SGST, service charge, and grand total. Use **Print / save bill** to create a clean, white PDF through the browser.

This sample does not collect payments or send orders to a café. Cart and bills last for the current page session. No database is connected and no existing project databases are used.

## License

This project is provided for the Mosaic Café website and its authorised use.
