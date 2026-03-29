# Personal Portfolio

## Current State
- Hero has "Open to work" badge with green dot pulsing animation
- Quick Facts includes Krishaweb entry
- Skills/Services cards have no external links
- Service icons: some may be broken (contentful slug, cpanel slug may have changed on simpleicons CDN)
- BlogSection on homepage shows all posts with no limit
- BlogSection has no "View All" button
- ACF JSON files exist but need updating for new fields

## Requested Changes (Diff)

### Add
- "View All Posts" button at bottom of BlogSection on homepage (navigates to /blog)
- More informative Quick Facts: Available for Freelance, WordPress Core Contributor, WordCamp Speaker/Organiser, Open Source Contributor, Remote/Global Client Base
- Clickable links on skill/service cards (optional—add a subtle "Learn More" or link to #contact or relevant URL)
- Interactive hero enhancements: animated typing text for role, floating tech badges, or animated background particles

### Modify
- Hero: remove the "Open to work" status badge (the bottom-right card with green dot + "Open to work" text)
- Quick Facts: replace Krishaweb entry with 3-4 better entries (Freelance Available, WordCamp Organiser, Open Source Contributor, Remote Work Ready)
- BlogSection on homepage: limit to 3 posts, show "View All Posts" button below grid
- BlogSection on /blog page: show all posts (no limit), no "View All" button needed
- Service icons: fix all 8 to use reliable devicon or simpleicons URLs:
  - WordPress Development → simpleicons wordpress/21759B ✓
  - WooCommerce & eCommerce → simpleicons woocommerce/96588A ✓
  - Shopify & Wix → simpleicons shopify/96BF48 ✓
  - HTML/CSS Frameworks → devicons tailwindcss ✓
  - React.js & Next.js → simpleicons react/61DAFB ✓
  - AI & Automation → devicons for n8n or use make.com icon
  - Headless CMS → use contentstack devicon or a CMS icon (contentful slug → verify or use devicon)
  - DevOps & Hosting → use a server/cloud icon; cpanel simpleicons may have changed slug

### Remove
- "Open to work" hero badge (the absolute-positioned bottom-right div in the hero card)
- Krishaweb from Quick Facts defaultQuickFacts array

## Implementation Plan
1. In HeroSection: remove the `<div className="absolute bottom-6 right-6 ..."` block containing status text
2. Add hero interactivity: animated typewriter for role titles cycling through ["Full-Stack Developer", "WordPress Expert", "React Developer", "AI Automation Builder"]
3. In defaultQuickFacts array: replace Krishaweb entry, update to: Based in India, 8+ Years Experience, Freelance Available, WordPress Community Organiser, WordCamp Speaker, Remote-Friendly
4. Fix service icon URLs — switch from simpleicons CDN (unreliable for some slugs) to:
   - Use devicons CDN for all 8 service icons (more stable)
   - Specific URLs confirmed: devicon icons for wordpress, woocommerce, shopify, tailwindcss, react, n8n, express (or use react for headless), cpanel alternatives
5. In SkillsSection/service cards: wrap each card with a subtle clickable link (data-ocid) pointing to #contact scroll
6. In BlogSection: accept a `limit` prop; when on homepage pass `limit={3}`, on /blog page pass no limit
7. Add "View All Posts" button below the 3 blog posts on homepage
8. Update ACF JSON files to reflect Quick Facts structure changes
