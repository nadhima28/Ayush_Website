# Ayush Ajanth's Journey

A single-page site for Ayush's milestone achievements. **Edit only `content.js` to update everything.**

## Categories (5 tabs)

1. **Chess**
2. **Guinness World Record**
3. **Maths**
4. **Robotics**
5. **Workshops in Science and Technology**

Each category has:
- **Milestones** — date, title, description (optional image per milestone)
- **Reference photos** — a gallery of images you list for that category

## How to update

1. **Open `content.js`** in any text editor.

2. **Page header:** Edit `pageTitle`, `subtitle`, `heroQuote`, and `footerMessage` at the top.

3. **Per category** (each object in the `tabs` array):
   - **label** — Name shown on the tab.
   - **milestones** — List of `{ date, title, description }`. Add optional **image** (filename) for a photo on that milestone.
   - **photos** — List of image filenames for the "Reference photos" section under that category (e.g. `photos: ["chess1.jpg", "medal.png"]`).

4. **Adding images:** Put all image files in the **Photos** folder. In `content.js` use just the filename:
   - On a milestone: `image: "event.jpg"`
   - In the category’s **photos** array: `photos: ["chess1.jpg", "medal.png"]`

5. **Save `content.js`** and refresh the page. Click any photo to view it larger.

## Viewing the page

Double-click `index.html` to open in your browser. If content doesn’t load (blank categories), use **Open with Live Server** in VS Code/Cursor.
