# Yaswanth Infotech — Organica Organic Grocery eCommerce Website

A fully responsive organic fruit and vegetable eCommerce website built by **Yaswanth Infotech** with HTML, CSS and JavaScript. It works on all devices and is used for learning and client demos.

## Live demo

**[https://organica-yaswanthinfotech.vercel.app/](https://organica-yaswanthinfotech.vercel.app/)**

## Preview

![Organica desktop preview](./readme-images/desktop.png "Desktop preview")

## Pages

- **Home (`index.html`):** complete. Includes the "All Organic Products" hero, "Up To 50% Off" banner, trendy products, trusted partners, client feedback and newsletter sign-up.
- **Product details (`product-details.html`):** complete.
- **Shop, cart, checkout, blog, about, contact, wishlist and 404:** the HTML files exist but are currently empty. Their stylesheets are in `assets/css/`, so these pages can be built out next.

## Project structure

```
.
├── index.html           # Home page
├── product-details.html # Product details page
├── shop.html, cart.html, checkout.html, blog.html, about.html,
│   contact.html, whishlist.html, 404.html   # Pages still to build
├── assets/
│   ├── css/             # Stylesheets, one per page plus main.css
│   ├── images/          # Hero, product, testimonial and icon images
│   └── js/
│       └── script.js    # Front-end behaviour
├── essential files/     # Design notes: style guide and page text
├── favicon.svg
├── readme-images/       # Screenshots used in this README
└── README.md
```

## Design reference

`essential files/style-guide.md` lists the colour variables and fonts used on the site. `essential files/index.txt` holds the page text notes.

## Run it locally

No build step or dependencies are needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/KoriviYaswanth2005/Organica-yaswanthinfotech.git
   cd Organica-yaswanthinfotech
   ```
2. Open `index.html` in a browser, or serve the folder with VS Code Live Server.

## Customising

- **Brand name and text:** edit the header, hero and footer in `index.html`. The page title currently reads "Sumani-Organica - Quality organic fruit & vegetables."
- **Colours and fonts:** update the values listed in `essential files/style-guide.md`, then the matching values in `assets/css/`.
- **Product images:** replace the files in `assets/images/` and update the matching `<img>` tags.

## Credits

- **Template:** Organica by Korivi Yaswanth. The original template is free to use and has no stated licence.
- **Adapted by:** Yaswanth Infotech

## Licence

The original template does not state a licence. Confirm usage rights with the original author before publishing or using this site commercially. Changes made by Yaswanth Infotech are © Yaswanth Infotech. All rights reserved.
