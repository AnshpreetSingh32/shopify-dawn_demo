# Shopify Developer Interview Task - Featured Collection Grid

This project is a custom Shopify section that displays a grid of products from a selected collection. It was built as a demonstration of proficiency in Shopify Liquid, theme architecture, and modern front-end practices.

### **Links and Password**
1.  **Preview Link:** 
```
https://demo-ansh-32.myshopify.com/
```
2.  **Store Password:** 
```
@Ansh32
```
3. **Code Link:**
```
https://github.com/AnshpreetSingh32/shopify-dawn_demo.git
```

### **What Was Built**

A new section, `featured-collection-grid.liquid`, was created with the following features:

*   **Dynamic Collection Selection:** Merchants can choose any collection from their store to feature.
*   **Customizable Product Grid:** Control the number of products displayed (3, 6, 9, or 12) in a responsive 3-column layout.
*   **Advanced Product Card:** Each card includes the product image, title, formatted price, an 'Add to Cart' button, and automated badges.
*   **Engaging User Experience:** Product cards feature a hover animation, reveal a second product image (if available), and show a 'Quick View' button overlay.
*   **Automatic Badging System:**
    *   **Sale:** Appears if the product has a `compare_at_price`.
    *   **New:** Appears for products created within the last 30 days.
    *   **Low Stock:** Appears if a product's inventory is below 5.
*   **Full Customization:** Merchants can control the section's background color, top/bottom padding, and toggle the visibility of product titles.

### **Code Structure**

The solution is structured for readability, reusability, and best practices:

*   **`sections/featured-collection-grid.liquid`**: This is the main section file. It contains the Shopify schema for all customization settings and the primary HTML/Liquid logic for the grid layout.
*   **`snippets/product-card-custom.liquid`**: The code for an individual product card was extracted into this snippet for reusability. It handles all the complex logic related to displaying images, prices, badges, and hover states for a single product.
*   **`assets/featured-collection-grid.css`**: All CSS for this section is encapsulated in its own file to keep the code clean and prevent conflicts with other theme styles.

### **How a Merchant Can Use It**

1.  From the Shopify Admin, go to **Online Store > Themes**.
2.  Click **Customize** to open the Theme Editor.
3.  Navigate to the page where you want to add the section (e.g., the Homepage).
4.  In the left sidebar, click **"Add section"** and select **"Featured Collection Grid"**.
5.  Use the settings in the right sidebar to:
    *   Select a collection.
    *   Choose how many products to show.
    *   Customize the background color and padding.
    *   Decide whether to show product titles.
6.  Click **Save**.




