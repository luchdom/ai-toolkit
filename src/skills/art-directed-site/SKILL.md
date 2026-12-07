---
name: art-directed-site
description: Design original portfolios, product launches, and editorial websites from real content and visual references. Use for comparing art directions, prototyping a scroll transition on desktop and mobile, or building out a chosen design.
---

# Art-directed site

Start at the stage the user asks for. Use an existing brief, chosen direction, or approved storyboard. For a request to explore, finish with the requested comparison or preview. For a full build, take the direction through implementation and browser checks. Pause for a choice when the user wants to make it.

## Read the brief and the references

- Identify who the site is for, the main action visitors should take, and the part of the story they need to understand first. Read the project's design system, current site, copy, and assets where available. Preserve any copy the user marks as exact, including in early mockups.
- Open the supplied references. When asked to find inspiration, select two or three examples with different strengths. For an Awwwards entry, follow through to the live site to study the interaction. A still can establish composition and color. Describe movement or timing as observed only when you can see it play.
- For each reference, give the link, one specific observation, and one decision it suggests for this brief. Translate the idea into an original composition using the project's own or licensed images, type, and copy.

## Show two directions

When the direction is open, render two small hero studies using the same real headline, primary action, and available assets. Vary the subject's scale or crop, the headline's placement, or the reading order so the directions differ even in grayscale. Explain in one sentence how each direction connects to the audience and what would move. For a text-only request, describe the alternatives in chat.

## Make the hardest transition playable

Choose one change that reveals something about the subject. Describe what the visitor sees at the start, what stays recognizable as they scroll, and what they learn when the scene settles. Give the copy enough time and space to be read.

Build the hero and that transition as a runnable page. Use normal scrolling so the visitor can pause halfway, reverse direction, and continue to the next section. Compose the phone view around the available width and touch input. Give reduced-motion visitors the same information and links through stills or ordinary sections in reading order.

Open the preview and share a working link or artifact. If the user wants to try it on their phone, use an authorized network preview or hosted preview and give the address they can open there. Say which viewports and inputs you actually tested.

## Build out the chosen direction

Carry the selected typography, spacing, imagery, and motion into the remaining sections. Use the project's existing components and stack. CSS and native scroll cover fades, masks, and shared shapes. Use Three.js when a change in depth, lighting, or viewpoint explains the subject. Load heavy art as it approaches the viewport and keep the headline and primary action usable while it loads.

When available, use `$design-taste-frontend` for composition, `$motion-design` for timing, and `$unslop-ui` to critique the rendered page. `$threejs` can help implement a selected 3D scene. These are optional aids.

Compare the result with the selected study in a browser at desktop and phone widths. Scroll through the transition in both directions, follow the primary action by keyboard, and try reduced motion. Check the mobile network load before reporting performance.

## Worked example

Lucas Domingues's portfolio paired a bright accent on a dark field with a continuous scroll scene. The red Playlist payment reader and the purple Nubank phone share a screen, which gave the two chapters a visual connection. As the keypad fades, the payment confirmation gives way to the banking interface. The balance then disappears outside trusted Wi-Fi, demonstrating Modo Rua. In reduced motion, the case studies use stills. [Lando Norris reference](https://www.awwwards.com/sites/lando-norris) · [Igloo Inc reference](https://www.awwwards.com/sites/igloo-inc) · [Portfolio transition](https://luchdom.com/#checkout)
