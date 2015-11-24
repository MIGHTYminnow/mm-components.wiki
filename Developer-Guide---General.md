## Mm Components Developer Guide

This guide contains information on extending and customizing Mm Components.

### General

#### Enabling Specific Components

Not every site needs every component. We can easily enable only specific components using the `mm_components_active_components` filter:

```php
add_filter( 'mm_components_active_components', 'xxx_enable_specific_components' );
/**
 * Only enable specific components.
 */
function xxx_enable_specific_components( $components ) {

	// Turn off any components we don't want.
	unset( $components['countdown'] );
	unset( $components['hero-banner'] );
	// etc...

	return $components;
}
```

#### Customizing Available Options

##### Setting Color Options
In order to keep a site's branding consistent, it is often a good idea to limit the available colors. This can be achieved using the `mm_get_available_colors_for_vc` filter in the **theme's** `functions.php`:

```php
add_filter( 'mm_get_available_colors_for_vc', 'xxx_set_theme_colors' );
/*
 * Set theme color options for Mm components.
 *
 * @return  array  The array of theme colors.
 */
function xxx_set_theme_colors( $context = '' ) {

	$colors = array(
		'default' => __( 'Default', 'xxx-theme' ),
		'blue'    => __( 'Blue', 'xxx-theme' ),
		'green'   => __( 'Green', 'xxx-theme' ),
	);

	return $colors;
}
```

By passing a context, for example, `mm-button`, you can set color options for specific components. So if you want your buttons to have the options of blue, green, and purple, and your custom header to have the options of red, orange, and yellow, that's totally possible!


##### Set Overlay Colors
```php
add_filter( 'mm_get_overlay_colors', 'xxx_set_theme_overlay_colors' );
/**
 * Return an array of registered overlay color names.
 *
 * @since   1.0.0
 *
 * @param   string  $context  The context to pass to our filter.
 *
 * @return  array             The array of overlay colors.
 */
function mm_get_overlay_colors( $context = '' ) {

	$colors = array(
		''      => __( 'None', 'mm-components' ),
		'white' => __( 'White', 'mm-components' ),
		'black' => __( 'Black', 'mm-components' ),
	);

	return $colors;
}
```

##### Set Button Styles

##### Set Button Border Weights

##### Set Button Corner Styles

##### Setting Social Icon Types