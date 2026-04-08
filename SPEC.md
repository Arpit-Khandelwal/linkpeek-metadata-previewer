# URL Metadata Previewer - Specification

## Project Overview
- **Name**: LinkPeek - URL Metadata Previewer
- **Type**: Single-page web tool
- **Core Functionality**: Fetches and displays Open Graph, Twitter Card, and basic metadata from any URL in a beautiful preview card
- **Target Users**: Developers, marketers, content creators who want to preview how links appear when shared

## UI/UX Specification

### Layout Structure
- **Header**: App title + tagline
- **Input Section**: Large URL input field with "Preview" button
- **Preview Section**: Card displaying fetched metadata
- **Footer**: Minimal credits

### Visual Design
- **Color Palette**:
  - Background: `#0a0a0f` (deep dark)
  - Card Background: `#14141f` (dark purple-gray)
  - Primary Accent: `#00d4aa` (mint green)
  - Secondary Accent: `#7c5cff` (electric purple)
  - Text Primary: `#ffffff`
  - Text Muted: `#8888aa`
  - Border: `#2a2a3f`
- **Typography**:
  - Headings: "Syne", bold, 700
  - Body: "DM Sans", 400/500
  - Monospace (URLs): "JetBrains Mono"
- **Spacing**: 8px base unit
- **Visual Effects**:
  - Glassmorphism card with subtle blur
  - Glow effect on primary button hover
  - Smooth fade-in animations for preview
  - Gradient border on featured images

### Components
1. **URL Input**: Large input with icon, placeholder text, rounded corners
2. **Preview Button**: Gradient background, glow on hover
3. **Metadata Card**:
   - Site favicon + site name
   - Title (large, bold)
   - Description (truncated to 3 lines)
   - Image (if available, with gradient overlay)
   - URL display (monospace)
4. **Loading State**: Pulsing skeleton animation
5. **Error State**: Friendly error message with retry suggestion
6. **Empty State**: Placeholder showing example preview

## Functionality Specification

### Core Features
1. **URL Input Validation**: Basic URL format validation
2. **Metadata Fetching**: 
   - Use corsproxy.io to bypass CORS
   - Parse og:title, og:description, og:image, og:site_name
   - Parse twitter:card, twitter:image, twitter:title
   - Fallback to <title>, <meta name="description">
3. **Preview Display**: Show available metadata in card format
4. **Copy to Clipboard**: Copy formatted metadata as JSON
5. **Dark/Light Toggle**: Switch themes

### User Interactions
1. Enter URL → Click Preview (or press Enter)
2. Loading state shows while fetching
3. Preview card appears with metadata
4. Click "Copy JSON" to copy metadata

### Edge Cases
- Invalid URL → Show error message
- No metadata found → Show available basic info + "No preview available"
- Network error → Show retry option
- CORS blocked → Show error with suggestion

## Acceptance Criteria
- [ ] URL input accepts any valid URL
- [ ] Preview button triggers metadata fetch
- [ ] At minimum, displays page title and URL
- [ ] OG/Twitter metadata displayed when available
- [ ] Loading state visible during fetch
- [ ] Error state for invalid URLs or failed fetches
- [ ] Responsive on mobile devices
- [ ] Animations smooth and performant
