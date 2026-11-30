# Mosaic Café

[![Live Site](https://img.shields.io/badge/Live_Site-Visit_Mosaic_Café-183928?style=for-the-badge&logo=googlechrome&logoColor=white)](https://mosaic-cafe-india.sunsetbonus32.chatgpt.site)

An immersive café website that combines animated drink showcases, realistic menu photography, custom drink options, and a searchable 76-item food and beverage catalogue.

## Technology

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111)
![Cloudflare](https://img.shields.io/badge/Cloudflare_Edge-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![D1](https://img.shields.io/badge/D1_Database-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## Highlights

- Six animated drink experiences with pointer tilt, floating motion, and keyboard navigation
- Drink customisation for size, milk, ice, sweetness, add-ons, and quantity
- Searchable 76-item menu across coffee, tea, juices, burgers, quick bites, pasta, mains, pizza, and desserts
- A distinct product image for every menu item
- Category filters and responsive menu cards
- Demonstration shopping bag with quantity controls and total calculation
- Responsive layouts for desktop, tablet, and mobile
- Isolated deployment configuration with a dedicated D1 database binding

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

## Live website

[mosaic-cafe-india.sunsetbonus32.chatgpt.site](https://mosaic-cafe-india.sunsetbonus32.chatgpt.site)

## Notes

- The shopping bag and checkout are demonstrations and do not process real orders or payments.
- The deployment database is isolated from other projects and is reserved for future persistent menu, order, or customer data.

## License

This project is provided for the Mosaic Café website and its authorised use.
