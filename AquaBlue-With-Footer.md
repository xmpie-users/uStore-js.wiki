### What is it?

The AquaBlue theme that is provided by XMPie by default with every uStore installation, is a great theme and works perfectly fine, but one large hole is that the footer area is not editable in the backoffice theme editor. 

Virtually every store you create for your customers will need to have some company and contact information added to the footer, and because of this gap in the AquaBlue theme, you are forced to create your own custom theme, or resort to CSS and JavaScript hacks to add this basic information to the footer.

XMPie recognises this gap in the product, and intends to create a widget-like tool to enable entry of basic HTML code in various places of the storefront, including the footer. However, this will take time and in the meanwhile, customers without the skill, knowledge or capability to create a custom theme or use CSS and JavaScript to hack the AquaBlue theme are trapped.

The "AquaBlue With Footer" is a theme created by XMPie Training to help fill this gap until uStore offers a better solution out-of-the-box. 

### What's changed in the theme?

The "AquaBlue With Footer" theme is an exact copy of the standard AquaBlue theme, but with these additions:

* The footer area includes a logo and three columns of text (or links) that can be customized in uStore Admin via the theme editor. Note that uStore v16.1 introduces a new "widget" feature which allows you to inject pieces of code into various places in the theme including the footer. This feature may be better suited for you than this custom theme.
* The footer area is responsive and changes display for mobile devices.
    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsFooterMobile.jpg "Desktop and Mobile Footer")
* There is a custom About Us page that can be customized to add additional information. Again, the headings and text of the About Us page can be edited in the theme editor.
* The "text" areas of the About Us page can include HTML code so you can add links, images and other basic HTML formatting to the About Us page.
* From v15 uStore, the AquaBlue with Footer theme also offers a new feature: the ability to add up to 3 custom web links to the product category navbar.
* Note that from v16.1, this theme also incldues "slots" for the new uStore Widgets. However because of the custom footer in this theme, the slot for the footer is not included. (This changes from v25.3 onwards. The Theme editor now offers to use the custom footer form, or the widget slot.)
* Note that from v17.1, this theme also includes settings to change from the default home page banner to a carousel slider with up to five (5) images. Controls to swap between banner and slider, and to upload and configure images, text and buttons are provided in the Homepage Banner settings of the theme editor in the uStore admin backoffice.
* Note that from v25.3 onwards, there is a new option in the theme editor under "Footer Setup". There is now an option called "Layout" that allows you to select to use the theme editor form to set values that appear in a preset footer layout, or ignore the form, and use a widget in the footer for full control.

### How to use features of the theme

* After installation, create a new test store, and on the Appearance tab of the store setup, select the "AquaBlue With Footer" theme.
* Save the new store, and select "Customize theme" from the "Store setting" drop-down.
* The theme editor will display 3 new sections:

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsEditor.jpg "uStore Theme Editor")
* About Us Setup allows you to change all the text of the page in three different sections. The "Text" areas can contain HTML code allowing you to have much more freedom to control the content and the way it is displayed. Yes, it would be nice to have an HTML editor display here, but this is only a temporary workaround until XMPie provides a better solution.

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsAddHTML.jpg "About Us Setup")
    * "Text 1", "Text 2" and "Text 3" areas can contain HTML code
    * To remove a heading or text area from the page, enter a space in the provided textbox.
* Footer Setup controls the way the footer content will be populated:
    * The first setting "Layout" (introduced in v25.3) allows you to switch between using the input FORM fields on this panel to set simple values that will be used in a preset footer layout; or to ignore the form fields, and display the WIDGET of your choice in the footer area. (You will select and configure the chosen widget in the "Widget" section of the Theme Editor.)
    * If you select to use the FORM option, then the following will help describe the settings:
    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsFooter.jpg?raw=true "Footer Setup")
    * Each text line can have a link to internal or external URL if desired. If you don't want a link, leave the corresponding URL field empty and the corresponding text field will be displayed as text instead of a link.
    * URL could also be "mailto:user@company.com" to setup a link on an email address text line.
    * If you don't want one of the provided text lines, enter a space in the provided textbox.
* Add Category links allows the addition of up to 3 custom web URLs to the product category navbar.

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AddCategoryLinks.jpg "Add category links")
    * URLs must start with http or https or they will be ignored.
    * The Position setting controls whether the custom items will be added to the start or end of the category list. If the value is "Start" the custom entries will be added to the start of the list. Any other value will put the custom items at the end of the list.
    * The custom web links are also added to the "All categories" menu.

* From v17.1 onwards, the Homepage Banner section includes new settings. After clicking Homepage Banner to open the section, scroll down to see the new settings:

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/HomePageBannerCarousel1.jpg "Carousel settings on the Homepage Banner")
    * Show Carousel Slider: For backward compatibility, the default setting is "false" which will show the default static banner. Changing this setting to "true" will change from the default static banner, to a carousel slider. Note that you will first have to add additional images in order to see slider behaviour.
    * Slide Duration: The length of time (in seconds) each slide will be displayed before moving to the next slide. Accepted values are numbers between 3 and 15. Any other value outside of this range will be ignored and the default of 6 seconds will be used.
    * Transition Speed: This is the speed of the change between slides. Accepted values are numbers between 1 and 5. Any other value outside of this range will be ignored and the default of 2 seconds will be used.
    * Scrolling down further will show settings for Slides 2-5 as shown below:

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/HomePageBannerCarousel2.jpg "More Carousel settings")
    *  Image #: Upload an image to activate that slide #. Slides without images will be ignored.
    * Title #/Subtitle #/Text color #: Text can be applied over the top of the image if desired, and the color changed by using the color picker. Font face and base size are controlled by other settings in the theme editor. For additional changes like padding, you can use the Custom CSS section to control the text appearance of each slide individually by using the class name which is unique for each slide.
    * Button text #/Button URL #: The button will not appear on the slide unless both text and URL are defined. 

* From uStore v17.2 + patch 6316 onwards, the Homepage Banner section includes new setting "Product rows" which controls the number of rows of featured products shown on the home page. Default is 2 rows. Permitted values 1-15 rows. Note that changing the slider does not automatically refresh the preview in the theme editor. Simply make a change to another setting to see the preview update. Also note that if the last group/category does not contain many products, your change may not be obvious until the group has sufficient products to fill the number of rows selected.

* Once you have uploaded an image for a carousel slide, it is easy to replace it with a new image in future. If you want to remove a slide from the carousel, from uStore v26.1, you can type "hide" in the title field to hide that individual slide. If all slides are hidden, the carousel will disappear all together.

### How do you get it?

Download the theme package for your uStore version here: 
* [Download for uStore v26.3](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v26.3.19784/AquaBlueWithFooter.zip)
* [Download for uStore v26.2 with patches 9004-9013](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v26.2.19377/AquaBlueWithFooter.zip)
* [Download for uStore v26.2](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v26.2.19366/AquaBlueWithFooter.zip)
* [Download for uStore v26.2 pre-release](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v26.2.19360/AquaBlueWithFooter.zip)
* [Download for uStore v26.1 with patches 8805-8812](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v26.1.19120/AquaBlueWithFooter.zip)
* [Download for uStore v26.1](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v26.1.19111/AquaBlueWithFooter.zip)
* [Download for uStore v25.3 with patches 8503-8517](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v25.3.17689/AquaBlueWithFooter.zip)
* [Download for uStore v25.3 with patches 8503-8511](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v25.3.17677/AquaBlueWithFooter.zip)
* [Download for uStore v25.3](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v25.3.17667/AquaBlueWithFooter.zip)
* [Download for uStore v25.2 with patches 8201-8207](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v25.2.17413/AquaBlueWithFooter.zip)
* [Download for uStore v25.2](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v25.2.17405/AquaBlueWithFooter.zip)
* [Download for uStore v25.1](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v25.1.17026/AquaBlueWithFooter.zip)
* [Download for uStore v19.0 with patches 7601-7607](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v19.0.16088/AquaBlueWithFooter.zip)
* [Download for uStore v19.0 with patches 7601-7604](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v19.0.16073/AquaBlueWithFooter.zip)
* [Download for uStore v19.0](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v19.0.16069/AquaBlueWithFooter.zip)
* [Download for uStore v18.0 with patches 7001-7015](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v18.0.15115/AquaBlueWithFooter.zip)
* [Download for uStore v18.0 with patches 7001-7006](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v18.0.15109/AquaBlueWithFooter.zip)
* [Download for uStore v18.0](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v18.0.15088/AquaBlueWithFooter.zip)
* [Download for uStore v17.2 with patches 6301-6316](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.2.13984/AquaBlueWithFooter.zip)
* [Download for uStore v17.2 with patches 6301-6312](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.2.13980/AquaBlueWithFooter.zip)
* [Download for uStore v17.2 with patches 6301-6310](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.2.13978/AquaBlueWithFooter.zip)
* [Download for uStore v17.2](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.2.13965/AquaBlueWithFooter.zip)
* [Download for uStore v17.1 with patches 6001-6026](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.1.13731/AquaBlueWithFooter.zip)
* [Download for uStore v17.1 with patches 6001-6019](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.1.13716/AquaBlueWithFooter.zip)
* [Download for uStore v17.1 with patches 6001-6003](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.1.13687/AquaBlueWithFooter.zip)
* [Download for uStore v17.1 with patch 6001](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.1.13686/AquaBlueWithFooter.zip)
* [Download for uStore v17.1](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.1.13684/AquaBlueWithFooter.zip)
* [Download for uStore v17.0 with patches 5701-5721](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.0.13488/AquaBlueWithFooter.zip)
* [Download for uStore v17.0 with patches 5701-5712](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.0.13479/AquaBlueWithFooter.zip)
* [Download for uStore v17.0 with patches 5701-5708](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v17.0.13470/AquaBlueWithFooter.zip)
* [Download for uStore v16.1 with patches 4801 and 4802](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v16.1.12427/AquaBlueWithFooter.zip)
* [Download for uStore v16.1](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v16.1.12424/AquaBlueWithFooter.zip)
* [Download for uStore v16.0](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v16.0.12217/AquaBlueWithFooter.zip)
* [Download for uStore v15.3](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.3.10747/AquaBlueWithFooter.zip)
* [Download for uStore v15.2](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.2.10511/AquaBlueWithFooter.zip)
* [Download for uStore v15.1 with patches 3002-3007 or later](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.1.10290/AquaBlueWithFooter.zip)
* [Download for uStore v15.1](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.1.10280/AquaBlueWithFooter.zip)
* [Download for uStore v15.0 with patch 2715 or later](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.0.10153/AquaBlueWithFooter.zip)
* [Download for uStore v15.0 with patch 2714 or later](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.0.10152/AquaBlueWithFooter.zip)
* [Download for uStore v15.0 with patch 2712 or later](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.0.10143/AquaBlueWithFooter.zip)
* [Download for uStore v15.0 with patch 2710 or later](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.0.10142/AquaBlueWithFooter.zip)
* [Download for uStore v15.0 with patch 2705 or later](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.0.10129/AquaBlueWithFooter.zip)
* [Download for uStore v15.0](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v15.0.10123/AquaBlueWithFooter.zip)
* [Download for uStore v14.1 with patch 2522 installed](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v14.1.9331/AquaBlueWithFooter.zip)
* [Download for uStore v14.1 with patch 2502 installed](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v14.1.9301/AquaBlueWithFooter.zip)
* [Download for uStore v14.1 build 9296](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v14.1.9296/AquaBlueWithFooter.zip)
* [Download for uStore v14 build 8977 (v14 with patch 2206 and later)](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v14.0.8977/AquaBlueWithFooter.zip)
* [Download for uStore v14 build 8963](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v14.0.8963/AquaBlueWithFooter.zip)
* [Download for uStore v13.4 build 8028](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v13.4.8028/AquaBlueWithFooter.zip)
* [Download for uStore v13.2 build 7885](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/v13.2/AquaBlueWithFooter.zip)
* [Download for uStore v13.1 build 7659](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/13.1.7659/AquaBlueWithFooter.zip)
* [Download for uStore v13.0 build 7491](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/13.0.7491/AquaBlueWithFooter.zip)
* [Download for uStore v13.0 build 7488](https://raw.githubusercontent.com/xmpie-users/uStore-js/refs/heads/master/themes/AquaBlueWithFooter/13.0.7488/AquaBlueWithFooter.zip)

### How do you install the Theme? (for the first time on a server)
* Download the theme for your uStore version.
* Login to your uStore admin and go to Presets -> Theme Management.
* Click "New Theme" and upload the zip file.
* Create or select a store and apply the theme by selecting it on the Appearance tab of the store setup.

### How do you update/replace the Theme? (to update the theme after a uStore upgrade)
* Download the theme for your new uStore version.
* Login to your uStore admin and go to Presets -> Theme Management.
* Select "AquaBlue With Footer", click "Replace" and upload the new zip file.

### How do you get support for this theme?

The "AquaBlue With Footer" theme was not created by XMPie R&D / Products team, and so the official XMPie support channel may or may not help, depending on the problem you have. If you have questions or problems that support cannot help with, please try asking via the [XMPie Users Google Group](https://groups.google.com/forum/#!forum/xmpie-users).