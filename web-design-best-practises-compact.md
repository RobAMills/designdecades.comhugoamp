# Web Design Best Practices - Token-Efficient Rules

## 1. TYPOGRAPHY
- **H1**: 32-48px, bold, one per page
- **H2**: 24-32px, bold
- **H3**: 18-24px
- **Body**: 14-16px desktop, 1.5 line-height
- **Max 2-3 fonts per site**

## 2. SPACING (White Space)
- **Section gaps**: 40-60px desktop
- **Padding increments**: 8px, 16px, 24px, 32px
- **Substantial space around CTAs**

## 3. COLOR
- **Limit to 3-5 colors**
- **Text contrast**: 4.5:1 minimum (WCAG AA)
- **Never rely on color alone for information**

## 4. RESPONSIVE BREAKPOINTS
- **Mobile**: 375px-480px
- **Tablet**: 481px-768px
- **Desktop**: 769px+
- **Mobile-first design**
- **12-column grid desktop**

## 5. NAVIGATION
- **Top horizontal**: 5-12 items
- **Hamburger menu below 768px**
- **Highlight current page**
- **Breadcrumbs on nested pages**

## 6. CALL-TO-ACTION
- **44px minimum height**
- **Contrasting color**
- **Action text** ("Sign Up Now" not "Submit")
- **Above fold + repeat lower**
- **One primary CTA per section**
- **Substantial surrounding white space**

## 7. FORMS
- **Single column layout**
- **Visible labels** (not placeholder-only)
- **Clear required/optional indicators**
- **Inline validation feedback**
- **Mobile-appropriate input types**

## 8. ACCESSIBILITY (WCAG AA)
- **4.5:1 text contrast**
- **Keyboard navigation** (logical tab order)
- **Semantic HTML** (H1-H3, nav, main, article)
- **Alt text** for content images
- **Visible focus indicators**
- **Skip links** for keyboard users

## 9. IMAGES
- **Max-width: 100%, height: auto**
- **Descriptive alt text** (or alt="" if decorative)
- **Optimize for web** (WebP, JPEG, compressed)
- **Lazy loading** below fold

## 10. FOOTER
- **Business info**: name, address, phone, email
- **Legal links**: privacy, terms
- **Secondary navigation**
- **One CTA** (contrasting color)
- **Social links**
- **Mobile: stack vertically**

## 11. COMMON MISTAKES TO AVOID
- ❌ Low contrast text
- ❌ More than 3 fonts
- ❌ Inconsistent spacing
- ❌ Multiple primary CTAs
- ❌ Poor mobile responsiveness
- ❌ Forms without visible labels
- ❌ Line length > 75 characters
- ❌ Text smaller than 14px
- ❌ No alt text on images
- ❌ Unaligned elements

## 12. LLM PROMPT TEMPLATE (Minimal)

*When requesting design from Claude/LLM, include:*

```
Design [section] for [device]. 

Layout: [description]
Colors: [hex codes]
Font: [serif/sans-serif]
Primary CTA: "[exact button text]"

Rules:
- WCAG AA contrast (4.5:1)
- 1.5 line-height body
- 44px min button size
- Single-column forms
- Mobile responsive 375px minimum
```

## 13. QUICK CHECKLIST
- [ ] 4.5:1 contrast verified
- [ ] Single primary CTA per section
- [ ] Responsive 375px-1920px
- [ ] Body text 14-16px, 1.5 line-height
- [ ] 44px+ buttons
- [ ] Single-column forms
- [ ] Keyboard navigation works
- [ ] Alt text on images
- [ ] Tested mobile/tablet/desktop
- [ ] Consistent spacing (8px grid)

---
**Use this with LLMs to save tokens. Reference by rule number ("Follow rule 6") instead of re-explaining.**
