# Arc Portfolio Animation

A stunning portfolio website animation featuring smooth revealer transitions, sequential image displays, and elegant text animations built with GSAP and custom easing functions.

## ✨ Features

- **Smooth Revealer Transitions**: Dual revealer panels that open with custom easing
- **Sequential Image Display**: Images transition one after another without overlap
- **Synchronized Animations**: Revealer and image scaling start simultaneously
- **GSAP Flip Animation**: Smooth transition from full-screen to stacked image layout
- **Text Split Animation**: Beautiful text reveal animations with custom timing
- **Responsive Design**: Optimized for all screen sizes
- **Custom Easing**: Unique bounce and hop animations using GSAP CustomEase

## 🚀 Demo

The animation sequence:
1. Dual revealer panels slide away
2. First image scales from 1.5x to 1x (simultaneous with revealers)
3. Sequential image transitions (direct, no overlap)
4. Images flip to stacked thumbnail layout
5. Text content animates in with staggered timing
6. Cover image reveals with clip-path animation

## 📦 Dependencies

- **GSAP 3.13.0** - Main animation library
- **GSAP Flip Plugin** - For layout transitions
- **GSAP CustomEase** - For custom easing functions
- **SplitType** - For text animation splitting

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.13.0/gsap.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.13.0/Flip.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13/dist/CustomEase.min.js"></script>
<script src="https://unpkg.com/split-type"></script>
```

## 🎯 Installation

1. Clone or download the files
2. Replace placeholder images with your own:
   ```
   ./assets/img1.jpeg
   ./assets/img2.jpeg
   ./assets/img3.jpeg
   ./assets/img4.jpeg
   ./assets/img5.jpeg
   ./assets/img6.jpeg
   ./assets/img7.jpeg
   ```
3. Open `index.html` in your browser

## 🎨 Customization

### Image Timing
```javascript
// Adjust image transition timing
images.forEach((img, index) => {
    scaleTl.call(showNextImage, [], index === 0 ? ">-0.5" : ">0.3");
    // Change ">0.3" to adjust timing between images
});
```

### Animation Duration
```javascript
// Revealer duration
duration: 1.5  // Change this value

// Image scale duration
duration: 3    // Change this value

// Text animation duration
duration: 3    // Change this value
```

### Custom Easing
```javascript
// Modify existing eases or create new ones
CustomEase.create(
    "hop",
    "M0,0 C0.355,0.022 0.448,0.079 0.5,0.5 0.542,0.846 0.615,1 1,1"
);
```

### Colors & Styling
```css
/* Background color */
background-color: #fff;

/* Text color */
color: #000;

/* Revealer color */
background-color: #fff;
```

## 🎭 Animation Breakdown

### 1. Revealer Animation
- Two panels (top & bottom) slide away simultaneously
- Custom "hop" easing for smooth motion
- Duration: 1.5 seconds each

### 2. Image Sequence
- First image: Scales from 1.5x to 1x over 3 seconds
- Subsequent images: Direct transitions without overlap
- Timing: 0.3 seconds between each image

### 3. Layout Flip
- Images transition from full-screen to stacked thumbnails
- Uses GSAP Flip for smooth layout changes
- Stagger effect with -0.3 amount

### 4. Text Animation
- SplitType splits text into lines
- Each line animates from translateY(100%) to 0
- Staggered timing: 0.1 seconds between elements

## 🔧 Technical Details

### Image Management
```javascript
function showNextImage() {
    // Hide current image immediately
    const currentActive = document.querySelector(".img.active") || 
                         document.querySelector(".img:first-child");
    if (currentActive) {
        gsap.set(currentActive, {
            opacity: 0,
            visibility: "hidden"
        });
    }

    // Show next image directly
    const nextImage = images[currentImageIndex];
    gsap.set(nextImage, {
        opacity: 1,
        visibility: "visible",
        scale: 1
    });
}
```

### Timeline Structure
```javascript
mainTl
    .add(revealerTl)           // Revealer animation
    .add(scaleTl, "<")         // Image sequence (simultaneous)
    .add(flipAnimation)        // Layout transition
    .to(textElements)          // Text animation
    .to(coverImage)            // Cover reveal
```

## 🎪 Performance Tips

1. **Image Optimization**: Use optimized images (WebP format recommended)
2. **Preloading**: Consider preloading images for smoother transitions
3. **Will-Change**: CSS `will-change` property is used for optimized animations
4. **Transform Usage**: All animations use transform properties for better performance

## 🐛 Troubleshooting

### Images Not Loading
- Check image paths in HTML
- Ensure images exist in `./assets/` folder
- Verify image file extensions match HTML references

### Animation Not Smooth
- Reduce image file sizes
- Check browser performance
- Disable other heavy scripts during animation

### Text Not Splitting
- Ensure SplitType library is loaded
- Check console for JavaScript errors
- Verify text content exists before splitting

## 📱 Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🎨 Customization Examples

### Change Image Transition Speed
```javascript
// Faster transitions
scaleTl.call(showNextImage, [], index === 0 ? ">-0.5" : ">0.1");

// Slower transitions  
scaleTl.call(showNextImage, [], index === 0 ? ">-0.5" : ">0.8");
```

### Modify Text Animation
```javascript
.to(".word h1, .nav-item p, .line p, .site-info h2, .line span", {
    y: 0,
    duration: 2,      // Faster text animation
    ease: "power2.out", // Different easing
    stagger: 0.05,    // Faster stagger
    delay: 1,         // Less delay
    opacity: 1
})
```

### Custom Revealer Direction
```javascript
// Slide revealers left instead of up/down
revealerTl.to(".r-1", {
    clipPath: "polygon(0% 0%, 0% 0%, 0% 100%, 0% 100%)",
    duration: 1.5,
    ease: "hop"
})
```

## 📄 License

This project is open source and available under the MIT License.

## 🙋‍♂️ Support

For questions or issues:
1. Check the troubleshooting section
2. Review GSAP documentation
3. Test with browser developer tools
4. Verify all dependencies are loaded correctly

---

**Made with ❤️ using GSAP and modern web technologies**
