# Shree Temple Website

A simple, static multi-page website for **Shree Temple**, a temple
information website focused on Lord Ganesh. The project presents basic
temple information, opening hours, activities, photographs, and contact
details through a straightforward HTML and CSS interface.

## Features

-   **Home page** --- Welcome section, brief temple introduction, and
    temple timings.
-   **About page** --- Temple background, mission, and regular religious
    activities.
-   **Gallery page** --- Displays temple photographs.
-   **Contact page** --- Shows address and contact details, with a basic
    message form.
-   **Shared navigation** --- Links between the website's pages.
-   **Shared styling** --- A common CSS stylesheet provides the colour
    palette, typography, spacing, and layout.

## Pages

  File             Description
  ---------------- -----------------------------------------
  `index.html`     Website homepage and temple timings
  `about.html`     Temple history, mission, and activities
  `gallery.html`   Temple photo gallery
  `contact.html`   Contact information and message form
  `style.css`      Styles used across the website

## Project Structure

``` text
temple-project/
├── index.html
├── about.html
├── gallery.html
├── contact.html
├── style.css
├── 1.jpg
├── 2.jpeg
└── 3.jpg
```

## Technologies Used

-   **HTML5** --- Page structure and content.
-   **CSS3** --- Visual styling and layout.

This is a front-end static website. It does not currently use a backend,
database, or JavaScript framework.

## Getting Started

No installation or build tools are required.

1.  Clone the repository:

    ``` bash
    git clone https://github.com/shivanibhalewar/temple-project.git
    ```

2.  Open the project folder:

    ``` bash
    cd temple-project
    ```

3.  Open `index.html` in a web browser.

You can also use the **Live Server** extension in Visual Studio Code to
preview the website locally.

## Customization

-   Update the temple text and timings in `index.html` and `about.html`.
-   Replace `1.jpg`, `2.jpeg`, and `3.jpg` with your own photographs.
    Keep the filenames the same, or update the image paths in
    `gallery.html`.
-   Change colours, spacing, and other visual styles in `style.css`.
-   Update the address, phone number, and email in `contact.html` with
    verified contact information.

## Important Notes

-   The address, phone number, and email currently shown in
    `contact.html` are sample details. Replace them with accurate
    information before publishing.
-   The contact form is currently only a front-end form. It does not
    send or store messages because no backend or form-processing service
    is configured.
-   The navigation label for the gallery page is currently shown as
    **Services** on the homepage and **Gallery** on the other pages.
    Consider making the label consistent.

## Deployment

The website can be hosted on any static web hosting service, such as
**GitHub Pages**. Since the project uses plain HTML and CSS, no
server-side runtime is required.

## Repository

[View the source code on
GitHub](https://github.com/shivanibhalewar/temple-project)

------------------------------------------------------------------------

*Created as a simple web development project to practise building a
multi-page website using HTML and CSS.*
