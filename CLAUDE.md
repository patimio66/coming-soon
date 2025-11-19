# CLAUDE.md - AI Assistant Guide

## Project Overview

This is an **HTML5 Responsive Coming Soon / Under Construction Template** - a simple, elegant landing page with a countdown timer. The project is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

**Project Type**: Static website template
**Primary Use Case**: Coming soon / under construction landing pages
**Technology Stack**: HTML5, CSS3, JavaScript (moment.js), Bootstrap 4
**License**: CC BY 4.0 (requires attribution)

---

## Repository Structure

```
coming-soon/
├── index.html              # Main HTML file (entry point)
├── styles/
│   └── main.css           # Custom CSS with responsive design
├── scripts/
│   └── bundle.js          # Bundled JavaScript (moment.js + countdown logic)
├── img/
│   └── 247.jpg            # Background image for countdown section
├── README.md              # User-facing documentation
├── LICENSE.md             # CC BY 4.0 license text
├── mockup.jpg             # Preview image for README
└── .gitmodules            # Git submodules configuration
```

---

## Key Files and Their Purpose

### `index.html` (46 lines)
- **Purpose**: Main HTML structure
- **Key Elements**:
  - Bootstrap 4.1.3 grid layout (responsive)
  - Left section: Countdown timer (days, hours, minutes, seconds)
  - Right section: Main info area and social media icons
  - Font Awesome 5 icons for social media
  - Google Fonts: Lato, Muli, Roboto
- **Customization Points**:
  - Lines 25-28: Timer display structure
  - Lines 32-33: Main info container (currently empty)
  - Lines 35-37: Social media links (Facebook, Instagram)

### `styles/main.css` (285 lines)
- **Purpose**: Custom styling and responsive design
- **Key Features**:
  - Mobile-first responsive design (breakpoints: 576px, 768px)
  - Flexbox layout throughout
  - Clip-path polygon effect for left section background
  - Drop shadow effects
  - Font Awesome icon pseudo-elements (::before)
- **Customization Points**:
  - Line 40: Background image path
  - Lines 48-49: Clip-path polygon shape (desktop)
  - Lines 53-54: Clip-path polygon shape (mobile)
  - Lines 246-284: Social media icon definitions

### `scripts/bundle.js` (Line 1 + bundled code)
- **Purpose**: Countdown timer functionality
- **Key Components**:
  - **Line 1**: `var yourDate = "2022-07-01 18:00"` - **CRITICAL CUSTOMIZATION POINT**
  - Moment.js library (bundled)
  - Countdown calculation logic
  - DOM manipulation to update timer display
- **Note**: This is a minified bundle; source code not available in repo

---

## Development Workflow

### Standard Development Process

1. **No Build System Required**
   - This is a static template with no build process
   - Direct editing of HTML, CSS, and JS files
   - Changes are immediately visible when refreshing the browser

2. **Testing Locally**
   ```bash
   # Simple HTTP server options:
   python3 -m http.server 8000
   # OR
   npx serve
   # Then open: http://localhost:8000
   ```

3. **Customization Workflow**
   - Edit countdown date in `scripts/bundle.js:1`
   - Modify content and social links in `index.html`
   - Adjust styling in `styles/main.css`
   - Replace background image in `img/247.jpg`

### Git Workflow

- **Current Branch**: `claude/add-claude-documentation-01KhtuFcxoRcGu9EbXo5MJUu`
- **Commit History**: Clean, focused commits (see recent commits)
- **Branch Strategy**: Feature branches with descriptive names
- **No Pre-commit Hooks**: Direct commits allowed

---

## Key Conventions and Best Practices

### HTML Conventions
- **Indentation**: Mixed (spaces/tabs) - maintain consistency within files
- **Attributes**: Unquoted attribute values (HTML5 style): `<meta charset=UTF-8 />`
- **Comments**: Minimal; structure is self-documenting

### CSS Conventions
- **Methodology**: Component-based styling (no BEM or other methodology)
- **Units**:
  - `em` for font sizes and spacing (relative sizing)
  - `vw/vh` for viewport-based dimensions
  - `px` for borders and fixed dimensions
- **Browser Prefixes**: Webkit prefixes included (-webkit-)
- **Mobile-First**: Base styles for mobile, then media queries for larger screens
- **Header Comment**: Includes project name, version, date, author

### JavaScript Conventions
- **Date Format**: `"yyyy-mm-dd HH:mm"` (24-hour format)
- **Code Style**: Minified bundle; no readable source
- **Global Variable**: `yourDate` exposed at top of file for easy customization

### Responsive Design Breakpoints
```css
/* Mobile: < 576px (base styles) */
@media screen and (max-width: 576px) { ... }

/* Tablet: 576px - 768px */
@media screen and (min-width: 576px) and (max-width: 768px) { ... }

/* Desktop: > 768px (default styles) */
```

---

## Important Constraints and Requirements

### License Requirements (CC BY 4.0)
- **Attribution Required**: Must credit original author
- **Modifications Allowed**: Can adapt and build upon
- **Commercial Use**: Permitted
- **Share-Alike NOT Required**: Can use different license for adaptations
- **Important**: When making changes, indicate modifications were made

### External Dependencies (CDN-hosted)
1. **Bootstrap 4.1.3**: `https://stackpath.bootstrapcdn.com/bootstrap/4.1.3/css/bootstrap.min.css`
2. **Google Fonts**: Lato, Muli (weights 300, 700), Roboto
3. **Font Awesome 5**: `https://kit.fontawesome.com/3c09bcb51a.js`

**Note**: No package.json or npm dependencies; all external resources via CDN

---

## Common Tasks for AI Assistants

### Task 1: Update Countdown Date
```javascript
// File: scripts/bundle.js:1
// Change this line:
var yourDate = "2022-07-01 18:00"
// To desired date (format: yyyy-mm-dd HH:mm)
```

### Task 2: Modify Social Media Links
```html
<!-- File: index.html:35-37 -->
<li class=icon><a class=facebook href="URL_HERE"></a></li>
<li class=icon><a class=instagram href="URL_HERE"></a></li>
<!-- Add more icons: twitter, github, linkedin, youtube, medium, stackoverflow -->
```

### Task 3: Add More Social Icons
Available icons (defined in `styles/main.css:246-284`):
- `.twitter` - Twitter icon
- `.facebook` - Facebook icon
- `.instagram` - Instagram icon
- `.github` - GitHub icon
- `.stackoverflow` - Stack Overflow icon
- `.youtube` - YouTube icon
- `.medium` - Medium icon
- `.linkedin` - LinkedIn icon

Example:
```html
<li class=icon><a class=github href="https://github.com/username"></a></li>
```

### Task 4: Change Background Image
1. Replace `img/247.jpg` with new image
2. Recommended dimensions: 1920x1080 or similar aspect ratio
3. Ensure good contrast with white text overlay

### Task 5: Add Content to Main Info Section
```html
<!-- File: index.html:32-33 -->
<div class=mainInfo>
    <h1>Your Title Here</h1>
    <p class=slogan>Your tagline or description here</p>
</div>
```

---

## Testing Checklist

When making changes, verify:

- [ ] Countdown timer displays correctly
- [ ] Timer updates every second
- [ ] Responsive design works on mobile (< 576px)
- [ ] Responsive design works on tablet (576-768px)
- [ ] Responsive design works on desktop (> 768px)
- [ ] Social media links are functional
- [ ] Background image loads properly
- [ ] Clip-path polygon renders correctly
- [ ] All fonts load from Google Fonts CDN
- [ ] Font Awesome icons display correctly
- [ ] No console errors in browser DevTools

---

## Debugging Tips

### Countdown Timer Not Working
- Check `scripts/bundle.js:1` - ensure date format is correct
- Verify date is in the future
- Check browser console for JavaScript errors
- Ensure moment.js loads successfully

### Styling Issues
- Verify CDN resources load (check Network tab)
- Check CSS specificity conflicts
- Test in different browsers (Chrome, Firefox, Safari)
- Validate responsive breakpoints with DevTools device emulation

### Font Awesome Icons Missing
- Confirm Font Awesome kit loads: `https://kit.fontawesome.com/3c09bcb51a.js`
- Check class names match CSS pseudo-elements
- Verify icon font family: "Font Awesome 5 Brands"

---

## Architecture Notes

### Design Patterns
- **Layout**: Flexbox-based responsive grid
- **Styling**: Component-based CSS (no preprocessor)
- **JavaScript**: Imperative style with moment.js
- **No Framework**: Vanilla JS with utility library only

### Performance Considerations
- All external resources loaded via CDN (cached by browsers)
- Single bundled JS file (no module loading overhead)
- Minimal CSS (5KB uncompressed)
- Single background image (consider optimization if large)

### Browser Compatibility
- Modern browsers (Chrome, Firefox, Safari, Edge)
- IE11+ (Bootstrap 4 baseline)
- Mobile browsers (iOS Safari, Chrome Mobile)
- Uses autoprefixer or manual webkit prefixes

---

## Security Considerations

### Current Security Posture
- **No Backend**: Static files only, no server-side processing
- **No User Input**: No forms or data collection (form elements exist but not functional)
- **External Resources**: CDN-hosted libraries (potential supply chain risk)
- **XSS Risk**: Low (no user-generated content)

### Recommendations for Production
1. Use Subresource Integrity (SRI) for CDN resources
2. Implement Content Security Policy (CSP) headers
3. Serve over HTTPS
4. Regular dependency updates (check CDN versions)

---

## When to Ask for Clarification

As an AI assistant, ask the user for clarification when:

1. **Ambiguous Date Formats**: If countdown date is unclear
2. **Content Requirements**: What text/content to add to main info section
3. **Design Changes**: Significant layout or styling modifications
4. **Icon Selection**: Which social media platforms to include
5. **License Compliance**: If modifications require specific attribution
6. **Build Process**: If user wants to add build tools (webpack, gulp, etc.)
7. **Functionality Additions**: Email capture, analytics, etc.

---

## Quick Reference Commands

```bash
# View structure
ls -la

# Check git status
git status

# Start local server (Python 3)
python3 -m http.server 8000

# View recent commits
git log --oneline -10

# Check current branch
git branch

# View file content
cat index.html

# Search for text
grep -r "pattern" .
```

---

## Resources and Links

- **Original Repository**: https://github.com/nipanimaju/coming-soon
- **Font Awesome Icons**: https://fontawesome.com/v5.15/icons?d=gallery&p=2
- **Bootstrap 4 Docs**: https://getbootstrap.com/docs/4.1/
- **Moment.js Docs**: https://momentjs.com/docs/
- **CC BY 4.0 License**: https://creativecommons.org/licenses/by/4.0/

---

## Version History

- **v1.0** (July 2, 2020): Initial release by Pawel Zuchowski
- **Recent Updates**:
  - Links updated to "AW - Another Way" social media
  - Font Awesome icons corrected
  - Various community contributions merged

---

## Contact and Attribution

**Original Author**: Pawel Zuchowski
**Current Maintainer**: Check repository contributors
**License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
**Donations**: PayPal - paypal.me/nipanimaju

---

*This CLAUDE.md was generated to help AI assistants understand and work with this codebase effectively. Last updated: 2025-11-19*
