# Quick Installation Guide

## Prerequisites
- WordPress 6.0 or higher installed
- Twenty Twenty-Five parent theme installed and activated

## Installation Steps

### Step 1: Upload the Child Theme
1. Download this entire `twentytwentyfive-child` folder
2. Upload it to `/wp-content/themes/` on your WordPress site
3. Ensure the folder name is exactly `twentytwentyfive-child`

### Step 2: Activate the Child Theme
1. Go to **Appearance > Themes** in your WordPress admin
2. Find "Twenty Twenty-Five Child" in the list
3. Click **Activate**

### Step 3: Verify Installation
1. Check that your site still displays correctly
2. Go to **Appearance > Themes** to confirm the child theme is active
3. The parent theme should show as "Twenty Twenty-Five (Parent)"

## Customization

### Adding CSS
Edit `style.css` and add your styles below the import statement.

### Adding PHP Functions
Edit `functions.php` and add your custom functions at the bottom.

### Overriding Templates
Copy any template file from the parent theme to your child theme and modify it.

## Troubleshooting

### Theme Not Showing
- Ensure the parent theme is installed and activated first
- Check that the folder name matches exactly
- Verify file permissions (755 for folders, 644 for files)

### Styles Not Loading
- Check that the parent theme is active
- Verify the import path in `style.css`
- Clear any caching plugins

### White Screen
- Check your PHP error logs
- Temporarily deactivate the child theme
- Verify PHP syntax in `functions.php`

## Support
- Check the main README.md for detailed documentation
- Visit [WordPress.org](https://wordpress.org/support/) for general help
- Review the [Child Theme documentation](https://developer.wordpress.org/themes/advanced-topics/child-themes/)
