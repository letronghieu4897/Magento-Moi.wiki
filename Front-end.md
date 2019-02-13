![Front-end](https://www.canva.com/learn/wp-content/uploads/2015/10/Best-Desktop-Wallpapers-For-Creatives-2015-Edition_01.png)
# Front-end
### [Go Footer](#footer)
- **[1.Storefront Theme](#1-storefront-theme)**
	- **[2.XML : eXtensible Markup Language.](#2-xml)**
	- **[3.XSD : XML Schema Definition.](#3-xsd)**
	- **[4.Locate : Templates, Layouts, styles](#4-locate)**
	- **[5.Theme structure](#5-theme-structure)**
	- **[6.Theme inheritance](#6-theme-inheritance)**
	- **[7.Adding Custom Favicons](#7-adding-custom-favicons)**
	- **[8.Configure images properties for a theme](#8-configure-images-properties-for-a-theme)**
	- **[9.Configure product video options](#9-configure-product-video-options)**
	- **[10.JavaScript Bundling](#10-javaScript-bundling)**

- **[1.Storefront Layout](#1-storefront-layout)**
	- **[2.Layout instructions](#2-layout-instructions)**
	- **[3.Layout file types](#3-layout-file-types)**
	- **[4.Extend a layout](#4-extend-a-layout)**
	- **[5.Override a layout](#5-override-a-layout)**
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
4. etc/view.xml			: Configuration file.
```

### 1 theme.xml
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

### 4. etc/view.xml
```xml
/Volumes/Secure/caomoi/app/design/frontend/Caomoi/moiThemeTwo/etc/view.xml
================================================================================================
<?xml version="1.0"?>
<!--
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<view xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/view.xsd">
    <media>
        <images module="Magento_Catalog">
            <image id="bundled_product_customization_page" type="thumbnail">
                <width>140</width>
                <height>140</height>
            </image>
            <image id="cart_cross_sell_products" type="small_image">
                <width>240</width>
                <height>300</height>
            </image>
        </images>
    </media>
    <vars module="Magento_Catalog">

        <!-- Gallery and magnifier theme settings. Start -->
        <var name="gallery">
            <var name="navtype">slides</var> <!-- Sliding type of thumbnails (slides/thumbs) -->
            <var name="transition">
                <var name="effect">slide</var> <!-- Sets transition effect for slides changing (slide/crossfade/dissolve) -->
                <var name="duration">500</var> <!-- Sets transition duration in ms -->
            </var>
            <var name="fullscreen">
                <var name="nav">thumbs</var> <!-- Fullscreen navigation style (false/thumbs/dots) -->
                <var name="loop">true</var> <!-- Fullscreen navigation loop (true/false/null) -->
                <var name="arrows">false</var> <!-- Turn on/off arrows on the sides preview in fullscreen (true/false/null) -->
                <var name="caption">false</var> <!-- Display alt text as image title in fullscreen(true/false) -->
                <var name="navdir">horizontal</var> <!--Sliding direction of thumbnails in fullscreen(horizontal/vertical)  -->
                <var name="navtype">slides</var> <!-- Sliding type of thumbnails (slides/thumbs) -->
                <var name="transition">
                    <var name="effect">dissolve</var> <!-- Sets transition effect for slides changing (slide/crossfade/dissolve) -->
                    <var name="duration">500</var> <!-- Sets transition duration in ms -->
                </var>
            </var>
        </var>

        <var name="magnifier">
            <var name="fullscreenzoom">20</var>  <!-- Zoom for fullscreen (integer)-->
            <var name="top"></var> <!-- Top position of magnifier -->
        </var>

        <var name="breakpoints">
            <var name="mobile">
                <var name="conditions">
                    <var name="max-width">767px</var>
                </var>
                <var name="options">
                    <var name="options">
                        <var name="nav">dots</var>
                    </var>
                </var>
            </var>
        </var>
        <!-- end. Gallery and magnifier theme settings -->

        <var name="product_small_image_sidebar_size">100</var>  <!-- Override for small product image -->
        <var name="product_base_image_size">275</var>           <!-- Override for base product image -->
        <var name="product_base_image_icon_size">48</var>       <!-- Base product image icon size -->

        <var name="product_list_image_size">166</var>           <!-- New Product image size used in product list -->
        <var name="product_zoom_image_size">370</var>           <!-- New Product image size used for zooming -->

        <var name="product_image_white_borders">0</var>
    </vars>
    <vars module="Magento_Bundle">
        <var name="product_summary_image_size">58</var>         <!-- New Product image size used for summary block-->
    </vars>
    <vars module="Js_Bundle">
        <var name="bundle_size">1MB</var>
    </vars>
    <exclude>
        <item type="file">Lib::jquery/jquery.min.js</item>
    </exclude>
</view>
```

```xsd
/Volumes/Secure/caomoi/vendor/magento/framework/Config/etc/view.xsd
================================================================================================
<?xml version="1.0" encoding="UTF-8"?>
<!--
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
    <xs:element name="view">					= = = = = = = = = =	<element> view </element>
        <xs:complexType>						= = = = = = = = = =	Contain many elements and/or attributes
            <xs:choice maxOccurs="unbounded">	= = = = = = = = = =	<choice> : Only one element inside <choice> container is chosen in one time.
                <xs:element name="vars" maxOccurs="unbounded"> = = = = = = = = = = "unbounded" = 1.
                    <xs:complexType>
                        <xs:sequence>			= = = = = = = = = = <sequence> : element appear sequencelly
                            <xs:element name="var" type="varType" maxOccurs="unbounded"/>
                        </xs:sequence>
                        <xs:attribute name="module" type="xs:string" use="required"/>
                    </xs:complexType>
                    <xs:unique name="varNameIdentifier">
                        <xs:selector xpath="var"/>
                        <xs:field xpath="@name"/>
                    </xs:unique>
                </xs:element>
                <xs:element name="exclude" minOccurs="0" type="excludeType"/>
                <xs:element name="media" minOccurs="0" type="mediaType"/>
            </xs:choice>
        </xs:complexType>
        <xs:unique name="varsModuleIdentifier">
            <xs:selector xpath="vars"/>
            <xs:field xpath="@module"/>
        </xs:unique>
    </xs:element>
    <xs:complexType name="varType" mixed="true">
        <xs:sequence minOccurs="0" maxOccurs="unbounded">
            <xs:element name="var" type="varType"/>
        </xs:sequence>
        <xs:attribute name="name" type="xs:string" use="required"/>
        <xs:attribute name="value" type="xs:string"/>
    </xs:complexType>
    <xs:complexType name="mediaType" mixed="true">
        <xs:sequence>
            <xs:element name="images" type="imageType" minOccurs="0" maxOccurs="unbounded"/>
            <xs:element name="videos" type="videoType" minOccurs="0" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>

    <xs:complexType name="imageType">
        <xs:sequence>
            <xs:element name="image" minOccurs="1" maxOccurs="unbounded">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="width" type="xs:positiveInteger" minOccurs="0" nillable="true"/>
                        <xs:element name="height" type="xs:positiveInteger" minOccurs="0" nillable="true"/>
                        <xs:element name="constrain" type="xs:boolean" minOccurs="0" nillable="true"/>
                        <xs:element name="aspect_ratio" type="xs:boolean" minOccurs="0" nillable="true"/>
                        <xs:element name="frame" type="xs:boolean" minOccurs="0" nillable="true"/>
                        <xs:element name="transparency" type="xs:boolean" minOccurs="0" nillable="true"/>
                        <xs:element name="background" minOccurs="0" nillable="true">
                            <xs:simpleType>
                                <xs:restriction base="xs:string">
                                    <xs:pattern value="\[(\d{1,3}),\s*(\d{1,3}),\s*(\d{1,3})\]"/>
                                </xs:restriction>
                            </xs:simpleType>
                        </xs:element>
                    </xs:sequence>
                    <xs:attribute name="id" type="xs:string" use="required"/>
                    <xs:attribute name="type">
                        <xs:simpleType>
                            <xs:union>
                                <xs:simpleType>
                                    <xs:restriction base="xs:string">
                                        <xs:enumeration value="thumbnail"/>
                                        <xs:enumeration value="small_image"/>
                                        <xs:enumeration value="image"/>
                                        <xs:enumeration value="swatch_image"/>
                                        <xs:enumeration value="swatch_thumb"/>
                                    </xs:restriction>
                                </xs:simpleType>
                                <xs:simpleType>
                                    <xs:restriction base="xs:string">
                                        <xs:pattern value="[a-z]+(_?[a-z])+"/>
                                    </xs:restriction>
                                </xs:simpleType>
                            </xs:union>
                        </xs:simpleType>
                    </xs:attribute>
                </xs:complexType>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="module" type="xs:string" use="required"/>
    </xs:complexType>

    <xs:complexType name="videoType">
        <xs:sequence>
            <xs:element name="video" minOccurs="1" maxOccurs="unbounded">
                <xs:complexType>
                    <xs:sequence>
                        <xs:element name="play_if_base" type="xs:boolean" minOccurs="0"/>
                        <xs:element name="show_related" type="xs:boolean" minOccurs="0"/>
                        <xs:element name="video_auto_restart" type="xs:boolean" minOccurs="0"/>
                    </xs:sequence>
                    <xs:attribute name="id" type="xs:string" use="required"/>
                    <xs:attribute name="type" use="required">
                        <xs:simpleType>
                            <xs:restriction base="xs:string">
                                <xs:enumeration value="play_if_base"/>
                                <xs:enumeration value="show_related"/>
                                <xs:enumeration value="video_auto_restart"/>
                            </xs:restriction>
                        </xs:simpleType>
                    </xs:attribute>
                </xs:complexType>
            </xs:element>
        </xs:sequence>
        <xs:attribute name="module" type="xs:string" use="required"/>
    </xs:complexType>

    <xs:complexType name="excludeType">
        <xs:sequence>
            <xs:element name="item" type="itemType" maxOccurs="unbounded"/>
        </xs:sequence>
    </xs:complexType>
    <xs:complexType name="itemType">
        <xs:simpleContent>
            <xs:extension base="xs:string">
                <xs:attribute name="type" use="required">
                    <xs:simpleType>
                        <xs:restriction base="xs:string">
                            <xs:enumeration value="file"/>
                            <xs:enumeration value="directory"/>
                        </xs:restriction>
                    </xs:simpleType>
                </xs:attribute>
            </xs:extension>
        </xs:simpleContent>
    </xs:complexType>
</xs:schema>

```


## 2. XML
### [Go Header](#front-end)
```diff
+ USE XML to transfer data. You want to send data from server to client, but you don't need to send layout as HTML. You can use XML. 
```
```xml
<?xml version="1.0"?>
<note>
  <to id="attribute">Tove</to>
  <from>Jani</from>
</note>
```

## 3. XSD
### [Go Header](#front-end)
```xsd
SCHEMA 
======================================================================================================
<?xml version="1.0"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema"
targetNamespace="https://www.w3schools.com"
xmlns="https://www.w3schools.com"
elementFormDefault="qualified">

<xs:element name="note">
  <xs:complexType>
    <xs:sequence>
      <xs:element name="to" type="xs:string"/>
      <xs:element name="from" type="xs:string"/>
    </xs:sequence>
  </xs:complexType>
</xs:element>

</xs:schema>
```

### Reference to XSD
```xml
<?xml version="1.0"?>

<note
xmlns="https://www.w3schools.com"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xsi:schemaLocation="https://www.w3schools.com/xml/note.xsd">

OR

xsi:noNamespaceSchemaLocation="urn:magento:framework:Config/etc/theme.xsd>

  <to>Tove</to>
  <from>Jani</from>
  <heading>Reminder</heading>
  <body>Don't forget me this weekend!</body>
</note>
```

```diff
- urn:magento:framework:Config/etc/theme.xsd

urn:magento = = = = = = = = = URN identifier
framework 	= = = = = = = = = reference type identifier
Config/etc/theme.xsd  = = = = path to framework's directory.
```

### XSD in MAGENTO
```php
- Magento support 2 types 
	+ Module XSD
	+ Framework XSD

Module XSD 		: urn:magento:module:Magento_Flow:flows/content.xsd
	- urn:magento 		= = = = = = is the URN identifier
	- module 			= = = = = = is the reference type identifier
	- Magento_Flow 		= = = = = = is the name of the module. This must be exactly the same as the module specified by ComponentRegistrar in the registration.php file.
	- flows/content.xsd = = = = = = is the relative path to the module’s directory.

Framework XSD 	: urn:magento:framework:Api/etc/extension_attributes.xsd
	- urn:magento 		= = = = = = is the URN identifier
	- framework 		= = = = = = is the reference type identifier. You can also add additional framework libraries as separate components with framework-<sub-name>
	- Api/etc/extension_attributes.xsd = = = = = = is the relative path to the framework’s directory.
```

### Element XSD
```php
1. <xs:complexType> 	= = = = = = = element contain elements and/or attributes

2. <xs:sequence>		= = = = = = = element appears sequentially

3. <xs:choice>			= = = = = = = allow only one of all element declared in <choice> container.

4. <xs:annotation> 		= = = = = = = comments 
├── 5. <xs:documentation> 	= = = = = = = inside <annotation> to input text 

6. <xs:key>				= = = = = = = specify an attribute or element value as a key (unique, non-nullable and always presents)

7. <xs:selector>		= = = = = = = select a set of elements for an identity constraint

8. <xs:field>			= = = = = = = identify a single element or attribute

9. Xpath 				= = = = = = = note/to[1] : get first <to> element insite <note> element

10. <xs:restriction>	= = = = = = = define element with a restriction
├── 11. <xs:pattern>		= = = = = = = as regular expression
├── 12. <xs:enumeration>	= = = = = = = as enum, when you have some value as radio button.
```

## 4. Locate
### [Go Header](#front-end)
```php
FLOW 

Templates 	: Use template path hints : <url>?templatehints=1 to define file template

Layouts 	: Finding template file, then find layout in 
----------------------------------------------------------------------------------------
1. <current_theme_dir>/<Namespace>_<Module>/layout/

2. <parent_theme(s)_dir>/<Namespace>_<Module>/layout/

3. <module_dir>/view/frontend/layout/

4. <module_dir>/view/base/layout/
----------------------------------------------------------------------------------------

Styles : 
----------------------------------------------------------------------------------------
1. Theme styles <current_theme_dir>/web/css/

2. Module theme styles <current_theme_dir>/<Namespace>_<Module>/web/css/

3. Parent theme styles <parent_theme_dir>/web/css/

4. Parent theme Module styles <parent_theme_dir>/<Namespace>_<Module>/web/css/

5. Module styles for the frontend area <module_dir>/view/frontend/web/css/

6. Module styles for the base area <module_dir>/view/base/web/css/
----------------------------------------------------------------------------------------
```

## 5. Theme structure
### 1. Magento theme structure
```php
app/design/frontend/<Vendor>/				: Custom Theme
vendor/magento/theme-frontend-<theme_code>	: Composer
```
### 2. Theme Components 
```php
<theme_dir>/
├── <Vendor>_<Module>/		: Module-specific styles, layouts, and templates.
│	├── web/
│	│	├── css/			: Module-specific styles (module are in the _module.less file, and styles for widgets are in _widgets.less)
│	│	│	├── source/
│	├── layout/				: Layout files which extend the default module or parent theme layouts. (override/base/ : default | override/<parent_theme>/ )
│	│	├── override/
│	├── templates/			: extend templates
├── etc/
├── i18n/ 					: .csv files with translations.
├── media/					: theme preview 
├── web/					: Static files
│	├── css/
│	│	├── source/ 		: except "source" sub-directory (Contain .less)
│	├── fonts/				: theme fonts
│	├── images/				: theme images
│	├── js/					: theme javascript files
├── composer.json 			: Describes the theme dependencies
├── registration.php 		: Register 
├── theme.xml 				: Declare
```

### 3. Theme files
```php
1. STATIC FILEs
==================================================================
<theme_dir>/
├── media/
├── web
│	├── css/ (except the "source" sub-directory)
│	├── fonts/
│	├── images/
│	├── js/
==================================================================


2. DYNAMIC FILEs
==================================================================
<theme_dir>/
├── Magento_<module>/ 
│	├── web/
│	│	├── css/
│	│	│	├── source/
│	├── layout/
│	│	├── override/
│	├── templates/
├── web/
│	├── css/
│	│	├── source/
==================================================================
```

## 6. Theme inheritance
### [Go Header](#front-end)
```php
1. Set parent theme 		: In theme.xml  ( <parent> -------- </parent> )

2. Override view.xml		: etc/view.xml

3. Override Static assets 	: /web/

4. Override templates 		: module template ( /<Module_Template>/template/... ) EXAMPLE : Magento_Checkout/template/cart/minicart.phtml 

5. Extend layouts 			: Unlike templates or images, Layout not only override also can be extended : .../layout/...

6. Override layouts 		: .../layout/override/...
```

## 7. Adding Custom Favicons
### [Go Header](#front-end)
```php
1. Insert image in 	: 	<your_theme_dir>/Magento_Theme/web 

2. Create 			: 	<your_theme_dir>/Magento_Theme/layout/default_head_blocks.xml

3. Clear cache browser, pub/static and var (Except file .htaccess)
```
```xml
default_head_blocks.xml

<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <head>
        <link src="Magento_Theme::favicon-32x32.png" rel="icon" sizes="32x32" />
    </head>
</page>
```

## 8. Configure images properties for a theme
### [Go Header](#front-end)
```php
Stored in ../etc/view.xml

php <magento install dir>/bin/magento catalog:images:resize
```

### Types of image in magento 2

**1. Base**
![Base](https://www.ostraining.com/cdn/images/magento/images/base-image.png)

**2. Thumbnail**
![Thumbnail](https://www.ostraining.com/cdn/images/magento/images/thumbnail-images.png)
**3. Small**
![Small](https://www.ostraining.com/cdn/images/magento/images/small-image.png)

**4. Swatch**
![Swatch](https://www.ostraining.com/cdn/images/magento/images/swatch-images-magento.png)


## 9. Configure product video options
### [Go Header](#front-end)
```xml 
Config.xml 
====================================================================================

<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Store:etc/config.xsd">
    <default>
        <catalog>
            <product_video>
                <play_if_base>1</play_if_base>					: Play automatically on page load.	|
                <show_related>1</show_related>					: Display related videos.			|	Default is 0
                <video_auto_restart>1</video_auto_restart>		: Auto re-play video.				|
            </product_video>
        </catalog>
    </default>
</config>
```

## 10. JavaScript Bundling
### [Go Header](#front-end)

### What is JavaScript Bundling 
```php
1. JS bundling is optimization technique : reduce number of requests for JS files. 

2. Bundling : Merge a lot of JS files into few bundle files. And then downloading those bundles to each page 

3. Because Sychrono, page rendering is blocked until all bundles finished downloading.

4. Only working on Production mode

5. Only enable using CLI
```

### Enable JavaScript bundling
```bash 
$ php bin/magento deploy:mode:set production						= switch to production mode
	
$  php -f bin/magento config:set dev/js/enable_js_bundling 1		= Enable JavaScript bundling

$  php -f bin/magento config:set dev/js/minify_files 1				= Optimize bundling by minifying JavaScript files

$  php -f bin/magento config:set dev/static/sign 1					= Enable cache busting on static file URLs. This ensures users get the latest version of the assets anytime they update
```

### Excluding files
```php
The <exclude> node in the etc/view.xml file			: Excluding from bundle process
```

### Setting bundle file size
```php
bundle_size 			: Should be at least 100kB

### Fine tuning your theme
```php
- In etc/view.xml 

- Identify which JavaScript files to bundle for theme:

	1. Create a blank page with the layouts you would like to tune.
	2. Compare the JavaScript files loaded in the pages with the JavaScript files in Magento.
	3. Use the results of that comparison to build your exclude list.

```
## 1. Storefront Layout
### [Go Header](#front-end)
```php
=========================================================
DEFINATION
=========================================================

1. Layout 		: represent structure of Page

2. Container 	: represent the placeholders within page structure

3. Block 		: represent UI controls or components within Container placeholders.
```
![Layout](https://devdocs.magento.com/common/images/layouts_block_containers_defn21.png)
```php
1. Layouts 		: Using XML to identifies all containers and blocks composing the page

2. Containers	: Assign content structure to page. ===== left-column, main-column, header and footer... =====
									
3. Blocks		: Render the UI elements. Using templates to generate the HTML. ===== category list, a mini cart, product tags =====
```
### Basic Layout 
```php
1. <Magento_Theme_module_dir>/view/frontend/layout/default.xml 				: Define page layout 
2. <Magento_Theme_module_dir>/view/frontend/layout/default_head_blocks.xml	: Define scripts, images...
```

### Layout file types : by role 
```php
1. Page layout 			: Declare PAGE, [XML], ===== two-column ... ===== <body>

2. Page configuration	: Declare STRUCTURE, CONTENTS and META-information [XML] of page <html>, <head>, <body>

3. Generic layout 		: Declare PAGE detailed STRUCTURE and CONTENTS <body> =====  Used for pages returned by AJAX requests, emails, HTML snippets, and so on =====
```

### Module and Theme layout files
```php
1. Base Layout (Module layout)
	- Page configuration and generic layout files	: <module_dir>/view/frontend/layout
	- Page layout 									: <module_dir>/view/frontend/page_layout

2. Theme layouts
	- Page configuration and generic layout files	: <theme_dir>/<Namespace>_<Module>/layout
	- Page layout 									: <theme_dir>/<Namespace>_<Module>/page_layout
```

### Layout files processing
```php
1. Collect all layouts files

2. Determines the sequence inherited themes

3. Travelling from last ancestor to current
	- Adds extending files
	- Replaces overridden layout files

4. Merges all layout files.
```

### Layout file validation
```php
1. Developer mode 				: validated in .xml and .xsd files. 

2. Production or Default mode 	: validated in .xml and .xsd files. store log in var/log without throwing exception
```

## 2. Layout instructions
### [Go Header](#front-end)

### What's in this topic
```php
1. Two possible ways to customize page layout : 
	- Changing layout files.
	- Altering templates.

2. Use it to
	- Move a page element to another parent element.
	- Add content.
	- Remove a page element.
```

### Common layout instructions 
```php
1. <block>										: Defines a block. use template to generate HTML
		
2. <container>									: Structure without content, hold blocks or containers. Renders child elements

3. before and after attributes					: Set position of elements

4. <action>										: Calls public methods on block API (Must be located inside <block>)
	
5. <referenceBlock> and <referenceContainer>	: Updates 

6. <move>										: set Block or Container as a child of another element.

7. <remove>										: Only remove static resources in <head> page. Removing blocks or Containers, use <remove> for <reference-->
	
8. <update> 									: Includes a certain layout file

9. <argument>									: Pass an argument

10. <arguments>									: Is a required container for <argument> : Not have its own attribute
```
## 3. Layout file types
### [Go Header](#front-end)

### What's in this topic
```php
1. Page Layout 			: 

2. Page Configuration	: 

3. Generic layouts		: 
```

### Page Layout
```php
1. <container>

2. <referenceContainer>

3. <move>

4. <update>
```

```xml
SAMPLE 
<Magento_Theme_module_dir>/view/frontend/page_layout/2columns-left.xml
================================================================================
<layout xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_layout.xsd">
    <update handle="1column"/>
    <referenceContainer name="columns">
        <container name="div.sidebar.main" htmlTag="div" htmlClass="sidebar sidebar-main" after="main">
            <container name="sidebar.main" as="sidebar_main" label="Sidebar Main"/>
        </container>
        <container name="div.sidebar.additional" htmlTag="div" htmlClass="sidebar sidebar-additional" after="div.sidebar.main">
            <container name="sidebar.additional" as="sidebar_additional" label="Sidebar Additional"/>
        </container>
    </referenceContainer>
</layout>

```
### Page Layout Declaration
```php
1. Module layout declarations	: <module_dir>/view/frontend/layouts.xml

2. Theme layout declaration		: <theme_dir>/<Namespace>_<Module>/layouts.xml
```
```xml
<Magento_Theme_module_dir>/view/frontend/layouts.xml
========================================================================
<page_layouts xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/PageLayout/etc/layouts.xsd">
    <layout id="1column">
        <label translate="true">1 column</label>
    </layout>
    <layout id="2columns-left">
        <label translate="true">2 columns with left bar</label>
    </layout>
    <layout id="2columns-right">
        <label translate="true">2 columns with right bar</label>
    </layout>
    <layout id="3columns">
        <label translate="true">3 columns</label>
    </layout>
</page_layouts>
```

### Page Configuration
```php
1. Module page configurations	: <module_dir>/view/frontend/layout

2. Theme page configurations	: <theme_dir>/<Namespace>_<Module>/layout
```

```php
===Page Configuration=== use to add content to wireframe defined in ===Page Layout===
```

### Generic Layout
```php
1. Module generic layouts	: <module_dir>/view/frontend/layout

2. Theme generic layouts	: <theme_dir>/<Namespace>_<Module>/layout
```

```php
Generic layouts define the contents and detailed structure inside the <body> section of the HTML page markup.
```
```xml
EXAMPLE
====================================================================================================
<layout xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/layout_generic.xsd">
    <update handle="formkey"/>
    <update handle="adminhtml_googleshopping_types_block"/>
    <container name="root">
        <block class="Magento\Backend\Block\Widget\Grid\Container" name="googleshopping.types.container" template="Magento_Backend::widget/grid/container/empty.phtml"/>
    </container>
</layout>
```

## 4. Extend a layout
### [Go Header](#front-end)

```php
Extending when amount of customization is SMALL
```
```php
Page Configuration or Generic Layout

<theme_dir>
 |__/<Namespace>_<Module>
   |__/layout
     |--<layout1>.xml
     |--<layout2>.xml
```
```php
EXAMPLE

For example, to customize the layout defined in 

<Magento_Catalog_module_dir>/view/frontend/layout/catalog_product_view.xml,
 
you need to add a layout file with the same name in your custom theme, such as:

<theme_dir>/Magento_Catalog/layout/catalog_product_view.xml
```

```php
Page Layout

<theme_dir>
 |__/<Namespace>_<Module>
   |__/page_layout
     |--<layout1>.xml
     |--<layout2>.xml
```
### Processing extending layouts
```php
1. Load layout handle, layout instructions
2. Appends to the result
```

## 5. Override a layout
### [Go Header](#front-end)

```php
Overrding when amount of customizations is LARGE
```

### Override Base layouts
```php
<theme_dir>
  |__/<Namespace_Module>
    |__/layout
      |__/override
         |__/base
           |--<layout1>.xml
           |--<layout2>.xml
```

### Override Theme layouts\
```php
<theme_dir>
  |__/<Namespace_Module>
    |__/layout
      |__/override
         |__/theme
            |__/<Parent_Vendor>
               |__/<parent_theme>
                  |--<layout1>.xml
                  |--<layout2>.xml
```
# Footer
### [Go Header](#front-end)