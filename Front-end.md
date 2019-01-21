![Front-end](https://varianto25.com/assets/img/wallpapers/front-end/social.jpg)
# Front-end
### [Go Footer](#footer)
- **[1. Override Order Confirmation Email](#1override-order-confirmation-email)**
- **[2. Override block, theme.........](#2override-block-theme)**
- **[3. Create new tab](#3create-new-tab)**
- **[4. Create new CMS page and add css](#4create-new-cms-page-and-add-css)**
- **[5. Add static block into sidebar left](#5add-static-block-into-sidebar-left)**
- **[6. Add static block into a block](#6add-static-block-into-a-block)**
- **[7. Container and Block](#7container-and-block)**
- **[8. Banner and Slider](#8banner-and-slider)**
- **[9. Multiple languages (Translate Languages)](#9multiple-languages)**
- **[10. Fix layout of theme ](#10fix-layout-of-theme)**
- **[11. Get image from Category Image](#11get-image-from-category-image)**
- **[12. Navigation Attribute](#12navigation-attribute)**
*** 
## 1.Override Order Confirmation Email
### [Go Header](#front-end)
```txt
Marketing > Email Template > Add New Template > Choose New Order > Load
```
```bash
$ OVERRIDE ORDER CONFIRMATION EMAIL
. ________________________________________________________________________________________
├── design
│     └── frontend
|	     └── [Vendor]
|		     └── [Extention]
|			      └── Magento_Sales
|					 └── templates
|						 └── email
|							└── items
|							      └── order
|								     └── default.phtml
. _________________________________________________________________________________________
```
```txt 
Go to registration.php 
\vendor\magento\module-sales\registration.php
```
```php
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */

\Magento\Framework\Component\ComponentRegistrar::register(
    \Magento\Framework\Component\ComponentRegistrar::MODULE,
    'Magento_Sales',
    __DIR__
);

```
```txt
Create folder in 

├── design
│     └── frontend
|	     └── [Vendor]
|		     └── [Extention]

With name is Magento_Sales : get from registration.php

Then create path source same path into file default.phtml [Look at Tree]
```
## 2.Override block, theme.........
### [Go Header](#front-end)
```php
1. Go into file registration.php : -> get name of folder : [Netpower_Ghn]
2. Go to design > frontend > [Vendor] > [Theme] > Create folder with name get from [Netpower_Ghn] [1].
3. Create file name the same with file is overrided [Same path] (from template/...)
```

```xml
Block 
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <update handle="review_product_form_component"/>
    <body>
        <referenceBlock name="product.info.details">
            <referenceBlock name="reviews.tab" remove="true"/>
             <block class="Magento\Review\Block\Product\Review" name="trustpilot.review.tab" template="Trustpilot_Reviews::review.phtml" />
        </referenceBlock>
    </body>
</page>


1. referenceBlock : Only need the name. [Or referenceContainer]
2. Only reference container contain the block we want to override. 
```
## 3.Create new tab 
### [Go Header](#front-end)
```xml
<Example> Review Product </Example>
. ___________________________________________
├── [Vendor]_[Extention]
│            ├── layout
|	     │     └── catalog_product_view.xml
|	     └── templates 
|		   └── review.phtml
. ____________________________________________

<1> Create theme </1>
<2> Create file same name in Core : catelog_product_view.xml</2>
<3> Create new block </3>
<4> Create template file : templates > review.phtml
```
```xml
catalog_product_view.xml

<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceBlock name="product.info.details">
            <referenceBlock name="reviews.tab" remove="true"/>
            <block class="Magento\Catalog\Block\Product\View" name="trustpilot.review.tab" as="trustpilot.reviews" template="Trustpilot_Reviews::review.phtml" group="detailed_info">
            	<arguments>
            		<argument translate="true" name="title" xsi:type="string">Review</argument>
            	</arguments>
            </block>
        </referenceBlock>
    </body>
</page>
```
```php
$block : this variable use as Class in block declare above. [Magento\Catalog\Block\Product\View] 

We can you $block as View. 
```

## 4.Create new CMS page and add css
### [Go Header](#front-end)
```txt
1
```
- Create forlder follow below tree
```txt
. ________________________________________________________________________________________
├── app
│     └── code
|	     └── design
|		     └── frontend
|			      └── [Vendor Theme]
|					 	└── [Source Theme]
|								  └── web 
|									   └── scss
|											 ├── helper
|											 ├── layout
|											 └── mixins
. __________________________________________________________________________________________
```
```txt
2
```
- Create gulpfile.js in root folder
```javascript
var gulp = require('gulp');
var sass = require('gulp-sass');
var livereload = require('gulp-livereload');
//var sourcemaps = require('gulp-sourcemaps');

gulp.task('sass-porto_child', function(){
  return gulp.src('app/design/frontend/Smartwave/porto_child/web/css/custom.scss')
  	//.pipe(sourcemaps.init())
    .pipe(sass({outputStyle: 'compressed'})) //expanded, nested, compact, compressed
  	//.pipe(sourcemaps.write())
    .pipe(livereload())
    .pipe(gulp.dest('app/design/frontend/Smartwave/porto_child/web/css/'))
    .pipe(gulp.dest('pub/static/frontend/Smartwave/porto_child/nb_NO/css/'));
});

gulp.task('watch', function(){
    livereload.listen();
	  gulp.watch('app/design/frontend/Smartwave/porto_child/web/css/scss/**/*', ['sass-porto_child']);   
});
```
- Change name folder in above file
```txt
3
```
- Create new file package.json
- Copy package.json.sample -> package.json
- Run sudo npm install

```txt
4
```
- Create content for CMS Page 
```html

EXAMPLE

<h1 style="color:#4A4A4A;"><strong>DEKK OG FELG GUIDE</strong></h1>
<p style="width: 484px;">Vi vet det kan vær forrvirende å bestille dekk. Her for du forklaringen som kanskje gjør det litt enkeler. Alle dekk står det et noen tall og bokstav kombinasjoner, som sier noe om type, størrelse og kvaliteten på dekket.</p>
<h2 style="color:#4A4A4A;"><strong>205<span style="color: #b4b4b4;">/55 R 16 87V</span> | SLITEBANE</strong></h2>
<p style="width: 484px;">Det første tallet (205) er bredden på dekkets slitebane i millimeter, her 205 mm.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/</span>55 <span style="color: #b4b4b4;">R 16 87V </span>| PROFIL</strong></h2>
<p style="width: 484px;">Dekkets profil sier noe om dekkets høyde i forhold til bredde. 55 betyr at dekkets høyde er 55 prosent av bredden.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55</span> R <span style="color: #b4b4b4;">16 87V</span> | KONSTRUKSJON</strong></h2>
<p style="width: 484px;">Indikerer konstruksjonsmåte, i dette tilfellet radialdekk. Kan også være D diagonale (gammel måte).</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55 R</span> 16 <span style="color: #b4b4b4;"> 87V</span> | FELG</strong></h2>
<p style="width: 484px;">Felgens størrelse, diameter målt i tommer.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55 R 16</span> 87<span style="color: #b4b4b4;">V</span> | BELASTNINGSKLASSE</strong></h2>
<p style="width: 484px;">Belastningsklasse, egen tabel som, 87 = 545 kg. <br> <br> ESK: 545 kg x 4 hjul = 2&nbsp;180 kg totalvekt på bil.</p>
<h2 style="color:#4A4A4A;"><strong><span style="color: #b4b4b4;">205/55 R 16 87</span>V<span style="color: #b4b4b4;"></span> | HASTIGHETSKLASSE</strong></h2>
<p>Belastningsklasse, v = 240 km/h <br><br> Q = 160 km/h, <br><br> R = 170 km/h <br><br> S = 180 km/h <br><br> T = 190 km/h <br><br> H = 210 km/h <br><br> V = 240 km/h <br><br> W = 270 km/h <br><br> Y = 300 km/h</p>
```

```txt
5
```
* Code css 
	- Create file scss in folder layout has been already created above. 
```txt
6
```
- Create file custom.scss in folder scss has been already created above. 

```scss 
Import file scss into this file.
//EXAMPLE
//IMPORT SCSS ONLY, NO CSS HERE
@import "scss/helper/variables";
@import "scss/mixins/media";
@import "scss/mixins/css3-mixins";
@import "scss/mixins/custom";

@import "scss/layout/common";
@import "scss/layout/contact";
@import "scss/layout/cart";
@import "scss/layout/checkout";
@import "scss/layout/header";
@import "scss/layout/footer";
@import "scss/layout/home";
@import "scss/layout/category";
@import "scss/layout/new-product-list";
@import "scss/layout/product";
@import "scss/layout/product-list";
@import "scss/layout/login";
@import "scss/layout/register";
@import "scss/layout/blog";
@import "scss/layout/page";
@import "scss/layout/my-profile";
@import "scss/layout/search";
@import "scss/layout/popup";
@import "scss/layout/quick-add-to-cart";
@import "scss/layout/update-cart";
@import "scss/layout/404";

/*
	Example for media mixins:
	@include phone{
		//content goes here
	}

	Example for css3 mixins:
	@include border-radius(2px 3px 4px 5px);
	
*/

```

```txt
7
```
- Next, We look at the gulpfile.js created before. 

## 5.Add static block into sidebar left
### [Go Header](#front-end)
**1** For only one page specific.
```txt
1. Go to Admin site 
2. Content > Pages > [Your Page] > Edit > Design > Layout Update XML
3. Add to Layout Update XML the below code.
```

```xml
<referenceContainer name="sidebar.additional">
     <block class="Magento\Cms\Block\Block" name="[sidebar_left]">
        <arguments>
            <argument name="block_id" xsi:type="string">[sidebar_left]</argument>
        </arguments>
    </block>
</referenceContainer>
```

**2** For all page 
/app/design/frontend/<Vendor>/<theme>/Magento_Cms/layout/cms_page_view.xml
```txt
. ________________________________________________________________________________________
├── app
|	 └── design
|		   └── frontend
|			      └── [Vendor Theme]
|					 	 └── [Source Theme]
|								  └── Magento_Cms
|									   		└── layout
|											 	   └── cms_page_view.xml
. __________________________________________________________________________________________
```
```xml
<?xml version="1.0"?>
<!--
/**
 * Copyright © 2013-2017 Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
-->
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="sidebar.additional">
            <block class="Magento\Cms\Block\Block" name="mycustomstaticblock">
                <arguments>
                    <argument name="block_id" xsi:type="string">static_block_id</argument>
                </arguments>
            </block>
        </referenceContainer>
    </body>
</page>
```
## 6.Add static block into a block 
### [Go Header](#front-end)
```txt
1. Select Block you want to add a other block into it.

2. Insert Widget > Choose block you want to insert. 
```

```xml
CODE LOOK LIKE THIS : 

{{widget type="Magento\Cms\Block\Widget\Block" template="widget/static_block/default.phtml" block_id="135" type_name="CMS Static Block"}}
```

## 7.Container and Block 
### [Go Header](#front-end)
```php
1. Container : referenceContainer is call this container, this container will contain all child. After call that , The container will echo all child. If you want to add container or block into this. CODE BELOW

2. Block : Only ready that block, not convert child of block. This is difference between Block and Container. You want to Overwrite Block. Write referenceBlock to overwrite.
```
```xml
1. Check where is the container you want to reference. 

2. Often registration.php to see name of Folder

3. Create a Folder with name you found above

4. And then , create path the same with path of container you want to reference. With same name file.

5. Add code below
```

```xml
<?xml version="1.0"?>
<!--
/**
 * Copyright © 2018 Porto. All rights reserved.
 */
-->
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" layout="2columns-left" xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd">
    <body>
        <referenceContainer name="page.top">
            <container name="banner-top-container" htmlTag="div" htmlClass="banner-top" before="-">            
                <container name="banner-top-container-inside">
                    <block class="Magento\Cms\Block\Block" name="banner-top">
                        <arguments>
                            <argument name="block_id" xsi:type="string">category_banner_top</argument>
                        </arguments>
                    </block>
                </container>
            </container>
        </referenceContainer>
    </body>
</page>
```
**Explain**
```txt
<container name="banner-top-container" htmlTag="div" htmlClass="banner-top" before="-">  

1. before="-" 					: Insert container on head.
2. before="<container-name>" 	: Insert container on top of this container name.
3. WITH after is opposite.
```
```txt
1. Inspect to check container or block base on command 
```

## 8.Banner and Slider
### [Go Header](#front-end)
```txt
1. Load or Copy extension : Banner Slider.

2. Create a banner and add banner to slider.

3. Add banner to page.
```

## 9.Multiple languages
### [Go Header](#front-end)
```txt
. ________________________________________________________________________________________
├── app
|	 └── design
|		   └── frontend
|			      └── [Vendor Theme]
|					 	 └── [Source Theme]
|									└── i18n
|										 └── nb_NO.csv 
. __________________________________________________________________________________________
```

```xml
Translate English to Norway languages

"Add to Cart","LEGG I HANDLEKURV"
```

## 10.Fix layout of theme 
### [Go Header](#front-end)
```php
Example in Bridgestone
. ________________________________________________________________________________________
├── app
|	 └── design
|		   └── frontend
|			      └── Smartwave
|					 	 ├── porto
|						 |	   └── pla pla pla
|						 |				 └── category_filter.phtml
|						 └── porto-child 
|							    └── pla pla pla 
|										  └── category_filter.phtml  
. __________________________________________________________________________________________
```
```php 
1. Create a path the same with folder of theme. 
porto : Parent theme.
porto-child : Theme overwrite.

2. Copy file from porto to porto-child 
```

## 11.Get image from Category Image 
### [Go Header](#front-end)
### *NOTE : WRONG WAY
```phtml
<?php
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
$storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
$mediaUrl =$storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA);
$category = $objectManager->get('Magento\Framework\Registry')->registry('current_category'); //Get Current Category
?>
<?php if($category): ?>
<?php 
$subcats = $category->getChildrenCategories();
$_helper = $this->helper('Magento\Catalog\Helper\Output');
    if(count($subcats)>0){
?>
<div class="block-category-list">
    <div class="block-head">
        <p> <?= __('FINN DEKK') ?> </p>
    </div>
    <div class="block-title">
        <img src="<?= $mediaUrl ?>catalog/tmp/category/<?= strtolower(preg_replace('/[^A-Za-z0-9\-]/', '', str_replace(" ", "_", $category->getName())));?>.png"/>
        <strong><?php echo $category->getName() ?></strong>
    </div>
    <div class="block-content">
        <ol class="items">
        <?php
        foreach($subcats as $subcat){ 
        ?>
            <li class="item">
                <img src="<?= $mediaUrl ?>catalog/tmp/category/<?= strtolower(preg_replace('/[^A-Za-z0-9\-]/', '', str_replace(" ", "_", $subcat->getName())));?>.png"/>
                <a href="<?php echo $subcat->getUrl() ?>"><?php echo $subcat->getName() ?></a>
            </li>
        <?php
            }
        ?>
        </ol>
    </div>
    <script type="text/javascript">
    require([
        'jquery'
    ], function ($) {
        $("#layered-filter-block").before($(".block.block-category-list"));
    });
    </script>
</div>
<?php
    }
?>
<?php endif; ?>
```

```phtml
GET MEDIA URL to combine with path image in category.

$storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
$mediaUrl =$storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA);


```

```phtml

$mediaUrl ?>catalog/tmp/category/<?= strtolower(preg_replace('/[^A-Za-z0-9\-]/', '', str_replace(" ", "_", $category->getName())));

1. $mediaUrl : Above 

2. catalog/tmp/category : Folder contain image in admin categories image

3. strtolower : Transfer to lower words 

4. preg_replace : Remove special letters 

5. str_replace : replace any word you need. 

=> Purpose : Replace name of Category to a lower words without space between words. To specific image name. 

YOU WANT TO CHANGE IMAGE IN MENU LEFT SIDEBAR. 
1. Set the name of image with rule : <nameoficon>. 
2. Load it in specific category.
DONE.
```

### RIGHT WAY 
```phtml
<?php
$objectManager = \Magento\Framework\App\ObjectManager::getInstance();
$storeManager = $objectManager->get('\Magento\Store\Model\StoreManagerInterface');
$mediaUrl =$storeManager->getStore()->getBaseUrl(\Magento\Framework\UrlInterface::URL_TYPE_MEDIA);
$category = $objectManager->get('Magento\Framework\Registry')->registry('current_category'); //Get Current Category
?>
<?php if($category): ?>
<?php 
$subcats = $category->getChildrenCategories();
$_helper = $this->helper('Magento\Catalog\Helper\Output');
    if(count($subcats)>0){
?>
<div class="block-category-list">
    <div class="block-head">
        <p> <?= __('FINN DEKK') ?> </p>
    </div>
    <div class="block-title">
        <div class="container-icon-title">
            <img src="<?= $category->getImageUrl();?>"/>
        </div>
        <strong><?php echo $category->getName(); ?></strong>
    </div>
    <div class="block-content">
        <ol class="items">
        <?php
        foreach($subcats as $subcat){ 
            $_category = $objectManager->create('Magento\Catalog\Model\Category')->load($subcat->getId());
            
        ?>
            <li class="item">
                <div class="container-icon-content">
                    <img src="<?= $_category->getImageUrl();?>"/>
                </div>
                <a href="<?php echo $subcat->getUrl() ?>"><?php echo strtoupper($subcat->getName()) ?></a>
            </li>
        <?php
            }
        ?>
        </ol>
    </div>
    <script type="text/javascript">
    require([
        'jquery'
    ], function ($) {
        $("#layered-filter-block").before($(".block.block-category-list"));
    });
    </script>
</div>
<?php
    }
?>
<?php endif; ?>
```

```html
<img src="<?= $category->getImageUrl();?>"/> 

Get image of Category 
```

```php
<?php
        foreach($subcats as $subcat){ 
           ******** $_category = $objectManager->create('Magento\Catalog\Model\Category')->load($subcat->getId()); ********
        ?>
            <li class="item">
                <div class="container-icon-content">
                    <img src="<?= $_category->getImageUrl();?>"/>
                </div>
                <a href="<?php echo $subcat->getUrl() ?>"><?php echo strtoupper($subcat->getName()) ?></a>
            </li>
        <?php
            }
        ?>

GET IMAGE OF CHILD CATEGORY.
```
## 12.Navigation Attribute
### Hiding Attribute in Navigation
```php
- Store > Product > Choose Attribute > Storefront Properties > Use in Layered Navigation -> NO
```

### Find Attribute
```php
- Go to store > F12 > Check attribute =<"attribute-name">

- Copy attribute-name > Go to Admin site > Store > Product > Search Attribute with attribute-name
```
# Footer
### [Go Header](#front-end)