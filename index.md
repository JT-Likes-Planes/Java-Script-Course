# HTML, CSS and JavaScript in 3 Hours

You will build one project: a personal page with an About section and a task list that remembers your tasks. There are six stages of roughly 30 minutes, and each ends with a **Save Point**: a complete, working copy of the project that you can open in your browser and compare with your own files.

| Stage | Topic | Time | Save Point |
|---|---|---|---|
| 1 | Setup and HTML basics | 30 min | [Open](savepoints/1/) |
| 2 | Structuring a page with HTML | 25 min | [Open](savepoints/2/) |
| 3 | CSS basics | 35 min | [Open](savepoints/3/) |
| 4 | CSS layout and responsive design | 25 min | [Open](savepoints/4/) |
| 5 | JavaScript basics | 30 min | [Open](savepoints/5/) |
| 6 | JavaScript and the page: finish the app | 35 min | [Open](savepoints/6/) |

**You need:** a computer, a browser, and [Visual Studio Code](https://code.visualstudio.com). Type the code yourself instead of pasting; you learn far faster.

**Using a Save Point:** if you get stuck, open the Save Point for your stage. Right-click the page and choose *View page source* to see the HTML. The CSS and JS files open at `savepoints/N/style.css` and `savepoints/N/script.js` under the same address. Copy the folder if you want to start the next stage from a known-good state.

---

## Stage 1: Setup and HTML basics (30 min)

**Goal:** create your first page and see it in the browser.

1. On your Desktop, create a folder called `my-site`.
2. In VS Code choose File, Open Folder, and pick `my-site`. Use the New File icon to create `index.html`.

HTML describes the **content and structure** of a page using **tags** such as `<p>Hello</p>`. Most tags have an opening tag and a closing tag. Type this into `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My First Page</title>
</head>
<body>
  <h1>Hi, I'm Sam</h1>
  <p>This is my first web page.</p>
</body>
</html>
```

- `<!DOCTYPE html>` tells the browser this is a modern HTML page.
- `<head>` holds information about the page. It is not shown.
- `<body>` holds everything visible. `<h1>` is the main heading and `<p>` is a paragraph.

Save (Ctrl+S) and double-click `index.html` to open it in the browser. **Try it:** change the name, add three paragraphs and an `<h2>`, then refresh (F5) after each change.

**Troubleshooting:** raw code in the browser means the file was saved as `.txt`; it must end in `.html`. Changes not showing means you forgot to save or refresh.

**[Save Point 1](savepoints/1/)**

## Stage 2: Structuring a page with HTML (25 min)

**Goal:** use the elements real pages are built from, and add a form.

Semantic elements describe the regions of a page: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`. Links use `<a href="#about">`, where `#about` jumps to the element with `id="about"`. Lists use `<ul>` with `<li>` items. Forms use `<form>`, `<label>`, `<input>` and `<button>`.

Replace everything inside `<body>` with the structure from [Save Point 2](savepoints/2/) (view its source). The key parts are:

```html
<form id="task-form">
  <label for="task-input">New task</label>
  <input id="task-input" type="text" placeholder="e.g. Learn CSS" required>
  <button type="submit">Add</button>
</form>
<ul id="task-list">
  <li>Finish this course</li>
</ul>
```

The `id` values (`about`, `tasks`, `task-form`, `task-input`, `task-list`) are name tags that CSS and JavaScript will use later, so spell them exactly.

**Troubleshooting:** clicking Add reloads the page for now; JavaScript fixes that in Stage 6. If nav links don't jump, check that each `href` matches an `id`.

**[Save Point 2](savepoints/2/)**

## Stage 3: CSS basics (35 min)

**Goal:** make the page look good.

CSS controls how things **look**. A rule has a **selector** (what to style) and **declarations** (how):

```css
p {
  color: navy;
  font-size: 18px;
}
```

1. Create `style.css` next to `index.html`.
2. Inside `<head>` of `index.html`, below the `<title>`, add:

```html
<link rel="stylesheet" href="style.css">
```

Every element is a box: **content**, then **padding** (space inside), **border**, then **margin** (space outside). Starting a stylesheet with `* { box-sizing: border-box; }` makes widths predictable.

Build up `style.css` using [the Stage 3 file](savepoints/3/style.css) as your guide. Key ideas:

- `:root { --accent: #4f46e5; }` defines a **variable**; use it with `var(--accent)`. Change it once and the whole page's colour changes.
- `a:hover` styles an element only while the mouse is over it.
- `rem` is a size relative to the base font size.
- `margin: 2rem auto` centres a box horizontally.

**Try it:** change `--accent` to `#e11d48`, then try `border-radius: 0` and `30px`.

**Troubleshooting:** nothing changes? Check the `<link>` is inside `<head>` and the file is named exactly `style.css`. A missing `;` or `}` breaks every rule after it.

**[Save Point 3](savepoints/3/)**

## Stage 4: CSS layout and responsive design (25 min)

**Goal:** lay things out side by side and make the page work on phones.

Flexbox arranges the children of a container in a row. Turn it on with `display: flex` on the **parent**. Add to the end of `style.css`:

```css
header { display: flex; justify-content: space-between; align-items: center; }

#task-form { display: flex; gap: 0.5rem; flex-wrap: wrap; }
#task-form input { flex: 1; min-width: 150px; }
```

`justify-content: space-between` pushes the title left and the nav right, `gap` spaces the children, and `flex: 1` makes the input take the spare room.

A **media query** applies styles only when a condition is true, such as a narrow screen:

```css
@media (max-width: 500px) {
  header { flex-direction: column; text-align: center; }
}
```

To test: press F12 in the browser, click the phone/tablet icon, and pick a phone size.

**Try it:** add `<img src="photo.jpg" alt="Me">` to the About section and `img { max-width: 100%; }` to the CSS.

**[Save Point 4](savepoints/4/)**

## Stage 5: JavaScript basics (30 min)

**Goal:** learn the core ideas before touching the page.

HTML is the skeleton, CSS is the look, JavaScript is the **behaviour**. Create `script.js`, add `<script src="script.js"></script>` just above `</body>`, then open the browser Console (F12, Console tab). Anything passed to `console.log` appears there.

```js
const name = "Sam";            // const: a value that won't be reassigned
let score = 0;                 // let: a value that will change
score = score + 10;

function greet(person) {       // a reusable block of code
  return "Hello, " + person + "!";
}

if (score >= 10) { console.log("Nice score!"); }   // a decision

const fruits = ["apple", "banana"];                // an array (a list)
fruits.push("cherry");
fruits.forEach((fruit, index) => console.log(index, fruit));  // a loop

const task = { text: "Learn JS", done: false };    // an object (grouped values)
```

The arrow `=>` is a short way to write a function; you will use it constantly in Stage 6. **Try it:** write `isAdult(age)` that returns `true` when `age` is 18 or more.

**Troubleshooting:** a red Console error names the file and line. "X is not defined" is usually a typo; "Unexpected token" is usually a missing bracket or quote.

**[Save Point 5](savepoints/5/)** (open the Console to see its output)

## Stage 6: JavaScript and the page, finish the app (35 min)

**Goal:** make the task list work and remember tasks after a refresh.

The browser turns your HTML into a tree called the **DOM**. Three tools do most of the work: `document.querySelector("#id")` finds an element, `addEventListener("click", fn)` runs code when something happens, and `document.createElement("li")` makes a new element.

Replace the contents of `script.js` with the final version in [Save Point 6](savepoints/6/script.js), and add the Stage 6 rules from its `style.css`. How it works:

- Tasks live in one array, and `render()` redraws the list from it. This pattern powers most web apps.
- `event.preventDefault()` stops the form reloading the page.
- `localStorage` is small storage inside the browser. It only holds text, so `JSON.stringify` converts the array to text and `JSON.parse` converts it back.
- `|| []` means "if nothing was saved yet, use an empty list".
- Clicking a task toggles `done`; clicking the ✕ removes it with `splice`. `event.stopPropagation()` stops the ✕ click also toggling the task.

**Test it:** add three tasks, mark one done, delete one, then refresh. They should still be there.

**Troubleshooting:** "Cannot read properties of null" means a `querySelector` id doesn't match your HTML. Tasks vanishing on refresh means `save()` isn't being called. The `<script>` tag must be at the bottom of `<body>`.

**[Save Point 6: the finished app](savepoints/6/)**

## Where to go next

Edit tasks on double-click, add All / Done / Not done filters, add a dark-mode button that swaps the CSS variables, or explore [MDN Web Docs](https://developer.mozilla.org), the best free reference for all three languages.
