# Vlada Oleksiienko portfolio: how to publish and edit

## What is in this folder

- `index.html`: the whole website (text, layout and data in one file)
- `headshot.jpg`, `interpreting.jpg`: photos
- `Vlada_Oleksiienko_CV.pdf`, `McKinsey_Forward_Certificate.pdf`, `EY_Girls_in_Corporate_Finance_Certificate.pdf`: files the site links to

Keep all files in the same folder. The site finds them by name.

## Publish it (Netlify, about 2 minutes)

1. Unzip this archive so you have a normal folder.
2. Go to https://app.netlify.com/drop and sign up for a free account.
3. Drag the whole folder onto the page. You get a link such as `something.netlify.app` straight away.
4. To use your own address (for example vlada-oleksiienko.com), buy the domain at any registrar, then in Netlify open Domain management and add it. Netlify shows the exact settings to copy.

To update the live site later, open the site in Netlify, go to Deploys, and drag the changed folder onto the deploy area again.

GitHub Pages also works: create a repository, upload these files, then turn on Pages in Settings.

## How to edit

Open `index.html` in any text editor (VS Code is free and works well). Use Find (Ctrl+F or Cmd+F) to jump to the names below.

| What to change | Search for |
| --- | --- |
| Email, LinkedIn, Medium, file names, contact form | `const CONFIG` |
| The four numbers under the hero | `HERO_METRICS` |
| Case studies | `const CASES` |
| Power BI dashboards | `const DASHBOARDS` |
| Excel models | `const MODELS` |
| Articles | `const ARTICLES` |
| Work and education timeline | `const TIMELINE` |
| Skills | `const SKILLS` |
| Certificates and achievements | `const CERTS` |
| Beyond Finance projects | `const CREATIVE` |

### Add a project or article

Copy one whole item (from `{` to the closing `}`) inside the same list, paste it after a comma, and change the text. Keep the quotes and commas as they are.

### Add a photo or file

1. Put the file in the same folder as `index.html`.
2. Write its exact file name in the item, for example `img: 'my-photo.jpg'` (Beyond Finance) or `fileUrl: 'budget-model.xlsx'` (Excel card).

### Add a live Power BI report

In Power BI Service, open the report and choose File, then Embed report. Copy the link into the `embedUrl: ''` field of that dashboard. "Publish to web" makes the report public, so use it only with data that is not confidential.

### Make the contact form work

Create a free form at https://formspree.io, copy its address, and paste it into `formEndpoint: ''` in `CONFIG`. Until then the form only shows a demo confirmation and sends nothing.

### Remove the "illustrative data" notice

In `CONFIG`, set `showSampleNotice: false`. The "Illustrative data" labels on the Power BI and Excel cards stay until you replace those demos with your own work (delete the label text in the card code, or ask Claude to do it).

## Good to know

- The site loads Tailwind, React and icons from public CDNs, so it needs an internet connection to display. That is normal for this kind of site.
- Test changes by double-clicking `index.html` in your browser before uploading.
- If something breaks after an edit, the most common cause is a missing comma or quote. Compare with the item above it.
