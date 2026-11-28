# React – Introduction and JSX

## 1. What is React?

**React** is a JavaScript library used to build user interfaces (UIs), especially interactive websites and web applications.

It helps us build a UI by breaking it into small, reusable pieces called **components**.

### Why use React?

- Build reusable UI components.
- Update the UI when data changes.
- Organize large user interfaces into smaller pieces.
- Handle interactive features such as forms, buttons, and dynamic content.

> React is a library, not a programming language or a replacement for JavaScript. We write React applications using JavaScript (often with JSX).

## 2. What is an external library?

A **library** is reusable code written by other developers that we can use in our projects.

A library does not have to remain on another computer or be loaded from the internet every time. We can install it locally in our project using a package manager such as npm, or load it from a CDN.

For example, React can be installed in a project using:

```bash
npm install react react-dom
```

## 3. Why are React and React DOM separate?

React supports different environments. The core React package provides shared functionality, while a renderer connects React to a particular platform.

| Package | Purpose |
|---|---|
| `react` | Core React functionality, including components and hooks |
| `react-dom` | Renders React applications into a web browser's DOM |
| `react-native` | Helps build native mobile applications using React concepts |

For a browser-based React application, we generally use **React and React DOM**.

Conceptually:

- React = shared functionality for building UI.
- React DOM = functionality for displaying that UI in a web browser.
- React Native = renderer and platform APIs for native mobile apps.

### Loading React through CDN

In simple learning examples, React can be loaded using script tags:

```html
<script src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
```

These are illustrative React 18 CDN URLs. In modern projects, React is commonly installed through npm and bundled using a build tool.

## 4. What is the DOM?

**DOM** stands for **Document Object Model**.

The browser converts an HTML document into a tree-like structure of objects. JavaScript can use the DOM to read and update the page.

For example:

```html
<h1>Hello, world!</h1>
```

The browser represents this heading as an element in the DOM tree.

React DOM is responsible for connecting React's UI to the browser DOM.

## 5. Setting up and rendering a React application

A basic React page needs an HTML element where React can display the application.

### HTML structure

```html
<!DOCTYPE html>
<html>
  <head>
    <title>My React App</title>
  </head>
  <body>
    <div id="root"></div>

    <!-- Scripts or bundled application code are loaded here -->
  </body>
</html>
```

Important HTML elements:

- `<!DOCTYPE html>`: Tells the browser to use modern HTML standards mode.
- `<html>`: The root element of the HTML document.
- `<head>`: Contains metadata, the page title, stylesheets, and other resources. Most of this content is not displayed as page content.
- `<body>`: Contains the page content displayed in the browser.
- `<div id="root"></div>`: An element that React can use as the root of the application.

### React DOM: `createRoot()` and `render()`

```jsx
const rootElement = document.getElementById("root");
const root = ReactDOM.createRoot(rootElement);

root.render(<h1>Hello, React!</h1>);
```

What happens?

1. `document.getElementById("root")` finds the HTML element with the ID `root`.
2. `ReactDOM.createRoot()` creates a React root associated with that DOM element.
3. `root.render()` tells React what UI to display inside that root.

**Remember:**

- `createRoot()` = sets up the React root.
- `render()` = displays or updates the React UI.

In modern React applications, the code is usually written in a JavaScript or JSX file and bundled by a development tool.

## 6. What is Babel?

**Babel** is a JavaScript compiler (often called a transpiler) that can transform modern JavaScript syntax and JSX into JavaScript that the configured environment can run.

For example, browsers do not directly understand JSX syntax. A build tool can use Babel to transform JSX into regular JavaScript.

Babel is not the only tool that can transform JSX. Other tools, such as esbuild and SWC, can also handle JSX transformation.

## 7. What is JSX?

**JSX** stands for **JavaScript XML**.

JSX is a syntax extension for JavaScript. It lets us write markup-like syntax inside JavaScript code, making React UI easier to describe.

### Without JSX

A React element can be created using `React.createElement()`:

```javascript
const heading = React.createElement(
  "h1",
  null,
  "Hello, React!"
);
```

### With JSX

The same UI can be written more simply:

```jsx
const heading = <h1>Hello, React!</h1>;
```

JSX makes UI code easier to read and write.

### JSX is not HTML

JSX looks similar to HTML, but it follows JavaScript and JSX rules.

For example:

```jsx
const name = "Jhashank";

const greeting = <h1>Hello, {name}!</h1>;
```

The `{name}` expression inserts the JavaScript variable's value into the JSX.

## 8. Why does JSX need to be transformed?

Web browsers understand JavaScript, HTML, and CSS, but they do not directly understand JSX syntax.

Therefore, JSX must be transformed into regular JavaScript before the browser executes it.

For example:

```jsx
const heading = <h1>Hello!</h1>;
```

A JSX transformer converts this into JavaScript using React's JSX runtime. Conceptually, it creates a React element that React can render.

The exact generated code depends on the JSX transform configuration.

**Typical flow:**

```text
JSX code
   ↓
JSX transformer (for example, Babel)
   ↓
JavaScript code
   ↓
Browser executes the JavaScript
   ↓
React DOM updates the browser DOM
```

## 9. Advantages of JSX

### 1. Easy to read and write

JSX allows us to describe UI using familiar markup-like syntax.

```jsx
const title = <h1>Welcome to React</h1>;
```

### 2. Insert JavaScript expressions

We can use curly braces `{}` to insert JavaScript expressions into JSX.

```jsx
const userName = "Jhashank";
const age = 22;

function App() {
  return (
    <div>
      <h1>Hello, {userName}</h1>
      <p>Next year, you will be {age + 1}.</p>
    </div>
  );
}
```

### 3. Easier to organize UI

JSX makes it convenient to combine markup and JavaScript logic when creating React components.

### 4. Helps identify mistakes

JSX tools and development environments can report syntax errors and other issues while we write code. JSX itself does not automatically prevent every application error.

## 10. Important JSX rules

### Rule 1: Return one parent element

A component should return one enclosing JSX element. Use a `<div>` or a React Fragment (`<>...</>`) when necessary.

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <p>Welcome to React.</p>
    </>
  );
}
```

### Rule 2: Close all tags

Unlike some HTML syntax, JSX requires elements to be properly closed.

```jsx
<img src="photo.png" alt="A sample" />
<input type="text" />
```

### Rule 3: Use `className` instead of `class`

Because `class` is a JavaScript keyword, JSX uses `className` for CSS classes.

```jsx
<h1 className="heading">Hello React</h1>
```

### Rule 4: Use curly braces for JavaScript expressions

```jsx
const price = 100;

function App() {
  return <p>Price: {price}</p>;
}
```

Curly braces can contain expressions, such as variables, calculations, and function calls. They cannot contain ordinary JavaScript statements such as `if` directly.

### Rule 5: Use camelCase for most JSX attributes

```jsx
<button onClick={handleClick}>Click me</button>
```

For example, React uses `onClick` rather than HTML's lowercase `onclick`.

## 11. Complete small example

```jsx
function App() {
  const name = "Jhashank";

  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Welcome to your first React application.</p>
    </div>
  );
}

export default App;
```

Here:

- `App` is a React component.
- `name` is a JavaScript variable.
- JSX describes the UI returned by the component.
- `{name}` inserts the variable's value into the heading.
- `export default App` makes the component available to other modules.

## 12. Quick revision

| Concept | Meaning |
|---|---|
| React | JavaScript library for building user interfaces |
| Component | Reusable piece of UI |
| React DOM | Connects React to the browser DOM |
| React Native | Used to build native mobile applications |
| DOM | Document Object Model |
| `createRoot()` | Creates a React root |
| `render()` | Displays or updates React UI |
| Babel | JavaScript compiler that can transform JSX |
| JSX | JavaScript syntax extension for describing UI |
| `{}` in JSX | Inserts a JavaScript expression |
| `className` | JSX attribute used to assign CSS classes |

## Key takeaway

React helps us build user interfaces using reusable components. JSX makes it easier to write those interfaces by allowing markup-like syntax inside JavaScript. Since browsers do not understand JSX directly, a JSX transformer converts it into JavaScript, which React can use to render the UI.
