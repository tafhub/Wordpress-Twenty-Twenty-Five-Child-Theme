# Twenty Twenty-Five Child Theme

A child theme for the WordPress Twenty Twenty-Five theme that allows you to customize the parent theme without losing your changes during updates.

## Features

- **Safe Updates**: Your customizations are preserved when the parent theme is updated
- **Clean Structure**: Follows WordPress best practices for child themes
- **Easy Customization**: Add your own styles and functionality without modifying the parent theme
- **Modern Development**: Compatible with WordPress 6.0+ and Twenty Twenty-Five theme

## Installation

### Method 1: Manual Installation

1. Download or clone this repository
2. Upload the entire `twentytwentyfive-child` folder to your WordPress installation's `/wp-content/themes/` directory
3. Go to **Appearance > Themes** in your WordPress admin
4. Activate the "Twenty Twenty-Five Child" theme

### Method 2: ZIP Upload

1. Create a ZIP file of the `twentytwentyfive-child` folder
2. Go to **Appearance > Themes > Add New > Upload Theme**
3. Upload the ZIP file and activate the theme

## Requirements

- WordPress 6.0 or higher
- Twenty Twenty-Five parent theme installed and activated
- PHP 7.4 or higher

## File Structure

```
twentytwentyfive-child/
├── style.css              # Main stylesheet with theme header
├── functions.php          # Theme functions and customizations
├── screenshot.png         # Theme preview image (1200x900px)
└── README.md             # This file
```

## Customization

### Adding Custom Styles

Edit the `style.css` file to add your custom CSS. The parent theme styles are automatically imported.

### Adding Custom Functionality

Edit the `functions.php` file to add:
- Custom post types
- Custom taxonomies
- Widget areas
- Shortcodes
- Hooks and filters
- Any other PHP functionality

### Example: Adding Custom CSS

```css
/* Add your custom styles below the import statement */

body {
    font-family: 'Your Custom Font', sans-serif;
}

.site-header {
    background-color: #your-color;
}
```

### Example: Adding Custom PHP

```php
// Add this to functions.php

function my_custom_function() {
    // Your custom code here
}
add_action('init', 'my_custom_function');
```

## Best Practices

1. **Never edit the parent theme files** - they will be overwritten during updates
2. **Use WordPress hooks and filters** instead of directly modifying template files
3. **Test your changes** in a staging environment before applying to production
4. **Keep backups** of your child theme before making major changes
5. **Use child theme template files** when you need to override parent theme templates

## Template Overrides

To override parent theme templates, copy the template file from the parent theme to your child theme and modify it. WordPress will automatically use your child theme version.

Example: To override `header.php`:
1. Copy `/wp-content/themes/twentytwentyfive/header.php` to `/wp-content/themes/twentytwentyfive-child/header.php`
2. Make your modifications to the copied file

## Support

- **WordPress Codex**: [Child Themes](https://developer.wordpress.org/themes/advanced-topics/child-themes/)
- **WordPress Support Forums**: [WordPress.org](https://wordpress.org/support/)
- **Theme Development**: [Theme Handbook](https://developer.wordpress.org/themes/)

## License

This child theme is licensed under the GPL v2 or later, just like WordPress.

## Changelog

### Version 1.0.0
- Initial release
- Compatible with Twenty Twenty-Five theme
- Basic child theme structure
- Proper style enqueuing

## Contributing

Feel free to submit issues, feature requests, or pull requests to improve this child theme.

---

**Note**: This child theme requires the Twenty Twenty-Five parent theme to be installed and activated on your WordPress site.
