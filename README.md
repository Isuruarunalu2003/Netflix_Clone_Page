# Video Streaming Website Template

![Banner](banner.png)

A responsive, feature-rich HTML template designed for video streaming platforms, inspired by Netflix. This project utilizes Bootstrap 4 and various jQuery plugins to create an immersive user interface.

## Features

*   **Responsive Design:** Built with Bootstrap 4 for compatibility across all device sizes.
*   **Dynamic Sliders:**
    *   **Hero Slider:** Full-width slider with animations using Slick Slider.
    *   **Content Carousels:** Multiple carousels for "Top Picks", "Popular Movies", and "Suggested Sports" using Owl Carousel and Slick.
*   **Interactive UI:**
    *   **Trending Section:** Tabbed interface for Overview, Episodes, Trailers, and Similar content.
    *   **Dropdowns:** Custom styled dropdowns for notifications and user settings.
    *   **Parallax Effect:** Immersive background sections.
*   **Video Integration:** Support for video trailers.

## Technologies Used

*   **HTML5 & CSS3**
*   **Bootstrap 4** - CSS Framework
*   **jQuery** - JavaScript Library
*   **Slick Slider** - Carousel/Slider
*   **Owl Carousel** - Touch-enabled jQuery plugin for responsive carousel sliders.
*   **Magnific Popup** - Lightbox plugin.
*   **Select2** - Replacement for select boxes.
*   **FontAwesome** - Icons.
*   **Animate.css** - CSS animations.

## Code Snippets

### Main Slider Initialization
The main hero slider is initialized using Slick Slider with custom animation support.

```javascript
$('#home-slider').slick({
    autoplay : false,
    speed : 800,
    lazyload : 'progressive',
    arrows : true,
    dots : false,
    prevArrow : '<div class="slick-nav prev-arrow"><i class="fa fa-chevron-right"></i></div>',
    nextArrow : '<div class="slick-nav next-arrow"><i class="fa fa-chevron-left"></i></div>',
    responsive : [
        {
            breakpoint : 992,
            settings : {
                dots : true,
                arrows : false,
            }
        }
    ]
}).slickAnimation();
```

## Installation & Usage

1.  **Download or Clone** the repository.
2.  **Open** the project folder.
3.  **Launch** `index.html` in your preferred web browser.

## File Structure

*   `index.html` - The main entry point of the website.
*   `css/` - Contains all stylesheets (Bootstrap, custom styles, plugin styles).
*   `js/` - Contains JavaScript files (jQuery, Bootstrap, plugin scripts).
*   `images/` - Stores all image assets (logos, thumbnails, backgrounds).
*   `video/` - Stores video assets.
*   `main.js` - Custom JavaScript for initialization and logic.

## Credits

*   Libraries: jQuery, Bootstrap, Slick, Owl Carousel, Select2, Magnific Popup.