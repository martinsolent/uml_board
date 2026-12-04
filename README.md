![UMLboard: free UML diagrams in your browser](umlboard-banner.png)

# UMLboard

UMLboard is a free, browser-based tool for drawing UML diagrams. It works like a wireframing board: drag shapes out of a tray, drop them on a canvas, and join them up. There's nothing to install and no account to create, and your work saves in your browser as you go.

It was made for teaching systems analysis and design, so students can get straight to the diagram without signing up for anything.

![UMLboard showing a class diagram for a library system](uml_screenshot.png)

**Use it online:** https://martinsolent.github.io/uml_broard/

**Download it:** [UMLboard.html](https://martinsolent.github.io/uml_broard/download.html) (one file, runs in your browser without installing anything)

**Promotional video:** [watch it online](https://martinsolent.github.io/uml_broard/promo.html) ([MP4](UMLboard-promo.mp4))

## What you can draw

UMLboard covers 11 UML diagram types:

- Class diagrams
- Object diagrams
- Use case diagrams
- Sequence diagrams
- Activity diagrams (with swimlanes)
- State machine diagrams
- Component diagrams
- Deployment diagrams
- Package diagrams
- Communication diagrams
- Composite structure diagrams

The first time you open it, you'll find a worked example of most of these, each on its own tab. They're all based on the same library system (members, loans, books), so you can see how one system looks from different angles. To add an example as a new tab, use **New diagram**. Every one of the 11 types is in that list.

## Getting started

1. Open UMLboard in your browser.
2. Pick a tab, or choose **New diagram** at the top and start from a blank page or an example.
3. Drag a shape from the tray on the left onto the canvas. You can also click a shape to drop it in the middle of the screen.
4. To connect two shapes, choose a relationship type at the bottom of the tray (inheritance, association, dependency and so on). Hover over a shape until blue dots appear, then drag from a dot onto another shape.
5. Click any shape or line to change it in the panel on the right.

## Editing diagrams

Selecting something opens its settings in the right-hand panel. What you see there depends on what you've selected.

For classes you can set the name, a stereotype such as «entity», the attributes and the operations. Write one attribute or operation per line, starting with `+` for public, `-` for private, `#` for protected or `~` for package. The box grows to fit as you type. You can also switch a class between a normal class, an abstract class, an interface and an enumeration.

For lines you can change the relationship type, add a label, set the multiplicity at each end (`1`, `0..*` and so on), reverse the direction, and choose straight or right-angled routing.

A few other things are worth knowing:

- Double-click a shape, or press Enter, to jump straight to editing its text.
- Moving a package, system boundary, node or swimlane moves everything inside it too.
- In sequence diagrams, drag a message arrow up or down to reorder it.
- A required interface (the socket) can face any direction. Put a provided interface (the ball) inside it to show two components plugged together.
- Shapes can be given a pastel fill colour, which helps when you're picking out part of a diagram in class.
- Select several shapes with Shift and drag, then use the align buttons to line them up.

## Moving around the canvas

Drag any empty space to pan. To zoom, hold Ctrl (or ⌘ on a Mac) and scroll, pinch on a trackpad, or use the + and − buttons. **Fit** zooms to show the whole diagram.

The sun and moon button switches between light and dark mode. Exports always come out black on white, whichever mode you're in.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Undo / redo | Ctrl+Z / Ctrl+Shift+Z (⌘ on a Mac) |
| Duplicate | Ctrl+D |
| Copy / paste | Ctrl+C / Ctrl+V |
| Select all | Ctrl+A |
| Delete | Delete or Backspace |
| Nudge a shape | Arrow keys (hold Shift for bigger steps) |
| Edit text | Enter or F2 |
| Fit to screen | Shift+1 |
| Pan | Hold Space and drag |

## Saving and exporting

UMLboard saves automatically in the browser you're using. If you come back on the same computer and browser, your tabs will still be there. That copy doesn't travel to other devices, and clearing your browser data deletes it, so export anything you want to keep.

Under **Export** you can save the current diagram as:

- **PNG**, an image for documents, slides and Moodle
- **SVG**, a sharp vector image that you can resize and open in Word, PowerPoint, Figma or draw.io
- **Mermaid code**, which you can paste into a GitHub README or a Markdown page so the diagram is drawn from text
- **JSON**, a save file for one diagram or all your tabs

To carry on from a JSON file later, or on another computer, click **Open** and choose the file. You can add its diagrams as new tabs or replace the ones you have. JSON files are also a simple way for students to hand in editable diagrams.

A note on Mermaid: class, sequence and state diagrams become proper Mermaid diagrams. The other types are turned into Mermaid flowcharts, because Mermaid has no matching UML diagram for them. A comment at the top of the code says what was simplified. Mermaid also does its own layout, so the result won't be positioned exactly like your canvas.

## Downloading UMLboard and using it offline

The whole app is a single file. You can download it and run it on your own computer:

1. [Download UMLboard.html](https://martinsolent.github.io/uml_broard/download.html). The download starts by itself.
2. Find `UMLboard.html` in your Downloads folder and move it somewhere handy if you like.
3. Double-click it. It opens in your default browser and works the same as the online version.

In this repository the same file is called `index.html`, which is the name GitHub Pages needs. You can also get it, with everything else, from the green **Code** button by choosing **Download ZIP**.

Some things to bear in mind when you use the downloaded copy:

- The app runs fully on your computer. Nothing you draw is uploaded anywhere.
- The fonts load from Google Fonts. Without an internet connection the app still works, but it falls back to your computer's standard fonts.
- Work saved in the downloaded copy is separate from work saved in the online version, even in the same browser. Use JSON export and **Open** to move diagrams between them.
- It works in current versions of Chrome, Edge, Firefox and Safari.

You can also put `index.html` on any web server, or fork this repository and turn on GitHub Pages, to host your own copy for a class.

## Using it in teaching

Some ways it has been set up to help:

- Students don't need accounts, so a whole class can start in seconds.
- The example tabs give students something to pick apart before they draw their own.
- Students can submit JSON files that you can open and mark, or PNG images for portfolios and reports.
- The Mermaid export ties in with teaching GitHub and Markdown.

## Licence

See the [LICENSE](LICENSE) file in this repository.
