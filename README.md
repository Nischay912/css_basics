# CSS Basics - Learning Notes  

This repository contains my personal notes and examples for learning **CSS (Cascading Style Sheets)**, the language used to style and design web pages.  

## Introduction to CSS  
CSS controls the **look and feel** of a webpage. It defines colors, layouts, fonts, spacing, animations, and responsiveness.  

## Ways to Apply CSS  
1. **Inline CSS** – Applied directly to elements using the `style` attribute.  
2. **Internal CSS** – Written inside a `<style>` tag in the HTML `<head>`.  
3. **External CSS** – Written in a `.css` file and linked using `<link>`.  

## Example: Basic CSS  
```css
/* External CSS example */
body {
    background-color: #f4f4f4;
    font-family: Arial, sans-serif;
}

h1 {
    color: darkblue;
    text-align: center;
}

p {
    font-size: 16px;
    line-height: 1.5;
}
