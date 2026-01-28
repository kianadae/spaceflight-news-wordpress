# Quick Start Installation Guide

## 🚀 Fast Setup (5 minutes)

### Step 1: Plugin Installation (2 minutes)

1. **Upload Plugin Files**
   ```
   Upload the entire 'spaceflight-news-plugin' folder to:
   /wp-content/plugins/
   ```

2. **Activate Plugin**
   - WordPress Admin → Plugins → Activate "Spaceflight News Fetcher"

3. **Configure Settings**
   - Go to: Spaceflight News (in admin menu)
   - Leave default settings or adjust as needed
   - Click "Fetch News Now"

### Step 2: Theme Files Installation (2 minutes)

1. **Copy Template File**
   ```
   Copy: template-space-news-home.php
   To: /wp-content/themes/YOUR-THEME/
   ```

2. **Copy CSS File**
   ```
   Copy: space-news-styles.css
   To: /wp-content/themes/YOUR-THEME/css/
   ```
   (Create the /css/ folder if it doesn't exist)

3. **Copy JavaScript File**
   ```
   Copy: space-news-scripts.js
   To: /wp-content/themes/YOUR-THEME/js/
   ```
   (Create the /js/ folder if it doesn't exist)

4. **Add Functions**
   - Open: /wp-content/themes/YOUR-THEME/functions.php
   - Copy and paste ALL contents from: functions-additions.php
   - Add to the END of your functions.php file

### Step 3: ACF Installation (1 minute)

1. **Install ACF Plugin**
   - Plugins → Add New
   - Search: "Advanced Custom Fields"
   - Install & Activate

2. **Fields Auto-Register**
   - The fields will automatically appear when you use the template
   - No manual setup needed!

### Step 4: Create Homepage (1 minute)

1. **Create New Page**
   - Pages → Add New
   - Title: "Home" or "Space News"

2. **Assign Template**
   - Page Attributes → Template
   - Select: "Space News Homepage"

3. **Fill in ACF Fields**
   - Hero Title: "Explore the Universe"
   - Hero Subtitle: "Stay updated with the latest space exploration news"
   - Hero CTA Text: "Explore News"
   - Hero CTA Link: "#featured-news"
   - Fill other fields as desired

4. **Set as Homepage**
   - Settings → Reading
   - "Your homepage displays" → "A static page"
   - Select your new page

5. **Publish!**

## ✅ Verification Checklist

After installation, verify:

- [ ] Plugin is activated
- [ ] News articles appear in admin (after fetch)
- [ ] Homepage displays correctly
- [ ] Animations work (scroll down)
- [ ] Images load properly
- [ ] Links work
- [ ] Responsive on mobile

## 🎨 Quick Customization

### Change Colors

Edit `space-news-styles.css`:
```css
:root {
    --primary-color: #YOUR-COLOR;
    --secondary-color: #YOUR-COLOR;
}
```

### Change Update Frequency

In plugin settings:
- Spaceflight News → Update Frequency → Choose option

### Change Number of Posts

In page ACF fields:
- Posts Per Page → Enter number (default: 10)

## 🔧 Common Issues & Fixes

### Issue: News not showing
**Fix**: Go to Spaceflight News → Click "Fetch News Now"

### Issue: Styles not loading
**Fix**: 
1. Check file path in browser console
2. Clear WordPress cache
3. Hard refresh browser (Ctrl+F5)

### Issue: ACF fields not showing
**Fix**: 
1. Verify ACF plugin is active
2. Ensure template is selected on the page
3. Save the page again

### Issue: Images not loading
**Fix**: 
1. Check /wp-content/uploads/ permissions (755)
2. Fetch news again
3. Check error logs

## 📞 Need Help?

1. Check README.md for detailed documentation
2. Check WordPress debug.log for errors
3. Verify all files are in correct locations
4. Test with default WordPress theme first

## 🎯 What You Should See

After successful installation:

1. **Admin Panel**: 
   - "Spaceflight News" menu item
   - Settings page with statistics
   - Recent articles listed

2. **Homepage**:
   - Hero section with animation
   - Featured news grid (3 articles)
   - Latest news feed with pagination
   - Smooth scroll animations

3. **Custom Post Type**:
   - "Space News" in admin menu
   - Articles with metadata
   - Featured images

## 📊 Default Settings

The plugin comes with these defaults:
- Search Phrase: (empty - gets all articles)
- Date Cutoff: 30 days ago
- Update Frequency: Hourly
- Cache Duration: 1 hour
- Posts Per Page: 10

## 🚦 First Time Setup Checklist

Complete these in order:

1. ✅ Install and activate plugin
2. ✅ Copy theme files
3. ✅ Add functions code
4. ✅ Install ACF plugin
5. ✅ Create page
6. ✅ Assign template
7. ✅ Fill ACF fields
8. ✅ Set as homepage
9. ✅ Fetch news
10. ✅ Test frontend

**Estimated Total Time**: 10-15 minutes

---

## 🎉 You're Done!

Your space news website should now be live and automatically updating with the latest spaceflight news!

Visit your homepage to see it in action.
