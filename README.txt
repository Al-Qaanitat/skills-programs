AL-QAANITAT WEBSITE
====================

FOLDER STRUCTURE:
  index.html        — Main website file
  css/style.css     — All styling
  js/script.js      — Navbar + animations
  images/           — Put your images here

IMAGES TO ADD:
  images/logo.png           — Your institute logo (square, min 200x200px)
  images/course-poster.jpg  — Course flyer/poster (3:4 ratio, e.g. 900x1200px)
  images/student-1.jpg      — Student work (square)
  images/student-2.jpg      — Student work (square)
  images/student-3.jpg      — Student work (square)
  images/student-4.jpg      — Flyer design (3:4 ratio)
  images/student-5.jpg      — Flyer design (3:4 ratio)
  images/student-6.jpg      — Flyer design (3:4 ratio)

HOW TO ADD LOGO:
  In index.html, find "hero-logo-placeholder" div.
  Replace the entire div with:
    <img src="images/logo.png" alt="Al-Qaanitat Logo" style="width:90px;height:90px;object-fit:contain;">

HOW TO ADD COURSE POSTER:
  In index.html, find "course-poster-placeholder" div.
  Inside it, replace everything with:
    <img src="images/course-poster.jpg" alt="Canva Mastery Course Poster">

HOW TO ADD STUDENT WORK IMAGES:
  In index.html, find each "gallery-placeholder" div.
  Inside it, replace everything with:
    <img src="images/student-1.jpg" alt="Student Work">

DEPLOY TO FIREBASE:
  1. npm install -g firebase-tools
  2. firebase login
  3. firebase init hosting (select this folder, public dir = ".")
  4. firebase deploy
