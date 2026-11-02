---
title: The Shape of Running
tags:
  - notes
  - running
  - design
description: A daily activity calendar and weekly running charts for my homepage.
date: 2026-10-28
---
When I run, I often cover the same ground. This was especially true years ago, when I was in school—it made tracking the distance easier. If I ran a new route, I had to drive it in a car to measure the mileage, so for the most part, I stuck to familiar routes. It was important to keep track, though. I recorded each run in a notebook. Each page had a grid for that day’s mileage, workouts, heart rate, and more. Each night, I’d go to my room and tally the mileage for the day and week. It was completely analog, but it was the only way to learn about my fitness, understand when I needed to rest, and decide what to do next.

Around this time, I experimented with other ways to track my runs. I wondered what visual designs or patterns I might find by plotting their paths. I found aerial photos of campus and maps of town, then traced my runs on vellum and bound the pages into a book for a student project.

<figure>
{% storyImage "./notes/2026/the-shape-of-running/week-in-the-life.jpg" "Week in the Life book." %}
<figcaption>Week In The Life Book. 2004.</figcaption>
</figure>

So much has changed. The logging I once did manually is now calculated in real time by my watch. It’s a far cry from the days of paper and pencil, but as I thought about this website, I remembered this old project and realized I had covered _this_ ground before.

In 2021, I used the data to create a running log on this website. The log included a list of runs with their duration, distance, and a few other metrics. It was a pretty simple table—not much different from that original paper running log. Recently, though, I wondered what I could create that wasn’t just a log of numbers, but something more visual.

## Weekly Mileage & VO<sub>2</sub> Max
The first metric I wanted to include was miles run per week. Weekly mileage helps me understand my level of effort and training load from week to week. Mileage alone doesn’t tell me about my running fitness. There are many ways to measure fitness, but one of the most important is VO<sub>2</sub> max, which indicates the maximum amount of oxygen my body can process. Together, mileage and VO<sub>2</sub> provide a good picture of how effort and fitness gains intersect over time. Mileage is displayed in a bar chart, with VO<sub>2</sub> max shown as a dot overlaid on the mileage bar.

<figure>
{% storyImage "./notes/2026/the-shape-of-running/weekly-mileage.jpeg" "Weekly Mileage dashboard" %}
<figcaption>Design for Weekly Mileage & VO<sub>2</sub> </figcaption>
</figure>

## Running Days
The second graph helps me visualize my daily activities by distance. Each day could have been represented by a bar on a bar chart, but the distances don’t vary much from day to day. The problem reminded me of the contributions calendar GitHub uses for commits. Each week is a column, with weekday and month labels. A day with a run is shaded according to that day’s total mileage: a lighter shade for shorter distances and a darker shade for longer ones. Clicking on a day takes you to that day’s running activities.

<figure>
{% storyImage "./notes/2026/the-shape-of-running/running-days.jpeg" "Running Days dashboard" %}
<figcaption>Design for Running Days</figcaption>
</figure>

Both graphs use `eleventy.js` for calculations, so they can be created at build time. Unlike many chart libraries that rely on JavaScript for rendering, these charts are built before they’re sent to the browser. This means they load quickly without adding to the burden of rendering the site. Accessibility was also considered: both graphs use semantic markup, and the Running Days chart was designed with tap targets large enough to use comfortably, even on mobile.

I’m pleased with this update. It was fun to revisit a design problem so similar to one I’d explored long ago, before I made my first website.
