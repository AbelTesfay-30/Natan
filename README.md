# NATAN - Modern Men's Streetwear eCommerce Website

A fully responsive, modern eCommerce website for NATAN men's clothing brand, built with vanilla HTML, CSS, and JavaScript.

## 🎯 Features

### Core Functionality
- ✅ Fully responsive design (mobile, tablet, desktop)
- ✅ Dynamic product filtering (All, Baggy Jeans, Trousers, New Arrivals)
- ✅ Working shopping cart with add/remove/quantity controls
- ✅ Cart persistence using localStorage
- ✅ Smooth scroll navigation
- ✅ Contact form with validation
- ✅ Mobile-friendly hamburger menu
- ✅ Scroll animations
- ✅ Cart sidebar with overlay

### Sections
1. **Hero Section** - Eye-catching landing with CTA buttons
2. **Featured Products** - 6 products with filtering capability
3. **About NATAN** - Brand story and mission
4. **Customer Reviews** - 3 testimonials with star ratings
5. **Contact Section** - Contact info and validated form
6. **Footer** - Social media links and copyright

## 📁 Project Structure

```
natan-shop/
│
├── index.html          # Main HTML file
├── style.css           # All styling and responsive design
├── script.js           # JavaScript functionality
├── images/             # Product images folder
│   └── README.md       # Image guidelines
└── README.md           # This file
```

## 🚀 Getting Started

### Option 1: Open Directly
Simply open `index.html` in your web browser.

### Option 2: Use Live Server (Recommended)
1. Install Live Server extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Option 3: Python Server
```bash
python -m http.server 8000
```
Then visit: http://localhost:8000

## 🎨 Customization

### Adding Real Product Images
1. Add your product images to the `images/` folder
2. Update the `products` array in `script.js`:

```javascript
const products = [
    {
        id: 1,
        name: 'NATAN Baggy Denim Jeans',
        price: 2500,
        category: 'baggy-jeans',
        image: 'images/baggy-jeans-1.jpg', // Update this
        isNew: true
    },
    // ... more products
];
```

3. Update the product card HTML in `script.js` to use `<img>` tags:

```javascript
productCard.innerHTML = `
    <img src="${product.image}" alt="${product.name}" class="product-image">
    <div class="product-info">
        ...
    </div>
`;
```

### Changing Colors
Edit CSS variables in `style.css`:

```css
:root {
    --primary-color: #000000;      /* Main brand color */
    --secondary-color: #ffffff;    /* Background color */
    --accent-color: #333333;       /* Accent color */
}
```

### Adding More Products
Add new product objects to the `products` array in `script.js`:

```javascript
{
    id: 7,
    name: 'Your Product Name',
    price: 2800,
    category: 'baggy-jeans', // or 'trousers'
    image: '👖',
    isNew: true // or false
}
```

## 📱 Contact Information

- **Phone:** 0942714609
- **Email:** azaheltradingplc@gmail.com
- **Location:** Addis Ababa, Ethiopia

## 🛠️ Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Animations)
- Vanilla JavaScript (ES6+)
- LocalStorage API
- Intersection Observer API

## ✨ Key Features Explained

### Product Filtering
Click filter buttons to show specific categories. The "New Arrivals" filter shows products marked with `isNew: true`.

### Shopping Cart
- Click "Add to Cart" to add products
- Cart icon shows total item count
- Click cart icon to open sidebar
- Adjust quantities with +/- buttons
- Remove items with trash icon
- Cart data persists in browser localStorage

### Form Validation
Contact form validates:
- All fields are required
- Email format (example@domain.com)
- Phone number (10 digits)

### Responsive Design
- Desktop: Full navigation, multi-column layouts
- Tablet: Adjusted grid layouts
- Mobile: Hamburger menu, single-column layouts

## 🎯 Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Opera

## 📝 Notes

- Currently uses emoji placeholders for product images
- Checkout functionality shows notification (implement payment gateway as needed)
- Social media links are placeholder (#) - update with actual URLs
- Form submission shows success message (implement backend as needed)

## 🚀 Deployment

### Deploy to GitHub Pages
1. Create a GitHub repository
2. Push your code
3. Go to Settings > Pages
4. Select main branch
5. Your site will be live at: `https://yourusername.github.io/repository-name`

### Deploy to Netlify
1. Drag and drop the project folder to Netlify
2. Or connect your GitHub repository
3. Site will be live instantly

## 📄 License

This project is created for NATAN clothing brand.

## 👨‍💻 Developer Notes

- Clean, commented code for easy maintenance
- No external dependencies or frameworks
- Optimized for performance
- SEO-friendly structure
- Accessibility considerations included

---

**Built with ❤️ for NATAN - Modern Men's Streetwear**
