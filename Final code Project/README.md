# Safe Road Driving School Website

## Project name and description
Safe Road Driving School is a multi-page, HTML-only website for a fictional small business that teaches people to drive and helps them apply for lessons. It was built as the Module 02 Final Project to demonstrate the complete HTML Foundations curriculum. The plain appearance is intentional: no CSS, JavaScript, frameworks or inline styles are used, so the focus stays on structure, meaning and accessibility.

## Pages included
- `index.html`: home page with welcome section, reasons to choose the school, and how it works
- `about.html`: the school's story, team (description list) and external resource
- `services.html`: services list and a lesson packages data table
- `blog.html`: two articles, with an image in a figure and figcaption
- `contact.html`: contact details, email and telephone links, opening hours
- `application.html`: lesson application form
- `pages/faq.html`: frequently asked questions, stored in a child folder
- `images/`: image files used on the site
- `media/`: supporting media files

## HTML features used
- Valid document structure on every page: doctype, `lang`, `charset`, viewport, description and author meta tags, and a unique title
- Semantic landmarks: `header`, `nav`, `main`, `section`, `article`, `footer`
- Logical heading hierarchy, with one `h1` per page
- Paragraphs, `strong` for importance and `em` for emphasis
- Ordered lists, unordered lists and description lists
- Internal links, external links, relative links, email (`mailto:`) and telephone links, and fragment links (`#why-choose-us`, `#opening-hours`)
- Child-folder paths (`pages/faq.html`) and parent-folder paths (`../index.html`, `../images/driving-lesson.jpg`)
- Images with meaningful alt text, `figure` and `figcaption`
- A real data table with `caption`, `thead`, `tbody` and header cells using `scope`
- A complete form with text, email, telephone, select, radio, checkbox and textarea controls, labels, `fieldset` and `legend`, validation constraints (`required`, `minlength`, `maxlength`, `pattern`) and a submit button
- Keyboard-usable native elements only, with every control labelled

## What I learned
- Native HTML elements give meaning, keyboard support and accessibility for free, so a `div` should not replace a button, heading or label.
- Relative paths must be written carefully, especially when a page lives in a child folder and needs `../` to go back up.
- The W3C Nu HTML Checker catches mistakes the browser quietly forgives, such as duplicate IDs, bad heading levels and misplaced legends.
- Planning the folder structure first makes navigation easier to keep working.

## Challenges encountered
- Keeping navigation links correct on every page, particularly the page inside the `pages` folder.
- Writing a form that is both complete and valid, with legends and labels placed correctly.
- Fixing validation errors one by one until each page passed.
- Setting up GitHub Pages so the project index loads at the top level of the repository.

## Resources and media licences/attributions
- All text content was written for this project, and the school, address, email and telephone details are fictional.
- Images: [replace with your image source and licence, for example "Photo taken by me" or "Photo from Unsplash by Name, free to use under the Unsplash licence"]
- External link: UK Government guidance on learning to drive, `gov.uk`, linked from the About page.
- Reference material: MDN Web Docs and the W3C Nu HTML Checker.