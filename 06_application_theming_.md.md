# Chapter 6: Application Theming

In our journey so far, we've learned how our GitHub Profile Checker app fetches data, displays it, and provides useful feedback using [Chapter 5: Dynamic DOM Updates](05_dynamic_dom_updates_.md). We can change the content and even show/hide parts of the page. But what if a user wants to change the entire *look and feel* of the application? What if they prefer a bright, sunny look over the default dark design?

This is where **Application Theming** comes in!

### What is Application Theming?

Imagine your app is like a room. When you first step in, it has a certain decoration style – maybe dark walls, cool lighting, and specific furniture. **Application Theming** is like having a magical switch that instantly redecorates your entire room! Flip the switch, and suddenly the walls are light, the lighting is bright, and the furniture looks different.

In our app, this "redecoration" means changing the visual style:
*   The **background colors** change.
*   The **text colors** change.
*   The **container (card) styles** change.

It's all about providing a different aesthetic experience, adapting the app's look to your preference without needing to reload the entire page. It makes the app more personal and comfortable for the user.

### How to Use the Theme Switch

Our GitHub Profile Checker app has a simple theme switch built right into the `index.html` file. It's a small toggle switch usually located in the top-right corner of the screen.

```html
<!-- index.html (simplified) -->
<body>
  <div class="absolute top-5 right-5 flex items-center gap-2">
    <label class="text-sm">Dark Mode</label>
    <input type="checkbox" id="theme-toggle" class="toggle-checkbox hidden">
    <label for="theme-toggle" class="toggle-label w-12 h-6 bg-gray-600 rounded-full flex items-center p-1 cursor-pointer transition">
      <div class="dot bg-white w-4 h-4 rounded-full shadow transform transition"></div>
    </label>
  </div>
  <!-- ... rest of your app content ... -->
</body>
```
To use it, it's super simple:
1.  **Click** or **Tap** the theme toggle switch.
2.  Watch as the entire application instantly changes its colors and appearance!

### What Happens "Under the Hood"?

When you flip the theme switch, here's a simple step-by-step of what occurs:

```mermaid
sequenceDiagram
    participant User
    participant Theme Toggle (HTML Input)
    participant script.js
    participant Body Element (HTML)
    participant Container Element (HTML)

    User->>Theme Toggle (HTML Input): Clicks the switch
    Theme Toggle (HTML Input)->>script.js: Triggers 'change' event
    script.js->>Body Element (HTML): Toggles CSS classes for background/text
    script.js->>Container Element (HTML): Toggles CSS classes for background/text
    Body Element (HTML)->>Web Page (Appearance Changes): Updates colors
    Container Element (HTML)->>Web Page (Appearance Changes): Updates colors
```
Essentially, our JavaScript "listens" for your interaction with the switch. When it detects a change, it then quickly adds or removes special CSS classes from the main elements of our webpage. These CSS classes contain all the visual instructions (like "make the background light gray" or "make the text black"), causing the app's look to change instantly.

### Diving into the Code

The magic of theme switching happens in a small block of JavaScript code at the very end of our `index.html` file, right before the closing `</body>` tag.

First, we need to "grab" the elements we want to control:

```javascript
// index.html (inside <script> tag at the end of body)
// Theme toggle handler
const themeToggle = document.getElementById("theme-toggle");
const body = document.getElementById("body");
const container = document.getElementById("container");

// ... (rest of the code below) ...
```

*   `document.getElementById("theme-toggle")`: This line finds the actual `input type="checkbox"` element that serves as our switch, identified by its `id="theme-toggle"`.
*   `document.getElementById("body")`: This finds the `<body>` tag of our HTML document, which is the main background and default text color holder for the entire page.
*   `document.getElementById("container")`: This finds the large `div` element that holds all the search bar and profile card content, identified by its `id="container"`.

Next, we tell JavaScript to watch for changes on our `themeToggle` switch:

```javascript
// index.html (inside <script> tag at the end of body)
// ... (code from above) ...

themeToggle.addEventListener("change", () => {
  // This code runs every time the switch is flipped!
  // ... (theme changing logic below) ...
});
```
*   `themeToggle.addEventListener("change", () => { ... });`: This is a "listener." It waits for the `change` event on the `themeToggle` element. The `change` event fires when a checkbox is checked or unchecked. When it happens, the code inside the `{}` block will run.

Finally, inside that listener, we perform the actual theme switch:

```javascript
// index.html (inside <script> tag at the end of body)
// ... (code from above) ...

themeToggle.addEventListener("change", () => {
  body.classList.toggle("bg-white");
  body.classList.toggle("text-black");
  container.classList.toggle("bg-gray-100");
  container.classList.toggle("text-black");
});
```

*   `body.classList.toggle("bg-white")`: This is the core of the theming.
    *   `body.classList`: This allows us to work with the CSS classes currently applied to the `body` element.
    *   `.toggle("bg-white")`: This is a powerful method! If the `body` element *doesn't* have the `bg-white` class, it adds it. If it *does* have it, it removes it. This makes it perfect for a switch!
    *   `bg-white` and `text-black` are **Tailwind CSS** classes. `bg-white` means "background white," and `text-black` means "text color black."
*   Similarly, for the `container` element, we `toggle` its background to `bg-gray-100` (a very light gray) and its text to `text-black`.

When you toggle the switch:
*   If the app is in dark mode (default), these `toggle` commands add the light-mode classes.
*   If the app is in light mode, these `toggle` commands remove the light-mode classes, effectively returning it to the dark mode defined by the original `body` and `container` classes.

This simple `toggle` mechanism, applied to the main elements (`body` and `container`), allows us to completely flip the app's visual style with just a few lines of code!

### Elements and Their Class Changes

Here's a summary of how the main elements change their appearance:

| HTML Element | Initial Dark Mode Class             | Switched Light Mode Class             | JavaScript Action (on toggle)                   |
| :----------- | :---------------------------------- | :------------------------------------ | :---------------------------------------------- |
| `body`       | `bg-gray-900`, `text-white`         | `bg-white`, `text-black`              | `body.classList.toggle("bg-white")`             |
|              |                                     |                                       | `body.classList.toggle("text-black")`           |
| `container`  | `bg-gray-800`, `text-white` (default) | `bg-gray-100`, `text-black`           | `container.classList.toggle("bg-gray-100")`     |
|              |                                     |                                       | `container.classList.toggle("text-black")`      |

This table clearly shows that application theming is achieved by swapping out sets of CSS classes on key HTML elements, and JavaScript is the conductor orchestrating this swap.

### Conclusion

You've now successfully explored **Application Theming**! This concept allows our GitHub Profile Checker to offer different visual styles, making the user experience more flexible and personalized. By understanding how JavaScript interacts with CSS classes on different elements using `classList.toggle()`, you can implement dynamic theming in your own web projects. This completes our journey through the core concepts of the GitHub Profile Checker!

---