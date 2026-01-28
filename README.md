# Spaceflight News - WordPress Plugin & Theme

> Submission for The Web Guys - WordPress Developer Test

## 🚀 Live Demo
**Demo Site:** https://your-demo-url.com  
**Admin Access:** Contact for credentials

## 📺 Quick Tour
- Homepage with animated news feed
- Admin panel with API configuration
- Automatic news updates via WordPress Cron

## 🛠️ Technologies
- WordPress 5.8+
- PHP 7.4+
- Advanced Custom Fields
- Spaceflight News API v4
- JavaScript (AOS animations)

# Spaceflight News WordPress Plugin & Theme Integration

Complete WordPress solution for fetching and displaying spaceflight news from the Spaceflight News API.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [File Structure](#file-structure)
- [ACF Field Setup](#acf-field-setup)
- [Customization](#customization)
- [Troubleshooting](#troubleshooting)
- [API Documentation](#api-documentation)

## 🚀 Overview

This project consists of two main parts:

### Part 1 - Backend Plugin
A custom WordPress plugin that:
- Fetches news from the Spaceflight News API v4
- Caches data locally to respect API rate limits
- Provides an admin panel for configuration
- Automatically updates news on a scheduled basis
- Stores news as custom post types

### Part 2 - Frontend Theme
A beautiful, animated homepage template that:
- Displays news in an engaging grid layout
- Uses Advanced Custom Fields (ACF) for flexible content
- Includes smooth animations and transitions
- Is fully responsive and mobile-friendly
- Follows WordPress best practices

## ✨ Features

### Backend Features
- ✅ Custom admin panel with settings
- ✅ Search phrase filtering
- ✅ Date cutoff configuration
- ✅ Adjustable update frequency (hourly, twice daily, daily)
- ✅ Manual fetch button
- ✅ Statistics dashboard
- ✅ Automatic caching system
- ✅ Featured image handling
- ✅ Custom post type for news articles
- ✅ Rate limit protection

### Frontend Features
- ✅ Hero section with customizable content
- ✅ Featured news grid
- ✅ Latest news feed
- ✅ Smooth scroll animations (AOS)
- ✅ Pagination support
- ✅ Responsive design
- ✅ SEO optimized
- ✅ Fast loading with lazy images
- ✅ Call-to-action section

## 📦 Requirements

- WordPress 5.8 or higher
- PHP 7.4 or higher
- MySQL 5.6 or higher
- Advanced Custom Fields (ACF) plugin (Free or Pro)

## 🔧 Installation

### Step 1: Install the Plugin

1. Copy the plugin files to your WordPress installation:
   ```
   /wp-content/plugins/spaceflight-news-plugin/
   ```

2. Plugin structure:
   ```
   spaceflight-news-plugin/
   ├── spaceflight-news-plugin.php
   ├── includes/
   │   ├── class-sfn-admin.php
   │   ├── class-sfn-api.php
   │   └── class-sfn-cron.php
   └── assets/
       └── css/
           └── admin.css
   ```

3. Activate the plugin:
   - Go to **Plugins** → **Installed Plugins**
   - Find "Spaceflight News Fetcher"
   - Click **Activate**

### Step 2: Install Theme Files

1. Copy the template file to your theme:
   ```
   /wp-content/themes/your-theme/template-space-news-home.php
   ```

2. Copy the CSS file:
   ```
   /wp-content/themes/your-theme/css/space-news-styles.css
   ```

3. Copy the JavaScript file:
   ```
   /wp-content/themes/your-theme/js/space-news-scripts.js
   ```

4. Add the functions to your theme's `functions.php`:
   ```php
   // Copy contents from functions-additions.php
   ```

### Step 3: Install ACF Plugin

1. Install Advanced Custom Fields:
   - Go to **Plugins** → **Add New**
   - Search for "Advanced Custom Fields"
   - Install and activate

2. The ACF fields will be automatically registered if you added the functions code

## ⚙️ Configuration

### Plugin Settings

1. Navigate to **Spaceflight News** in the WordPress admin menu

2. Configure the following settings:

   **Search Phrase** (Optional)
   - Enter keywords to filter news (e.g., "SpaceX", "NASA", "Mars")
   - Leave blank to fetch all articles

   **Date Cutoff**
   - Only fetch articles published after this date
   - Default: 30 days ago

   **Update Frequency**
   - Hourly: Updates every hour
   - Twice Daily: Updates twice per day
   - Daily: Updates once per day

3. Click **Save Changes**

4. Click **Fetch News Now** to immediately fetch articles

### Creating the Homepage

1. Create a new page:
   - Go to **Pages** → **Add New**
   - Title it "Home" or "Space News"

2. Assign the template:
   - In the page editor, find **Template** in the right sidebar
   - Select "Space News Homepage"

3. Configure ACF fields:
   - Fill in the Hero section fields
   - Configure Featured section
   - Set up News feed options
   - Configure CTA section (optional)

4. Set as homepage:
   - Go to **Settings** → **Reading**
   - Set "Your homepage displays" to "A static page"
   - Choose your newly created page as the Homepage

## 📖 Usage

### Admin Panel Features

#### Statistics Dashboard
- **Total Articles**: Number of articles stored
- **Last Updated**: When data was last fetched
- **Next Update**: When the next automatic update will occur

#### Manual Fetch
Use the "Fetch News Now" button to immediately fetch the latest news from the API.

#### Recent Articles
View the 5 most recent articles with their API IDs.

### Frontend Display

The homepage template displays news in three sections:

1. **Hero Section**
   - Eye-catching header with title, subtitle, and CTA
   - Customizable through ACF fields

2. **Featured News**
   - Grid of 3 most recent articles
   - Large images and excerpts
   - Hover effects and animations

3. **Latest News Feed**
   - Paginated list of all news articles
   - Horizontal card layout
   - Links to original sources

## 📁 File Structure

```
Project Root
├── Plugin Files
│   ├── spaceflight-news-plugin.php          # Main plugin file
│   └── includes/
│       ├── class-sfn-admin.php              # Admin panel
│       ├── class-sfn-api.php                # API handler
│       └── class-sfn-cron.php               # Cron jobs
│
└── Theme Files
    ├── template-space-news-home.php         # Homepage template
    ├── css/
    │   └── space-news-styles.css            # Custom styles
    ├── js/
    │   └── space-news-scripts.js            # Custom scripts
    └── functions-additions.php              # Functions to add
```

## 🎨 ACF Field Setup

### Hero Section
- `hero_title` (Text): Main headline
- `hero_subtitle` (Textarea): Supporting text
- `hero_cta_text` (Text): Button text
- `hero_cta_link` (URL): Button link
- `hero_image` (Image): Hero image

### Featured Section
- `featured_section_title` (Text): Section title
- `featured_section_description` (Textarea): Section description

### News Feed
- `news_feed_title` (Text): Feed section title
- `news_feed_posts_per_page` (Number): Posts per page

### CTA Section
- `show_cta_section` (True/False): Show/hide CTA
- `cta_title` (Text): CTA headline
- `cta_description` (Textarea): CTA description
- `cta_button_text` (Text): Button text
- `cta_button_link` (URL): Button link

## 🎨 Customization

### Styling

Edit `space-news-styles.css` to customize:

```css
:root {
    --primary-color: #0066cc;      /* Main brand color */
    --secondary-color: #ff6b35;    /* Accent color */
    --dark-bg: #1a1a2e;           /* Dark background */
    --light-bg: #f8f9fa;          /* Light background */
}
```

### Animations

The template uses AOS (Animate On Scroll) library. Customize animations in `space-news-scripts.js`:

```javascript
AOS.init({
    duration: 800,      // Animation duration
    easing: 'ease-in-out',
    once: true,         // Animate only once
    offset: 100,        // Offset from viewport
});
```

### Layout

Adjust grid columns in CSS:

```css
.news-grid {
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
}
```

## 🔍 Troubleshooting

### News Not Fetching

1. Check API connection:
   - Visit https://api.spaceflightnewsapi.net/v4/articles/
   - Ensure it returns data

2. Check WordPress cron:
   - Install WP Crontrol plugin
   - Verify `sfn_fetch_news_event` is scheduled

3. Check error logs:
   - Enable WP_DEBUG in wp-config.php
   - Check `/wp-content/debug.log`

### Images Not Displaying

1. Check file permissions:
   ```bash
   chmod 755 /wp-content/uploads/
   ```

2. Verify URL is correct in post meta:
   - Check `_sfn_image_url` meta field

3. Re-fetch articles using the manual fetch button

### ACF Fields Not Showing

1. Ensure ACF plugin is active
2. Check page template is assigned correctly
3. Verify field group is assigned to correct template
4. Clear WordPress cache

### Styling Issues

1. Check if CSS file is loading:
   - View page source
   - Search for `space-news-styles.css`

2. Check browser console for errors
3. Clear browser cache
4. Check for CSS conflicts with theme

## 📚 API Documentation

### Spaceflight News API v4

**Base URL**: `https://api.spaceflightnewsapi.net/v4/`

**Endpoints Used**:
- `/articles/` - Fetch articles

**Parameters**:
- `limit`: Number of results (default: 50)
- `ordering`: Sort order (e.g., `-published_at`)
- `published_at_gte`: Date filter (ISO 8601 format)
- `search`: Search term

**Rate Limits**:
- The API has rate limits
- Plugin implements caching to minimize requests
- Cache duration: 1 hour

**Response Format**:
```json
{
  "results": [
    {
      "id": 123,
      "title": "Article Title",
      "summary": "Article summary...",
      "url": "https://...",
      "image_url": "https://...",
      "news_site": "Space.com",
      "published_at": "2024-01-01T12:00:00Z"
    }
  ]
}
```

## 🔐 Security

The plugin follows WordPress security best practices:

- ✅ Sanitization of all inputs
- ✅ Escaping of all outputs
- ✅ Nonce verification for forms
- ✅ Capability checks for admin actions
- ✅ Prepared statements for database queries
- ✅ Direct file access prevention

## 🚀 Performance

Optimization features:

- Transient caching for API responses
- Lazy loading images
- Minified CSS and JS (in production)
- Efficient database queries
- Pagination for large datasets

## 📄 License

This project is licensed under GPL v2 or later.

## 🤝 Support

For issues or questions:
1. Check the troubleshooting section
2. Review WordPress debug logs
3. Verify plugin and theme files are correctly installed

## 📝 Credits

- **API**: [Spaceflight News API](https://spaceflightnewsapi.net/)
- **Animation Library**: [AOS - Animate On Scroll](https://michalsnik.github.io/aos/)
- **Framework**: WordPress
- **Fields**: Advanced Custom Fields

## 🎯 Future Enhancements

Potential improvements:
- [ ] Category filtering
- [ ] Search functionality
- [ ] Archive pages
- [ ] Single article pages
- [ ] Email notifications
- [ ] Social sharing
- [ ] Dark mode toggle
- [ ] Multi-language support

---

**Note**: This is a test project demonstrating WordPress development skills, including custom plugin development, API integration, custom post types, ACF implementation, and frontend design.
