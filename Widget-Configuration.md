# Widget Configuration

BlogBuster features a comprehensive widget system that allows you to dynamically control content blocks on your homepage and sidebar without code changes.

## 🏠 Homepage Widgets

### Hero Section Widget
**Location**: Top of homepage
**Purpose**: Main call-to-action and featured content

#### Configuration Options
- **Title**: Main headline (e.g., "Welcome to BlogBuster")
- **Subtitle**: Supporting text
- **Background Image**: Hero background
- **CTA Button**: Text and link
- **Featured Content**: Link to important post/guide

#### Admin Setup
1. Go to Admin → Homepage Settings → Hero Section
2. Enable/disable widget
3. Upload background image
4. Set title, subtitle, and CTA details
5. Link to featured content

---

### Trending Posts Widget
**Location**: Homepage middle section
**Purpose**: Showcase popular/recent content

#### Features
- **Post selection**: Manual or automatic (by views/date)
- **Display limit**: Number of posts to show (3-6 recommended)
- **Image thumbnails**: Featured images
- **Read more links**: Direct to full posts

#### Configuration
```python
# In admin panel
- Enable: ✓
- Title: "Trending Now"
- Post Count: 4
- Selection Method: "Most Viewed" or "Recent"
- Show Images: ✓
- Show Excerpts: ✓
```

---

### Quick Tips Widget
**Location**: Homepage
**Purpose**: Short, actionable tips in card format

#### Tip Structure
Each tip contains:
- **Icon**: Visual representation
- **Title**: Short headline (50 chars max)
- **Description**: Brief explanation (100 chars max)
- **Link**: Optional link to full guide

#### Admin Management
1. Admin → Quick Tips → Add Tip
2. Choose icon from predefined set
3. Write concise title and description
4. Optionally link to related content

#### Example Tips
- 💡 "10 Ways to Speed Up Your Website"
- 🔍 "SEO Checklist for Bloggers"
- 📱 "Mobile Optimization Guide"

---

### Newsletter Signup Widget
**Location**: Homepage footer
**Purpose**: Email list building

#### Features
- **Headline**: "Stay Updated"
- **Description**: Value proposition
- **Email field**: Subscriber collection
- **Privacy notice**: Trust signals
- **Integration**: Mailchimp, ConvertKit, etc.

#### Setup Steps
1. Configure email service integration
2. Customize widget text
3. Add privacy policy link
4. Test signup flow

---

## 📱 Sidebar Widgets

### Popular Posts Widget
**Location**: Post detail pages, sidebar
**Purpose**: Cross-promotion of popular content

#### Configuration Options
- **Title**: "Popular Posts" or "Most Read"
- **Post Count**: 5-8 posts
- **Time Frame**: "All time" or "Last 30 days"
- **Exclude Current**: Don't show current post
- **Show View Counts**: Display popularity metrics

#### Display Format
```
📈 Most Popular
1. How to Start a Blog (2.3K views)
2. SEO Best Practices (1.8K views)
3. Content Marketing Guide (1.5K views)
...
```

---

### Related Posts Widget
**Location**: Post detail pages
**Purpose**: Content discovery based on categories/tags

#### Matching Logic
1. **Same Category**: Posts in same category
2. **Shared Tags**: Posts with common tags
3. **Author Posts**: Other posts by same author
4. **Fallback**: Recent posts in same category

#### Configuration
- **Title**: "Related Articles" or "You Might Also Like"
- **Match Priority**: Category > Tags > Author
- **Minimum Matches**: Show widget only if X+ matches
- **Exclude Current**: Always true

---

### Recent Posts Widget
**Location**: Sidebar, homepage
**Purpose**: Showcase fresh content

#### Features
- **Publication Date**: Most recent first
- **Category Filter**: Show from specific category
- **Exclude Categories**: Hide certain categories
- **Image Thumbnails**: Show featured images
- **Date Display**: "2 days ago" format

---

### Author Bio Widget
**Location**: Post detail pages
**Purpose**: Author credibility and social proof

#### Content Elements
- **Author Photo**: Profile picture
- **Name**: Display name
- **Bio**: Short biography (100-200 words)
- **Social Links**: Twitter, LinkedIn, website
- **Post Count**: "Author of X articles"
- **Join Date**: "Blogging since YYYY"

#### Admin Setup
1. Admin → Users → Select Author
2. Upload profile picture
3. Write bio text
4. Add social media links
5. Configure display preferences

---

### Category List Widget
**Location**: Sidebar
**Purpose**: Site navigation and content discovery

#### Display Options
- **Alphabetical**: A-Z listing
- **Post Count**: Show number of posts per category
- **Hierarchy**: Parent/child relationships
- **Icons**: Category-specific icons
- **Collapse/Expand**: For large category lists

#### Configuration
```python
# Widget settings
- Show Post Counts: ✓
- Show Empty Categories: ✗
- Maximum Depth: 2 levels
- Sort Order: Alphabetical
```

---

### Social Sharing Widget
**Location**: Post detail pages
**Purpose**: Content sharing and reach expansion

#### Supported Platforms
- **Twitter/X**: Tweet with link
- **Facebook**: Share link
- **LinkedIn**: Professional sharing
- **Reddit**: Community sharing
- **Email**: Direct sharing
- **Copy Link**: Clipboard functionality

#### Customization
- **Button Style**: Icons only, text + icons, text only
- **Position**: Above content, below content, floating
- **Tracking**: Share count display
- **Custom Text**: Pre-filled share messages

---

### Tag Cloud Widget
**Location**: Sidebar
**Purpose**: Tag-based navigation

#### Features
- **Font Sizing**: Proportional to post count
- **Color Coding**: Different colors for popularity
- **Limit**: Show top X tags
- **Exclude Tags**: Hide certain tags
- **Alphabetical Sort**: Override popularity sorting

---

## ⚙️ Widget Management

### Admin Interface
1. **Global Settings**: Admin → Homepage Settings
2. **Widget-Specific**: Admin → Sidebar Widgets
3. **Enable/Disable**: Toggle visibility
4. **Ordering**: Drag-and-drop reordering
5. **Preview**: Live preview of changes

### Template Integration
Widgets are rendered via context processors:

```python
# context_processors.py
def homepage_widgets(request):
    return {
        'hero_widget': HeroWidget.objects.filter(active=True).first(),
        'trending_posts': get_trending_posts(),
        'quick_tips': QuickTip.objects.filter(active=True)[:6],
    }
```

### Custom Widgets
To create custom widgets:

1. Create model in `models.py`
2. Add admin configuration
3. Create template partial
4. Update context processor
5. Add to admin interface

---

## 🎨 Styling and Theming

### CSS Classes
Widgets use consistent CSS classes:
- `.widget` - Base widget container
- `.widget-header` - Widget title section
- `.widget-content` - Main content area
- `.widget-item` - Individual items

### Responsive Design
- **Mobile**: Stacked layout
- **Tablet**: 2-column widgets
- **Desktop**: Full sidebar width

### Customization
Override styles in `static/css/custom.css`:

```css
/* Custom widget styling */
.widget-custom {
  border-radius: 12px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}
```

---

## 📊 Analytics and Performance

### Widget Metrics
- **Click-through rates** for each widget
- **Conversion tracking** (newsletter signups)
- **Engagement metrics** (time on page)
- **A/B testing** capabilities

### Performance Optimization
- **Lazy loading** for below-fold widgets
- **Caching** for expensive queries
- **Database optimization** for popular content
- **CDN integration** for images

---

## 🔧 Troubleshooting

### Common Issues

**Widgets not appearing:**
- Check if enabled in admin
- Verify template includes widget tags
- Clear cache if using caching

**Content not updating:**
- Check widget refresh settings
- Verify cron jobs for automated widgets
- Clear application cache

**Styling issues:**
- Check CSS loading order
- Verify Tailwind classes
- Use browser dev tools

---

## 🚀 Advanced Configuration

### Conditional Display
Show widgets based on conditions:

```python
# Show only on post detail pages
{% if request.resolver_match.url_name == 'post_detail' %}
  {% include 'partials/widgets/related_posts.html' %}
{% endif %}
```

### Custom Logic
Override widget behavior in views:

```python
def post_detail(request, slug):
    post = get_object_or_404(Post, slug=slug)

    # Custom related posts logic
    related_posts = get_related_posts_custom(post)

    context = {
        'post': post,
        'related_posts': related_posts,
        # ... other context
    }
    return render(request, 'post_detail.html', context)
```

---

**Need help configuring widgets?** Check the [[Troubleshooting]] page or open an issue on GitHub.
