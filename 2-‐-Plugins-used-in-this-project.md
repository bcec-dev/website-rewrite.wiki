## AddToAny Share Buttons
 - https://wordpress.org/plugins/add-to-any/
 - used for adding share buttons (facebook, WhatsApp, Copy links, etc) to Event posts

## Advanced Custom Fields. (ACF)
 - https://www.advancedcustomfields.com/
 - used for creating new custom post type, fields and taxonomies
 - used for creating Sermon post type, Announcement post type.

## Advanced Database Cleaner
 - https://wordpress.org/plugins/advanced-database-cleaner/
 - used for cleanup the database (especially the wp_options table, somehow the wpml adds a lot of "transients" entries to the table)
 - used for optimize the wp_options table after using the "WP-Optimize" plugin to cleanup the "transients" entries
  <img width="257" height="318" alt="image" src="https://github.com/user-attachments/assets/ef7f9768-c49a-431f-baae-95e259914315" />
 
## Block visibility
 - https://wordpress.org/plugins/block-visibility/
 - used in the template of Sermon post for displaying newsletter link text:

![image](https://github.com/user-attachments/assets/cf1e19b8-7639-46e5-bacb-a92fbd0229ef)

The setting:   
![image](https://github.com/user-attachments/assets/f7955c48-6909-4057-9ac0-1270d3692953)

## Carousel Slider Block
 - https://wordpress.org/plugins/carousel-block/
 - used in "Getting to Know Us" page to display the carousel slides of images for 6 cores sermons link 
<img width="500" height="144" alt="image" src="https://github.com/user-attachments/assets/b02077d8-07b2-4408-b5ab-38495990de45" />

## Child Theme Configurator
 - https://wordpress.org/plugins/child-theme-configurator/
 - used for creating child theme

## Duplicate Page
 - https://wordpress.org/plugins/duplicate-page/
 - used for duplicate posts, pages by just one click

## Dynamic Year Block
 - https://wordpress.org/plugins/dynamic-year-block/
 - used in footer to display the current year automatically

## FileBird Lite
 - https://wordpress.org/plugins/filebird/
 - used in 'Media' to have virtual folder to organizer uploaded media, images/document.
 - unfortunately, it does not work for "Event" type.

![image](https://github.com/user-attachments/assets/e5a6941c-ebdf-4d4e-817c-f670be553847)


## GenerateBlocks
 - https://wordpress.org/plugins/generateblocks/
 - used for displaying custom fields using block editor
 - used for displaying sermon post
 - added more styles and properties setting for blocks

## Open External Links in a New Window
 - https://wordpress.org/plugins/open-external-links-in-a-new-window/
 - used for making all external links to open in new tab/window
 - it uses Javascripts to add 'onClick' to all external links to use window.open to open the link in a new tab/window

## Popup Maker
 - https://wordpress.org/plugins/popup-maker/
 - used for popup of Bio in Leadership pages

## Intuitive Custom Post Order
 - https://wordpress.org/plugins/intuitive-custom-post-order/
 - used for supporting changing order of posts ( currently only enable for Announcement post type )
 - can use drag and drop to change the orders.

## Random Image Block for Block Editor
 - https://wordpress.org/plugins/random-image-block-for-block-editor/
 - used in main home page to display random images from a gallery. **( Remarks: not using it now, we use youtube video instead )**
 - wpegnine will cache the page for 10 mins, so even the plugin change the images, but user will not see the effect. In order to fix it, we added some logic to export the images array from the plugin, and then use javascript to change the image src when reloading the page.
 - random-image-block-forblock-editor/random-image-block.php:

```
    // new logic -- start
    // Safely encode images array
    $encoded_images = wp_json_encode( $images );
    $content .= sprintf(
	  '<script type="text/javascript">window.udRandomImages = %s;</script>',
	  $encoded_images
    );
    // new logic -- end
```

  - in twentytwntyfour-child/js/custom-script.js:

```
// script to workaround the cache issue of the random image not being displayed
  // in the homepage
  const imgElement = document.querySelector('.ud-random-img-block__images img');
  if (imgElement && window.udRandomImages) {
      // Hide the image initially
      imgElement.style.opacity = '0';
      
      // Array of your image URLs
      const imageUrls = window.udRandomImages;
      
      // Get random image
      const randomImage = imageUrls[Math.floor(Math.random() * imageUrls.length)];
      
      // Preload the new image
      const newImg = new Image();
      newImg.onload = function() {
          // Once loaded, update src and show
          imgElement.src = randomImage.url;
          imgElement.style.opacity = '1';
          imgElement.style.transition = 'opacity 0.3s ease-in';
      };
      newImg.src = randomImage.url;
  }
```

## Redirection
 - https://wordpress.org/plugins/redirection/
 - used for setup 301 redirects
 - e.g redirect "/zh-hant/category/worship-videos-tc/cantonese-worship-videos-tc/" to "/zh-hant/看片/"
  
<img width="50%" alt="image" src="https://github.com/user-attachments/assets/189c812c-040a-429d-90b1-df02eada96b6" />


## Sermon Filter Plugin
 - we created this plugin for providing sermons filtering on the watch page.
 - source code was placed in the sermon-filter-button directory of this repo

## Simple Banner 
 - https://wordpress.org/plugins/simple-banner/ 
 - used to display banner at the top of each page for special announcement. (e.g for snowstorm warning)
 - there is setting page to turns off/on anytime

## SVG Support
 - https://wordpress.org/plugins/svg-support/
 - enable SVG upload to the media

## The Events Calendar
 - https://wordpress.org/plugins/the-events-calendar/
 - for our events support

## The Events Calendar Pro
 - https://theeventscalendar.com/products/wordpress-events-calendar/ 
 - we paid for the subscription to add this to support repeat events for 'the events calendar' plugin

## The Icon Block
 - https://wordpress.org/plugins/icon-block/
 - used in anniversary page for adding svg inline image

## Twentig
 - https://twentig.com/get-started/
 - enhance core blocks to have more property and style to set
 - e.g Cover: styles (shadow, inner border, rounded), aspect ratio, shapes, stretched link, hover effect
 - stretched link setting can also be applied to 'Group', 'Column', etc. 
 - https://twentig.com/quickstart-guide/

## User Role Editor
 - https://wordpress.org/plugins/user-role-editor/
 - allows to create new user roles and change capabilities of each roles
 - currently use it to create a 'Editor without Pages access' role, which I removed all "Pages" access of a "Editor" role
 - all the 'Content' editors will be assigned to "Editor without Pages access" so that the web page design will not be touched.

## WP Carousel
 - https://wordpress.org/plugins/wp-carousel-free/
 - carousel to display multiple images
 - used in "Get to know us" page, "Our Story" section

## WP-Optimize - Clean, Compress, Cache
 - https://wordpress.org/plugins/wp-optimize/
 - used for cleanup database (especially the wp_options table, somehow the wpml adds a lot of "transients" entries to the table)
 - to clean up the transients
<img width="464" height="96" alt="image" src="https://github.com/user-attachments/assets/b9396a0c-9526-4a09-8904-c0107eca58be" />

 - after removing all transitent, use "Advanced Database Cleaner" plugin to optimize the wp_option table.

## WP File Manager
 - https://wordpress.org/plugins/wp-file-manager/
 - used for file manager so that we can create directory and file using the admin page ui
 - it is for creating override templates files in theme directory for the 'Event Calendar plugin'

## WPML Multilingual CMS
 - https://wpml.org/
 - turns WordPress websites multilingual. It adds the basic translation controls and allows content translation.
 - used for creating different menu bar for each languages
 - associate Post/Page with language so that the corresponding language of menu bar being used.
 - BCEC got it free; BOD IT has the account

## WPML String Translation
 - https://wpml.org/
 - required by WPML Multilingual CMS plugin

