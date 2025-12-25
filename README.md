# Moaren Home - Premium Home Textiles Landing Page

![Moaren Home](https://www.genspark.ai/api/files/s/4fDznvSL)

**Live The Difference**

A sophisticated, luxury e-commerce landing page for Moaren Home, showcasing premium towels and bed sheets with elegant design and modern functionality.

---

## 🏢 Company Information

- **Company:** Moaren Group LLC
- **Brand:** Moaren Home
- **Address:** 14 Hillsdale Rd, East Brunswick, NJ 08816
- **Phone:** +1 (717) 722-9661
- **Tagline:** "LIVE THE DIFFERENCE"

---

## 🎨 Brand Identity

### Colors
- **Forest Green:** #174127 (Primary brand color)
- **Pantone 280C Blue:** #012169 (Secondary brand color)
- **Black:** #000000
- **Gold Accent:** #d4af37 (For premium highlights)

### Typography
- **Serif Font:** Playfair Display (headings, logo)
- **Sans-serif Font:** Lato (body text)

### Logo
- Elegant M monogram above brand name
- Available at: `https://www.genspark.ai/api/files/s/4fDznvSL`

---

## ✨ Features Implemented

### 1. **Hero Section**
- Full-screen gradient hero with large centered brand logo
- Logo in elegant white rounded box with glass-morphism effect
- Original colored logo (green forest theme)
- Animated "LIVE THE DIFFERENCE" tagline
- Dual call-to-action buttons
- Scroll indicator animation
- Responsive design for all devices

### 2. **About Section**
- Company overview and brand story
- Feature grid highlighting:
  - Premium Quality
  - Comfort First
  - Exceptional Craftsmanship
  - Sustainable Choice
- Fade-in animations on scroll

### 3. **Products Showcase**
Complete product catalog with elegant cards:
- **Bath Towels** - Luxuriously soft and absorbent
- **Bath Sheets** - Extra-large coverage
- **Kitchen Towels** - Durable and stylish
- **Hand Towels** - Elegant essentials
- **Towel Sets** - Complete collections (Best Value)
- **Beach Towels** - Oversized for summer
- **Bed Sheets** - Silky smooth sanctuary (New)

Features:
- High-quality product photography
- Premium badges (Premium, Luxury, Best Value, New)
- Hover animations
- "Inquire Now" CTAs
- Background overlay for brand consistency

### 4. **Why Choose Us Section**
- Gradient background with brand colors
- Four key differentiators:
  - Quality Assurance
  - Fast Delivery
  - Customer Support
  - Satisfaction Guarantee
- Glass-morphism card effects

### 5. **Contact Section**
- **Contact Information Cards:**
  - Physical address with map marker
  - Phone number (clickable)
  - Business hours
  
- **Contact Form:**
  - Name (required)
  - Email (required with validation)
  - Phone (auto-formatting)
  - Product interest dropdown
  - Message textarea (required)
  - Submit with success/error feedback

### 6. **Navigation & Footer**
- **Fixed Header:**
  - Original colored brand logo (60px height)
  - Smooth scroll navigation
  - Mobile hamburger menu
  - Call-to-action button
  - Shadow effect on scroll

- **Brand Section:**
  - Large centered logo in white rounded box (180px height)
  - Original colored logo visible
  - Gradient background with brand colors
  - Positioned before footer for maximum impact

- **Footer:**
  - Large colored logo in white rounded box (100px height)
  - Original green logo clearly visible on dark background
  - Company information and tagline
  - Quick links to all sections
  - Product categories navigation
  - Full contact details
  - Copyright notice

### 7. **Interactive Features**
- Smooth scrolling to sections
- Back-to-top button (appears on scroll)
- Mobile-responsive menu
- Form validation
- Phone number auto-formatting
- Intersection Observer animations
- Active navigation highlighting
- Image lazy loading

---

## 📁 Project Structure

```
moaren-home/
├── index.html          # Main landing page
├── css/
│   └── style.css      # All styles with brand colors
├── js/
│   └── script.js      # Interactive features
├── images/
│   └── logo.png       # Moaren Home logo (local)
├── README.md          # Project documentation
├── DEPLOY.md          # Deployment instructions
└── .gitignore         # Git ignore file
```

---

## 🚀 Current Functional URIs

### Main Pages
- **Home:** `/` or `index.html`
  - Full landing page experience

### Navigation Sections
- **Home Section:** `#home`
- **About Section:** `#about`
- **Products Section:** `#products`
- **Contact Section:** `#contact`

### Interactive Elements
- **Phone Call:** `tel:+17177229661`
- **Navigation Links:** Smooth scroll to sections
- **Contact Form:** Client-side validation (ready for backend integration)

---

## 🎯 Technologies Used

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with:
  - CSS Grid & Flexbox
  - CSS Variables
  - Animations & Transitions
  - Media Queries (responsive design)
- **JavaScript (Vanilla)** - Interactive features:
  - DOM manipulation
  - Event handling
  - Intersection Observer API
  - Form validation

### External Libraries (CDN)
- **Google Fonts** - Playfair Display & Lato
- **Font Awesome 6.4.0** - Icons

---

## 📱 Responsive Design

Fully optimized for:
- ✅ Desktop (1200px+)
- ✅ Laptop (992px - 1199px)
- ✅ Tablet (768px - 991px)
- ✅ Mobile (320px - 767px)

### Breakpoints
- `@media (max-width: 768px)` - Tablet & mobile adjustments
- `@media (max-width: 480px)` - Small mobile optimizations

---

## 🔧 Features Not Yet Implemented

### Backend Integration
1. **Contact Form Submission**
   - Server-side form processing
   - Email notifications
   - Database storage of inquiries
   - CAPTCHA spam protection

2. **E-commerce Functionality**
   - Shopping cart system
   - Product detail pages
   - Checkout process
   - Payment gateway integration
   - Order management

3. **Content Management**
   - Admin panel for product management
   - Image upload system
   - Inventory tracking
   - Price management

4. **Customer Features**
   - User accounts & authentication
   - Order history
   - Wishlist functionality
   - Product reviews & ratings

5. **Analytics & SEO**
   - Google Analytics integration
   - Search engine optimization
   - Social media integration
   - Newsletter subscription

---

## 🎨 Customization Guide

### Changing Brand Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --forest-green: #174127;  /* Primary color */
    --pantone-blue: #012169;  /* Secondary color */
    --gold: #d4af37;          /* Accent color */
}
```

### Updating Logo
Replace logo URL in `index.html`:
```html
<img src="YOUR_LOGO_URL" alt="Moaren Home Logo">
```

### Adding Products
Add new product cards in the products section:
```html
<div class="product-card">
    <div class="product-image">
        <div class="product-badge">New</div>
        <i class="fas fa-icon-name product-icon"></i>
    </div>
    <div class="product-content">
        <h3 class="product-title">Product Name</h3>
        <p class="product-description">Description</p>
        <a href="#contact" class="product-link">Inquire Now <i class="fas fa-arrow-right"></i></a>
    </div>
</div>
```

---

## 📝 Recommended Next Steps

### Phase 1: Backend Development
1. Set up backend server (Node.js/Express or similar)
2. Implement contact form API endpoint
3. Configure email service (SendGrid, Mailgun, etc.)
4. Add form data storage (database)

### Phase 2: E-commerce Features
1. Create product database schema
2. Build product detail pages
3. Implement shopping cart functionality
4. Integrate payment gateway (Stripe, PayPal)
5. Add order management system

### Phase 3: User Experience
1. Add product image gallery
2. Implement product filtering & search
3. Create customer account system
4. Add product reviews & ratings
5. Implement live chat support

### Phase 4: Marketing & SEO
1. Optimize for search engines
2. Add social media integration
3. Implement email marketing
4. Create blog section
5. Add Google Analytics

### Phase 5: Advanced Features
1. Multi-language support
2. Currency conversion
3. Wishlist functionality
4. Product recommendations
5. Loyalty program

---

## 🌐 Deployment Instructions

### Option 1: Deploy to Publish Tab
For quick deployment, use the **Publish tab** in your development environment:
1. Click on the **Publish** tab
2. Review your files
3. Click **Publish** to deploy
4. Your site will be live with a public URL

### Option 2: GitHub Pages
1. Create a GitHub repository
2. Push all files to the repository
3. Go to Settings → Pages
4. Select branch and root folder
5. Save and get your live URL

### Option 3: Netlify
1. Sign up at netlify.com
2. Drag and drop your project folder
3. Or connect to GitHub repository
4. Automatic deployment on push
5. Free SSL certificate included

### Option 4: Vercel
1. Sign up at vercel.com
2. Import from GitHub
3. Or use Vercel CLI: `vercel --prod`
4. Automatic deployment
5. Free hosting with custom domain

### Option 5: Traditional Hosting
1. Purchase hosting (Bluehost, HostGator, etc.)
2. Use FTP client (FileZilla)
3. Upload files to public_html
4. Configure domain settings
5. Test live site

---

## 🔒 Browser Compatibility

Tested and compatible with:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

---

## 📄 License

© 2024 Moaren Home - Moaren Group LLC. All rights reserved.

---

## 👨‍💻 Development Notes

### Performance Optimizations
- Lazy loading for images
- CSS animations optimized for 60fps
- Minimal JavaScript for fast load times
- CDN-hosted external libraries
- Compressed and minified assets (for production)

### Accessibility Features
- Semantic HTML structure
- ARIA labels where needed
- Keyboard navigation support
- Focus indicators
- Alt text for images
- Color contrast compliance

### Best Practices Implemented
- Mobile-first responsive design
- Clean, maintainable code
- Cross-browser compatibility
- SEO-friendly markup
- Progressive enhancement
- Graceful degradation

---

## 📞 Support

For questions or support regarding this website:
- **Phone:** +1 (717) 722-9661
- **Address:** 14 Hillsdale Rd, East Brunswick, NJ 08816

---

**Built with ❤️ for Moaren Home - Where Quality Meets Elegance**