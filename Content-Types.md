# Content Types

BlogBuster supports multiple content types to cater to different publishing needs. Each content type has its own model, admin interface, and frontend templates.

## 📝 Posts

Standard blog articles with rich content, categories, and tags.

### Features
- **Rich text content** with HTML support
- **Featured images** for visual appeal
- **Categories and tags** for organization
- **SEO optimization** with meta descriptions
- **Reading time estimation**
- **View tracking** for analytics
- **Draft/Published status** with scheduling

### Creating a Post

1. Go to Admin → Posts → Add Post
2. Fill in:
   - **Title**: SEO-friendly headline
   - **Slug**: URL-friendly version (auto-generated)
   - **Content**: Full article content
   - **Excerpt**: Short summary for previews
   - **Featured Image**: Upload or select image
   - **Category**: Choose from existing categories
   - **Tags**: Add relevant keywords
   - **Status**: Draft or Published
   - **SEO Title/Meta**: Custom SEO settings

### Post URLs
- Detail view: `/posts/{slug}/`
- Category view: `/category/{category-slug}/`
- Tag view: `/tag/{tag-slug}/`

---

## 🛍️ Buying Guides

Curated product recommendations with comparisons and affiliate links.

### Features
- **Product listings** with images and links
- **Price ranges** for budget guidance
- **Affiliate link integration**
- **Pros/cons analysis**
- **Verdict badges** (Best Overall, Best Budget, etc.)
- **Category organization**

### Guide Structure
```json
{
  "title": "Best Wireless Headphones 2024",
  "products": [
    {
      "name": "Sony WH-1000XM5",
      "price_range": "$300-$400",
      "affiliate_link": "https://...",
      "pros": ["Excellent noise cancellation", "Long battery life"],
      "cons": ["Expensive", "Heavy"],
      "verdict": "Best Overall"
    }
  ]
}
```

### Admin Fields
- **Title and Description**
- **Products** (with details, links, pricing)
- **Verdict Section** (final recommendations)
- **Category** (Electronics, etc.)
- **Tags** (wireless, headphones, audio)

---

## ⭐ Product Reviews

Comprehensive product evaluations with structured scoring.

### Features
- **Overall score** (0-10 scale)
- **Category ratings** (Design, Performance, Value, etc.)
- **Pros and cons** lists
- **"Why Trust Us"** credibility section
- **Affiliate integration**
- **Structured data** for rich snippets

### Review Components

#### Scoring System
- **Overall**: 0-10 (displayed as stars)
- **Categories**: Design (1-10), Performance (1-10), Value (1-10), etc.
- **Weighted average** calculation

#### Content Sections
1. **Introduction** - Product overview
2. **Detailed Review** - In-depth analysis
3. **Pros & Cons** - Structured lists
4. **Specifications** - Technical details
5. **Verdict** - Final recommendation
6. **Trust Section** - Credibility explanation

### Admin Interface
- **Product Information** (name, brand, category)
- **Rating Scores** (sliders for each category)
- **Content Sections** (rich text editors)
- **Media** (product images, review photos)

---

## 📚 How-To Series

Step-by-step tutorial guides with progress tracking.

### Features
- **Difficulty levels** (Beginner, Intermediate, Advanced)
- **Prerequisites** checklist
- **Estimated completion time**
- **Step-by-step instructions**
- **Progress tracking** (completed steps)
- **Required tools/materials**
- **Tips and warnings**

### Series Structure
```
How to Build a Custom PC
├── Prerequisites
│   ├── Basic computer knowledge
│   ├── Screwdriver set
│   └── Anti-static wristband
├── Step 1: Planning Your Build
├── Step 2: Gathering Components
├── Step 3: Assembly
├── Step 4: Testing
└── Step 5: Optimization
```

### Admin Fields
- **Title and Overview**
- **Difficulty Level**
- **Time Estimate**
- **Prerequisites** (checklist)
- **Steps** (numbered list with content)
- **Tools Required**
- **Tips Section**
- **Category and Tags**

---

## 🏷️ Categories and Tags

### Categories
Hierarchical organization for content:
- **Tech** → Smartphones, Laptops, Gaming
- **Lifestyle** → Health, Travel, Home
- **Business** → Productivity, Finance, Marketing

### Tags
Flexible keyword system:
- **SEO-focused** (blogging, content-marketing)
- **Technical** (django, python, tailwind)
- **Content type** (review, guide, tutorial)

### Managing Taxonomy
- **Categories**: Admin → Categories
- **Tags**: Auto-created when adding to posts
- **SEO**: Categories have meta descriptions
- **URLs**: Clean, readable category/tag URLs

---

## 🔍 Search and Filtering

### Search Functionality
- **Full-text search** across titles and content
- **Category filtering**
- **Tag filtering**
- **Content type filtering**
- **Date range filtering**

### URL Examples
```
/search/?q=django&category=tech&type=post
/category/tech/
/tag/python/
/posts/ (all posts)
```

---

## 📊 Content Analytics

### Built-in Metrics
- **View counts** per post
- **Reading time** estimation
- **Publication dates**
- **Category/tag popularity**
- **Content type distribution**

### Admin Dashboard
- **Recent posts** with view counts
- **Popular content** rankings
- **Content status** overview (draft/published)
- **Category distribution** charts

---

## 🎨 Content Templates

Each content type has dedicated templates:

### Post Templates
- `post_detail.html` - Individual post view
- `post_list.html` - Category/tag listing
- `index.html` - Homepage featured posts

### Guide Templates
- `buying_guide_detail.html` - Product guide view
- `buying_guides_list.html` - Guides listing

### Shared Components
- `base.html` - Common layout
- `partials/sidebar_widgets.html` - Sidebar content
- `partials/` - Reusable components

---

## 🚀 Next Steps

- [[Create your first post|First Steps]]
- [[Configure widgets|Widget Configuration]]
- [[Optimize for SEO|SEO Optimization]]
- [[Set up analytics|Analytics]]
