# Booking agent article illustrations

Generated with the built-in imagegen tool on 2026-11-21.

Article title: Od „napisz odpowiedź” do „umów wizytę”. Jak testować takiego agenta?

## Assets

- `hero-prod-test.png`: cover illustration; one shared application design, two isolated instances. Suggested alt text: „Dwie miniaturowe recepcje salonu, PROD i TEST, zbudowane według jednego projektu”.
- `testing-journey.png`: inline illustration near the discussion of test-chat limits. Suggested alt text: „Trzy etapy testowania: SMS, chat i pełny proces obsługi wizyty w odizolowanym środowisku”.

These are editorial metaphors, not architecture diagrams or application screenshots.

## Cover prompt

```text
Use case: stylized-concept.
Asset type: eye-catching editorial hero illustration for a Polish developer blog, wide landscape 16:9, suitable for cropping as a blog and social cover. No article title in the artwork.
Article context: "Od napisz odpowiedź do umów wizytę. Jak testować takiego agenta?" A massage-salon CRM grows from AI-written replies into booking workflows. The solution runs ONE application implementation as TWO separate instances, with separate databases and simulated delivery in TEST.
Primary request: create a beautiful tactile miniature scene of TWO matching massage-salon reception rooms on separate solid display plinths. One is a real, warmly furnished salon reception; the other is its carefully crafted translucent prototype inside a clear acrylic sandbox enclosure. Both have the SAME room design, a reception desk, a small sculptural chat bubble and an oversized physical appointment calendar with booking tiles. Both have the same small, simple geometric receptionist figurine, subtly suggesting the same AI agent. Keep the scene legible and focused.
Place one architectural blueprint in the foreground showing this reception design once, suggesting one design used twice. The rooms and their booking tiles are entirely separate; no connections suggesting shared client data.
Style/medium: premium editorial 3D illustration with the charm of physical stop-motion miniatures, convincing wood, paper and frosted acrylic textures, refined soft shadows, slightly playful adult design, strong visual silhouette. Warm natural salon materials contrasted with the translucent test model. Three-quarter elevated studio camera, close enough to read at thumbnail size, generous clean surrounding space.
Text, verbatim: only "PROD" on a small label on the furnished model's plinth and "TEST" on the prototype plinth. No other words, no code, no article title.
Constraints: two distinct environments, the same application design. Avoid generic glowing AI brains, cyberpunk, stock corporate clip art, photoreal human faces, busy dashboards, unreadable microtext, watermarks and logos. Opaque background. Render one finished illustration, not a sheet of options.
```

## Journey prompt

```text
Use case: illustration-story.
Asset type: engaging inline editorial illustration for a Polish blog about testing an AI massage-salon receptionist, wide landscape 3:2.
Primary request: tell a left-to-right visual story in THREE spacious tactile miniature vignettes: SMS testing, a dedicated test chat, and an isolated full booking workspace. It should feel like an art-directed miniature still life, not a technical diagram.
Scene one: a large upright mobile phone, one simple sculptural message bubble, and a tiny calendar tile beside it.
Scene two: an open laptop with a few large abstract speech bubbles on its screen; appointment tiles begin to spill beyond the limited chat area, visually expressing that testing just a conversation is becoming too small for the job.
Scene three: a complete miniature massage-salon reception on its own solid plinth inside a clear acrylic sandbox enclosure, with a wooden desk, a small geometric AI receptionist figurine, a booking calendar and a few physical client tokens. The bubbles and appointment tiles are now neatly contained within this larger testing workspace.
Style/medium: premium editorial 3D illustration with the charm of handmade stop-motion miniatures, believable paper, wood and frosted acrylic, refined studio light and soft shadows, calm clean backdrop, warm salon materials. Three-quarter elevated camera, strong silhouettes, playful but sophisticated adult design. Vignettes grow modestly in richness from left to right, leaving enough separation for immediate readability. Keep all elements large and graphic enough to survive blog display.
Text, verbatim: three small physical plinth labels only, "SMS", "CHAT", "TEST", under the corresponding vignettes. No additional text, no arrows, no code, no article headline.
Constraints: no grids or technical schematics, no generic AI brains, no neon cyberpunk, no stock corporate clip art, no real brands or phone manufacturer logos, no watermark. Opaque background. Render one finished illustration.
```
