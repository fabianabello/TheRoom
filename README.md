This folder is my MANI202 learning report website.

- index.html: the main page. It opens on an illustrated Forward College
  entrance, and clicking the door zooms into a 3D classroom built with
  three.js r128 (loaded from a CDN). Each object in the room is one chapter
  of my report, and clicking it opens a drawer with my text. All the text
  is in the `const C=[...]` list.
- Characters are flat picture cards (the `person()` function):
  - Fabi (girl1.webp front, girl1_back.webp back) sits in the mint chair at
    station 4 (the bootcamp laptop desk) and faces Laura.
  - Laura (laura_top.webp) stands behind an orange lectern beside the
    whiteboard, teaching.
- report.html: a plain scrolling version of the same report.
- mural.webp: our team's Mural board. eiffel.png: used on the entrance.

To preview: right-click index.html and choose "Open with Live Server".
Opening the file directly won't work, because the 3D room loads its
images over the network.
