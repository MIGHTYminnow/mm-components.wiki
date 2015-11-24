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