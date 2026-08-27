---
title: "Technology Showcase: PyNifly"
linkTitle: "Technology Showcase: PyNifly"
date: 2026-08-25
summary: "Showcase of [PyNifly](/technologies/pynifly), a new technology in my mod-making pipeline."
description: "Technology Showcase: PyNifly | Information about PyNifly, a new technology in my mod-making pipeline."
tags:
  - Info
  - Showcase
params:
  sections:
    - section:
        name: "Technologies"
        link: "/technologies"
        pages:
          - page:
              name: "PyNifly"
              link: "/technologies/pynifly"
          - page:
              name: "3ds Max"
              link: "/technologies/3ds-max"
---

Good news (to me!): It's time to finally, finally retire [3ds Max](/technologies/3ds-max) from my mod-making pipeline, and welcome [PyNifly](/technologies/pynifly) as its replacement!

For context, using [3ds Max](/technologies/3ds-max) was a workaround carried over from the times when I first started making mods in 2018. Back then, there was no up-to-date [Blender](/technologies/blender) plugin that could handle NIF files, so you either used [3ds Max](/technologies/3ds-max) to skin and export NIF meshes, or you opted for [Outfit Studio](https://github.com/ousnius/BodySlide-and-Outfit-Studio) (which I wasn't familiar with at the time).

I chose [3ds Max](/technologies/3ds-max). I solely used it to skin meshes to NPC skeletons and export the actual NIF files -- all the modelling was done and continues to be done in [Blender](/technologies/blender). And even though I used [3ds Max](/technologies/3ds-max) minimally and mostly via scripts, I had my fair share of problems with it: The GUI is unintuitive and cluttered (it is much more suited for architecture design than character modelling), its native scripting language is a genuine headache and lacks proper documentation, and the constant licensing issues ([3ds Max](/technologies/3ds-max) is a proprietary software that you need a license for) made me dread opening the software everytime.

But thankfully, no more! Over the last year, I have been using [PyNifly](/technologies/pynifly) extensively, and it achieves everything [3ds Max](/technologies/3ds-max) did, and then some! [PyNifly](/technologies/pynifly) is an open-source [Blender](/technologies/blender) plugin that brings NIF file format support to [Blender](/technologies/blender), and from all my time of using it, I can confidently say that it works flawlessly. Importing and exporting NIF meshes is smooth, the skinning feature works great, and especially its more recently introduced shape keys support has been very valuable for me as a facial animation designer.

So, I will be retiring [3ds Max](/technologies/3ds-max) from my mod-making pipeline. Removing a whole software from the process like this significantly cuts down on overhead, and being able to do all my modelling work solely in [Blender](/technologies/blender) has done wonders for the efficiency and comfortableness of creating and editing new meshes.

Therefore, my sincere thanks go to [PyNifly](/technologies/pynifly)'s developer [BadDogSkyrim](https://github.com/BadDogSkyrim) and all other contributors for providing us with such a helpful tool! It has truly made my life that much easier.

For anyone interested, you can check [PyNifly](/technologies/pynifly) out on [GitHub](https://github.com/BadDogSkyrim/PyNifly). Leave it a star while you're at it!
