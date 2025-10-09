# Semantic HTML Form Implementation

## Project Description
This repository contains a semantic HTML form implementation following best practices for accessibility, structure, and functionality. The form demonstrates proper use of semantic HTML5 elements, form structure, and accessibility features.

## Form Purpose
The user registration form is designed to collect comprehensive user information through an accessible interface. It includes sections for personal information, contact details, account settings, and user preferences.

## Form Sections

### 1. Personal Information
- First name (required)
- Last name (required)
- Date of birth (required)
- Email address 
- Gender identity
- Country
- ZIP/Postal code
- Preferred contact time 

### 2. Preferences and interests 
- Favourite colour
- Experience level
- Birth month
- Interests
- Password creation and confirmation 


### 4. Feedback and additional details 
- Tell us about yourself
- Suggestions for improvement 

## File Structure

## Implementation Approach

### Semantic HTML Principles
- Used semantic HTML5 elements (`header`, `main`, `footer`, `nav`, `fieldset`, `legend`)
- Applied proper document structure 
- Implemented ARIA roles and attributes for enhanced accessibility

### Form Structure
- Organized form into logical sections using `fieldset` and `legend` elements
- Implemented proper labeling for all form controls
- Used appropriate input types for better user experience and validation
- Included both required and optional fields with clear indicators

### Accessibility Features
- Added `aria-required` attributes for required fields
- Implemented proper label associations
- Included screen reader-friendly content
- Used semantic markup for better screen reader interpretation

### Validation and User Experience
- Applied HTML5 form validation attributes
- Included helpful instructions for complex fields
- Implemented appropriate input type 

## How to Use/View the Form

### Local Viewing
1. Clone or download the repository
2. Open `index.html` in any modern web browser
3. The form is ready for interaction and testing

### GitHub Pages (Optional)
If deployed via GitHub Pages:
1. Navigate to the repository settings
2. Enable GitHub Pages for the main branch
3. Access the form via the provided GitHub Pages URL# 🎨 Form Styling Assignment

## 📌 Project Overview
This project is a **semantic HTML form** styled with **modern CSS**.  
It demonstrates mastery of CSS properties including typography, layout, spacing, color management, responsive design, and interactive states.  

---

## 🖌 Styling Approach
The CSS was structured to ensure readability, reusability, and maintainability:  
- **CSS Variables** (`:root`) were used for color management, making it easy to update the palette.  
- **Box Model Principles** were applied for consistent spacing (margins, padding, borders).  
- **Flexbox** was used for checkbox and radio alignment.  
- **Pseudo-classes** (`:hover`, `:focus`, `:active`) provide interactive feedback.  
- **Transitions** ensure smooth state changes.  
- **Media Queries** improve responsiveness on smaller screens.  

---

## 🎨 Color Palette

**Primary Colors**
- Primary Blue: `#2563eb`
- Primary Dark: `#1e40af`
- Primary Light: `#3b82f6`

**Neutral Colors**
- Background: `#f9fafb`
- White: `#ffffff`
- Text Dark: `#1f2937`
- Text Light: `#6b7280`
- Border: `#d1d5db`
- Border Focus: `#2563eb`

**Status Colors**
- Success: `#10b981`
- Error: `#ef4444`
- Warning: `#f59e0b`

**Accent Colors**
- Accent Purple: `#8b5cf6`
- Accent Pink: `#ec4899`

---

## 📝 Design Decisions
- **Form Container**: Centered on the page, with max-width `600px`, white background, padding, rounded corners, and box-shadow for visual depth.  
- **Typography**: Clear hierarchy with bold headings, medium-weight labels, and lighter placeholder text.  
- **Inputs**: Full-width, padded, rounded corners with border & shadow focus indicators.  
- **Buttons**: Submit uses the primary color scheme (blue), reset uses the accent scheme (purple/pink). Both include hover and active states.  
- **Fieldsets**: Group related inputs with borders, legends styled for hierarchy.  
- **Checkboxes & Radios**: Aligned using flexbox, enlarged slightly for accessibility.  
- **Responsive**: On small screens, inputs remain full width and checkboxes stack vertically.  

---

## ✨ Features Implemented
- ✅ CSS variables for maintainable theming  
- ✅ Custom form container with shadow and rounded corners  
- ✅ Styled text inputs, selects, textareas, file upload, and date/time inputs  
- ✅ Custom hover, focus, and active states with transitions  
- ✅ Flexbox alignment for checkboxes and radio buttons  
- ✅ Consistent typography and placeholder styling  
- ✅ Responsive design for mobile usability  

---

## 🖼️ Screenshots of Styled Form

### Personal Information Section
![Screenshot - Personal Info](screenshots/personal-info.png)  
*Styled inputs for name, email, date of birth, age, gender, and profile photo upload.*

---

### Contact & Address Section
![Screenshot - Contact Info](screenshots/contact-info.png)  
*Styled inputs for email, phone, website, address, city, country, ZIP code, and contact time.*

---

### Preferences & Interests
![Screenshot - Preferences](screenshots/preferences.png)  
*Dropdowns for favourite color, experience, and multiple select for interests, plus styled password fields.*

---

### Feedback Section
![Screenshot - Feedback](screenshots/feedback.png)  
*Textarea fields styled consistently with other inputs, with placeholder text and focus states.*

---

### Checkboxes & Buttons
![Screenshot - Buttons](screenshots/buttons.png)  
*Checkboxes and reset/submit buttons styled with hover/active states. Reset uses accent colors, submit uses primary colors.*

---

## 🌍 Browser Compatibility
Tested in:  
- Google Chrome ✅  
- Mozilla Firefox ✅  
- Microsoft Edge ✅  
  



