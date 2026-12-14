# Ex05 Image Carousel
## Date: 14/12/2026
## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
 App.jsx
```jsx
import ImageCarousel from "./components/ImageCarousel";
import "./App.css";

// Sample online image URLs for the carousel
const SAMPLE_IMAGES = [
  {
    url: "https://picsum.photos/id/1015/800/450",
    title: "River Valley Mountains",
  },
  {
    url: "https://picsum.photos/id/1018/800/450",
    title: "Misty Mountain Trail",
  },
  {
    url: "https://picsum.photos/id/1036/800/450",
    title: "Snowy Alpine Peaks",
  },
  {
    url: "https://picsum.photos/id/1039/800/450",
    title: "Forest Waterfall",
  },
  {
    url: "https://picsum.photos/id/1043/800/450",
    title: "Autumn Pines & Lake",
  },
];

function App() {
  return (
    <main className="app-container">
      <header className="app-header">
        <h1>Image Carousel in React</h1>
      </header>

      <ImageCarousel images={SAMPLE_IMAGES} />
    </main>
  );
}

export default App;

```

## OUTPUT

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8891d525-41eb-4b76-a5db-eef55584355f" />


## RESULT
The program for creating Image Carousel using React is executed successfully.
