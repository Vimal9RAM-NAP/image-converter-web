<div align="center">

  <img src="assets/logo-banner2.png" alt="Image PRO Converter" width="100%">

</div>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Canvas](https://img.shields.io/badge/Canvas_API-E34F26?style=flat-square&logo=html5&logoColor=white)
![WebP](https://img.shields.io/badge/WebP-4285F4?style=flat-square&logo=googlechrome&logoColor=white)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=flat-square&logo=svg&logoColor=black)
![Browser](https://img.shields.io/badge/Browser_Based-333333?style=flat-square&logo=googlechrome&logoColor=white)

*A browser-based image conversion tool for converting images between popular formats, with adjustable export quality and live image previews.*

## Overview

***Image PRO Converter*** i*s a lightweight web application designed to make image conversion simple and accessible. It allows users to upload images, preview their dimensions and file size, choose an output format, and export the converted result directly from their browser.*

*Built using JavaScript and the HTML Canvas API, the application performs image processing locally without requiring a dedicated backend.*

## Features

- **Multiple Image Formats** — Export images as WEBP, JPEG, PNG, and SVG.
- **Live Image Preview** — Preview uploaded images before conversion.
- **Adjustable Quality** — Control export quality for supported formats.
- **Image Information** — Display original image dimensions and file size.
- **Drag-and-Drop Upload** — Upload images by dragging them into the application.
- **Automatic Downloads** — Download converted images directly.
- **Local Processing** — Uses browser capabilities for image processing.

## Supported Formats

| Format | Export Support | Description |
|---|---|---|
| WEBP | Yes | Modern web image format |
| JPEG | Yes | Compressed image format |
| PNG | Yes | Lossless image format |
| SVG | Yes | SVG container with embedded raster image |

*Supported input includes common browser-readable image formats, including PNG, JPEG, WEBP, and SVG.*

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Custom styling |
| Tailwind CSS | Interface styling |
| JavaScript | Application logic |
| Canvas API | Image rendering and conversion |
| FileReader API | Reading uploaded image files |
| Blob API | Creating downloadable image files |

## Project Structure

```text
Image-PRO-Converter/
│
├── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        ├── main.js
        └── converter.js
```

## Getting Started

### Prerequisites

- A modern web browser.
- An internet connection to load Tailwind CSS and Google Fonts.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/image-pro-converter.git
   ```

2. Navigate to the project directory:

   ```bash
   cd image-pro-converter
   ```

3. Open `index.html` in your browser.

*You can also use a local development server.*

## How to Use

1. Open Image PRO Converter.
2. Upload an image using the file selector or drag-and-drop area.
3. Preview the uploaded image.
4. Select your preferred export format.
5. Adjust the quality setting when available.
6. Click **Export Image**.
7. Download the converted image.

## How It Works

*Image PRO Converter uses native browser APIs to handle image processing.*

- FileReader reads the uploaded image.
- The HTML Image API loads the image for rendering.
- Canvas draws the image and generates the converted output.
- Canvas `toDataURL()` exports the image in the selected format.
- Blob creates downloadable SVG output.

*JPEG exports use a white background to handle transparent image areas.*

## License

This project is open source and available under the `MIT License`
