# Spotify Clone

A static clone of the Spotify Web Player interface, built with HTML and CSS.

**Live demo:** [muhammadhilal072.github.io/Spotify-Clone](https://muhammadhilal072.github.io/Spotify-Clone/)

## Overview

This project recreates the look of the Spotify Web Player home screen as a front-end practice exercise. It focuses on page layout with Flexbox, a sidebar, playlist cards, and a fixed bottom music-player bar, all styled with plain CSS and no frameworks.

It is a visual UI clone only — see [Notes & Limitations](#notes--limitations).

## Features

- Sidebar with Home and Search navigation and a "Your Library" section
- Library prompt boxes for creating a playlist and browsing podcasts
- Sticky top navigation bar with back/forward icons, "Explore Premium" and "Install App" buttons
- Playlist card sections: "Recently Played", "Trending now near you", and "Featured Charts"
- Fixed bottom music-player bar with album artwork, song/artist text, playback control icons, and a styled progress bar
- Hover states on navigation items, icons, and song text
- Basic responsiveness: some navigation elements are hidden on screens up to 1000px wide

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure (`index.html`) |
| CSS3 | Layout and styling, including Flexbox (`project.css`) |
| [Font Awesome](https://fontawesome.com/) 7.2.0 (CDN) | Navigation and library icons |
| [Google Fonts](https://fonts.google.com/) — Montserrat | Typography |

No JavaScript, frameworks, or build tools are used.

## Project Structure

```text
Spotify-Clone/
├── index.html            # Page markup
├── project.css           # All styles
├── logo.png              # Favicon
├── card1img.jpeg         # Playlist card images
├── card2img.jpeg
├── card3img.jpeg
├── card4img.jpeg
├── card5img.jpeg
├── card6img.jpeg
├── library_icon.png      # Sidebar and navigation icons
├── backward_icon.png
├── forward_icon.png
├── player_icon1.png      # Player control icons
├── player_icon2.png
├── player_icon3.png
├── player_icon4.png
├── player_icon5.png
├── play_musicbar.png
├── README.md
└── .gitignore
```

## Prerequisites

- A modern web browser
- An internet connection for the Font Awesome and Google Fonts CDNs (the page still loads without them, but icons and the Montserrat font will not appear)

No packages need to be installed.

## Getting Started / How to Run

Clone the repository and open the page:

```bash
git clone https://github.com/MuhammadHilal072/Spotify-Clone.git
cd Spotify-Clone
```

Then open `index.html` in your browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

and visit `http://localhost:8000` in your browser.

You can also view the deployed version directly: [https://muhammadhilal072.github.io/Spotify-Clone/](https://muhammadhilal072.github.io/Spotify-Clone/)

## Notes & Limitations

- This is a **visual UI clone only**. There is no JavaScript in the project, so no audio plays and the buttons, links, and player controls are not functional.
- Playlist cards use placeholder titles and descriptions, and some card images repeat across sections.
- The layout is designed mainly for desktop widths; only a basic breakpoint (hiding some navigation elements below 1000px) is included.
- This project was built for learning purposes and is not affiliated with Spotify.

## Future Improvements

- Add JavaScript so the play/pause button and progress bar actually control an audio file
- Give each playlist card its own real title and description
- Improve the layout for tablet and mobile screen sizes
- Add a screenshot of the live page to this README

## Author

**Muhammad Hilal**

- GitHub: [github.com/MuhammadHilal072](https://github.com/MuhammadHilal072)
- LinkedIn: [linkedin.com/in/muhammad-hilal-376197359](https://www.linkedin.com/in/muhammad-hilal-376197359/)
