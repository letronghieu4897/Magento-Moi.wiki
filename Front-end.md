![Front-end](https://www.canva.com/learn/wp-content/uploads/2015/10/Best-Desktop-Wallpapers-For-Creatives-2015-Edition_01.png)
# Front-end
### [Go Footer](#footer)
- **[1.Storefront Theme](#1-storefront-theme)**

*********

## 1. Storefront Theme
### [Go Header](#front-end)

```php
app/design/frontend/Caomoi/
├── moiTheme/
│   ├── etc/
│   │   ├── view.xml
│   ├── web/
│   │   ├── images
│   │   │   ├── logo.svg
│   ├── registration.php
│   ├── theme.xml
│   ├── composer.json

Caomoi 		: Vendor
moiTheme	: Theme
```

```php
STEP BY STEP

1. theme.xml	 		: To declare new custom theme for system. 
2. registration.php		: To register component of custom theme.
3. composer.json 		: To Dependency , Manage install/update.
```

### 1. theme.xml
```xml
theme.xml
================================================================================================
<theme xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/theme.xsd">
    <title>Moi theme 2</title> <!-- your theme's name -->
    <parent>Magento/blank</parent> <!-- the parent theme, in case your theme inherits from an existing theme -->
    <media>
        <preview_image>media/fox.png</preview_image> <!-- the path to your theme's preview image -->
    </media>
</theme>
```

```xsd
xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/theme.xsd
================================================================================================
<?xml version="1.0" encoding="UTF-8"?>
<!--
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:annotation>
        <xs:documentation xml:lang="en">
            Magento Design Theme Configuration File
        </xs:documentation>
    </xs:annotation>

    <xs:element name="theme">
        <xs:complexType>	= = = = = = = = = = = complexType (XML element that contains others elements and/or attributes)
            <xs:sequence>
                <xs:element name="title" type="title"/>
                <xs:element name="parent" type="parent_theme" minOccurs="0"/>
                <xs:element name="media" type="media" minOccurs="0"/>
            </xs:sequence>
        </xs:complexType>
    </xs:element>

    <xs:simpleType name="title">
        <xs:restriction base="xs:string">
            <xs:pattern value=".*[^\s].*"/> = = = = = = = = = = =  ^\s [\* only SPACE, \s SPACE, TAB any white space. ^ : is NOT]
        </xs:restriction>
    </xs:simpleType>

    <!-- Short theme name: '<theme>'. Fully-qualified theme name: '<path>/<theme>'. -->
    <xs:simpleType name="parent_theme">
        <xs:restriction base="xs:string">
            <xs:pattern value="([^/]+/)?[^/]+"></xs:pattern>
        </xs:restriction>
    </xs:simpleType>

    <xs:complexType name="media">
        <xs:sequence>
            <xs:element name="preview_image" type="preview_image" maxOccurs="1"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="preview_image">
        <xs:simpleContent>
            <xs:extension base="xs:string">
                <xs:attribute name="order" type="xs:integer" use="optional"/>
            </xs:extension>
        </xs:simpleContent>
    </xs:complexType>

</xs:schema>
```
### 2. registration.php
```php
registration.php
================================================================================================
<?php
/**
 * Copyright © 2015 Magento. All rights reserved.
 * See COPYING.txt for license details.
 */
\Magento\Framework\Component\ComponentRegistrar::register(
    \Magento\Framework\Component\ComponentRegistrar::THEME,
    'frontend/Caomoi/moiTheme',
    __DIR__
);
```

```php
\Magento\Framework\Component\ComponentRegistrar.php
================================================================================================
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
namespace Magento\Framework\Component;

/**
 * Provides ability to statically register components.
 *
 * @author Josh Di Fabio <joshdifabio@gmail.com>
 *
 * @api
 * @since 100.0.2
 */
class ComponentRegistrar implements ComponentRegistrarInterface
{
    /**#@+
     * Different types of components
     */
    const MODULE = 'module';
    const LIBRARY = 'library';
    const THEME = 'theme';
    const LANGUAGE = 'language';
    const SETUP = 'setup';
    /**#@- */

    /**#@- */
    private static $paths = [
        self::MODULE => [],
        self::LIBRARY => [],
        self::LANGUAGE => [],
        self::THEME => [],
        self::SETUP => []
    ];

    /**
     * Sets the location of a component.
     *
     * @param string $type component type
     * @param string $componentName Fully-qualified component name
     * @param string $path Absolute file path to the component
     * @throws \LogicException
     * @return void
     */
    public static function register($type, $componentName, $path)
    {
        self::validateType($type);		
        if (isset(self::$paths[$type][$componentName])) {
            throw new \LogicException(
                ucfirst($type) . ' \'' . $componentName . '\' from \'' . $path . '\' '
                . 'has been already defined in \'' . self::$paths[$type][$componentName] . '\'.'
            );
        } else {
            self::$paths[$type][$componentName] = str_replace('\\', '/', $path);
        }
    }

    /**
     * {@inheritdoc}
     */
    public function getPaths($type)
    {
        self::validateType($type);
        return self::$paths[$type];
    }

    /**
     * {@inheritdoc}
     */
    public function getPath($type, $componentName)
    {
        self::validateType($type);
        return self::$paths[$type][$componentName] ?? null;
    }

    /**
     * Checks if type of component is valid
     *
     * @param string $type
     * @return void
     * @throws \LogicException
     */
    private static function validateType($type)
    {
        if (!isset(self::$paths[$type])) {
            throw new \LogicException('\'' . $type . '\' is not a valid component type');
        }
    }
}
```
```php
EXPLAINATION
================================================================================================
1. register($type, $componentName, $path) : get parameter from registration.php
$type 			= 'theme'
$componentName	= 'frontend/Caomoi/moiTheme'
$path			= '/Volumes/Secure/caomoi/app/design/frontend/Caomoi/moiTheme/'

2. Run function validateType($type) : To check type, if type not define, throw exception.
Type below : 
	const MODULE = 'module';
    const LIBRARY = 'library';
    const THEME = 'theme';
    const LANGUAGE = 'language';
    const SETUP = 'setup';

3. Check in array store components were declared, if it existed throw exception.

4. Store data to $paths

private static $paths = [
        self::MODULE => [],
        self::LIBRARY => [],
        self::LANGUAGE => [],
        self::THEME => [],
        self::SETUP => []
    ];

self::$paths[$type][$componentName] = str_replace('\\', '/', $path);

Change '/' to '\' for $path get from registration.php store data to $paths to register to system new theme. 
```

### 3. composer.json
```json
composer.json
================================================================================================
{
  "name": "Caomoi/moiThemeTwo",
  "description": "N/A",
  "require": {
    "php": "~5.5.0|~5.6.0|~7.0.0",
    "magento/theme-frontend-blank": "100.0.*",
    "magento/framework": "100.0.*"
  },
  "type": "magento2-theme",
  "version": "100.0.1",
  "license": [
    "OSL-3.0",
    "AFL-3.0"
  ],
  "autoload": {
    "files": [
      "registration.php"
    ]
  }
}
```
# Footer
### [Go Header](#front-end)