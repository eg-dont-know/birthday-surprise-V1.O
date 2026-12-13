# 🌸 Birthday Surprise

An anime-inspired birthday tribute website for **Sadie Sink**: a heartfelt message, a photo story, and falling cherry blossoms, all in one fully responsive page.

🔗 **Live demo:** [birthday-surprise-v10.vercel.app](https://birthday-surprise-v10.vercel.app/)

---

## ✨ Features

- **Hero welcome** with a full-screen photo and a live age counter that ticks every second (years, months, days, hours, minutes, seconds)
- **Falling sakura petals** drawn on a canvas, running behind the content
- **A Special Message For You**, a personal birthday letter
- **Your Story Arc**, a photo timeline with alternating left and right layouts
- **Hall of Fame**, a swipeable, snap-scrolling card carousel with arrow buttons on desktop
- **The Y.V.A. Collection**, a photo grid that opens in a full-screen lightbox gallery
- **Scroll animations** that fade each section in as you reach it
- **Fully responsive**: photos keep their natural proportions and faces stay in frame on phones, tablets and laptops

## 🛠️ Built With

| Purpose | Tool |
| --- | --- |
| Structure | HTML5 |
| Styling | [Tailwind CSS](https://tailwindcss.com/) (CDN) + custom CSS |
| Scroll animations | [AOS](https://michalsnik.github.io/aos/) |
| Photo lightbox | [lightGallery](https://www.lightgalleryjs.com/) |
| Petal effect and age counter | Vanilla JavaScript (Canvas API) |
| Fonts | Google Fonts: Mochiy Pop One and Poppins |
| Hosting | [Vercel](https://vercel.com/) |

No build step and no dependencies to install.

## 📁 Project Structure

```
birthday-surprise/
├── index.html      # Page structure and content
├── style.css       # Custom theme styles
├── script.js       # Age counter, petals, gallery and carousel logic
└── img/            # Photos (photo1.jpg … photo12.jpg)
```

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/eg-dont-know/birthday-surprise-V1.O.git
   cd birthday-surprise-V1.O
   ```
2. **Open the site**
   Double-click `index.html`, or serve it locally:
   ```bash
   npx serve .
   ```

An internet connection is needed the first time, because Tailwind, AOS, lightGallery and the fonts load from CDNs.

## 🎨 Customising

- **Name, message and captions:** edit the text in `index.html`.
- **Photos:** replace the files in `img/` and keep the same names, or update the `src` paths in `index.html`.
- **Birth date for the age counter:** change the `birthDate` value at the top of `script.js`.
- **Colours and fonts:** edit `style.css` (`.text-sakura`, `.bg-navy`, `.font-anime`).

## ☁️ Deployment

The site is static, so it deploys anywhere. On Vercel:

1. Import the GitHub repository at [vercel.com/new](https://vercel.com/new).
2. Leave the framework preset as **Other**, with no build command.
3. Click **Deploy**.

## 💌 Credits

Made with ❤️ by [don't know](https://www.instagram.com/e.g.dont.know?utm_source=qr).

All photos belong to their respective owners and are used here for a personal, non-commercial birthday tribute.
