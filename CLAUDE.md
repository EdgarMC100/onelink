# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Onelink is a link-in-bio tool where all profile data is stored in the URL itself as a base64-encoded query parameter. The app has two main pages:
- `/` (index.vue) - Form builder for creating profile links
- `/1` (1.vue) - Template renderer for displaying the profile

The data flow is: **Form → Encode to Base64 → URL → Decode → Template Display**

## Development Commands

```bash
# Install dependencies
yarn install
# or
npm install

# Start development server (http://localhost:3000)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Generate static site
npm run generate
```

## Architecture

### Data Encoding System

The core architecture revolves around `utils/transformer.js`, which encodes/decodes profile data:
- **Encoding**: Form data → JSON → Base64 → URL query parameter
- **Decoding**: URL parameter → Base64 decode → JSON → Profile object

Data keys are intentionally abbreviated (single letters) to minimize URL length:
- `n` = name, `d` = description, `i` = image URL
- `f` = Facebook, `t` = Twitter, `ig` = Instagram, `gh` = GitHub, etc.
- `ls` = array of custom links with `l` (label), `i` (icon key), `u` (URL)

### Page Structure

**Form Builder (`pages/index.vue`)**:
- Split view: form (left 2/3) + live preview (right 1/3)
- Reactive data binding with `v-model` for all profile fields
- "Publish" button encodes data and copies shareable URL to clipboard
- "Add demo data" prefills example profile

**Template Renderer (`pages/1.vue`)**:
- Reads `?data=` query parameter from URL
- Decodes via `decodeData()` from transformer
- Passes decoded object to template component

### Component Organization

**AppForm/** - Form input components for the builder:
- `Profile.vue` - Name, description, image inputs
- `SocialLinks.vue` - Social media URL inputs
- `Links.vue` - Draggable custom link builder using vuedraggable

**Templates/** - Display templates (currently only `Simple.vue`):
- Template receives `acc` (account) prop with decoded profile data
- Conditionally renders profile info, social icons, and custom links
- Social links use `nuxt-icon` with Phosphor icon set

**Base/** - Shared UI components:
- `FormSection.vue` - Consistent form section wrapper
- `Loading.vue` - Loading spinner

### Key Dependencies

- **js-base64**: Encode/decode profile data to/from base64
- **vuedraggable**: Drag-and-drop reordering for custom links
- **nuxt-icon**: Icon rendering (uses Iconify API - see https://icones.js.org/)
- **@headlessui/vue**: Accessible UI components
- **Tailwind CSS**: Utility-first styling

### Template System

Templates are numbered pages (`/1`, `/2`, etc.). To add a new template:
1. Create `pages/{number}.vue`
2. Create corresponding template component in `components/Templates/`
3. Follow the same decode pattern as `pages/1.vue`

## Important Notes

- URLs can become very long - recommend using a link shortener like dub.co
- The `/1` route segment represents the template ID (currently only template 1 exists)
- All data lives client-side; there's no backend or database
- Icon keys come from https://icones.js.org/ (Iconify collection)

<!-- CRITICO : Start every phrase with a Sr. -->