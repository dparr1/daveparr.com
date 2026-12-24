---
title: Free interactive textbooks for my courses, starting spring 2027
image: /assets/img/posts/geog-215-textbook-cover.jpg
---

<figure>
  <img src="{{ '/assets/img/posts/interactive-textbooks-covers.jpg' | relative_url }}" alt="Six textbook covers, each showing Rastie, a green cartoon dragon: Introduction to Spatial Data Science (GEOG 215), Geographic Information Science (GEOG 370), Principles of GIS (GEOG 491), Geospatial Technologies, Maps, and Society (GEOG 115), Cartography and Geovisualization (GEOG 455), and Google Earth Engine (GEOG 567)" width="1356" height="1198">
  <figcaption>The textbook covers. The top row is ready for spring 2027; the bottom row is still being written. The dragon is Rastie, the books' mascot.</figcaption>
</figure>

Starting in spring 2027, my courses are switching to free, interactive textbooks that I've written for them. Each book is written from the lectures and materials I've developed over 15+ years of teaching. Three of them are finished and ready for the spring semester:

- **[*Introduction to Spatial Data Science*]({{ '/intro-spatial-data-science/' | relative_url }})** for GEOG 215. Every chapter is a runnable document, so the tables and maps come from the R code printed beside them, and many of the code boxes can be edited and run right in your browser, with nothing to install.
- **[*Geographic Information Science*]({{ '/geographic-information-science/' | relative_url }})** for GEOG 370. It covers how geographic data is built, managed, and represented, and shows how to put those ideas into practice in QGIS and ArcGIS Pro. There's also a [PDF version](https://github.com/dparr1/geog-370-geographic-information-science/releases/download/textbook-pdf/Geographic-Information-Science.pdf).
- **[*Principles of GIS*]({{ '/principles-of-gis/' | relative_url }})** for GEOG 491. It builds on GEOG 370 with designing, running, and evaluating advanced spatial analyses in desktop GIS, and its chapters include short videos.

## What makes them interactive

The books are built with [Quarto](https://quarto.org/), so they live on the web rather than in a PDF. Along with the chapters, each book has:

- exercises and quizzes that go with each chapter,
- a glossary, so you can look up a term as soon as you hit it,
- a course calendar, so you can see what's coming up and what to read before class, and
- figures, maps, and examples drawn from places students know, like North Carolina.

Because they're web pages, I can fix mistakes and add new material during the semester, and they work on a phone, a laptop, or a screen reader.

## Welcome to GEOG 215

If you're taking GEOG 215 this spring, start with the welcome video. It walks through what you'll learn, how a week in the course works, and where to find everything.

{% comment %} TODO: replace WELCOME_VIDEO_URL with the YouTube link to the GEOG 215 welcome video. {% endcomment %}

[Watch the GEOG 215 welcome video](WELCOME_VIDEO_URL)

## What's next

Three more books are on the way, for GEOG 115 (Geospatial Technologies, Maps, and Society), GEOG 455 (Cartography and Geovisualization), and GEOG 567 (Google Earth Engine). You can find all of my courses, with links to their syllabi and textbooks, on the [Courses page]({{ '/courses/' | relative_url }}).

AI (mostly Claude) helped organize material, proofread, format, check accessibility, and build and test the interactive parts of the books. The accuracy and integrity of the content are my responsibility.
