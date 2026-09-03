# Copilot Instructions for Shiv Computer Center Website

## Purpose
This guide helps AI assistants and developers maintain, update, and improve the Shiv Computer Center business website while ensuring quality, accuracy, and professionalism.

## Core Principles

### 1. Business Integrity
- **Never fabricate information** - Use only verified business data
- **No fictional claims** - Don't invent services, certifications, or awards
- **Accurate contact info** - Keep phone, email, and WhatsApp current
- **Truthful testimonials** - Only include real customer feedback (currently none provided)
- **Honest capabilities** - Present services exactly as provided

### 2. Professional Standards
- Maintain corporate branding consistency
- Use professional tone and language
- Ensure mobile-first responsive design
- Keep accessibility standards (WCAG 2.1 Level AA minimum)
- Optimize for performance (page load < 3 seconds)
- Follow SEO best practices

### 3. Code Quality
- Write clean, maintainable HTML5/CSS3/JavaScript
- Use semantic HTML
- Avoid unnecessary dependencies
- Include comments for complex logic
- Test on multiple devices before committing

## Website Structure

### Pages
1. **index.html** - Homepage with hero section, services overview, CTA buttons
2. **services.html** - Detailed service descriptions
3. **contact.html** - Contact form and location information

### Directories
- `/css/` - Stylesheets (style.css, responsive.css)
- `/js/` - JavaScript (main.js, navigation.js)
- `/assets/` - Images, icons, favicon
  - `/logo/` - Logo and favicon
  - `/images/` - Background images, service images
  - `/icons/` - SVG service icons

## Content Update Guidelines

### Services Section
When updating services:
```
ACTUAL SERVICES (Verified):
- Computer Hardware & Networking
- Branded & Assembled PCs
- CCTV Camera Installation
- CCTV Repair & Maintenance
- Printer Repair
- Laptop Repair
- System Updates & Maintenance
- Data Recovery
- AMC Services
- Cartridge & Toner Refilling
- Fiber Splicing
- New CCTV Installation
```

### Contact Information
Keep these fields current:
- **WhatsApp:** 99277-27294
- **Phone:** 83519-91141
- **Email:** shivcomputercenter6@gmail.com
- **Address:** Near Rotary Chowk, Sai Road, Baddi, Himachal Pradesh - 173205

## Design Maintenance

### Typography
- **Headlines:** Clean, bold, high contrast
- **Body Text:** 16px minimum for accessibility
- **Line Height:** 1.6 for readability
- **Color Contrast:** 7:1 for WCAG AAA compliance

### Color Palette (to be defined)
When establishing colors:
- Primary: Professional blue/tech color
- Secondary: Accent color for CTAs
- Background: Clean white/light gray
- Text: Dark gray/charcoal
- Ensure sufficient contrast ratios

### Spacing
- Use consistent 16px base grid
- Maintain rhythm with multiples of 8px
- Adequate whitespace for readability
- Mobile padding: 16px; Desktop: 24-32px

### Responsive Breakpoints
```css
/* Mobile First Approach */
320px  - Extra small devices
480px  - Small devices
768px  - Tablets
1024px - Desktop
1440px - Large desktop
```

## Component Standards

### Buttons
- **Call Now Button:** Phone number as href `tel:83519-91141`
- **WhatsApp Button:** Opens WhatsApp with preset message
- **Links:** Semantic `<a>` tags with descriptive text
- **Styling:** Clear visual hierarchy, adequate touch targets (44px minimum)

### Navigation
- **Mobile:** Hamburger menu (max-width: 768px)
- **Desktop:** Horizontal menu bar
- **Active state:** Clear visual indicator
- **Keyboard navigation:** Full support with Tab key

### Service Cards
- **Icon:** SVG or icon font
- **Title:** Clear, scannable
- **Description:** Brief, benefit-focused
- **Consistent sizing:** Grid layout
- **Mobile:** Single column, stacked
- **Desktop:** 2-3 column grid

### Forms
- **Clear labels:** Associated with inputs via `for` attribute
- **Validation:** Client-side feedback
- **Accessibility:** ARIA labels where needed
- **Mobile:** Touch-friendly input sizes

## SEO Guidelines

### Meta Tags (Must Have)
```html
<meta name="description" content="..." />
<meta name="keywords" content="..." />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="author" content="Shiv Computer Center" />
<meta name="robots" content="index, follow" />
```

### Open Graph (Social Sharing)
```html
<meta property="og:title" content="..." />
<meta property="og:description" content="..." />
<meta property="og:type" content="website" />
<meta property="og:url" content="..." />
```

### Structured Data
- Implement LocalBusiness schema for Google
- Include business address, phone, hours
- Add service schema for each service

### URL Structure
- Use descriptive, SEO-friendly URLs
- Lowercase with hyphens: `/services/printer-repair`
- Include target keywords naturally
- Maintain consistent structure

## Performance Checklist

- [ ] Page load time < 3 seconds (Core Web Vitals)
- [ ] Images optimized (compressed, right format)
- [ ] CSS/JS minified in production
- [ ] No render-blocking resources
- [ ] Mobile score 90+ (Lighthouse)
- [ ] Desktop score 90+ (Lighthouse)
- [ ] SEO score 90+ (Lighthouse)
- [ ] Accessibility score 90+ (Lighthouse)

## Accessibility Standards

### WCAG 2.1 Level AA Compliance
- [ ] Sufficient color contrast (4.5:1 for text)
- [ ] Keyboard navigation fully supported
- [ ] Images have alt text
- [ ] Form labels properly associated
- [ ] Heading hierarchy maintained (H1 > H2 > H3)
- [ ] ARIA labels for complex components
- [ ] Focus indicators visible
- [ ] No automatic audio/video playback

## Testing Checklist

### Before Committing Changes
1. **Cross-browser testing:**
   - Chrome/Edge (latest)
   - Firefox (latest)
   - Safari (latest)

2. **Mobile devices:**
   - iPhone (various sizes)
   - Android phones
   - Tablets (iPad, Android)

3. **Functionality:**
   - All links working
   - WhatsApp/Phone buttons functional
   - Forms submitting correctly
   - Navigation working on mobile/desktop

4. **Performance:**
   - Run Lighthouse audit
   - Check Core Web Vitals
   - Test on 3G connection

5. **Accessibility:**
   - Tab through all elements
   - Test with screen reader
   - Check color contrast
   - Verify heading hierarchy

## Git Workflow

### Commit Messages
Use clear, descriptive commit messages:
```
Format: [Type] Brief description

Types:
- feat:  New feature or page
- fix:   Bug fix
- perf:  Performance improvement
- style: CSS/styling changes
- docs:  Documentation updates
- refactor: Code structure improvements

Example:
feat: Add CCTV services section with detailed descriptions
fix: Correct responsive navigation on mobile devices
perf: Optimize hero image for faster loading
```

### Pull Requests
When submitting changes:
- Describe what changed and why
- Reference any related issues
- Confirm testing completed
- Ensure no fabricated information added

## Analytics & Monitoring (Future)

When implementing analytics:
- Track visitor behavior (non-invasive)
- Monitor form submissions
- Track button clicks (Call/WhatsApp)
- Respect user privacy
- Include privacy policy

## Maintenance Schedule

### Weekly
- Monitor contact form submissions
- Check for broken links

### Monthly
- Review analytics
- Update content if needed
- Security updates

### Quarterly
- Run full Lighthouse audit
- Review mobile usability
- Check SEO performance
- Update business information if changed

## Emergency Contacts

For urgent website issues:
- **WhatsApp:** 99277-27294
- **Phone:** 83519-91141
- **Email:** shivcomputercenter6@gmail.com

## References

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [Google SEO Starter Guide](https://developers.google.com/search/docs)
- [Web Vitals Guide](https://web.dev/vitals/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [Accessibility Guidelines](https://www.a11y-101.com/)

---

**Version:** 1.0
**Last Updated:** September 2026
**Status:** Active