Some research notes are attached here

# React.js
[Documentation](https://react.dev/)

[tutorial](https://react.dev/learn/tutorial-tic-tac-toe)

Core Concepts
1. Components: Components are the building blocks of a React application. Each component represents a piece of the UI, ranging from small, reusable pieces like buttons to large, complex sections like forms. Components can contain other components, enabling the creation of a component hierarchy.

2. JSX (JavaScript XML): JSX is a syntax extension for JavaScript that resembles XML or HTML. It allows developers to write HTML elements and components in their JavaScript code, making it easier to visualize the structure of the UI.

3. Virtual DOM: React uses a virtual DOM, which is a lightweight copy of the actual DOM. It keeps track of changes to the UI without directly modifying the real DOM, improving performance by minimizing actual DOM manipulations.

4. State and Props: State represents the data that a component manages and can change over time, triggering a re-render when updated. Props (short for properties) are inputs to a React component that are passed from its parent component.

5. Lifecycle Methods: React components have several lifecycle methods that developers can override to execute code at particular points in a component's life, such as when it is first created, updated, or removed from the DOM.


# Tailwind CSS

[Tailwind CSS](https://tailwindcss.com/) is a framework designed around the utility-first philosophy. Instead of writing classic CSS, it encourages you to combine multiple classes to create the desired appearance. Tailwind CSS was created back in 2017 by Adam Wathan and Steve Schoger.


Here’s how we used to style buttons since the beginnings:

```
.btn {
    background-color: blue;
    color: white;
    padding: 1rem;
}
```


Here’s how Tailwind CSS helps us to do it:


```
<button class="bg-blue-400 p-4 text-white">
    Click me
</button>
```

## Benefit
[Tailwind CSS](https://tailwindcss.com/) comes with the following benefits:
1. Say goodbye to unused styles;
2. You will never end up with 4,394 different color, margin, or z-index values;
3. Don’t bother with best practices that nobody in your team wants to follow anyway.

## How to set up Tailwind CSS
Ultimately, Tailwind CSS is just a collection of styles. It can be integrated into any project. For instance, the official website shows [how to use Tailwind CSS with its CLI tool](https://tailwindcss.com/docs/installation). Or using PostCSS: https://tailwindcss.com/docs/installation/using-postcss. And even apps that use Vite for processing and serving assets: https://tailwindcss.com/docs/guides/vite You may also be interested in how to integrate Tailwind CSS inside a Laravel project that uses Vite (like this very blog): https://tailwindcss.com/docs/guides/laravel Or if you’re still using Mix: https://tailwindcss.com/docs/guides/laravel#mix
