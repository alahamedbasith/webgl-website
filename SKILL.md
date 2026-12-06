---
name: "webgl-website"
description: "Build premium immersive WebGL/3D websites where a real 3D object (building, car, food, product, property) moves, assembles or explodes as you scroll, for any industry or person. Use for WebGL, 3D, immersive, scroll-3D, Awwwards-style or 'not a basic website' requests."
---

# WebGL Website — 3D scroll storytelling

The goal is a site that feels like a product film you control with the scroll wheel. A **real 3D object is the star**: a building that builds itself floor by floor, a car that turns while the camera glides to its wheels and headlights, a burger that splits into its layers. Text appears beside it, scene by scene.

**Quality bar: "simple" is a failure.** Particles, a gradient background or text effects on their own are not enough. If the subject is a physical thing (building, vehicle, food, product, property, device, furniture, jewellery), the hero MUST be a lit, shaded 3D model, or a photoreal real capture (see the realism bar), that changes as you scroll. Use particles, shaders or image effects only for abstract brands (agencies, AI/tech, personal brands with no product), or as supporting layers.

## The wow bar (read this first)

"Good" is not the target. The target is a site someone would screen-record and share. Before handing over, the site must have ALL of these:

- **A detailed star object.** A real, textured model, or a code-built one with rounded edges, small parts and real materials. Nobody should see plain boxes.
- **A cinematic look.** Reflections on the floor, soft shadows, glowing lights, light beams or haze, depth of field on close-ups, a little film grain.
- **7–10 scenes with at least 3 "wow" moments**: a transformation (assemble, explode, cutaway, x-ray), a ride or fly-through from inside, and a dramatic lighting change.
- **At least 2 things the visitor can play with**: drag to rotate, click a part, press a button on the object, change a colour or finish, switch day/night.
- **Designed motion everywhere**: an intro animation after the loader, headings that reveal behind masks, numbers that count, buttons and cards that react to the mouse.
- **3D beyond the hero**: the sections after the story also use WebGL, so the page never drops back to a plain website.

If any item is missing, the site is not finished.

## The realism bar (photoreal, not "3D")

The star must look like a **photograph** of the real thing, not a 3D render. The test: put a screenshot next to a real photo of the subject. If a stranger would say "that's a 3D model", it fails.

What can and cannot reach photoreal:
- **Hard, man-made things** (buildings, lifts, machines, devices, furniture, bottles, packaging): a well-built code model with real PBR textures, an HDRI, contact shadows and post-processing CAN look real.
- **Organic and soft things** (food, plants, people, animals, fabric, liquids, steam, fire): primitives built in code (spheres, cylinders, instanced grains) will NEVER look real, however many details are added. Never build these from shapes. Use one of the real-capture routes below.

**Real-capture routes, best first:**
1. **Photo/video-based (most realistic):** AI video made from the brand's own real photo (Google Flow / Veo, Kling, Runway image-to-video), scrubbed by scroll as an image sequence. Use one clip per scene, chained so that each clip's last frame is the next clip's first frame, so the whole story feels like one continuous shot. Generate stills for variants (each sauce, colour or finish) and crossfade between them for interactions.
2. **Scanned or AI-generated 3D with photo textures:** photogrammetry or Gaussian-splat captures (Polycam, Luma, KIRI Engine, Sketchfab models tagged "scan"/"photogrammetry"), or image-to-3D from the real product photo (Hunyuan3D, Tripo, Meshy, Rodin) with PBR textures. Render splats with a splat viewer (e.g. `@mkkellogg/gaussian-splats-3d` or Spark). Use this route when the visitor must be able to rotate the object freely.
3. **Hybrid (usually the best site):** the photoreal star (route 1 or 2) sits in a WebGL world for everything that is hard-surfaced or graphic: the room, the map, labels, particles, light beams, transitions. Blend them with matched colour grading, the same background colour, real depth of field and shared grain.

**Photoreal shading checklist (for anything rendered):**
- Use real photo-based textures (colour + normal + roughness), never flat colours or canvas-drawn noise for the hero.
- Organic surfaces need subsurface or translucency (`transmission` + `thickness`, `sheen` for soft skins), tiny specular highlights for moisture or oil, and micro-detail in the normal map.
- Use realistic scale and camera: a 50–100 mm equivalent lens for products and food (FOV 18–28), shallow depth of field on close-ups, and no wide-angle distortion.
- Lighting is a real photo studio set: a big soft key light, a rim light that separates the subject, bounce fill, an HDRI for reflections, soft contact shadows and ambient occlusion where things touch.
- The colour grade matches a photograph: filmic tone mapping, slightly lifted blacks, controlled highlights, and no oversaturated or plastic-looking colours.
- Steam, smoke and liquids are filmed or simulated (video frames, flipbook sprites or volumetric shaders), never soft blobs.

**Get the real assets before building.** Ask once for the brand's photos, videos or 3D files. If there are none, take the real product photo from their website or social media and generate the photoreal assets from it with the routes above, in the user's preferred browser and accounts. Tell the user up front when a route uses their paid credits.

## Choose the technique first

Three questions name the lead technique; a fourth decides whether to combine:
1. **Does the client sell a physical product?** No → particles and shaders (AI, tech, consultancies, agencies, founders).
2. **Is it hard or soft?** Hard: metal, glass, buildings, devices, machines. Soft: food, people, fabric, liquids, plants.
3. **Must visitors play with it?** Hard and yes → live 3D model; hard and no → live 3D model or a pre-rendered 3D film. Soft and they must turn it → 3D scan or AI 3D from photos; soft and no → scroll-controlled video.
4. **Does the client need a realistic look AND something to play with?** Yes → combine them, whatever the budget: video carries the realism, 3D carries the interaction.

Ways to combine, easiest first:
- **Video first, 3D after:** a video hero at the top, interactive 3D in the sections below.
- **3D in front of video:** a live model (car, bottle, shoe) over a background video (road, pour, track), colours matched.
- **Video on a 3D object:** a video playing on a 3D phone or laptop screen, a stadium board or an LED wall.
- **Handover:** the video's last frame matches the model's pose exactly, so the film turns into the interactive model with no visible cut. Most impressive, most work.

| Client type | Lead technique | Supporting layer |
|---|---|---|
| Restaurants, food | Scroll-controlled video | 3D branch map, a dish to spin |
| Drinks, perfume, cosmetics | Scroll-controlled video | Pre-rendered or live 3D bottle |
| Fashion | Scroll video or background loop | Image effects on the product grid |
| Sports brands, clubs, athletes | Scroll-controlled video | 3D shoe or jersey, 3D stadium; particles for services |
| Cars | Live 3D model (configurator) | Driving or reveal video |
| Real estate, interiors | 3D scan or live 3D model | Drone video of the area |
| Construction, engineering | Live 3D model (builds floor by floor) | Real site and drone footage |
| Lifts, machinery | Live 3D model (ride, x-ray) | Cutaway views |
| Electronics | Live 3D model (exploded view) | Video of people using it |
| Furniture, jewellery, watches | Live 3D model or pre-rendered film | Material picker, light sweeps |
| Hotels, travel, events | Background video loop | 3D scan of rooms or venue, 3D map |
| AI, tech, consultancies, founders | Particles and shaders | 3D typography, background loop |
| Photographers, portfolios | WebGL image effects | Shader background |

One technique is enough when the budget is small (a background video loop or a shader hero alone) or the brand is abstract (particles and shaders work better than adding video).

## 1. Brief (ask only what is missing, in one message)

- **Who it's for and the industry** (construction, cars, restaurant/food, real estate, product, fashion, tech, personal).
- **The star object**: what should be in 3D (their building, a car, a signature dish, the product). Default: Claude proposes one that fits the industry.
- **Assets they have**: 3D models (.glb/.gltf/.fbx/.obj), product photos, videos, logo, brand colours and fonts.
- **Reference**: a link, screenshot or reel they like. If they give one, study it first and name the techniques it uses.
- **Mood**: dark luxury, clean bright studio, bold playful, futuristic, warm/organic. Default: dark studio with one accent colour.
- **Pages/sections**: default is one page: the 3D story, then features/work, a showcase, a CTA and a footer.
- **Contact details** for the footer (placeholders if none).
- **Goal**: what a visitor should do after the site (call, book, order, visit a branch, request a quote). This decides the CTA.
- **Languages**: English only, or English and Arabic (right-to-left text side by side).
- **Client work only:** written permission to use the brand's name, logo and photos and to generate AI video or 3D from them; who hosts the site and owns the domain; who changes text and prices later.
- **Where to save**: a folder on their computer if they named one.

If the person says "random" or "just make one", don't ask. Pick everything and say what you picked in one line.

## 2. Write the scroll storyboard first (show it as a short table)

**Research first (a few minutes).** Use the brand's real name, services, numbers, colours and contact details when the user gives them or their current site is readable; otherwise use clearly marked placeholders. Then look at 2–3 award-level sites for this industry (search Awwwards, FWA or Codrops for the industry + "WebGL") and write down 3 ideas worth borrowing: a transition, a camera move, an interaction.

Plan 7–10 scenes. Every scene visibly changes the 3D object or the camera; no scene is just text over a still model. The storyboard must include: an opening hero shot, at least one transformation (assemble, explode, cutaway or x-ray), one view from inside or a fly-through, one macro close-up with shallow focus, one lighting or environment change (day→night, studio→site), 2 interactive moments, and a closing wide shot with the CTA. No two scenes in a row use the same kind of camera move.

| # | Scroll | Camera | Object | Text on screen |
|---|---|---|---|---|
| 1 | 0–15% | wide, slight low angle | hero pose, slow idle turn | Brand + headline |
| 2 | 15–35% | moves to the side | starts assembling / opening | Story line 1 |
| … | … | … | … | … |
| last | 85–100% | pulls back wide | final pose, settles | CTA |

Pick the matching industry recipe (section 4) and adapt it. Then choose at most 2 supporting effects (section 5).

## 3. Get the 3D model (and other assets)

**Model, in this order:**
1. **The user's own model.**
2. **A free model from the internet.** Search these, safest licence first:
   - **No credit needed (CC0, like Pixabay):** Poly Haven (realistic models, PBR textures and HDRIs; no sign-in), ambientCG (CC0 materials and some models), Kenney, Quaternius and KayKit (consistent low-poly packs), Smithsonian Open Access and NASA 3D Resources (scanned real objects).
   - **Credit the creator (mostly CC-BY):** Sketchfab (the largest library: turn on "Downloadable" and filter the licence; its downloads are moving to Epic's Fab, so search there too) and Poly Pizza (low-poly GLB/glTF, no account needed). Also the three.js example models; check each one's licence.
   - **Licence rules:** open the model page and read its licence before using it. Prefer CC0. CC-BY means credit the author with a link in the footer and the README. Never use NC (non-commercial), editorial-only or unclear licences in client work.
   - **Pick for the site's look:** GLB/glTF first; Poly Haven, Smithsonian and Sketchfab scans for realistic sites; low-poly packs only for playful brands.
   - **Know the limit:** free sites will not have the client's exact product (their car, dish or building). Use the client's own files, AI image-to-3D from their photos, or a model fixed or built in Blender.
   - If a download needs a sign-in, open the site in the user's preferred browser; never enter passwords yourself.
3. **AI image-to-3D** from a product photo: Meshy, Tripo, Rodin, Hunyuan3D. Give the user exact steps; they download the .glb.
4. **A model built in code** from Three.js shapes. This works for buildings (boxes, floor slabs, glass panels, columns), machines and simple hard-surface products, and for packaging such as a cup or box. It is NOT good enough for food, plants, people, animals, cars or anything organic: those need a real-capture route from the realism bar.

The best result is usually a real model for the star with a code-built environment around it.

**Detail checklist for anything built in code** (plain boxes fail the wow bar):
- Rounded or bevelled edges everywhere (`RoundedBoxGeometry`, `ExtrudeGeometry` with bevel, lathe profiles); no sharp default boxes or cylinders.
- Three levels of detail: big forms, medium parts (frames, panels, handles, rails, vents), and small details (bolts, seams, buttons, signage, cables, lights). Use `InstancedMesh` for repeated small parts.
- Real PBR textures (colour, normal, roughness) from Poly Haven or ambientCG (CC0) for metal, concrete, stone, wood and fabric; canvas-drawn textures only for displays, signs and decals.
- The brand's logo or name on the object as a decal, an engraving or a lit sign.
- A surrounding environment, not a void: floor, walls or site, props, and things that show scale (a door, a railing, a plant, a car).

**Check the model before building:**
```bash
npx @gltf-transform/cli inspect model.glb
```
- Look at the mesh/node names. Assembling or exploding needs **separate parts** (floors, wheels, doors, layers). If it is one merged mesh, split it by material, pick another model, or build that part in code.
- Optimise: `npx @gltf-transform/cli optimize in.glb model.glb --compress draco --texture-compress webp --texture-size 2048`. Target under about 8 MB for the hero.
- Credit CC-BY authors in the footer and README.
- **Fix it in Blender when the model needs work** (free; run it headless with a Python script, `blender -b -P fix.py`, or the `bpy` package): split a merged mesh into moving parts, clean and decimate AI-made or scanned meshes, set scale and origin, convert CAD, FBX or OBJ files to GLB, bake lighting and ambient occlusion into textures, and export animations. Not needed for particles and shaders, code-built models, video-based sites, or a clean GLB that already has separate parts.

**Lighting:** a free HDRI from Poly Haven (1k/2k .hdr), or `RoomEnvironment` (via PMREM) when downloads are blocked or the site must open from file://.

**Video (only for the image-sequence technique):** if there is none, give ready-to-paste prompts for an AI video tool (Google Flow / Veo, Kling, Runway): "Slow cinematic [orbit/push-in] around [subject], [steam/pour/light sweep], plain [colour] background, one continuous shot, no text, 6 seconds." Rules: no cuts, slow motion, a background that matches the site, subject centred. Generate at the highest resolution the tool and the user's credits allow (720p looks soft on a big screen; say so), and tell the user the credit cost first.

Extract every frame through ONE pipeline. Mixing two decode paths (for example ffmpeg straight to WebP for some frames and another decoder for others) shifts brightness by about 1% and the film flickers.
```bash
ffmpeg -i clip.mp4 png/%03d.png     # lossless PNGs first; make every WebP from these
```
- **Real frames:** a light sharpen (unsharp amount about 0.45), then WebP quality 88 at 1280 px wide for desktop and quality 82 at 960 px wide for phones. Quality around 66 visibly loses texture.
- **In-between frames (required for a smooth stop):** for each pair of frames A and B, compute dense optical flow both ways (OpenCV `DISOpticalFlow`, medium preset) and smooth it (Gaussian, sigma about 2.5). For t = 1/4, 1/2, 3/4: `Ft0 = -(1-t)*t*F01 + t*t*F10`, `Ft1 = (1-t)*(1-t)*F01 - t*(1-t)*F10`; remap A with `Ft0` and B with `Ft1`; blend `(1-t)*A + t*B`; same sharpen; WebP quality 80. Name them `001-1.webp`, `001-2.webp`, `001-3.webp`. Phones get only the 1/2 frame.
- **Check the in-betweens:** rebuild a frame the video already has from its two neighbours and compare it with the real one (it should beat a plain fade by 5–10 dB PSNR), and check that mean brightness and sharpness match the real frames.
- **Size:** about 96 real frames per 4-second clip. Four clips with in-betweens come to roughly 130 MB for desktop plus 45 MB for phones. That is fine from a folder; for hosting, tell the user and use fewer clips or only the 1/2 frames.

**Images/fonts:** user assets first; otherwise free-licence photos (Unsplash, Pexels) and Google Fonts (or @fontsource packages bundled locally).

If a download is blocked in the workspace, ask the user to attach the file instead of retrying.

## 4. Industry recipes (the scroll story for each)

**Construction / architecture**
- Scene 1: the site at dusk, empty ground with a blueprint grid glowing on it.
- Scene 2: the foundation rises, then floors stack one by one (each drops in from above with a small settle), with a crane arm turning.
- Scene 3: a **wireframe → solid** transition (blueprint lines fade into glass and concrete materials).
- Scene 4: a **cutaway**: a clipping plane slices the building to show floors and interior.
- Scene 5: the camera orbits the finished tower, windows light up one by one, stats count up (projects, years, sq ft).
- Extras: a day→night lighting change, scaffolding that disappears, a site-plan view from above.

**Cars / automotive**
- Scene 1: the car in a dark studio, a light strip sweeping across the paint, on a glossy reflective floor.
- Scene 2: a slow turntable spin; the camera drops low to the front, the headlights switch on (emissive + bloom).
- Scene 3: close-ups on the wheel/brake and the side profile, with HTML hotspot labels pinned to 3D points.
- Scene 4: the doors open (rotate the door nodes) and the camera moves into the interior.
- Scene 5: a configurator: paint swatches (change the body material colour), drag to rotate (limited OrbitControls), CTA.
- Materials: `MeshPhysicalMaterial` with clearcoat for paint, tinted transmission for glass, metalness for rims.

**Food / restaurant** (the food itself always comes from a real-capture route: AI video or stills from the real dish photo, or a scanned or AI-generated photo-textured model, never from primitives)
- Scene 1: the signature dish (burger, pizza, cake, biryani pot, drink) turning slowly under warm light, with real filmed steam.
- Scene 2: an **exploded view**: layers float apart vertically (bun, sauce, cheese, patty, lettuce), each with a label and a thin line.
- Scene 3: the camera circles while ingredients fall or sprinkle on (instanced meshes: sesame seeds, herbs, spices).
- Scene 4: the layers snap back together with a satisfying settle, plus a price/menu card.
- Scene 5: a menu grid with small rotating 3D thumbnails, and a CTA to order or book.
- Look: warm key light, soft shadow under the plate, background softly blurred, rich saturated colours.

**Real estate / interiors**: aerial view of the property → a camera path (`CatmullRomCurve3`) to the entrance → through the rooms → the balcony view. The roof lifts off to show the floor plan from above.

**Lifts / machinery / industrial equipment**: lobby doors under a light sweep → the visitor presses the call button (click) and the doors open → **a ride inside the cabin** (first-person view, floors passing behind glass, display counting) → the building turns to x-ray or cutaway, showing shaft, ropes and counterweight → machine-room exploded view with clickable part labels → a cabin finish configurator (steel, gold, black, glass) → the city at night from the top floor → CTA.

**Products / tech / devices**: hero turn → exploded view of the components with labels → feature close-ups → colour variants → CTA.

**Perfume / jewellery / glass**: refraction with `MeshPhysicalMaterial` (transmission, thickness, IOR), light sweeps, slow macro camera moves. A scroll image-sequence (technique A) also suits liquids and steam.

**Personal / agency (no physical product)**: a 3D object that stands for the person's work (a sculpture, their logo in metal or glass, a scene of their tools), or particles/shaders as the main effect, still with real lighting and depth.

## 5. Supporting techniques (mix in at most 2, or use as the main effect only for abstract brands)

| Technique | Best for | Recipe |
|---|---|---|
| **A. Scroll image-sequence** | Photoreal liquid, steam, fabric, food | Frames as `Image` objects drawn on a 2D canvas with cover scaling; scroll progress maps to the frame index; text pinned to scroll ranges. Follow "Photoreal scroll film" in section 6 |
| **C. Shader background** | Agencies, tech, SaaS | Full-screen plane + `ShaderMaterial`; uniforms `uTime`, `uMouse`, `uScroll`, `uResolution`, brand colours; simplex noise / FBM |
| **D. Particles** | Logos/text from particles, AI/data themes, dust/sparks around a model | `Points` + custom shader; targets sampled from text (canvas), geometry or SVG; morph on scroll; mouse repulsion |
| **E. WebGL image effects** | Portfolios, fashion, galleries | Plane meshes synced to HTML `<img>` positions; ripple, RGB shift or curve driven by scroll speed and hover |
| **F. 3D typography** | Bold statements, events | TextGeometry or troika-three-text with real materials, animated per letter |
| **G. Camera-path journey** | Walkthroughs, storytelling | `CatmullRomCurve3` camera path; scroll moves along it; a `lookAt` target per section |
| **H. Background video loop** | Hotels, travel, sports, events; a quick premium hero for almost any brand | A muted `<video autoplay loop playsinline>` behind the hero text, compressed MP4/WebM of a few MB, a poster image, paused when off-screen |
| **I. Video on a 3D object** | Device screens, stadium boards, LED walls in a 3D scene | `THREE.VideoTexture` from a muted `<video>`. Serve over http: like images, a video opened from file:// cannot be used as a WebGL texture |
| **J. Pre-rendered 3D film** | Luxury, perfume, jewellery, car reveals | Render the animation in Blender (Cycles) and play it as a scroll image-sequence (technique A) or a video. Perfect look, not interactive |

Small extras: custom cursor, magnetic buttons, word-by-word heading reveals, a page-load intro, a grain overlay, subtle bloom.

## 6. Build

**Stack:** Three.js + GSAP ScrollTrigger + Lenis, written in `src/main.js` and **bundled with esbuild into one classic script** (`js/app.js`, IIFE format), with named imports from `three` and the fonts bundled locally. The site then opens by double-clicking `index.html` and deploys anywhere. Include a `package.json` with a `build` script. Use Vite + React Three Fiber only when the user asks for React/Next.js or the site has many pages.

**Double-click support (file://):** `fetch` of .glb/.hdr files is blocked from file://. So either:
- embed the model in the bundle (`--loader:.glb=binary`, then `GLTFLoader.parse(bytes.buffer, '', onLoad)`) when it is under about 10 MB, or
- add a `start.bat` (`npx serve .` or `python -m http.server`) and tell the user to open the site with it.
Use `RoomEnvironment` instead of an .hdr file when the site must open from file://.

**Scroll engine:**
- A tall `.story` section (about 100vh per scene) with a **sticky full-screen canvas** inside it; HTML scene text sits on top as real HTML (good for SEO and accessibility). Never render body text inside WebGL.
- Lenis smooth scroll, connected to GSAP's ticker so ScrollTrigger stays in sync.
- One **master GSAP timeline** with a label per scene, `scrub: 1`, driven by ScrollTrigger over `.story`. It tweens:
  - `camera.position` AND a separate `target` Vector3 (call `camera.lookAt(target)` every frame); never tween the camera rotation directly;
  - object/part transforms (floors, layers, doors, wheels);
  - material values (opacity, emissive, colour, clipping-plane constant, wireframe blend);
  - light intensity and colour.
- Scene text: each block fades and rises in during its scene and fades out after.
- One render loop (`renderer.setAnimationLoop`). Mouse parallax and idle motion (a gentle turn or float) are lerped on top of the timeline values, so the scene never freezes when scrolling stops.
- Hotspots: project 3D points to the screen each frame (`vector.project(camera)`) and position HTML labels there.
- A progress indicator (scene dots or a thin bar) and a loader with real progress (`LoadingManager`).

**Photoreal scroll film (image-sequence player):** use this when the star comes from video frames (realism route 1). Each rule below fixes a real complaint from a user.
- **2D canvas, not WebGL, for the frames.** Images opened from file:// cannot be used as WebGL textures. Cap the canvas size, because the frames are only about 1280 px wide: `dpr = min(devicePixelRatio, 1.5, max(1, 2400 / width))`.
- **Decode ahead.** Drawing an `<img>` that is not decoded yet blocks the page, which feels like the scroll getting stuck. Keep a rolling window of 40–70 frames decoded with `img.decode()` in the scroll direction, and draw the nearest frame that is already decoded. When the scroll is fast, decode real frames only. Do not use `createImageBitmap` for this; in testing it ran on the main thread.
- **One layer of smoothing.** Lenis `lerp` about 0.14, and the film follows the scroll position exactly. No second lerp on the playhead and no eased frame index inside a scene; two layers feel like lag after the wheel stops.
- **Never cross-fade two real frames.** They can be 10–20 px apart, so a fade shows a double image, and at the end of the glide it looks like the film stops twice. Step through the real in-between frames from section 3 instead. A short mix between neighbouring sub-frames is fine.
- **Rest on a real frame.** Change the wheel's destination before the glide starts: use the Lenis `virtualScroll` option and adjust `data.deltaY` so that `targetScroll + deltaY` lands on a whole frame (if it becomes 0, call `preventDefault()` and return false). Never correct the position after the stop (a late nudge feels like a stick) and never fade to a frame at rest (it feels like a shake). For small deltas (touchpads, free-spinning wheels) follow the raw delta, then retarget in the scroll direction about 70 ms after the last event, while the glide is still moving.
- **The picture moves only when the user scrolls.** No intro zoom, no idle "breathing" zoom and no mouse parallax on the film; on upscaled video they look like shimmer or shake. Put idle life in separate layers (dust, text, WebGL extras).
- **No dead zones.** The first wheel notch must already move the film.
- **Cheap effects on top.** No `mix-blend-mode` or `backdrop-filter` over the full-screen canvas. Animate grain with `transform` only, opacity about 0.03. Cache label sizes instead of reading `offsetWidth` every frame. Compile WebGL scenes that appear later up front (`renderer.compile`) so they do not hitch on first view.
- **Variants (sauce, colour, finish):** generate stills with the hero still as the reference so the framing matches, cross-fade between them, and make the rest position land outside the cross-fade.
- **Loading order:** the first clip's real frames behind the loader, then the other clips' real frames, then the in-between frames.

**Interactive moments (at least 2):**
- Drag to rotate the object in a paused scene (OrbitControls with limited angles and no zoom, eased back to the scroll pose on release).
- Clickable 3D parts and hotspots (raycasting) that open a small info card or trigger an animation (open a door, press a button, start a machine).
- A configurator: swatches that change colour, material or finish with a smooth transition.
- Toggles: day/night, x-ray/solid, exploded/assembled.
- Always show a small hint ("Drag to rotate", "Tap a part") and make every interaction work by touch.

**Motion design for the HTML layer:**
- After the loader, an intro sequence: the scene fades up from black, the camera settles, and the headline reveals line by line behind a mask.
- Headings split into lines or letters with staggered reveals; numbers count up; labels slide in with thin animated lines.
- Scene changes get a designed transition (a light flash, a wipe, a blur pulse or a quick fade through black), not just a camera move.
- A custom cursor that changes over interactive 3D parts, magnetic buttons, and cards that tilt in 3D with the mouse.
- Optional sound: a mute/unmute button with soft ambience and small clicks (off by default).

**3D beyond the story:** the sections after the story keep using WebGL: small live 3D models or materials on service cards, image ripple or distortion on hover, a slow 3D scene behind the contact section or footer. Reuse one renderer where possible (one canvas, a scissor/viewport per element) to stay fast.

**Realism and cinematic kit (always):**
- `renderer.toneMapping = ACESFilmicToneMapping`, `outputColorSpace = SRGBColorSpace`, an environment map (HDRI or `RoomEnvironment` via PMREM), pixel ratio `min(devicePixelRatio, 2)`.
- A 3-light setup: a warm key light, a cool rim light and a soft fill. Use shadows from the key light (PCFSoft) on desktop, or a baked soft **contact shadow** under the object.
- Background colour = fog colour = page colour, so the scene has no visible edge.
- **Reflections and grounding:** a reflective floor (`Reflector`, or a glossy floor with a blurred reflection) under the star object, contact shadows, and ambient occlusion (`GTAOPass`) on desktop.
- **Atmosphere:** visible light beams (soft additive cones from spotlights), floating dust particles in the light, layered fog, emissive strips and practical lights in the scene, and a slow light sweep across the hero object.
- **Cinematic camera:** moves follow smooth curves (`CatmullRomCurve3`), the field of view changes between wide and close shots, close-ups use depth of field (`BokehPass`) with a focus pull, and a tiny handheld drift keeps shots alive.
- **Post-processing stack on desktop:** bloom for lights and emissives, depth of field on close-ups, a vignette, light film grain, very slight chromatic aberration, and anti-aliasing (SMAA). Tune it so it looks like a film, not a filter.
- Physical materials with roughness and metalness chosen on purpose. Never leave default grey materials.

**Design rules:** a display font (Syne, Clash Display, Space Grotesk, or a serif like Cormorant/Playfair) + a clean body font, one accent colour, huge headlines, small uppercase letter-spaced labels, generous spacing. Motion is slow and weighted (`power3`/`expo`), no bouncing. Write short, specific copy for the brand; never use lorem ipsum.

## 7. Performance and fallbacks (required)

- Check for WebGL; if it's missing, show a poster image (a render of the hero) with the same text layout.
- `prefers-reduced-motion`: no scrubbed camera moves; show each scene as a still with its text.
- Mobile: pixel ratio max 1.5, no post-processing, no real-time shadows (baked only), simpler materials, fewer particles, a smaller frame set, and the camera framed for a tall screen (pull back, centre the object, text below it).
- Pause rendering when the tab is hidden; dispose of geometries, materials and textures that are no longer used; lazy-load anything below the story.
- Targets: about 60 fps on desktop, smooth on a mid-range phone, something visible within about 2 s (loader or poster).
- Image-sequence sites: smaller frames for phones (960 px wide, half-way in-betweens only), and nearest-frame drawing with no mixing for touch scrolling.

## 8. Check it (screenshot every scene)

- Run it in a headless browser with WebGL (Chrome with SwiftShader: `--use-angle=swiftshader --enable-unsafe-swiftshader`) at 1440×900 and 390×844, served over http and also opened as file://.
- Scroll to each storyboard scene and screenshot it. Compare with the storyboard: did the object visibly change? Is it well framed, well lit, not too small, not clipped? Does text overlap the object badly? Is there any horizontal overflow on mobile?
- Read the console for errors, failed loads and WebGL warnings.
- **Scroll-feel check (image-sequence sites):** send real wheel events (Playwright `mouse.wheel`), record `scrollY` on every frame, and confirm three things: the page never moves backward, nothing moves again after the stop, and the rest position is a whole real frame (within 0.05 of a frame). Test one notch, several notches, both directions, from the very top, and touchpad-size deltas. Frame rates in SwiftShader are not real, so also ask the user how it feels on their machine and fix one complaint at a time.
- **Score every scene** from 1 to 5 on: realism, model detail, lighting and atmosphere, motion, composition, and text design. Any score under 4 is reworked. Then check the wow bar and the realism bar item by item.
- **Realism check:** place a hero screenshot next to a real photo of the subject (the brand's own photo, or a reference photo). If the screenshot looks like a render rather than a photo, it fails; go back to the realism bar and switch route.
- **Do at least two polish passes** (build → screenshot → fix → screenshot). Compare the result side by side with the reference sites from the research step and close the biggest gap in each pass.
- **Check on the real screen** when the user's computer is connected: open it in their browser, take a screenshot there, and fix anything that looks different from the headless test (colour, light patches, speed).
- Do not hand over a site you would describe as "good". Hand over when it would hold up next to the references.

## 9. Deliver

- Save the project to the folder the user asked for (on their computer if connected), and open it for them if asked.
- Include a README: how to open it, where to change text, colours, the model and the scenes (timeline labels), asset credits, and how to rebuild (`npm install && npm run build`). For image-sequence sites, also say how the frames were made and how big the folder is.
- Send screenshots of the key scenes in the chat.
- How to put it online free: drag the folder onto Netlify Drop (app.netlify.com/drop), or push it to GitHub and import it into Vercel; then connect the domain.
- **Client work, before quoting or launching:** check the AI tools' terms for commercial use (Google Flow's help page gives no direct yes or no and points to its Terms of Service; this is not legal advice); have the brand's written permission; plan AI credits per project (the restaurant demo used 48 of Flow's 50 free daily credits for four 4-second clips); use 1080p clips, since 720p looks soft on large screens and Flow's 1080p download may need a paid plan; and make a lighter hosted version, since a folder demo with in-between frames can be about 165 MB. Get the storyboard approved before generating any AI video.
- Offer one next step that fits: swap in their real model, add a configurator, add another scene, or a contact form.