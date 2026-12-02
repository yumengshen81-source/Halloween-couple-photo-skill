---
name: halloween-couple-photo
description: Create 3:4 Halloween couple images from a selfie and four choices, using embedded per-image layer analysis to reproduce character design, interaction, photographic treatments, vintage print covers or retro game visuals while separating identity references from style references.
---

# Halloween Couple Images

This is one complete, self-contained skill. It embeds the question mappings, all 66 reference occurrences, 64 distinct visual analyses, transfer decisions and fixed prompt fragments. No separate skill, image directory or JSON file is required at runtime. Duplicate occurrences retain their IDs without additional selection weight.

## 1. User-facing interaction

Use English for questions, options, clarification and delivery copy. Present only the question and clean option labels in the embedded `questions` data. **Never append parentheses containing mapped characters, settings, styles, reference IDs or implementation details.** Those details are internal execution data and remain available to the agent. Do not display the JSON or prompts unless the user asks.

Use the current portrait, chosen AI boyfriend or girlfriend, and answers already supplied. Request a portrait if missing. Ask which partner output they want only if unspecified; do not infer it from appearance. Do not re-ask known information or request the established 3:4 ratio. Once inputs are ready and generation is requested, generate the image.

The four user-facing questions are:

1. What kind of person are you most attracted to?
2. What does your perfect evening look like?
3. What kind of chemistry makes your heart race?
4. Which kind of picture feels most like you?

Read their options from `questions[].options[].label`. Do not expose `mapping_label` or explain the visual mapping during the quiz.

### Popup selection

Use an available interactive choice dialog for the quiz. In Codex, prefer `request_user_input_async` when available: create one question entry for each unanswered quiz question, set its title to `questions[].question`, and populate its options with `questions[].options[].label`. Present the four unanswered questions together in one dialog when supported. Do not duplicate the option list in chat, add parenthetical explanations, include internal mappings, or preselect answers on the user's behalf. A displayed default is not a submitted choice; wait for the user's response before compiling dependent prompts.

Map the submitted option label back to its internal option ID. Preserve answers already supplied and show only missing questions. If the AI partner preference is also missing, include a clean English choice titled `Which AI partner would you like?` with `AI boyfriend` and `AI girlfriend` as options, or ask it separately if the dialog has a question limit. Never infer the preference from the user's appearance.

Use another available interactive choice tool if the preferred tool is unavailable, respecting its mode and question-count limits. If the host offers no choice dialog, fall back to a concise numbered English quiz. Do not claim that a popup opened when no tool created one. Keep all reference JSON, mappings and execution notes internal.


## 2. Reference selection

Map answers to internal option IDs. For Q1, use only the chosen `references_by_partner_output.boyfriend` or `.girlfriend` branch. For Q2-Q4, use `reference_ids`. Never use the pooled Q1 list to select across partner branches.

Choose one specific reference version per question. Follow a user-specified version first; otherwise choose uniformly from the listed records whose `duplicate_of` is null. Do not blend multiple characters, color treatments or lenses into one generic style. Preserve the selected answer IDs and reference IDs during revisions; change versions when the user requests another draw.

This version balances unique images within the chosen branch, not character families: a character with several distinct images has more entries than a character with one. Do not claim equal character-family probabilities. Exact duplicates never increase probability.

Eight options have no actual reference image. Use `label_only_fallback` for these and keep its label-derived provenance distinct from observed evidence. When a user provides a new reference, analyze its visible layers and replace only the corresponding component for that run.

## 3. Full observation versus generation transfer

Read the entire selected `raw_layer_json`, then `generation_transfer`. Excluded source layers still remain in the observation record. Generation transfer depends on the reference's role.

| Input role | Transfer | Exclude from that input |
|---|---|---|
| User portrait | Recognizable facial proportions, original skin-tone basis and hair | Original scene, pose, light/shadow, optics, filters and beauty retouching |
| Q1 character design | Face/mask shape, hair, makeup marks, costume silhouette/intrinsic colors, materials, core accessories and costume text | Original scene, pose, photographic/cartoon medium, light, global grading, paper texture, subtitles and credits |
| Q2 environment | Foreground/middle/background, scene objects/materials, spatial depth and weather | Global monochrome, grading or grain that would override Q4 |
| Q3 interaction | Relative position, gaze, hand/foot contact, physical support and emotion | Source faces, body builds, outfits, scene/light, red moon/spotlight, frame and text |
| Q4 visual style | Medium, optics, lighting relationships, regional colors, contrast, filters, texture, necessary creative text/graphics and layout | Example identities, cast size, specific location, signatures, platform UI and unrelated stickers |

**Q4 controls the entire image medium.** A selected low-resolution game reference means both people and the environment use that game medium. A vintage cover requires coherent printed-image treatment and its cover design. A cartoon character reference does not automatically make the result cartoon. Do not force all results into photography or ban all text.

For example: retain X119's neck/chest staples but discard its lavender studio backdrop; retain X151's patent shine rather than replacing it with matte cloth; retain X165's Good Guys costume embroidery; archive but do not transfer X99's red subtitles. Retain X196's WITCHY title, issue block and barcode layout, while discarding its sound UI and credit sticker.

## 4. Per-image layer analysis

The embedded records preserve these visible layers:

1. Subject: face/mask or environmental objects, shapes, makeup marks and local details.
2. Hair: part, length, curl, volume, dye placement, hat or veil.
3. Clothing/materials: distinct inner/outer garments, collar/sleeve/waist, stripe direction, intrinsic colors, accessories, transparency, sheen, fibers and wear.
4. Space/composition: foreground/middle/background, position/crop, viewpoint, depth, occlusion, mirrors and glass.
5. Rendering: observed illumination direction/softness, light/dark regions, environmental versus subject color, contrast, medium, filter, grain, pixels and paper texture.
6. Typography/graphics: readable copy, placement, letterform/weight, outline/shadow, frame, stickers and UI; distinguish meaningful design from incidental overlays.
7. Palette: approximate quantized RGB swatches and area fractions, including background. Never transfer these directly as Q1 skin/costume colors.
8. Geometry/evidence limits: source dimensions and reflow; unreadable microcopy, exact font identity, camera metadata and hidden layers remain unknown.

These are visible-layer analyses, not recovered source-project layers, exact LUTs or camera settings. Palette values are approximate measurements; lighting plans and normalized layout coordinates are generation recommendations. Do not fill unknown fields with invented precision.

A new style reference needs image-specific observations in these layers, not broad terms such as vintage, atmospheric or high quality. An uploaded person image defaults to identity/design use; it replaces Q4 only when the user explicitly requests its style.

## 5. Reconstruction and color control

1. Establish Q4 medium/layout first and reserve space for title, frame and subjects.
2. Build Q2 foreground/middle/background and place the pair according to Q3, resolving occlusion, support and contact.
3. Reconstruct user identity and the specific Q1 design in that medium under the new illumination.
4. Follow the selected Q4 `style_reproduction_recipe.layer_order`. Compile only that one style version; do not include conditional instructions for other variants in the same prompt.
5. Control background color, intrinsic costume/makeup color, skin-tone basis, illumination color, shadow color, text accent and paper color separately. Preserve relative color areas and values; green-yellow treatment must not flatten every face into uniform green, and vintage must not automatically mean sepia.
6. Add the selected medium's surface texture, optical edges and creative typography. Text space was reserved in step one; do not casually place it over faces.

The entire canvas is always **3:4 vertical**. Recompose square sources: fit the circular fisheye field into a portrait canvas with its dark exterior, include instant-paper borders inside the total canvas, and take design only from horizontal character images. Never squeeze an image sideways and distort faces.

### Medium-specific finish

- Photography: shared optics/exposure and illumination for people/environment, skin detail appropriate to scale, identifiable hair/cloth/seams, gravity folds and contact shadows. Avoid waxiness, invented aging and overly sharp faces against implausibly blurred surroundings.
- Printed cover: coherent compressed tones, ink spread, fine print grain and aged edges; readable identity without modern beauty-retouched faces pasted onto paper. Typography shares the print surface. Distress follows the reference layout rather than coating faces indiscriminately.
- Game visual: faceted geometry, stair-step edges, low-resolution maps, simplified tones and dither together. A green-filtered photograph does not qualify. Retain eye/nose/mouth relationships and recognizable character silhouette.
- Fisheye photography: version-specific near/far scaling, curved side lines and dark exterior, with faces near optical center. X200 cool-gray diffuse overhead light, X201 warm starbursts/color fringe and X202 low-resolution game visuals remain separate.

Do not substitute 8K, masterpiece or perfect skin for material/rendering instructions. Do not automatically add orange-teal grading, dense fog, unmotivated glow, HDR or excessive bokeh.

## 6. Fixed master prompt

Compile Q1/Q2/Q3 from their filtered `fixed_prompt_fragment`; use the selected Q4 `style_reproduction_recipe` or its label-derived fallback. Resolve Q4 lighting/layout within the Q2 setting. Do not send a whole character source image as an image-wide style reference.

```text
Create one finished Halloween couple image on a 3:4 vertical canvas.
Identity input: use the uploaded person's recognizable facial proportions, skin-tone basis and hairstyle only. Exclude the input portrait's background, pose, shadows, lighting, filter and retouching. Rebuild that identity in the selected final medium.
AI partner output: {boyfriend_or_girlfriend}.
Character design only: {filtered_q1_fragment}. Retain this specific version's face/mask, hair, makeup markings, costume silhouette, intrinsic costume colors, material distinctions and core accessories. Source character lighting, scene, image medium and overlaid text do not transfer.
Environment only: {filtered_q2_fragment_or_label_fallback}.
Interaction only: {filtered_q3_fragment_or_label_fallback}. Preserve physical support, hand placement, gaze, occlusion and contact; replace source identities and costumes.
Final medium and full visual recipe: {selected_q4_recipe_or_label_fallback}. Execute its layer order, regional color relationships, exposure/contrast, optical perspective, texture and required framing/typography. This is the image-wide style authority.
Resolved scene lighting/rendering plan: {one_plan_adapted_from_q4_to_q2}. Apply consistently to both figures and the environment; do not inherit reference-person lighting.
Text and graphic plan: {required_creative_text_placement_font_shape_and_frame_or_explicit_none}. Preserve creative design text and costume graphics where specified. Exclude unrelated signatures, platform UI and incidental stickers. Never invent unreadable source copy.
Reframe to 3:4 without stretching faces. Exactly the user and one AI partner form the main couple. Maintain recognizable identity and coherent design in the chosen medium. Use only the selected reference versions. Do not mix neighboring style variants or substitute generic style words for their actual visual features.
```

Re-filter any source background/text observations appearing inside prompt fragments using `generation_transfer`. Do not paste the entire Q1/Q3 observation into generation. Resolve apparent conflicts by component role and Q4 medium; style-reference characters must not replace identity.

## 7. Generation and delivery

Use an available image generation/editing tool with the user's current portrait and compiled prompt. Send only the effective selected versions, never the entire 66-reference library.

Deliver the image and one short natural English description of the result. Do not show internal IDs, mappings, parenthetical production notes or prompt fragments in routine delivery.

When the user reports poor color or texture, locate the actual deviation in regional color/value, light, medium, optics, material, surface texture or typography. Keep answers and reference versions fixed and repair that layer. Do not add grain to hide the wrong medium or redraw a different reference. If no image was generated, do not claim reproduction quality was verified.

## 8. Embedded reference JSON and option mappings

`raw_layer_json` contains full visible observations. `generation_transfer` explains retained, optional and excluded information. `fixed_prompt_fragment` is the compilation entry point. Q4 records with source images also contain complete execution recipes. Duplicate records retain matching observations and original IDs. Sampled swatches do not replace regional color descriptions.

```json
{
  "output": {
    "aspect_ratio": "3:4",
    "orientation": "portrait",
    "people": 2
  },
  "source_summary": {
    "image_records": 66,
    "unique_visual_references": 64,
    "basis": "64 distinct embedded reference images individually viewed; 66 occurrence records, including two duplicates with original IDs and no additional selection weight. All visual data is embedded in this file; original image files are not runtime dependencies.",
    "analysis_scope": "Visible subjects, makeup/hair, costume materials, spatial layers, illumination/color/medium, filter/surface texture, typography/graphics, framing and sampled color distribution. No claim of recovered hidden project layers or exact camera settings."
  },
  "questions": [
    {
      "id": "q1",
      "question": "What kind of person are you most attracted to?",
      "options": [
        {
          "id": "q1-golden",
          "label": "The golden retriever",
          "mapping_label": null,
          "reference_status": "has_reference",
          "reference_ids": [
            "p1-X67",
            "p1-X69",
            "p1-X76",
            "p1-X79",
            "p1-X80"
          ],
          "references_by_partner_output": {
            "boyfriend": [
              "p1-X67",
              "p1-X69"
            ],
            "girlfriend": [
              "p1-X76",
              "p1-X79",
              "p1-X80"
            ]
          }
        },
        {
          "id": "q1-loner",
          "label": "The mysterious loner",
          "mapping_label": null,
          "reference_status": "has_reference",
          "reference_ids": [
            "p2-X88",
            "p2-X89",
            "p2-X91",
            "p2-X92",
            "p2-X93",
            "p2-X94",
            "p2-X95",
            "p2-X99",
            "p2-X100",
            "p2-X102",
            "p2-X103",
            "p2-X104",
            "p2-X105"
          ],
          "references_by_partner_output": {
            "boyfriend": [
              "p2-X88",
              "p2-X89",
              "p2-X91",
              "p2-X92",
              "p2-X93",
              "p2-X94",
              "p2-X95",
              "p2-X99",
              "p2-X100"
            ],
            "girlfriend": [
              "p2-X102",
              "p2-X103",
              "p2-X104",
              "p2-X105"
            ]
          }
        },
        {
          "id": "q1-nerd",
          "label": "The adorable nerd",
          "mapping_label": null,
          "reference_status": "has_reference",
          "reference_ids": [
            "p2-X112",
            "p2-X113",
            "p2-X114",
            "p2-X115",
            "p2-X117",
            "p2-X118",
            "p2-X119",
            "p3-X126",
            "p3-X127",
            "p3-X128"
          ],
          "references_by_partner_output": {
            "boyfriend": [
              "p2-X112",
              "p2-X113",
              "p2-X114",
              "p2-X115",
              "p3-X126",
              "p3-X127"
            ],
            "girlfriend": [
              "p2-X117",
              "p2-X118",
              "p2-X119",
              "p3-X128"
            ]
          }
        },
        {
          "id": "q1-artist",
          "label": "The tortured artist",
          "mapping_label": null,
          "reference_status": "has_reference",
          "reference_ids": [
            "p3-X133",
            "p3-X134",
            "p3-X135",
            "p3-X136",
            "p3-X137",
            "p3-X140",
            "p3-X141",
            "p3-X143",
            "p3-X144",
            "p3-X145",
            "p3-X147",
            "p3-X148",
            "p3-X150",
            "p3-X151"
          ],
          "references_by_partner_output": {
            "boyfriend": [
              "p3-X133",
              "p3-X134",
              "p3-X135",
              "p3-X136",
              "p3-X137",
              "p3-X140",
              "p3-X141"
            ],
            "girlfriend": [
              "p3-X143",
              "p3-X144",
              "p3-X145",
              "p3-X147",
              "p3-X148",
              "p3-X150",
              "p3-X151"
            ]
          }
        },
        {
          "id": "q1-redflag",
          "label": "The walking red flag",
          "mapping_label": null,
          "reference_status": "has_reference",
          "reference_ids": [
            "p3-X154",
            "p3-X155",
            "p3-X160",
            "p3-X161",
            "p4-X164",
            "p4-X165",
            "p4-X170",
            "p4-X171",
            "p4-X172"
          ],
          "references_by_partner_output": {
            "boyfriend": [
              "p3-X154",
              "p3-X155",
              "p4-X164",
              "p4-X165"
            ],
            "girlfriend": [
              "p3-X160",
              "p3-X161",
              "p4-X170",
              "p4-X171",
              "p4-X172"
            ]
          }
        }
      ]
    },
    {
      "id": "q2",
      "question": "What does your perfect evening look like?",
      "options": [
        {
          "id": "q2-adventure",
          "label": "Getting lost somewhere adventurous",
          "mapping_label": "Cemetery",
          "reference_status": "has_reference",
          "reference_ids": [
            "p4-X178"
          ]
        },
        {
          "id": "q2-movie",
          "label": "Watching an old movie together",
          "mapping_label": "Cinema",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "Cinema setting with screen light.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q2-fun",
          "label": "Doing something silly just for fun",
          "mapping_label": "Amusement park",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "Nighttime amusement park with rides.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q2-cozy",
          "label": "Spending a cozy night at home",
          "mapping_label": "Bedroom",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "Cozy bedroom with a soft table lamp.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q2-fancy",
          "label": "Dressing up and going somewhere fancy",
          "mapping_label": "Luxury car",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "A nighttime luxury-car date setting.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q2-mall",
          "label": "Going to the mall",
          "mapping_label": "Mall photo booth",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "A mall photo booth.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q2-fields",
          "label": "Watching the sunset over the fields",
          "mapping_label": "Farm",
          "reference_status": "has_reference",
          "reference_ids": [
            "p5-X183"
          ]
        }
      ]
    },
    {
      "id": "q3",
      "question": "What kind of chemistry makes your heart race?",
      "options": [
        {
          "id": "q3-laugh",
          "label": "We cannot stop laughing together",
          "mapping_label": "Playful poses and laughter",
          "reference_status": "has_reference",
          "reference_ids": [
            "p5-X184",
            "p5-X185"
          ]
        },
        {
          "id": "q3-eye",
          "label": "Intense eye contact",
          "mapping_label": "Romantic close-up",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "Close two-person framing with mutual eye contact.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q3-safe",
          "label": "Someone who makes me feel safe",
          "mapping_label": "Protective embrace",
          "reference_status": "has_reference",
          "reference_ids": [
            "p5-X186",
            "p5-X187",
            "p5-X188",
            "p5-X189"
          ]
        },
        {
          "id": "q3-danger",
          "label": "A dangerously magnetic attraction",
          "mapping_label": "Seductive, theatrically menacing pose",
          "reference_status": "has_reference",
          "reference_ids": [
            "p5-X191",
            "p5-X192"
          ]
        }
      ]
    },
    {
      "id": "q4",
      "question": "Which kind of picture feels most like you?",
      "options": [
        {
          "id": "q4-album",
          "label": "A picture from an old family album",
          "mapping_label": "Instant photo",
          "reference_status": "has_reference",
          "reference_ids": [
            "p6-X195"
          ]
        },
        {
          "id": "q4-80s",
          "label": "A picture that looks forty years old",
          "mapping_label": "1980s retro horror cover",
          "reference_status": "has_reference",
          "reference_ids": [
            "p6-X196"
          ]
        },
        {
          "id": "q4-flash",
          "label": "An unplanned flash snapshot",
          "mapping_label": "Direct flash",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "Real-camera near-axis direct-flash snapshot: one flash illuminates both people; crisp hard shadows, bright foreground and somewhat darker surroundings. Preserve skin texture and cloth folds, allowing slightly imperfect candid exposure. Avoid flat beauty-studio light, waxy skin and exaggerated bokeh.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q4-movie",
          "label": "A frame from a movie",
          "mapping_label": "Cinematic",
          "reference_status": "missing_reference",
          "reference_ids": [],
          "label_only_fallback": {
            "prompt": "Photographic film-still character: one scene-motivated key light and necessary environmental fill; natural facial modeling, readable dark clothing, moderate contrast and subtle fine grain; compatible focus for both figures. Do not automatically add orange-teal grading, dense fog, luminous outlines or excessive sharpening.",
            "provenance": "Derived only from the PDF option mapping, not observed in an actual reference image."
          }
        },
        {
          "id": "q4-weird",
          "label": "A weird picture I would send my friends immediately",
          "mapping_label": "Fisheye and distortion",
          "reference_status": "has_reference",
          "reference_ids": [
            "p6-X200",
            "p6-X201",
            "p6-X202"
          ]
        }
      ]
    }
  ],
  "reference_profiles": [
    {
      "id": "p1-X67",
      "answer_id": "q1-golden",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 1,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ivory round skull; asymmetrical large black round eye sockets; short nasal openings; horizontal stitched smile; very slender neck bones",
          "hair": "No hair",
          "costume_accessories_materials": "Black suit with fine white pinstripes bending along the lapels; bat bow tie with pointed wings and tiny white eyes; thin tan-ivory bony hands"
        },
        "layer_02_composition_space": "Tightly cropped bust; head tilted toward upper left, torso turned and hand holding chest/lapel; plain black ground without spatial detail",
        "layer_03_lighting_color_medium_surface": "Dimensional model or stop-motion-character appearance, production method unknown; soft upper-left highlights and right-side shade; ivory and black dominate; slight coarse grain and soft edges",
        "layer_04_text_graphic_frame": "No visible text, frame or watermark",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#040404",
              "area_fraction": 0.34
            },
            {
              "hex": "#09090E",
              "area_fraction": 0.217
            },
            {
              "hex": "#8E8D83",
              "area_fraction": 0.206
            },
            {
              "hex": "#05040A",
              "area_fraction": 0.113
            },
            {
              "hex": "#040407",
              "area_fraction": 0.093
            },
            {
              "hex": "#030304",
              "area_fraction": 0.024
            },
            {
              "hex": "#040309",
              "area_fraction": 0.005
            },
            {
              "hex": "#040403",
              "area_fraction": 0.003
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 570,
          "height": 856,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Ivory round skull; asymmetrical large black round eye sockets; short nasal openings; horizontal stitched smile; very slender neck bones",
          "hair": "No hair",
          "costume_materials": "Black suit with fine white pinstripes bending along the lapels; bat bow tie with pointed wings and tiny white eyes; thin tan-ivory bony hands"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Ivory round skull; asymmetrical large black round eye sockets; short nasal openings; horizontal stitched smile; very slender neck bones; Dimensional model or stop-motion-character appearance, production method unknown; soft upper-left highlights and right-side shade; ivory and black dominate; slight coarse grain and soft edges",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Ivory round skull; asymmetrical large black round eye sockets; short nasal openings; horizontal stitched smile; very slender neck bones. Hair: No hair. Costume/materials/accessories: Black suit with fine white pinstripes bending along the lapels; bat bow tie with pointed wings and tiny white eyes; thin tan-ivory bony hands. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p1-X69",
      "answer_id": "q1-golden",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 1,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Rear Jack has an ivory round skull, black sockets and slender limbs; foreground Sally has cyan skin, drawn facial/neck seams and red lips",
          "hair": "Jack has no hair; Sally has long dark-red waves",
          "costume_accessories_materials": "Jack wears black-white pinstriped formalwear and bat collar; Sally wears yellow-purple-black patterned patchwork short-sleeved dress with ragged edges"
        },
        "layer_02_composition_space": "Blue backdrop; seated Sally crosses arms and legs in front of standing Jack; right-rear silhouette resembles cast shadow or decoration; vertically layered full-body pair",
        "layer_03_lighting_color_medium_surface": "Photographic/composite cosplay appearance, production uncertain; soft highlights and shallow side shadows; cyan, deep red, yellow, purple and black-white remain distinct; not uniformly cartoon-rendered",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#334772",
              "area_fraction": 0.165
            },
            {
              "hex": "#58697F",
              "area_fraction": 0.134
            },
            {
              "hex": "#0C1B3E",
              "area_fraction": 0.128
            },
            {
              "hex": "#0E306A",
              "area_fraction": 0.125
            },
            {
              "hex": "#A0B5A3",
              "area_fraction": 0.117
            },
            {
              "hex": "#43293B",
              "area_fraction": 0.115
            },
            {
              "hex": "#242C4F",
              "area_fraction": 0.111
            },
            {
              "hex": "#4B4F6F",
              "area_fraction": 0.107
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 672,
          "height": 1195,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Rear Jack has an ivory round skull, black sockets and slender limbs; foreground Sally has cyan skin, drawn facial/neck seams and red lips",
          "hair": "Jack has no hair; Sally has long dark-red waves",
          "costume_materials": "Jack wears black-white pinstriped formalwear and bat collar; Sally wears yellow-purple-black patterned patchwork short-sleeved dress with ragged edges"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Rear Jack has an ivory round skull, black sockets and slender limbs; foreground Sally has cyan skin, drawn facial/neck seams and red lips; Photographic/composite cosplay appearance, production uncertain; soft highlights and shallow side shadows; cyan, deep red, yellow, purple and black-white remain distinct; not uniformly cartoon-rendered",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Rear Jack has an ivory round skull, black sockets and slender limbs; foreground Sally has cyan skin, drawn facial/neck seams and red lips. Hair: Jack has no hair; Sally has long dark-red waves. Costume/materials/accessories: Jack wears black-white pinstriped formalwear and bat collar; Sally wears yellow-purple-black patterned patchwork short-sleeved dress with ragged edges. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p1-X76",
      "answer_id": "q1-golden",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 1,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Narrow brows and dark eyes; pronounced downturned closed-mouth expression; natural complexion",
          "hair": "Long straight dark-brown/black hair with center part",
          "costume_accessories_materials": "Red-black zebra-pattern thin-strap top with central black buckle/keyhole; fine gold pendant; black denim lower garment"
        },
        "layer_02_composition_space": "Frontal waist-up subject in lower central frame with substantial headroom; wooden bar and crowd behind, circular multicolored light points above; separate near/middle/far layers",
        "layer_03_lighting_color_medium_surface": "Dark brown-amber base; face darker than lamps and bright rear areas; small yellow lamps and red-cyan rectangular lights; low-light photographic appearance with soft background and restrained skin retouching",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0A0B0D",
              "area_fraction": 0.155
            },
            {
              "hex": "#432C1C",
              "area_fraction": 0.15
            },
            {
              "hex": "#1F1813",
              "area_fraction": 0.135
            },
            {
              "hex": "#301C13",
              "area_fraction": 0.131
            },
            {
              "hex": "#19110D",
              "area_fraction": 0.131
            },
            {
              "hex": "#0F0E0C",
              "area_fraction": 0.123
            },
            {
              "hex": "#936743",
              "area_fraction": 0.091
            },
            {
              "hex": "#06080B",
              "area_fraction": 0.085
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Narrow brows and dark eyes; pronounced downturned closed-mouth expression; natural complexion",
          "hair": "Long straight dark-brown/black hair with center part",
          "costume_materials": "Red-black zebra-pattern thin-strap top with central black buckle/keyhole; fine gold pendant; black denim lower garment"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Narrow brows and dark eyes; pronounced downturned closed-mouth expression; natural complexion; Dark brown-amber base; face darker than lamps and bright rear areas; small yellow lamps and red-cyan rectangular lights; low-light photographic appearance with soft background and restrained skin retouching",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Narrow brows and dark eyes; pronounced downturned closed-mouth expression; natural complexion. Hair: Long straight dark-brown/black hair with center part. Costume/materials/accessories: Red-black zebra-pattern thin-strap top with central black buckle/keyhole; fine gold pendant; black denim lower garment. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p1-X79",
      "answer_id": "q1-golden",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 1,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile",
          "hair": "Blonde high curly/tousled pigtails with pink-red and blue ends",
          "costume_accessories_materials": "Red-left/blue-right satin bomber with gold trim; distressed cream-red cropped top; torn fishnets; broad metallic choker, studded wristwear and rings; baseball bat optional"
        },
        "layer_02_composition_space": "Slightly elevated close crouching view; bat projects diagonally toward lens with strong foreground foreshortening; torso/jacket middle layer, blurred gray-green industrial background",
        "layer_03_lighting_color_medium_surface": "Photographic appearance; strip highlights on satin, local skin sheen, worn cloth; subdued gray-green setting contrasts with red-blue-gold costume; subject sharper than background",
        "layer_04_text_graphic_frame": "Upper-right dragon icon and Lala signature; shirt wording partly obscured and not fully readable",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0C0908",
              "area_fraction": 0.169
            },
            {
              "hex": "#313C2E",
              "area_fraction": 0.146
            },
            {
              "hex": "#5A442D",
              "area_fraction": 0.139
            },
            {
              "hex": "#201D14",
              "area_fraction": 0.132
            },
            {
              "hex": "#72614A",
              "area_fraction": 0.131
            },
            {
              "hex": "#A99C87",
              "area_fraction": 0.108
            },
            {
              "hex": "#3F2013",
              "area_fraction": 0.093
            },
            {
              "hex": "#0F1A18",
              "area_fraction": 0.081
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile",
          "hair": "Blonde high curly/tousled pigtails with pink-red and blue ends",
          "costume_materials": "Red-left/blue-right satin bomber with gold trim; distressed cream-red cropped top; torn fishnets; broad metallic choker, studded wristwear and rings; baseball bat optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile; Photographic appearance; strip highlights on satin, local skin sheen, worn cloth; subdued gray-green setting contrasts with red-blue-gold costume; subject sharper than background",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile. Hair: Blonde high curly/tousled pigtails with pink-red and blue ends. Costume/materials/accessories: Red-left/blue-right satin bomber with gold trim; distressed cream-red cropped top; torn fishnets; broad metallic choker, studded wristwear and rings; baseball bat optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p1-X80",
      "answer_id": "q1-golden",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 1,
      "duplicate_of": "p1-X79",
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile",
          "hair": "Blonde high curly/tousled pigtails with pink-red and blue ends",
          "costume_accessories_materials": "Red-left/blue-right satin bomber with gold trim; distressed cream-red cropped top; torn fishnets; broad metallic choker, studded wristwear and rings; baseball bat optional"
        },
        "layer_02_composition_space": "Slightly elevated close crouching view; bat projects diagonally toward lens with strong foreground foreshortening; torso/jacket middle layer, blurred gray-green industrial background",
        "layer_03_lighting_color_medium_surface": "Photographic appearance; strip highlights on satin, local skin sheen, worn cloth; subdued gray-green setting contrasts with red-blue-gold costume; subject sharper than background",
        "layer_04_text_graphic_frame": "Upper-right dragon icon and Lala signature; shirt wording partly obscured and not fully readable",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0C0908",
              "area_fraction": 0.169
            },
            {
              "hex": "#313C2E",
              "area_fraction": 0.146
            },
            {
              "hex": "#5A442D",
              "area_fraction": 0.139
            },
            {
              "hex": "#201D14",
              "area_fraction": 0.132
            },
            {
              "hex": "#72614A",
              "area_fraction": 0.131
            },
            {
              "hex": "#A99C87",
              "area_fraction": 0.108
            },
            {
              "hex": "#3F2013",
              "area_fraction": 0.093
            },
            {
              "hex": "#0F1A18",
              "area_fraction": 0.081
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile",
          "hair": "Blonde high curly/tousled pigtails with pink-red and blue ends",
          "costume_materials": "Red-left/blue-right satin bomber with gold trim; distressed cream-red cropped top; torn fishnets; broad metallic choker, studded wristwear and rings; baseball bat optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile; Photographic appearance; strip highlights on satin, local skin sheen, worn cloth; subdued gray-green setting contrasts with red-blue-gold costume; subject sharper than background",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale makeup, red lips, turquoise smudged eye makeup, small cheek heart, mischievous smile. Hair: Blonde high curly/tousled pigtails with pink-red and blue ends. Costume/materials/accessories: Red-left/blue-right satin bomber with gold trim; distressed cream-red cropped top; torn fishnets; broad metallic choker, studded wristwear and rings; baseball bat optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X88",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale long face, dark eye bags, linear scars on nose/lips/brows/cheeks, thin dark-red lips",
          "hair": "Messy black hair with fine flyaway spikes in several directions",
          "costume_accessories_materials": "Tall black neck collar; layered worn black leather cross straps; silver/brass buckles, eyelets and rings; black trousers and tall boots; divergent metal scissor fingers"
        },
        "layer_02_composition_space": "Nearly full-body isolated standing figure against white; scissors spread beside body; tall slender silhouette; no environmental depth",
        "layer_03_lighting_color_medium_surface": "Even diffuse light and faint shadow; semi-gloss leather versus hard metal reflections; high-value white ground, dark figure; photographic character image with moderate detail",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#F3F4EF",
              "area_fraction": 0.187
            },
            {
              "hex": "#1D2223",
              "area_fraction": 0.167
            },
            {
              "hex": "#EFF1EC",
              "area_fraction": 0.142
            },
            {
              "hex": "#F5F6F1",
              "area_fraction": 0.136
            },
            {
              "hex": "#E9EAE5",
              "area_fraction": 0.132
            },
            {
              "hex": "#F6F7F2",
              "area_fraction": 0.124
            },
            {
              "hex": "#F8F9F4",
              "area_fraction": 0.064
            },
            {
              "hex": "#71716D",
              "area_fraction": 0.048
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 1082,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale long face, dark eye bags, linear scars on nose/lips/brows/cheeks, thin dark-red lips",
          "hair": "Messy black hair with fine flyaway spikes in several directions",
          "costume_materials": "Tall black neck collar; layered worn black leather cross straps; silver/brass buckles, eyelets and rings; black trousers and tall boots; divergent metal scissor fingers"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale long face, dark eye bags, linear scars on nose/lips/brows/cheeks, thin dark-red lips; Even diffuse light and faint shadow; semi-gloss leather versus hard metal reflections; high-value white ground, dark figure; photographic character image with moderate detail",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale long face, dark eye bags, linear scars on nose/lips/brows/cheeks, thin dark-red lips. Hair: Messy black hair with fine flyaway spikes in several directions. Costume/materials/accessories: Tall black neck collar; layered worn black leather cross straps; silver/brass buckles, eyelets and rings; black trousers and tall boots; divergent metal scissor fingers. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X89",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale broad jaw, linear facial scars, deep eye circles, shy sideways glance and slight smile",
          "hair": "Fine black hair spikes extending outward",
          "costume_accessories_materials": "White open shirt; black neck harness with three vertically aligned silver circles; black suspenders and silver clips; soft shirt versus rigid leather"
        },
        "layer_02_composition_space": "Bust; face turned slightly; branches occlude lower-left foreground; blurred gray-green outdoors behind",
        "layer_03_lighting_color_medium_surface": "Soft daylight appearance; pale face retains modeling; black-white costume and gray-green rear; face/neck rings clear, distant background soft",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#1D1719",
              "area_fraction": 0.145
            },
            {
              "hex": "#EDF4F2",
              "area_fraction": 0.138
            },
            {
              "hex": "#E1E9ED",
              "area_fraction": 0.135
            },
            {
              "hex": "#514E51",
              "area_fraction": 0.125
            },
            {
              "hex": "#9EA7A5",
              "area_fraction": 0.122
            },
            {
              "hex": "#767577",
              "area_fraction": 0.118
            },
            {
              "hex": "#C9D4DF",
              "area_fraction": 0.111
            },
            {
              "hex": "#2E292D",
              "area_fraction": 0.106
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 535,
          "height": 950,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale broad jaw, linear facial scars, deep eye circles, shy sideways glance and slight smile",
          "hair": "Fine black hair spikes extending outward",
          "costume_materials": "White open shirt; black neck harness with three vertically aligned silver circles; black suspenders and silver clips; soft shirt versus rigid leather"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale broad jaw, linear facial scars, deep eye circles, shy sideways glance and slight smile; Soft daylight appearance; pale face retains modeling; black-white costume and gray-green rear; face/neck rings clear, distant background soft",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale broad jaw, linear facial scars, deep eye circles, shy sideways glance and slight smile. Hair: Fine black hair spikes extending outward. Costume/materials/accessories: White open shirt; black neck harness with three vertically aligned silver circles; black suspenders and silver clips; soft shirt versus rigid leather. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X91",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Golden-amber irises, defined brow/jaw, light gray-pink skin; red makeup at mouth corner and fingertip",
          "hair": "Raised tousled short brown hair",
          "costume_accessories_materials": "Charcoal denim jacket with chest pockets, copper-colored buttons and visible seams; white V-neck undershirt; finger near lips"
        },
        "layer_02_composition_space": "Frontal bust on pale white ground; hand/mouth in front-middle layers; no identifiable background space",
        "layer_03_lighting_color_medium_surface": "Diffuse bright light with unequal facial sides; gray-white/brown base and small golden-eye/red-makeup accents; clear details; denim rather than generic leather jacket",
        "layer_04_text_graphic_frame": "Small four-point star at lower right is an added mark",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#FDFDFD",
              "area_fraction": 0.236
            },
            {
              "hex": "#352E2F",
              "area_fraction": 0.161
            },
            {
              "hex": "#E4DAD2",
              "area_fraction": 0.15
            },
            {
              "hex": "#282121",
              "area_fraction": 0.134
            },
            {
              "hex": "#C5ACA0",
              "area_fraction": 0.107
            },
            {
              "hex": "#171516",
              "area_fraction": 0.105
            },
            {
              "hex": "#69554C",
              "area_fraction": 0.094
            },
            {
              "hex": "#F9F9F8",
              "area_fraction": 0.012
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 714,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Golden-amber irises, defined brow/jaw, light gray-pink skin; red makeup at mouth corner and fingertip",
          "hair": "Raised tousled short brown hair",
          "costume_materials": "Charcoal denim jacket with chest pockets, copper-colored buttons and visible seams; white V-neck undershirt; finger near lips"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Golden-amber irises, defined brow/jaw, light gray-pink skin; red makeup at mouth corner and fingertip; Diffuse bright light with unequal facial sides; gray-white/brown base and small golden-eye/red-makeup accents; clear details; denim rather than generic leather jacket",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Golden-amber irises, defined brow/jaw, light gray-pink skin; red makeup at mouth corner and fingertip. Hair: Raised tousled short brown hair. Costume/materials/accessories: Charcoal denim jacket with chest pockets, copper-colored buttons and visible seams; white V-neck undershirt; finger near lips. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X92",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Blue eyes, light skin, slight brow lines, asymmetric raised smile; red mouth-corner/fingertip makeup",
          "hair": "Short blonde curls with separate strands",
          "costume_accessories_materials": "Black leather jacket and black crewneck; segmented silver necklace; no definite ring visible"
        },
        "layer_02_composition_space": "Near-frontal centered bust on white; index finger beside lips",
        "layer_03_lighting_color_medium_surface": "Bright soft photographic appearance; highlighted leather creases and fine facial lines; blonde-blue versus black-white contrast",
        "layer_04_text_graphic_frame": "Small four-point star at lower right",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#16161A",
              "area_fraction": 0.163
            },
            {
              "hex": "#FAFBFC",
              "area_fraction": 0.157
            },
            {
              "hex": "#D6B59E",
              "area_fraction": 0.141
            },
            {
              "hex": "#F7F8FA",
              "area_fraction": 0.125
            },
            {
              "hex": "#090C10",
              "area_fraction": 0.122
            },
            {
              "hex": "#E5CEBB",
              "area_fraction": 0.103
            },
            {
              "hex": "#AC8673",
              "area_fraction": 0.099
            },
            {
              "hex": "#3B302F",
              "area_fraction": 0.09
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 714,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Blue eyes, light skin, slight brow lines, asymmetric raised smile; red mouth-corner/fingertip makeup",
          "hair": "Short blonde curls with separate strands",
          "costume_materials": "Black leather jacket and black crewneck; segmented silver necklace; no definite ring visible"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Blue eyes, light skin, slight brow lines, asymmetric raised smile; red mouth-corner/fingertip makeup; Bright soft photographic appearance; highlighted leather creases and fine facial lines; blonde-blue versus black-white contrast",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Blue eyes, light skin, slight brow lines, asymmetric raised smile; red mouth-corner/fingertip makeup. Hair: Short blonde curls with separate strands. Costume/materials/accessories: Black leather jacket and black crewneck; segmented silver necklace; no definite ring visible. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X93",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Amber eyes, pink cheek blush, two fangs, brow/ear/lip piercings; pale skin with speckled texture",
          "hair": "Short black waves swept upward and tousled",
          "costume_accessories_materials": "Worn cream open shirt with dark-red right-side patch; silver necklaces; ornate large silver ring with red oval stone and other silver rings; thin pointed metal ornament before mouth"
        },
        "layer_02_composition_space": "Tight bust, hands/jewelry around lips; horizontal red bright band behind; dense local details",
        "layer_03_lighting_color_medium_surface": "Neutral soft frontal illumination with red hair-edge light; red background is not intrinsic character color; skin texture, hard metal highlights and rough cloth differ",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#150C0C",
              "area_fraction": 0.145
            },
            {
              "hex": "#A49D99",
              "area_fraction": 0.14
            },
            {
              "hex": "#281414",
              "area_fraction": 0.137
            },
            {
              "hex": "#B2B2B1",
              "area_fraction": 0.125
            },
            {
              "hex": "#705F5B",
              "area_fraction": 0.122
            },
            {
              "hex": "#92847F",
              "area_fraction": 0.121
            },
            {
              "hex": "#120707",
              "area_fraction": 0.109
            },
            {
              "hex": "#512D2D",
              "area_fraction": 0.102
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Amber eyes, pink cheek blush, two fangs, brow/ear/lip piercings; pale skin with speckled texture",
          "hair": "Short black waves swept upward and tousled",
          "costume_materials": "Worn cream open shirt with dark-red right-side patch; silver necklaces; ornate large silver ring with red oval stone and other silver rings; thin pointed metal ornament before mouth"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Amber eyes, pink cheek blush, two fangs, brow/ear/lip piercings; pale skin with speckled texture; Neutral soft frontal illumination with red hair-edge light; red background is not intrinsic character color; skin texture, hard metal highlights and rough cloth differ",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Amber eyes, pink cheek blush, two fangs, brow/ear/lip piercings; pale skin with speckled texture. Hair: Short black waves swept upward and tousled. Costume/materials/accessories: Worn cream open shirt with dark-red right-side patch; silver necklaces; ornate large silver ring with red oval stone and other silver rings; thin pointed metal ornament before mouth. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X94",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Bald wrinkled high forehead, hollow eyes and cheeks, long pointed ears, open mouth with uneven sharp teeth",
          "hair": "No hair",
          "costume_accessories_materials": "Old dark suit, white collar and dark tie; aged skin folds versus cloth"
        },
        "layer_02_composition_space": "Tightly framed upper body turned partly sideways; brown ground with unclear space",
        "layer_03_lighting_color_medium_surface": "Brown-sepia monochrome old-photo appearance; softened contours, heavy grain, paper mottling, scratches and vignette; whole-image brown is not intrinsic skin color",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#8F7444",
              "area_fraction": 0.141
            },
            {
              "hex": "#A08757",
              "area_fraction": 0.139
            },
            {
              "hex": "#473215",
              "area_fraction": 0.133
            },
            {
              "hex": "#533C1D",
              "area_fraction": 0.132
            },
            {
              "hex": "#634926",
              "area_fraction": 0.128
            },
            {
              "hex": "#7C6136",
              "area_fraction": 0.111
            },
            {
              "hex": "#3B270E",
              "area_fraction": 0.109
            },
            {
              "hex": "#B8A57D",
              "area_fraction": 0.108
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 584,
          "height": 879,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Bald wrinkled high forehead, hollow eyes and cheeks, long pointed ears, open mouth with uneven sharp teeth",
          "hair": "No hair",
          "costume_materials": "Old dark suit, white collar and dark tie; aged skin folds versus cloth"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Bald wrinkled high forehead, hollow eyes and cheeks, long pointed ears, open mouth with uneven sharp teeth; Brown-sepia monochrome old-photo appearance; softened contours, heavy grain, paper mottling, scratches and vignette; whole-image brown is not intrinsic skin color",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Bald wrinkled high forehead, hollow eyes and cheeks, long pointed ears, open mouth with uneven sharp teeth. Hair: No hair. Costume/materials/accessories: Old dark suit, white collar and dark tie; aged skin folds versus cloth. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X95",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Broad vampire grin, many sharp upper and lower teeth, strong smile lines and cheekbones",
          "hair": "Dark swept-back hair",
          "costume_accessories_materials": "Brown coarse/tweed blazer and black high collar; hard bright teeth versus wool surface"
        },
        "layer_02_composition_space": "Bust angled slightly left; blurred orange-warm room/shelving behind",
        "layer_03_lighting_color_medium_surface": "Amber film-frame appearance; low-resolution soft edges and light grain; local contrast without HDR; more than a pair of fangs",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#98511A",
              "area_fraction": 0.147
            },
            {
              "hex": "#33150F",
              "area_fraction": 0.145
            },
            {
              "hex": "#613117",
              "area_fraction": 0.137
            },
            {
              "hex": "#21110D",
              "area_fraction": 0.125
            },
            {
              "hex": "#7C3D15",
              "area_fraction": 0.12
            },
            {
              "hex": "#170C0A",
              "area_fraction": 0.114
            },
            {
              "hex": "#C4772B",
              "area_fraction": 0.108
            },
            {
              "hex": "#502110",
              "area_fraction": 0.104
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 736,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Broad vampire grin, many sharp upper and lower teeth, strong smile lines and cheekbones",
          "hair": "Dark swept-back hair",
          "costume_materials": "Brown coarse/tweed blazer and black high collar; hard bright teeth versus wool surface"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Broad vampire grin, many sharp upper and lower teeth, strong smile lines and cheekbones; Amber film-frame appearance; low-resolution soft edges and light grain; local contrast without HDR; more than a pair of fangs",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Broad vampire grin, many sharp upper and lower teeth, strong smile lines and cheekbones. Hair: Dark swept-back hair. Costume/materials/accessories: Brown coarse/tweed blazer and black high collar; hard bright teeth versus wool surface. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X99",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Neat cold expression with sharp jaw/cheekbones",
          "hair": "Glossy black combed-back hair",
          "costume_accessories_materials": "Black suit, white shirt, red patterned tie under shiny transparent snapped raincoat; silver axe blade and wood handle optional"
        },
        "layer_02_composition_space": "Centered upper body; axe on right with handle diagonally across lower torso; gray-olive old interior",
        "layer_03_lighting_color_medium_surface": "Film-frame appearance, cream-olive cast and coarse grain; clear plastic highlights with restrained room/subject contrast",
        "layer_04_text_graphic_frame": "Central red italic handwritten overlay reads I simply am on line one and not there on line two; added copy rather than clothing",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#C3B581",
              "area_fraction": 0.175
            },
            {
              "hex": "#0A0C0D",
              "area_fraction": 0.165
            },
            {
              "hex": "#826A3D",
              "area_fraction": 0.145
            },
            {
              "hex": "#5C5131",
              "area_fraction": 0.119
            },
            {
              "hex": "#898456",
              "area_fraction": 0.112
            },
            {
              "hex": "#B29E6A",
              "area_fraction": 0.107
            },
            {
              "hex": "#EAE6CA",
              "area_fraction": 0.105
            },
            {
              "hex": "#2A1B15",
              "area_fraction": 0.072
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 735,
          "height": 772,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Neat cold expression with sharp jaw/cheekbones",
          "hair": "Glossy black combed-back hair",
          "costume_materials": "Black suit, white shirt, red patterned tie under shiny transparent snapped raincoat; silver axe blade and wood handle optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Neat cold expression with sharp jaw/cheekbones; Film-frame appearance, cream-olive cast and coarse grain; clear plastic highlights with restrained room/subject contrast",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Neat cold expression with sharp jaw/cheekbones. Hair: Glossy black combed-back hair. Costume/materials/accessories: Black suit, white shirt, red patterned tie under shiny transparent snapped raincoat; silver axe blade and wood handle optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X100",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Neat cold male face",
          "hair": "Neatly combed-back dark hair",
          "costume_accessories_materials": "Transparent long raincoat with white snaps and flap pockets; suit, white shirt, gray-red tie, black trousers/shoes beneath; wooden axe handle down toward right floor"
        },
        "layer_02_composition_space": "Nearly full-body in interior; gray doorframe left and pale wall right; floor visible, axe close to floor; vertical depth",
        "layer_03_lighting_color_medium_surface": "Cool overhead-light appearance; bright wall versus dark suit; transparent plastic edges and gravity folds, not opaque white clothing",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#FDFDFC",
              "area_fraction": 0.21
            },
            {
              "hex": "#97978B",
              "area_fraction": 0.174
            },
            {
              "hex": "#3B3E3C",
              "area_fraction": 0.135
            },
            {
              "hex": "#6D706D",
              "area_fraction": 0.134
            },
            {
              "hex": "#868479",
              "area_fraction": 0.11
            },
            {
              "hex": "#555651",
              "area_fraction": 0.105
            },
            {
              "hex": "#BCB89F",
              "area_fraction": 0.087
            },
            {
              "hex": "#EEEDDA",
              "area_fraction": 0.046
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 618,
          "height": 920,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Neat cold male face",
          "hair": "Neatly combed-back dark hair",
          "costume_materials": "Transparent long raincoat with white snaps and flap pockets; suit, white shirt, gray-red tie, black trousers/shoes beneath; wooden axe handle down toward right floor"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Neat cold male face; Cool overhead-light appearance; bright wall versus dark suit; transparent plastic edges and gravity folds, not opaque white clothing",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Neat cold male face. Hair: Neatly combed-back dark hair. Costume/materials/accessories: Transparent long raincoat with white snaps and flap pockets; suit, white shirt, gray-red tie, black trousers/shoes beneath; wooden axe handle down toward right floor. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X102",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale face, red lips, upper fangs, thin eyeliner, conspicuous pointed ears",
          "hair": "Uneven short black fringe and long straight rear hair",
          "costume_accessories_materials": "Black shiny strapless top; small silver hoops and hanging-chain earrings; silver pointed-leaf/cluster necklace"
        },
        "layer_02_composition_space": "Tilted close bust, head turned back and chin raised in smile; another person's shoulder crops into right edge; dark green interior",
        "layer_03_lighting_color_medium_surface": "Near-axis strong-flash appearance with bright soft-detail face and dark green rear; fine white scratches/old-photo surface; source flash does not transfer as character design",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#272C24",
              "area_fraction": 0.145
            },
            {
              "hex": "#222720",
              "area_fraction": 0.143
            },
            {
              "hex": "#7D7156",
              "area_fraction": 0.134
            },
            {
              "hex": "#9C9277",
              "area_fraction": 0.127
            },
            {
              "hex": "#BFB8A4",
              "area_fraction": 0.123
            },
            {
              "hex": "#38382A",
              "area_fraction": 0.115
            },
            {
              "hex": "#5A523B",
              "area_fraction": 0.111
            },
            {
              "hex": "#1E211B",
              "area_fraction": 0.103
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 853,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale face, red lips, upper fangs, thin eyeliner, conspicuous pointed ears",
          "hair": "Uneven short black fringe and long straight rear hair",
          "costume_materials": "Black shiny strapless top; small silver hoops and hanging-chain earrings; silver pointed-leaf/cluster necklace"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale face, red lips, upper fangs, thin eyeliner, conspicuous pointed ears; Near-axis strong-flash appearance with bright soft-detail face and dark green rear; fine white scratches/old-photo surface; source flash does not transfer as character design",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale face, red lips, upper fangs, thin eyeliner, conspicuous pointed ears. Hair: Uneven short black fringe and long straight rear hair. Costume/materials/accessories: Black shiny strapless top; small silver hoops and hanging-chain earrings; silver pointed-leaf/cluster necklace. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X103",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Icy pale-blue face, yellow-green irises, purple-magenta eye shadow, red mouth/tongue; elongated upper teeth and lower fangs",
          "hair": "Black slicked-back hair",
          "costume_accessories_materials": "Black off-shoulder sheer ruffled edge and dark crystal drop earrings"
        },
        "layer_02_composition_space": "Close face/shoulders with head lifted and mouth open; dark unidentifiable background",
        "layer_03_lighting_color_medium_surface": "Strong cool-blue treatment; nose/chin bright, deep sharper under-neck shadow; high local contrast at eyes/teeth/lips; lips are not black",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#080708",
              "area_fraction": 0.244
            },
            {
              "hex": "#9E959E",
              "area_fraction": 0.166
            },
            {
              "hex": "#455465",
              "area_fraction": 0.157
            },
            {
              "hex": "#0D0B0B",
              "area_fraction": 0.137
            },
            {
              "hex": "#D1D2D7",
              "area_fraction": 0.112
            },
            {
              "hex": "#271F23",
              "area_fraction": 0.086
            },
            {
              "hex": "#796D75",
              "area_fraction": 0.076
            },
            {
              "hex": "#070506",
              "area_fraction": 0.021
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 1096,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Icy pale-blue face, yellow-green irises, purple-magenta eye shadow, red mouth/tongue; elongated upper teeth and lower fangs",
          "hair": "Black slicked-back hair",
          "costume_materials": "Black off-shoulder sheer ruffled edge and dark crystal drop earrings"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Icy pale-blue face, yellow-green irises, purple-magenta eye shadow, red mouth/tongue; elongated upper teeth and lower fangs; Strong cool-blue treatment; nose/chin bright, deep sharper under-neck shadow; high local contrast at eyes/teeth/lips; lips are not black",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Icy pale-blue face, yellow-green irises, purple-magenta eye shadow, red mouth/tongue; elongated upper teeth and lower fangs. Hair: Black slicked-back hair. Costume/materials/accessories: Black off-shoulder sheer ruffled edge and dark crystal drop earrings. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X104",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale face and dark eye area, pursed lips and sideways gaze; no visible vampire teeth",
          "hair": "Center-parted black fringe and two long braids",
          "costume_accessories_materials": "Black high collar, sheer mesh chest/shoulders/sleeves, layered organza shoulder ruffles, fitted belt and dark long skirt, black nails"
        },
        "layer_02_composition_space": "Nearly full-body centered, fingers curved down; blue-gray misty hall with candles and pumpkins behind",
        "layer_03_lighting_color_medium_surface": "Cool subject and warm rear candles; sheer layers versus thick skirt cloth; photographic/composite production uncertain",
        "layer_04_text_graphic_frame": "Happy Halloween in white above; lower-right cursive signature illegible; both independent of character design",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#3B4A4F",
              "area_fraction": 0.17
            },
            {
              "hex": "#090D0A",
              "area_fraction": 0.154
            },
            {
              "hex": "#1C323A",
              "area_fraction": 0.152
            },
            {
              "hex": "#1B221F",
              "area_fraction": 0.149
            },
            {
              "hex": "#101A1A",
              "area_fraction": 0.102
            },
            {
              "hex": "#0B1414",
              "area_fraction": 0.101
            },
            {
              "hex": "#313635",
              "area_fraction": 0.087
            },
            {
              "hex": "#777C7C",
              "area_fraction": 0.085
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 828,
          "height": 1242,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale face and dark eye area, pursed lips and sideways gaze; no visible vampire teeth",
          "hair": "Center-parted black fringe and two long braids",
          "costume_materials": "Black high collar, sheer mesh chest/shoulders/sleeves, layered organza shoulder ruffles, fitted belt and dark long skirt, black nails"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale face and dark eye area, pursed lips and sideways gaze; no visible vampire teeth; Cool subject and warm rear candles; sheer layers versus thick skirt cloth; photographic/composite production uncertain",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale face and dark eye area, pursed lips and sideways gaze; no visible vampire teeth. Hair: Center-parted black fringe and two long braids. Costume/materials/accessories: Black high collar, sheer mesh chest/shoulders/sleeves, layered organza shoulder ruffles, fitted belt and dark long skirt, black nails. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X105",
      "answer_id": "q1-loner",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale face, dark eye makeup and composed gaze",
          "hair": "Black fringe and two long braids beneath long black lace veil",
          "costume_accessories_materials": "Small white inner collar, pointed black outer collar, embossed/embroidered long black dress with front fasteners; lace gloves; brown metal-decorated book; stitched detached-hand prop on right shoulder"
        },
        "layer_02_composition_space": "Centered figure with book at chest and clear shoulder prop; gray mist, statues, candle/skull plinths behind",
        "layer_03_lighting_color_medium_surface": "Soft cool illumination, low-saturation gray-black; sheer veil versus opaque dress; shoulder prop must not become an anatomical third hand",
        "layer_04_text_graphic_frame": "Lower-right star mark; no readable title",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#09121A",
              "area_fraction": 0.135
            },
            {
              "hex": "#96AEBD",
              "area_fraction": 0.132
            },
            {
              "hex": "#0D1A24",
              "area_fraction": 0.128
            },
            {
              "hex": "#415868",
              "area_fraction": 0.128
            },
            {
              "hex": "#293946",
              "area_fraction": 0.123
            },
            {
              "hex": "#192631",
              "area_fraction": 0.121
            },
            {
              "hex": "#060A11",
              "area_fraction": 0.119
            },
            {
              "hex": "#668092",
              "area_fraction": 0.115
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale face, dark eye makeup and composed gaze",
          "hair": "Black fringe and two long braids beneath long black lace veil",
          "costume_materials": "Small white inner collar, pointed black outer collar, embossed/embroidered long black dress with front fasteners; lace gloves; brown metal-decorated book; stitched detached-hand prop on right shoulder"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale face, dark eye makeup and composed gaze; Soft cool illumination, low-saturation gray-black; sheer veil versus opaque dress; shoulder prop must not become an anatomical third hand",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale face, dark eye makeup and composed gaze. Hair: Black fringe and two long braids beneath long black lace veil. Costume/materials/accessories: Small white inner collar, pointed black outer collar, embossed/embroidered long black dress with front fasteners; lace gloves; brown metal-decorated book; stitched detached-hand prop on right shoulder. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X112",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Tall rectangular flat forehead, heavy brow, half-lidded eyes, downturned mouth and square jaw; yellow-olive green skin, forehead scars and bilateral neck bolts",
          "hair": "Sparse flat black short hair with two pale metal clamps atop head",
          "costume_accessories_materials": "Gray-black collar; modeled skin blocks contrast with silver neck hardware"
        },
        "layer_02_composition_space": "Isolated head/bust on white, nearly filling frame; no environmental layers",
        "layer_03_lighting_color_medium_surface": "Painted portrait with short strokes, crosshatching and stipple modeling; green-yellow face, dark hair and white ground; not asserted to be a photo",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#FDFDFD",
              "area_fraction": 0.219
            },
            {
              "hex": "#726F3E",
              "area_fraction": 0.148
            },
            {
              "hex": "#5E582C",
              "area_fraction": 0.128
            },
            {
              "hex": "#191815",
              "area_fraction": 0.128
            },
            {
              "hex": "#2D2E21",
              "area_fraction": 0.122
            },
            {
              "hex": "#444630",
              "area_fraction": 0.121
            },
            {
              "hex": "#A2A17A",
              "area_fraction": 0.093
            },
            {
              "hex": "#EFEFE7",
              "area_fraction": 0.041
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 333,
          "height": 500,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Tall rectangular flat forehead, heavy brow, half-lidded eyes, downturned mouth and square jaw; yellow-olive green skin, forehead scars and bilateral neck bolts",
          "hair": "Sparse flat black short hair with two pale metal clamps atop head",
          "costume_materials": "Gray-black collar; modeled skin blocks contrast with silver neck hardware"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Tall rectangular flat forehead, heavy brow, half-lidded eyes, downturned mouth and square jaw; yellow-olive green skin, forehead scars and bilateral neck bolts; Painted portrait with short strokes, crosshatching and stipple modeling; green-yellow face, dark hair and white ground; not asserted to be a photo",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Tall rectangular flat forehead, heavy brow, half-lidded eyes, downturned mouth and square jaw; yellow-olive green skin, forehead scars and bilateral neck bolts. Hair: Sparse flat black short hair with two pale metal clamps atop head. Costume/materials/accessories: Gray-black collar; modeled skin blocks contrast with silver neck hardware. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X113",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Green face, flat high forehead, head scars, smile, large ears, two metallic neck bolts",
          "hair": "Short flat black hair",
          "costume_accessories_materials": "Dark-brown blazer over black crewneck; cereal bowl and pink packaging are scene props"
        },
        "layer_02_composition_space": "Seated Frankenstein in kitchen/filming setup; bowl and clapper foreground, camera left and lamp right, character middle, cabinetry behind",
        "layer_03_lighting_color_medium_surface": "Warm brown-olive photographic/promotional film appearance with soft grain; green skin distinct from brown blazer, not generic black outerwear",
        "layer_04_text_graphic_frame": "Green/yellow-edged dark-shadowed GOON TOONS at top; Franken Berry on cereal box; clapper includes PROD. FRANKEN BERRY, SCENE TAKE ROLL and 5 12 3; smaller copy unclear",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#362812",
              "area_fraction": 0.168
            },
            {
              "hex": "#946532",
              "area_fraction": 0.146
            },
            {
              "hex": "#232414",
              "area_fraction": 0.125
            },
            {
              "hex": "#7B4D20",
              "area_fraction": 0.124
            },
            {
              "hex": "#141409",
              "area_fraction": 0.118
            },
            {
              "hex": "#A78B62",
              "area_fraction": 0.111
            },
            {
              "hex": "#52401C",
              "area_fraction": 0.109
            },
            {
              "hex": "#5A2C0E",
              "area_fraction": 0.1
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 915,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Green face, flat high forehead, head scars, smile, large ears, two metallic neck bolts",
          "hair": "Short flat black hair",
          "costume_materials": "Dark-brown blazer over black crewneck; cereal bowl and pink packaging are scene props"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Green face, flat high forehead, head scars, smile, large ears, two metallic neck bolts; Warm brown-olive photographic/promotional film appearance with soft grain; green skin distinct from brown blazer, not generic black outerwear",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Green face, flat high forehead, head scars, smile, large ears, two metallic neck bolts. Hair: Short flat black hair. Costume/materials/accessories: Dark-brown blazer over black crewneck; cereal bowl and pink packaging are scene props. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X114",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Gray-green patchwork face with broad dark-outlined forehead/cheek/neck panel seams; pale gray eyes",
          "hair": "Long black damp-looking separated strands and flyaways",
          "costume_accessories_materials": "Dark layered leather outfit with vertical chest straps/buckles, tall dark-teal lapel and dark shaggy fur shoulders"
        },
        "layer_02_composition_space": "Bust in dark interior, clear hair/shoulder outline",
        "layer_03_lighting_color_medium_surface": "Green-teal environment cast and bright hair rim; leather, fur and panel makeup are separate; seams divide large panels, not merely tiny scars",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#38543D",
              "area_fraction": 0.168
            },
            {
              "hex": "#0F1611",
              "area_fraction": 0.148
            },
            {
              "hex": "#1B231B",
              "area_fraction": 0.145
            },
            {
              "hex": "#121D17",
              "area_fraction": 0.117
            },
            {
              "hex": "#2C3A2A",
              "area_fraction": 0.117
            },
            {
              "hex": "#090D0B",
              "area_fraction": 0.11
            },
            {
              "hex": "#1C3428",
              "area_fraction": 0.107
            },
            {
              "hex": "#6B8C65",
              "area_fraction": 0.088
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 735,
          "height": 913,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Gray-green patchwork face with broad dark-outlined forehead/cheek/neck panel seams; pale gray eyes",
          "hair": "Long black damp-looking separated strands and flyaways",
          "costume_materials": "Dark layered leather outfit with vertical chest straps/buckles, tall dark-teal lapel and dark shaggy fur shoulders"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Gray-green patchwork face with broad dark-outlined forehead/cheek/neck panel seams; pale gray eyes; Green-teal environment cast and bright hair rim; leather, fur and panel makeup are separate; seams divide large panels, not merely tiny scars",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Gray-green patchwork face with broad dark-outlined forehead/cheek/neck panel seams; pale gray eyes. Hair: Long black damp-looking separated strands and flyaways. Costume/materials/accessories: Dark layered leather outfit with vertical chest straps/buckles, tall dark-teal lapel and dark shaggy fur shoulders. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X115",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Natural pink-gray weathered face, horizontal forehead staples and coarse neck/chest scars",
          "hair": "Short upright brown hair",
          "costume_accessories_materials": "Heavy black leather coat collar over cream partly unbuttoned Henley"
        },
        "layer_02_composition_space": "Tall narrow crop, character left, fragment of blonde woman's hair lower right; deep teal-black rear",
        "layer_03_lighting_color_medium_surface": "Photographic/promotional appearance, deep shadows and distressed fleck overlay; rigid leather versus soft inner shirt; added flecks are not skin texture",
        "layer_04_text_graphic_frame": "No clearly readable title",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0B0E10",
              "area_fraction": 0.158
            },
            {
              "hex": "#060808",
              "area_fraction": 0.138
            },
            {
              "hex": "#1B2125",
              "area_fraction": 0.13
            },
            {
              "hex": "#D8AE97",
              "area_fraction": 0.123
            },
            {
              "hex": "#423334",
              "area_fraction": 0.122
            },
            {
              "hex": "#876354",
              "area_fraction": 0.117
            },
            {
              "hex": "#080E11",
              "area_fraction": 0.11
            },
            {
              "hex": "#131113",
              "area_fraction": 0.1
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 374,
          "height": 930,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Natural pink-gray weathered face, horizontal forehead staples and coarse neck/chest scars",
          "hair": "Short upright brown hair",
          "costume_materials": "Heavy black leather coat collar over cream partly unbuttoned Henley"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Natural pink-gray weathered face, horizontal forehead staples and coarse neck/chest scars; Photographic/promotional appearance, deep shadows and distressed fleck overlay; rigid leather versus soft inner shirt; added flecks are not skin texture",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Natural pink-gray weathered face, horizontal forehead staples and coarse neck/chest scars. Hair: Short upright brown hair. Costume/materials/accessories: Heavy black leather coat collar over cream partly unbuttoned Henley. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X117",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale green skin, blue eyes, left/right forehead seams/staples and silver side-neck bolts",
          "hair": "Black frontal rolls and long waves with white/light-blonde bands beside forehead and along outer wave",
          "costume_accessories_materials": "Dark double-breasted blazer, thin ragged cream bandage-like underlayer, small hoop earrings"
        },
        "layer_02_composition_space": "Frontal bust with softly blurred warm-brown room behind",
        "layer_03_lighting_color_medium_surface": "Soft old-color photographic appearance, low-saturation green face and brown background; metal bolts bright and cloth soft; not unscarred white skin",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#191D1D",
              "area_fraction": 0.164
            },
            {
              "hex": "#2A2921",
              "area_fraction": 0.152
            },
            {
              "hex": "#A5A487",
              "area_fraction": 0.132
            },
            {
              "hex": "#060806",
              "area_fraction": 0.125
            },
            {
              "hex": "#77725B",
              "area_fraction": 0.122
            },
            {
              "hex": "#21221C",
              "area_fraction": 0.11
            },
            {
              "hex": "#444231",
              "area_fraction": 0.101
            },
            {
              "hex": "#121513",
              "area_fraction": 0.093
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 1104,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale green skin, blue eyes, left/right forehead seams/staples and silver side-neck bolts",
          "hair": "Black frontal rolls and long waves with white/light-blonde bands beside forehead and along outer wave",
          "costume_materials": "Dark double-breasted blazer, thin ragged cream bandage-like underlayer, small hoop earrings"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale green skin, blue eyes, left/right forehead seams/staples and silver side-neck bolts; Soft old-color photographic appearance, low-saturation green face and brown background; metal bolts bright and cloth soft; not unscarred white skin",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale green skin, blue eyes, left/right forehead seams/staples and silver side-neck bolts. Hair: Black frontal rolls and long waves with white/light-blonde bands beside forehead and along outer wave. Costume/materials/accessories: Dark double-breasted blazer, thin ragged cream bandage-like underlayer, small hoop earrings. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X118",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Vivid yellow-green makeup with mottled blue patches, purple eye shadow and red lips; black stitches around neck, spiderweb on right shoulder and seams on forearm",
          "hair": "High rolled black updo with white upper-left streak and red rose on right",
          "costume_accessories_materials": "Purple-black off-shoulder gathered dress with lace edging and cinched waist; petals, rolled hair and cloth folds differ"
        },
        "layer_02_composition_space": "Frontal waist-up with hands extending forward/down against gray",
        "layer_03_lighting_color_medium_surface": "Saturated green local subject color with soft gray background; shoulder/chest bright and cloth folds dark; no obvious large cheek seam, do not invent one",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#9FA69F",
              "area_fraction": 0.23
            },
            {
              "hex": "#0C090E",
              "area_fraction": 0.146
            },
            {
              "hex": "#828582",
              "area_fraction": 0.131
            },
            {
              "hex": "#281E1F",
              "area_fraction": 0.122
            },
            {
              "hex": "#9DB781",
              "area_fraction": 0.114
            },
            {
              "hex": "#B3BF9F",
              "area_fraction": 0.093
            },
            {
              "hex": "#4C5837",
              "area_fraction": 0.086
            },
            {
              "hex": "#909B8A",
              "area_fraction": 0.079
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 650,
          "height": 975,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Vivid yellow-green makeup with mottled blue patches, purple eye shadow and red lips; black stitches around neck, spiderweb on right shoulder and seams on forearm",
          "hair": "High rolled black updo with white upper-left streak and red rose on right",
          "costume_materials": "Purple-black off-shoulder gathered dress with lace edging and cinched waist; petals, rolled hair and cloth folds differ"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Vivid yellow-green makeup with mottled blue patches, purple eye shadow and red lips; black stitches around neck, spiderweb on right shoulder and seams on forearm; Saturated green local subject color with soft gray background; shoulder/chest bright and cloth folds dark; no obvious large cheek seam, do not invent one",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Vivid yellow-green makeup with mottled blue patches, purple eye shadow and red lips; black stitches around neck, spiderweb on right shoulder and seams on forearm. Hair: High rolled black updo with white upper-left streak and red rose on right. Costume/materials/accessories: Purple-black off-shoulder gathered dress with lace edging and cinched waist; petals, rolled hair and cloth folds differ. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p2-X119",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 2,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Mottled acid/olive-green skin, red right iris and milky-white left iris, heavy black-green eyes, forehead crack; silver staples following cheek/jaw/neck/chest incisions; wine-red lips",
          "hair": "Black blunt fringe and long waves with gray-white strands",
          "costume_accessories_materials": "Little dark garment edge visible, small hoop earring; chest metal is seam staples, not a chain necklace"
        },
        "layer_02_composition_space": "Very close head/neck/chest crop on pale lavender; forehead/eyes/mouth/seams readable in sequence",
        "layer_03_lighting_color_medium_surface": "Soft gray-purple ground contrasts with green face and red lips; eyelashes, staples and cracked makeup clear; not ordinary smooth green makeup",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#C8C1E3",
              "area_fraction": 0.291
            },
            {
              "hex": "#9FA77A",
              "area_fraction": 0.168
            },
            {
              "hex": "#0B0D12",
              "area_fraction": 0.133
            },
            {
              "hex": "#222428",
              "area_fraction": 0.121
            },
            {
              "hex": "#464E4C",
              "area_fraction": 0.119
            },
            {
              "hex": "#777F68",
              "area_fraction": 0.116
            },
            {
              "hex": "#CDCBD1",
              "area_fraction": 0.03
            },
            {
              "hex": "#C2BBD2",
              "area_fraction": 0.022
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 735,
          "height": 958,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Mottled acid/olive-green skin, red right iris and milky-white left iris, heavy black-green eyes, forehead crack; silver staples following cheek/jaw/neck/chest incisions; wine-red lips",
          "hair": "Black blunt fringe and long waves with gray-white strands",
          "costume_materials": "Little dark garment edge visible, small hoop earring; chest metal is seam staples, not a chain necklace"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Mottled acid/olive-green skin, red right iris and milky-white left iris, heavy black-green eyes, forehead crack; silver staples following cheek/jaw/neck/chest incisions; wine-red lips; Soft gray-purple ground contrasts with green face and red lips; eyelashes, staples and cracked makeup clear; not ordinary smooth green makeup",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Mottled acid/olive-green skin, red right iris and milky-white left iris, heavy black-green eyes, forehead crack; silver staples following cheek/jaw/neck/chest incisions; wine-red lips. Hair: Black blunt fringe and long waves with gray-white strands. Costume/materials/accessories: Little dark garment edge visible, small hoop earring; chest metal is seam staples, not a chain necklace. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X126",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Dirty chalk-white makeup, broad brown-purple eye circles, green moss-like marks on cheek/neck/hands",
          "hair": "Messy green wig with fine flyaways",
          "costume_accessories_materials": "Dirty cream-black wide-striped suit/trousers; stained deep-red shirt; gold watches on both wrists and rings; black-white striped underwear held in front is gag prop"
        },
        "layer_02_composition_space": "Nearly full-body frontal, hands hold prop at abdomen; pale pink wall with hard rear-left shadow",
        "layer_03_lighting_color_medium_surface": "Direct-flash hard-shadow appearance; costume grime/cloth texture visible; small red-green accents within black-white stripes; face is not uniformly white",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#EAE1E7",
              "area_fraction": 0.154
            },
            {
              "hex": "#EDE6EA",
              "area_fraction": 0.146
            },
            {
              "hex": "#2D1C21",
              "area_fraction": 0.131
            },
            {
              "hex": "#E4DDE1",
              "area_fraction": 0.127
            },
            {
              "hex": "#DED6D8",
              "area_fraction": 0.124
            },
            {
              "hex": "#614E48",
              "area_fraction": 0.12
            },
            {
              "hex": "#E8DFE5",
              "area_fraction": 0.108
            },
            {
              "hex": "#B2A89A",
              "area_fraction": 0.09
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 736,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Dirty chalk-white makeup, broad brown-purple eye circles, green moss-like marks on cheek/neck/hands",
          "hair": "Messy green wig with fine flyaways",
          "costume_materials": "Dirty cream-black wide-striped suit/trousers; stained deep-red shirt; gold watches on both wrists and rings; black-white striped underwear held in front is gag prop"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Dirty chalk-white makeup, broad brown-purple eye circles, green moss-like marks on cheek/neck/hands; Direct-flash hard-shadow appearance; costume grime/cloth texture visible; small red-green accents within black-white stripes; face is not uniformly white",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Dirty chalk-white makeup, broad brown-purple eye circles, green moss-like marks on cheek/neck/hands. Hair: Messy green wig with fine flyaways. Costume/materials/accessories: Dirty cream-black wide-striped suit/trousers; stained deep-red shirt; gold watches on both wrists and rings; black-white striped underwear held in front is gag prop. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X127",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Exaggerated large eyes, white face with broad black eye circles and stitched mouth",
          "hair": "Large fluffy pale-green curled/spiky hair",
          "costume_accessories_materials": "Black-white wide-striped jacket, white shirt and black tie; slender spread hands"
        },
        "layer_02_composition_space": "Cartoon-proportioned large-head bust, tilted head and spread hands; gray-blue manor/lawn rear",
        "layer_03_lighting_color_medium_surface": "Three-dimensional/digital character-render appearance, actual production unknown; smooth shaped blocks and large eyes; cool gray-blue rear and pale-green hair; undershirt is not red",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#181820",
              "area_fraction": 0.145
            },
            {
              "hex": "#8A968B",
              "area_fraction": 0.135
            },
            {
              "hex": "#1B2728",
              "area_fraction": 0.13
            },
            {
              "hex": "#394F49",
              "area_fraction": 0.127
            },
            {
              "hex": "#C3C2BF",
              "area_fraction": 0.122
            },
            {
              "hex": "#2B3238",
              "area_fraction": 0.119
            },
            {
              "hex": "#566C66",
              "area_fraction": 0.116
            },
            {
              "hex": "#0F1119",
              "area_fraction": 0.106
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 449,
          "height": 449,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Exaggerated large eyes, white face with broad black eye circles and stitched mouth",
          "hair": "Large fluffy pale-green curled/spiky hair",
          "costume_materials": "Black-white wide-striped jacket, white shirt and black tie; slender spread hands"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Exaggerated large eyes, white face with broad black eye circles and stitched mouth; Three-dimensional/digital character-render appearance, actual production unknown; smooth shaped blocks and large eyes; cool gray-blue rear and pale-green hair; undershirt is not red",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Exaggerated large eyes, white face with broad black eye circles and stitched mouth. Hair: Large fluffy pale-green curled/spiky hair. Costume/materials/accessories: Black-white wide-striped jacket, white shirt and black tie; slender spread hands. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X128",
      "answer_id": "q1-nerd",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "White face, magenta eye circles, black lips, olive moss marks on cheek/neck",
          "hair": "Long green curls and fringe",
          "costume_accessories_materials": "White collar/black tie; black-white horizontal sleeve stripes and vertical trouser stripes; black lace/mesh corset with silver front fasteners; asymmetric shirt tails"
        },
        "layer_02_composition_space": "Nearly full-body against pale wall, hands at waist; layered shirt tails and trousers",
        "layer_03_lighting_color_medium_surface": "Soft pale studio/interior appearance; black-white stripes, green hair and magenta eyes; mesh, shirt and trousers retain distinct materials",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#AEB1B7",
              "area_fraction": 0.17
            },
            {
              "hex": "#0F1012",
              "area_fraction": 0.156
            },
            {
              "hex": "#C3C7CC",
              "area_fraction": 0.141
            },
            {
              "hex": "#C9CFD7",
              "area_fraction": 0.13
            },
            {
              "hex": "#737652",
              "area_fraction": 0.113
            },
            {
              "hex": "#B9BCC1",
              "area_fraction": 0.106
            },
            {
              "hex": "#A5A7A8",
              "area_fraction": 0.095
            },
            {
              "hex": "#37392A",
              "area_fraction": 0.088
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "White face, magenta eye circles, black lips, olive moss marks on cheek/neck",
          "hair": "Long green curls and fringe",
          "costume_materials": "White collar/black tie; black-white horizontal sleeve stripes and vertical trouser stripes; black lace/mesh corset with silver front fasteners; asymmetric shirt tails"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "White face, magenta eye circles, black lips, olive moss marks on cheek/neck; Soft pale studio/interior appearance; black-white stripes, green hair and magenta eyes; mesh, shirt and trousers retain distinct materials",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: White face, magenta eye circles, black lips, olive moss marks on cheek/neck. Hair: Long green curls and fringe. Costume/materials/accessories: White collar/black tie; black-white horizontal sleeve stripes and vertical trouser stripes; black lace/mesh corset with silver front fasteners; asymmetric shirt tails. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X133",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Uneven pale-white face, smudged dark eyes and reddish lips, metal teeth; script forehead tattoo, eye tear mark, neck tattoo and tooth-mouth tattoo on hand",
          "hair": "Bright green short slicked-back hair",
          "costume_accessories_materials": "Cream subtly striped silky open shirt, black suspenders, multiple silver chains/watch/chunky rings"
        },
        "layer_02_composition_space": "Half-body, hand at chin, amber bar rear; rounded screenshot corners and painted UI concealment upper left",
        "layer_03_lighting_color_medium_surface": "Warm amber cinematic appearance; pinpoint silver highlights and soft shirt sheen; tattoos are designs, not illumination",
        "layer_04_text_graphic_frame": "Forehead script belongs to makeup/design but not fully legible; rounded screenshot/painted UI layer excluded",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#804623",
              "area_fraction": 0.148
            },
            {
              "hex": "#BB8A5E",
              "area_fraction": 0.147
            },
            {
              "hex": "#925429",
              "area_fraction": 0.134
            },
            {
              "hex": "#B96E37",
              "area_fraction": 0.125
            },
            {
              "hex": "#2D2115",
              "area_fraction": 0.124
            },
            {
              "hex": "#966944",
              "area_fraction": 0.11
            },
            {
              "hex": "#CFAD87",
              "area_fraction": 0.109
            },
            {
              "hex": "#543A22",
              "area_fraction": 0.103
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 724,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Uneven pale-white face, smudged dark eyes and reddish lips, metal teeth; script forehead tattoo, eye tear mark, neck tattoo and tooth-mouth tattoo on hand",
          "hair": "Bright green short slicked-back hair",
          "costume_materials": "Cream subtly striped silky open shirt, black suspenders, multiple silver chains/watch/chunky rings"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Uneven pale-white face, smudged dark eyes and reddish lips, metal teeth; script forehead tattoo, eye tear mark, neck tattoo and tooth-mouth tattoo on hand; Warm amber cinematic appearance; pinpoint silver highlights and soft shirt sheen; tattoos are designs, not illumination",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Uneven pale-white face, smudged dark eyes and reddish lips, metal teeth; script forehead tattoo, eye tear mark, neck tattoo and tooth-mouth tattoo on hand. Hair: Bright green short slicked-back hair. Costume/materials/accessories: Cream subtly striped silky open shirt, black suspenders, multiple silver chains/watch/chunky rings. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X134",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Worn white makeup, black smudged eyes, red extended scar-like smile",
          "hair": "Medium-length dirty brown-green waves",
          "costume_accessories_materials": "Long purple overcoat, green waistcoat, dark patterned inner collar/tie, purple leather gloves and pinstriped trousers"
        },
        "layer_02_composition_space": "Upper body leaning forward from slightly high view against flat gray-blue; small narrow held item at lower edge unidentified",
        "layer_03_lighting_color_medium_surface": "Patchy white makeup rather than uniform plastic; subdued purple-green cloth; soft even light; coarse fabric distinct from leather gloves",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#8990AA",
              "area_fraction": 0.232
            },
            {
              "hex": "#1F1B34",
              "area_fraction": 0.149
            },
            {
              "hex": "#32244E",
              "area_fraction": 0.137
            },
            {
              "hex": "#070810",
              "area_fraction": 0.133
            },
            {
              "hex": "#140F27",
              "area_fraction": 0.106
            },
            {
              "hex": "#817E93",
              "area_fraction": 0.09
            },
            {
              "hex": "#4F4C56",
              "area_fraction": 0.089
            },
            {
              "hex": "#ACAFBD",
              "area_fraction": 0.064
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Worn white makeup, black smudged eyes, red extended scar-like smile",
          "hair": "Medium-length dirty brown-green waves",
          "costume_materials": "Long purple overcoat, green waistcoat, dark patterned inner collar/tie, purple leather gloves and pinstriped trousers"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Worn white makeup, black smudged eyes, red extended scar-like smile; Patchy white makeup rather than uniform plastic; subdued purple-green cloth; soft even light; coarse fabric distinct from leather gloves",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Worn white makeup, black smudged eyes, red extended scar-like smile. Hair: Medium-length dirty brown-green waves. Costume/materials/accessories: Long purple overcoat, green waistcoat, dark patterned inner collar/tie, purple leather gloves and pinstriped trousers. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X135",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "White makeup, blue diamond tears above/below eyes, small high red curved brows, red nose and extended red smile",
          "hair": "Dark green shoulder-length slicked waves",
          "costume_accessories_materials": "Dull brick-red jacket, mustard waistcoat and teal patterned collared shirt"
        },
        "layer_02_composition_space": "Waist-up relaxed partly sideways seated posture, blurred teal-gray street rear",
        "layer_03_lighting_color_medium_surface": "Soft daylight film-frame appearance; red-yellow-teal clothing are intrinsic colors; makeup has edges and wear, rear soft",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#3C5250",
              "area_fraction": 0.171
            },
            {
              "hex": "#6E382D",
              "area_fraction": 0.161
            },
            {
              "hex": "#883D34",
              "area_fraction": 0.126
            },
            {
              "hex": "#9A774E",
              "area_fraction": 0.125
            },
            {
              "hex": "#AFA9A3",
              "area_fraction": 0.123
            },
            {
              "hex": "#303E39",
              "area_fraction": 0.121
            },
            {
              "hex": "#312D28",
              "area_fraction": 0.102
            },
            {
              "hex": "#8F5847",
              "area_fraction": 0.071
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "White makeup, blue diamond tears above/below eyes, small high red curved brows, red nose and extended red smile",
          "hair": "Dark green shoulder-length slicked waves",
          "costume_materials": "Dull brick-red jacket, mustard waistcoat and teal patterned collared shirt"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "White makeup, blue diamond tears above/below eyes, small high red curved brows, red nose and extended red smile; Soft daylight film-frame appearance; red-yellow-teal clothing are intrinsic colors; makeup has edges and wear, rear soft",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: White makeup, blue diamond tears above/below eyes, small high red curved brows, red nose and extended red smile. Hair: Dark green shoulder-length slicked waves. Costume/materials/accessories: Dull brick-red jacket, mustard waistcoat and teal patterned collared shirt. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X136",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Tall white bald forehead, fine black curved brows/eyeliner, round red nose, dark extended smile lines and red mouth",
          "hair": "Frizzy red side hair with bare crown",
          "costume_accessories_materials": "Large white ruff, jewel-purple/green patchwork-diamond satin clown outfit and purple gloves"
        },
        "layer_02_composition_space": "Bust with glove supporting cheek, white table front and tiled pool wall rear",
        "layer_03_lighting_color_medium_surface": "Low-definition archival-frame appearance, soft grainy contours; bright white face and colored local satin highlights; no fabricated camera or exact date",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#949592",
              "area_fraction": 0.17
            },
            {
              "hex": "#16121A",
              "area_fraction": 0.158
            },
            {
              "hex": "#82847C",
              "area_fraction": 0.149
            },
            {
              "hex": "#8E8C88",
              "area_fraction": 0.13
            },
            {
              "hex": "#283838",
              "area_fraction": 0.127
            },
            {
              "hex": "#601019",
              "area_fraction": 0.102
            },
            {
              "hex": "#9FA1A1",
              "area_fraction": 0.095
            },
            {
              "hex": "#7A5C59",
              "area_fraction": 0.07
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 485,
          "height": 606,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Tall white bald forehead, fine black curved brows/eyeliner, round red nose, dark extended smile lines and red mouth",
          "hair": "Frizzy red side hair with bare crown",
          "costume_materials": "Large white ruff, jewel-purple/green patchwork-diamond satin clown outfit and purple gloves"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Tall white bald forehead, fine black curved brows/eyeliner, round red nose, dark extended smile lines and red mouth; Low-definition archival-frame appearance, soft grainy contours; bright white face and colored local satin highlights; no fabricated camera or exact date",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Tall white bald forehead, fine black curved brows/eyeliner, round red nose, dark extended smile lines and red mouth. Hair: Frizzy red side hair with bare crown. Costume/materials/accessories: Large white ruff, jewel-purple/green patchwork-diamond satin clown outfit and purple gloves. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X137",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "High white forehead, yellow eyes, red curved lines from mouth through eyes to forehead, red nose",
          "hair": "Orange-red flared side rolls and central rising tuft",
          "costume_accessories_materials": "Aged ivory layered accordion ruff, large puff shoulders/sleeves with fine red piping; three fuzzy red chest pompoms, fitted waist and gathered skirt, pale gloves; red balloon optional"
        },
        "layer_02_composition_space": "Nearly full-body, large red balloon upper left and fine string foreground; gray plain rear",
        "layer_03_lighting_color_medium_surface": "Soft even light; lightly soiled/worn cloth and folding, red pompoms against ivory pleats; glossy balloon differs from diffuse cotton",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#8F9095",
              "area_fraction": 0.166
            },
            {
              "hex": "#BAB5B5",
              "area_fraction": 0.146
            },
            {
              "hex": "#9C989A",
              "area_fraction": 0.132
            },
            {
              "hex": "#D3D1D1",
              "area_fraction": 0.132
            },
            {
              "hex": "#49302D",
              "area_fraction": 0.119
            },
            {
              "hex": "#A12A37",
              "area_fraction": 0.107
            },
            {
              "hex": "#908487",
              "area_fraction": 0.101
            },
            {
              "hex": "#736E6E",
              "area_fraction": 0.097
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "High white forehead, yellow eyes, red curved lines from mouth through eyes to forehead, red nose",
          "hair": "Orange-red flared side rolls and central rising tuft",
          "costume_materials": "Aged ivory layered accordion ruff, large puff shoulders/sleeves with fine red piping; three fuzzy red chest pompoms, fitted waist and gathered skirt, pale gloves; red balloon optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "High white forehead, yellow eyes, red curved lines from mouth through eyes to forehead, red nose; Soft even light; lightly soiled/worn cloth and folding, red pompoms against ivory pleats; glossy balloon differs from diffuse cotton",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: High white forehead, yellow eyes, red curved lines from mouth through eyes to forehead, red nose. Hair: Orange-red flared side rolls and central rising tuft. Costume/materials/accessories: Aged ivory layered accordion ruff, large puff shoulders/sleeves with fine red piping; three fuzzy red chest pompoms, fitted waist and gathered skirt, pale gloves; red balloon optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X140",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Green prosthetic face with oversized white grin and exaggerated cheek/jaw",
          "hair": "Mostly covered by hat",
          "costume_accessories_materials": "Mustard broad-shouldered matching suit/trousers, mustard fedora with black band/feather; pale-blue striped shirt; black-white large circle/geometric tie and pocket square"
        },
        "layer_02_composition_space": "Frontal half-body in blue tiled room; upper-left mirror reflects back of same figure, not extra person",
        "layer_03_lighting_color_medium_surface": "Cool blue rear versus yellow costume/green face; matte felt, shirt weave and facial prosthetic differ; soft film-frame contour",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#4D5661",
              "area_fraction": 0.174
            },
            {
              "hex": "#745630",
              "area_fraction": 0.163
            },
            {
              "hex": "#624826",
              "area_fraction": 0.143
            },
            {
              "hex": "#444649",
              "area_fraction": 0.129
            },
            {
              "hex": "#7387A0",
              "area_fraction": 0.119
            },
            {
              "hex": "#43392C",
              "area_fraction": 0.112
            },
            {
              "hex": "#262222",
              "area_fraction": 0.086
            },
            {
              "hex": "#68645F",
              "area_fraction": 0.074
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 529,
          "height": 768,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Green prosthetic face with oversized white grin and exaggerated cheek/jaw",
          "hair": "Mostly covered by hat",
          "costume_materials": "Mustard broad-shouldered matching suit/trousers, mustard fedora with black band/feather; pale-blue striped shirt; black-white large circle/geometric tie and pocket square"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Green prosthetic face with oversized white grin and exaggerated cheek/jaw; Cool blue rear versus yellow costume/green face; matte felt, shirt weave and facial prosthetic differ; soft film-frame contour",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Green prosthetic face with oversized white grin and exaggerated cheek/jaw. Hair: Mostly covered by hat. Costume/materials/accessories: Mustard broad-shouldered matching suit/trousers, mustard fedora with black band/feather; pale-blue striped shirt; black-white large circle/geometric tie and pocket square. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X141",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Bright green smooth prosthetic face and broad white-toothed grin",
          "hair": "Little visible hair under broad black beret",
          "costume_accessories_materials": "Red tied neck scarf and navy-white horizontally striped sleeveless tank"
        },
        "layer_02_composition_space": "Side-oriented close bust with dark nighttime leaves behind; large face, cropped shoulders",
        "layer_03_lighting_color_medium_surface": "Warm green face versus dark rear; grain, dust and old scratches visible; shirt is not arbitrary geometric pattern",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#353136",
              "area_fraction": 0.205
            },
            {
              "hex": "#A3935F",
              "area_fraction": 0.15
            },
            {
              "hex": "#302D32",
              "area_fraction": 0.131
            },
            {
              "hex": "#B8AB8B",
              "area_fraction": 0.118
            },
            {
              "hex": "#474E4A",
              "area_fraction": 0.113
            },
            {
              "hex": "#8A7254",
              "area_fraction": 0.102
            },
            {
              "hex": "#2C272D",
              "area_fraction": 0.1
            },
            {
              "hex": "#473538",
              "area_fraction": 0.081
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 1080,
          "height": 1133,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Bright green smooth prosthetic face and broad white-toothed grin",
          "hair": "Little visible hair under broad black beret",
          "costume_materials": "Red tied neck scarf and navy-white horizontally striped sleeveless tank"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Bright green smooth prosthetic face and broad white-toothed grin; Warm green face versus dark rear; grain, dust and old scratches visible; shirt is not arbitrary geometric pattern",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Bright green smooth prosthetic face and broad white-toothed grin. Hair: Little visible hair under broad black beret. Costume/materials/accessories: Red tied neck scarf and navy-white horizontally striped sleeveless tank. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X143",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Natural pale freckled face, watery eyes/pink under-eyes, tense broad toothy smile",
          "hair": "Dark center-parted short braids folded under ears, two white crocheted bows",
          "costume_accessories_materials": "Only a small turquoise collar visible; no red dress evidence in this image"
        },
        "layer_02_composition_space": "Horizontal extremely close face against wood-brown/cream door; bows close to side edges",
        "layer_03_lighting_color_medium_surface": "Warm old-film-frame appearance with soft low-resolution facial detail; white bows and small turquoise collar accent",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#735355",
              "area_fraction": 0.151
            },
            {
              "hex": "#201817",
              "area_fraction": 0.142
            },
            {
              "hex": "#120D0C",
              "area_fraction": 0.142
            },
            {
              "hex": "#683526",
              "area_fraction": 0.127
            },
            {
              "hex": "#16171D",
              "area_fraction": 0.127
            },
            {
              "hex": "#887373",
              "area_fraction": 0.12
            },
            {
              "hex": "#423233",
              "area_fraction": 0.104
            },
            {
              "hex": "#3A1E18",
              "area_fraction": 0.088
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 740,
          "height": 529,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Natural pale freckled face, watery eyes/pink under-eyes, tense broad toothy smile",
          "hair": "Dark center-parted short braids folded under ears, two white crocheted bows",
          "costume_materials": "Only a small turquoise collar visible; no red dress evidence in this image"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Natural pale freckled face, watery eyes/pink under-eyes, tense broad toothy smile; Warm old-film-frame appearance with soft low-resolution facial detail; white bows and small turquoise collar accent",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Natural pale freckled face, watery eyes/pink under-eyes, tense broad toothy smile. Hair: Dark center-parted short braids folded under ears, two white crocheted bows. Costume/materials/accessories: Only a small turquoise collar visible; no red dress evidence in this image. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X144",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Natural face with light makeup",
          "hair": "Dark center-parted braids/back updo and large blue-gray rear bow",
          "costume_accessories_materials": "Burgundy high-round-neck button-front dress; vertical lace/embroidered chest panels, puff shoulders and fitted elbow cuffs, gathered waist skirt"
        },
        "layer_02_composition_space": "Almost full-body to below knees; finger near mouth and wood handle across waist; red barn and pale gray-white sky behind",
        "layer_03_lighting_color_medium_surface": "Soft outdoors; burgundy garment dominates, pale sky/red wall secondary; gravity folds; original hand action not bound to character",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#FDFDFD",
              "area_fraction": 0.271
            },
            {
              "hex": "#971F2C",
              "area_fraction": 0.164
            },
            {
              "hex": "#700F1B",
              "area_fraction": 0.153
            },
            {
              "hex": "#891122",
              "area_fraction": 0.123
            },
            {
              "hex": "#3F1312",
              "area_fraction": 0.117
            },
            {
              "hex": "#B5ABA5",
              "area_fraction": 0.091
            },
            {
              "hex": "#FAFDFC",
              "area_fraction": 0.067
            },
            {
              "hex": "#FEFEFE",
              "area_fraction": 0.014
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 432,
          "height": 767,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Natural face with light makeup",
          "hair": "Dark center-parted braids/back updo and large blue-gray rear bow",
          "costume_materials": "Burgundy high-round-neck button-front dress; vertical lace/embroidered chest panels, puff shoulders and fitted elbow cuffs, gathered waist skirt"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Natural face with light makeup; Soft outdoors; burgundy garment dominates, pale sky/red wall secondary; gravity folds; original hand action not bound to character",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Natural face with light makeup. Hair: Dark center-parted braids/back updo and large blue-gray rear bow. Costume/materials/accessories: Burgundy high-round-neck button-front dress; vertical lace/embroidered chest panels, puff shoulders and fitted elbow cuffs, gathered waist skirt. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X145",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale freckled/flushed face, black mascara tear streaks and broad toothy smile",
          "hair": "Brown double braids with red ribbon",
          "costume_accessories_materials": "Bright-red puff-sleeve button-front dress; axe behind back optional"
        },
        "layer_02_composition_space": "Central half-body; yellow wheat field/scarecrow and cyan sky rear; beige paper border and strong central cross-fold",
        "layer_03_lighting_color_medium_surface": "Saturated red-yellow-cyan; aged print/film-poster processing with stains, edge wear and fold layer; not merely warm sepia",
        "layer_04_text_graphic_frame": "Lower-right cartoon mug sticker reads IQ120; small Cyrillic unreadable; unrelated added sticker",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#D1E7DE",
              "area_fraction": 0.156
            },
            {
              "hex": "#22C0DD",
              "area_fraction": 0.146
            },
            {
              "hex": "#C51B1F",
              "area_fraction": 0.136
            },
            {
              "hex": "#511913",
              "area_fraction": 0.132
            },
            {
              "hex": "#73D1E1",
              "area_fraction": 0.129
            },
            {
              "hex": "#A87D42",
              "area_fraction": 0.125
            },
            {
              "hex": "#4E6433",
              "area_fraction": 0.105
            },
            {
              "hex": "#CFCA8E",
              "area_fraction": 0.073
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale freckled/flushed face, black mascara tear streaks and broad toothy smile",
          "hair": "Brown double braids with red ribbon",
          "costume_materials": "Bright-red puff-sleeve button-front dress; axe behind back optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale freckled/flushed face, black mascara tear streaks and broad toothy smile; Saturated red-yellow-cyan; aged print/film-poster processing with stains, edge wear and fold layer; not merely warm sepia",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale freckled/flushed face, black mascara tear streaks and broad toothy smile. Hair: Brown double braids with red ribbon. Costume/materials/accessories: Bright-red puff-sleeve button-front dress; axe behind back optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X147",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "White makeup, black lips/small dark nose, fine red lines past eyes to forehead, red irises",
          "hair": "Tightly center-parted double braids with white rose ties",
          "costume_accessories_materials": "Large aged-ivory ruff, worn white puff sleeves, white gloves with black stitching, heavy chain wrist bracelets, pale lower stockings"
        },
        "layer_02_composition_space": "Crouched/seated, elbows on knees and folded hands below chin; soft gray rear; no definite doll visible",
        "layer_03_lighting_color_medium_surface": "Selective low saturation: gray/white/black dominate with small red eyes/lines; soft deep shadows, clear pleat/chain layering",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#444341",
              "area_fraction": 0.132
            },
            {
              "hex": "#B1B0B0",
              "area_fraction": 0.132
            },
            {
              "hex": "#7A7674",
              "area_fraction": 0.13
            },
            {
              "hex": "#0F0C0C",
              "area_fraction": 0.124
            },
            {
              "hex": "#949190",
              "area_fraction": 0.123
            },
            {
              "hex": "#5E5C5A",
              "area_fraction": 0.121
            },
            {
              "hex": "#D9D9D9",
              "area_fraction": 0.121
            },
            {
              "hex": "#2B2927",
              "area_fraction": 0.118
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "White makeup, black lips/small dark nose, fine red lines past eyes to forehead, red irises",
          "hair": "Tightly center-parted double braids with white rose ties",
          "costume_materials": "Large aged-ivory ruff, worn white puff sleeves, white gloves with black stitching, heavy chain wrist bracelets, pale lower stockings"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "White makeup, black lips/small dark nose, fine red lines past eyes to forehead, red irises; Selective low saturation: gray/white/black dominate with small red eyes/lines; soft deep shadows, clear pleat/chain layering",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: White makeup, black lips/small dark nose, fine red lines past eyes to forehead, red irises. Hair: Tightly center-parted double braids with white rose ties. Costume/materials/accessories: Large aged-ivory ruff, worn white puff sleeves, white gloves with black stitching, heavy chain wrist bracelets, pale lower stockings. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X148",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "White face with freckled red spatter, yellow irises, sculpted red brows, long black lashes; red face lines across eyes toward forehead and mouth; nose hoop, dark-red lips/extended black smile",
          "hair": "Long center-parted red waves",
          "costume_accessories_materials": "White rosette/lace collar and front ribbon, white off-shoulder puff sleeves, red chest drip makeup; partial red balloon upper right"
        },
        "layer_02_composition_space": "Close bust on pale pink-gray; hair encloses sides and chest/collar below",
        "layer_03_lighting_color_medium_surface": "Bright soft/flash-like appearance; pale bright face contrasts with red hair/lips and yellow eyes; red makeup is not environmental light",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#9F8C89",
              "area_fraction": 0.179
            },
            {
              "hex": "#662F29",
              "area_fraction": 0.149
            },
            {
              "hex": "#825D50",
              "area_fraction": 0.137
            },
            {
              "hex": "#4C2822",
              "area_fraction": 0.128
            },
            {
              "hex": "#C5BAB6",
              "area_fraction": 0.119
            },
            {
              "hex": "#3D1E16",
              "area_fraction": 0.111
            },
            {
              "hex": "#8F312E",
              "area_fraction": 0.098
            },
            {
              "hex": "#9F6F61",
              "area_fraction": 0.08
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 839,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "White face with freckled red spatter, yellow irises, sculpted red brows, long black lashes; red face lines across eyes toward forehead and mouth; nose hoop, dark-red lips/extended black smile",
          "hair": "Long center-parted red waves",
          "costume_materials": "White rosette/lace collar and front ribbon, white off-shoulder puff sleeves, red chest drip makeup; partial red balloon upper right"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "White face with freckled red spatter, yellow irises, sculpted red brows, long black lashes; red face lines across eyes toward forehead and mouth; nose hoop, dark-red lips/extended black smile; Bright soft/flash-like appearance; pale bright face contrasts with red hair/lips and yellow eyes; red makeup is not environmental light",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: White face with freckled red spatter, yellow irises, sculpted red brows, long black lashes; red face lines across eyes toward forehead and mouth; nose hoop, dark-red lips/extended black smile. Hair: Long center-parted red waves. Costume/materials/accessories: White rosette/lace collar and front ribbon, white off-shoulder puff sleeves, red chest drip makeup; partial red balloon upper right. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X150",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale face with strong cheek/nose contour, high dark brows, red smoky eyes, long lashes and glossy red lips",
          "hair": "Sculpted short curls, white on left and black on right",
          "costume_accessories_materials": "Red round earrings, fluffy long white-black spotted fur broad collar, glossy red long gloves, black neck scarf; long cigarette holder optional"
        },
        "layer_02_composition_space": "Close bust, hand supports face, holder diagonal upper left and smoke rear layer",
        "layer_03_lighting_color_medium_surface": "Painterly/heavily retouched fashion-portrait appearance, actual production unknown; fur fibers and softened face, low-contrast rear; red-white-black dominate",
        "layer_04_text_graphic_frame": "Faint lower-central @tonybamber signature excluded",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#1A1919",
              "area_fraction": 0.207
            },
            {
              "hex": "#24211E",
              "area_fraction": 0.166
            },
            {
              "hex": "#171617",
              "area_fraction": 0.145
            },
            {
              "hex": "#B8AE97",
              "area_fraction": 0.13
            },
            {
              "hex": "#322924",
              "area_fraction": 0.111
            },
            {
              "hex": "#6D6351",
              "area_fraction": 0.11
            },
            {
              "hex": "#161415",
              "area_fraction": 0.082
            },
            {
              "hex": "#361817",
              "area_fraction": 0.048
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 735,
          "height": 973,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale face with strong cheek/nose contour, high dark brows, red smoky eyes, long lashes and glossy red lips",
          "hair": "Sculpted short curls, white on left and black on right",
          "costume_materials": "Red round earrings, fluffy long white-black spotted fur broad collar, glossy red long gloves, black neck scarf; long cigarette holder optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale face with strong cheek/nose contour, high dark brows, red smoky eyes, long lashes and glossy red lips; Painterly/heavily retouched fashion-portrait appearance, actual production unknown; fur fibers and softened face, low-contrast rear; red-white-black dominate",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale face with strong cheek/nose contour, high dark brows, red smoky eyes, long lashes and glossy red lips. Hair: Sculpted short curls, white on left and black on right. Costume/materials/accessories: Red round earrings, fluffy long white-black spotted fur broad collar, glossy red long gloves, black neck scarf; long cigarette holder optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X151",
      "answer_id": "q1-artist",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Pale face, high brows, sharp long wing eyeliner and red lips",
          "hair": "Short split-color curled bob/fringe, black on left and white on right, opposite to X150",
          "costume_accessories_materials": "Glossy fitted patent-black button-front bodice with pale grid/seam topstitch, large black circular buttons; exaggerated puff shoulders, black ribbon openwork/lacing, pale patterned high collar, small earrings"
        },
        "layer_02_composition_space": "Tall frame with substantial headroom; seated at desk, arms spread; pale office rear",
        "layer_03_lighting_color_medium_surface": "White interior overhead illumination, reflective patent-black surfaces; glossy garment must not become matte cloth; black-white hair and red lips accents",
        "layer_04_text_graphic_frame": "No clearly readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#ACAEA3",
              "area_fraction": 0.166
            },
            {
              "hex": "#2C2B2B",
              "area_fraction": 0.13
            },
            {
              "hex": "#07060B",
              "area_fraction": 0.128
            },
            {
              "hex": "#161417",
              "area_fraction": 0.125
            },
            {
              "hex": "#B9BBB0",
              "area_fraction": 0.123
            },
            {
              "hex": "#4E4B49",
              "area_fraction": 0.122
            },
            {
              "hex": "#E1E1D7",
              "area_fraction": 0.112
            },
            {
              "hex": "#8C847B",
              "area_fraction": 0.092
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 621,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Pale face, high brows, sharp long wing eyeliner and red lips",
          "hair": "Short split-color curled bob/fringe, black on left and white on right, opposite to X150",
          "costume_materials": "Glossy fitted patent-black button-front bodice with pale grid/seam topstitch, large black circular buttons; exaggerated puff shoulders, black ribbon openwork/lacing, pale patterned high collar, small earrings"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Pale face, high brows, sharp long wing eyeliner and red lips; White interior overhead illumination, reflective patent-black surfaces; glossy garment must not become matte cloth; black-white hair and red lips accents",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Pale face, high brows, sharp long wing eyeliner and red lips. Hair: Short split-color curled bob/fringe, black on left and white on right, opposite to X150. Costume/materials/accessories: Glossy fitted patent-black button-front bodice with pale grid/seam topstitch, large black circular buttons; exaggerated puff shoulders, black ribbon openwork/lacing, pale patterned high collar, small earrings. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X154",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Gray-ivory aged rigid mask, empty black eyes, raised nose, expressionless closed mouth, pits/cracks",
          "hair": "Short swept-back slightly messy brown hair",
          "costume_accessories_materials": "Thick gray-blue work coverall with raised collar, front zip and paired chest pockets; raised shoulder-side knife optional"
        },
        "layer_02_composition_space": "Nearly knee-length full-body crop; knife extends left; nighttime bushes in layered depth; strong bright edge behind head",
        "layer_03_lighting_color_medium_surface": "Cool blue night appearance with rear/side rim lighting hair/leaves; dark mask side/pits; coarse cloth and bright metal blade differ",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#303D43",
              "area_fraction": 0.155
            },
            {
              "hex": "#050811",
              "area_fraction": 0.146
            },
            {
              "hex": "#11151C",
              "area_fraction": 0.141
            },
            {
              "hex": "#232C33",
              "area_fraction": 0.138
            },
            {
              "hex": "#0A1017",
              "area_fraction": 0.125
            },
            {
              "hex": "#162129",
              "area_fraction": 0.103
            },
            {
              "hex": "#070D15",
              "area_fraction": 0.096
            },
            {
              "hex": "#707E72",
              "area_fraction": 0.094
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 900,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Gray-ivory aged rigid mask, empty black eyes, raised nose, expressionless closed mouth, pits/cracks",
          "hair": "Short swept-back slightly messy brown hair",
          "costume_materials": "Thick gray-blue work coverall with raised collar, front zip and paired chest pockets; raised shoulder-side knife optional"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Gray-ivory aged rigid mask, empty black eyes, raised nose, expressionless closed mouth, pits/cracks; Cool blue night appearance with rear/side rim lighting hair/leaves; dark mask side/pits; coarse cloth and bright metal blade differ",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Gray-ivory aged rigid mask, empty black eyes, raised nose, expressionless closed mouth, pits/cracks. Hair: Short swept-back slightly messy brown hair. Costume/materials/accessories: Thick gray-blue work coverall with raised collar, front zip and paired chest pockets; raised shoulder-side knife optional. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X155",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Billy puppet-like white forehead, black eye circles/red eyes, red cheek spirals, mouth seams and pronounced square chin",
          "hair": "Messy shoulder-length black hair",
          "costume_accessories_materials": "Black suit/waistcoat, white shirt, red bow tie/pocket square, white gloves; hard shiny mask versus matte suit"
        },
        "layer_02_composition_space": "Seated on old wooden box, gloved hands crossed over knees; deep dark framing/mesh fence rear, substantial headroom",
        "layer_03_lighting_color_medium_surface": "Green-yellow low-light old-film appearance; white face looks greenish under light; large dark areas, coarse grain and local softness; grading does not transfer to character",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#040605",
              "area_fraction": 0.174
            },
            {
              "hex": "#080B07",
              "area_fraction": 0.143
            },
            {
              "hex": "#3D491B",
              "area_fraction": 0.143
            },
            {
              "hex": "#0A1209",
              "area_fraction": 0.142
            },
            {
              "hex": "#1B220D",
              "area_fraction": 0.131
            },
            {
              "hex": "#060806",
              "area_fraction": 0.103
            },
            {
              "hex": "#808F59",
              "area_fraction": 0.093
            },
            {
              "hex": "#050706",
              "area_fraction": 0.073
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 611,
          "height": 900,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Billy puppet-like white forehead, black eye circles/red eyes, red cheek spirals, mouth seams and pronounced square chin",
          "hair": "Messy shoulder-length black hair",
          "costume_materials": "Black suit/waistcoat, white shirt, red bow tie/pocket square, white gloves; hard shiny mask versus matte suit"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Billy puppet-like white forehead, black eye circles/red eyes, red cheek spirals, mouth seams and pronounced square chin; Green-yellow low-light old-film appearance; white face looks greenish under light; large dark areas, coarse grain and local softness; grading does not transfer to character",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Billy puppet-like white forehead, black eye circles/red eyes, red cheek spirals, mouth seams and pronounced square chin. Hair: Messy shoulder-length black hair. Costume/materials/accessories: Black suit/waistcoat, white shirt, red bow tie/pocket square, white gloves; hard shiny mask versus matte suit. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X160",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses",
          "hair": "Dark-red short curls and short blunt curved fringe",
          "costume_accessories_materials": "Red round earrings, deep-red broad-collar coat, pale-pink high-neck inner layer and small brooch"
        },
        "layer_02_composition_space": "Bust turned sideways looking back, centered head against flat dark red",
        "layer_03_lighting_color_medium_surface": "Red-dominant theatrical portrait; white face contrasts strongly with red costume/rear; soft low-resolution grain, white-pink lens reflections",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#53050A",
              "area_fraction": 0.186
            },
            {
              "hex": "#470408",
              "area_fraction": 0.172
            },
            {
              "hex": "#4B0408",
              "area_fraction": 0.17
            },
            {
              "hex": "#380407",
              "area_fraction": 0.124
            },
            {
              "hex": "#3F0508",
              "area_fraction": 0.12
            },
            {
              "hex": "#50060B",
              "area_fraction": 0.088
            },
            {
              "hex": "#A05A51",
              "area_fraction": 0.082
            },
            {
              "hex": "#53040A",
              "area_fraction": 0.058
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 736,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses",
          "hair": "Dark-red short curls and short blunt curved fringe",
          "costume_materials": "Red round earrings, deep-red broad-collar coat, pale-pink high-neck inner layer and small brooch"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses; Red-dominant theatrical portrait; white face contrasts strongly with red costume/rear; soft low-resolution grain, white-pink lens reflections",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses. Hair: Dark-red short curls and short blunt curved fringe. Costume/materials/accessories: Red round earrings, deep-red broad-collar coat, pale-pink high-neck inner layer and small brooch. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p3-X161",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 3,
      "duplicate_of": "p3-X160",
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses",
          "hair": "Dark-red short curls and short blunt curved fringe",
          "costume_accessories_materials": "Red round earrings, deep-red broad-collar coat, pale-pink high-neck inner layer and small brooch"
        },
        "layer_02_composition_space": "Bust turned sideways looking back, centered head against flat dark red",
        "layer_03_lighting_color_medium_surface": "Red-dominant theatrical portrait; white face contrasts strongly with red costume/rear; soft low-resolution grain, white-pink lens reflections",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#53050A",
              "area_fraction": 0.186
            },
            {
              "hex": "#470408",
              "area_fraction": 0.172
            },
            {
              "hex": "#4B0408",
              "area_fraction": 0.17
            },
            {
              "hex": "#380407",
              "area_fraction": 0.124
            },
            {
              "hex": "#3F0508",
              "area_fraction": 0.12
            },
            {
              "hex": "#50060B",
              "area_fraction": 0.088
            },
            {
              "hex": "#A05A51",
              "area_fraction": 0.082
            },
            {
              "hex": "#53040A",
              "area_fraction": 0.058
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 736,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses",
          "hair": "Dark-red short curls and short blunt curved fringe",
          "costume_materials": "Red round earrings, deep-red broad-collar coat, pale-pink high-neck inner layer and small brooch"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses; Red-dominant theatrical portrait; white face contrasts strongly with red costume/rear; soft low-resolution grain, white-pink lens reflections",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Aged lined face with extremely pale thick makeup, thin red brows/red lips, oversized square transparent-frame glasses with reflective lenses. Hair: Dark-red short curls and short blunt curved fringe. Costume/materials/accessories: Red round earrings, deep-red broad-collar coat, pale-pink high-neck inner layer and small brooch. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p4-X164",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 4,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ivory elongated Ghostface mask with black drooping eyes/nose and elongated mouth",
          "hair": "Black hood conceals hair",
          "costume_accessories_materials": "Long black robe, broad sleeves, hanging strips and black gloves; thick/thin cloth layers distinct"
        },
        "layer_02_composition_space": "Nearly full-body with both arms making heart above head; subject middle, neon narrow street and distant buildings rear, double red heart light upper left",
        "layer_03_lighting_color_medium_surface": "Purple-blue-magenta night street with colored ground reflections; mask brighter than robe; digital/composite photographic production uncertain",
        "layer_04_text_graphic_frame": "Double neon hearts upper left are graphics, not text; side signs blurred, no invented wording",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#110D15",
              "area_fraction": 0.213
            },
            {
              "hex": "#673258",
              "area_fraction": 0.148
            },
            {
              "hex": "#0D0A11",
              "area_fraction": 0.124
            },
            {
              "hex": "#4B1C36",
              "area_fraction": 0.116
            },
            {
              "hex": "#09070B",
              "area_fraction": 0.109
            },
            {
              "hex": "#9E719E",
              "area_fraction": 0.103
            },
            {
              "hex": "#1B1425",
              "area_fraction": 0.1
            },
            {
              "hex": "#1C0D18",
              "area_fraction": 0.087
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 1104,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Ivory elongated Ghostface mask with black drooping eyes/nose and elongated mouth",
          "hair": "Black hood conceals hair",
          "costume_materials": "Long black robe, broad sleeves, hanging strips and black gloves; thick/thin cloth layers distinct"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Ivory elongated Ghostface mask with black drooping eyes/nose and elongated mouth; Purple-blue-magenta night street with colored ground reflections; mask brighter than robe; digital/composite photographic production uncertain",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Ivory elongated Ghostface mask with black drooping eyes/nose and elongated mouth. Hair: Black hood conceals hair. Costume/materials/accessories: Long black robe, broad sleeves, hanging strips and black gloves; thick/thin cloth layers distinct. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p4-X165",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "boyfriend",
      "source_page": 4,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Large Chucky doll head, blue eyes, heavy brow and toothy grin, red forehead/cheek scars/stitches",
          "hair": "Fluffy shoulder-length orange-brown hair swept back",
          "costume_accessories_materials": "Blue denim overalls with large red buttons; red Good Guys chest-pocket embroidery; small multicolored toy motifs; red-blue-green-white striped sleeves and red collar/cuffs; red-white lace-up shoes"
        },
        "layer_02_composition_space": "Cutout full-body doll, upright knife in left hand and right fist; dense gray grid ground is not a scene; large head/short limbs",
        "layer_03_lighting_color_medium_surface": "Physical-doll/render appearance uncertain; even soft shadows; plastic face versus denim texture/metal knife; cyan-red-blue multicolor design",
        "layer_04_text_graphic_frame": "Good Guys pocket lettering is costume design to keep; gray grid backing excluded",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#A1A3A3",
              "area_fraction": 0.215
            },
            {
              "hex": "#1E4154",
              "area_fraction": 0.161
            },
            {
              "hex": "#C5BCB7",
              "area_fraction": 0.134
            },
            {
              "hex": "#14222B",
              "area_fraction": 0.13
            },
            {
              "hex": "#691F15",
              "area_fraction": 0.117
            },
            {
              "hex": "#725649",
              "area_fraction": 0.101
            },
            {
              "hex": "#898C8A",
              "area_fraction": 0.094
            },
            {
              "hex": "#BBA196",
              "area_fraction": 0.048
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 572,
          "height": 1087,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Large Chucky doll head, blue eyes, heavy brow and toothy grin, red forehead/cheek scars/stitches",
          "hair": "Fluffy shoulder-length orange-brown hair swept back",
          "costume_materials": "Blue denim overalls with large red buttons; red Good Guys chest-pocket embroidery; small multicolored toy motifs; red-blue-green-white striped sleeves and red collar/cuffs; red-white lace-up shoes"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Large Chucky doll head, blue eyes, heavy brow and toothy grin, red forehead/cheek scars/stitches; Physical-doll/render appearance uncertain; even soft shadows; plastic face versus denim texture/metal knife; cyan-red-blue multicolor design",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Large Chucky doll head, blue eyes, heavy brow and toothy grin, red forehead/cheek scars/stitches. Hair: Fluffy shoulder-length orange-brown hair swept back. Costume/materials/accessories: Blue denim overalls with large red buttons; red Good Guys chest-pocket embroidery; small multicolored toy motifs; red-blue-green-white striped sleeves and red collar/cuffs; red-white lace-up shoes. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p4-X170",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 4,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "M3GAN doll-like large gray-blue eyes, dense lashes, smooth pale face and small closed mouth",
          "hair": "Long center-parted golden-brown soft waves",
          "costume_accessories_materials": "Camel-beige sleeveless A-line dress with large front covered buttons; gray-beige thin horizontal-striped long sleeves beneath; large black-gold-cream-red striped neck bow"
        },
        "layer_02_composition_space": "Seated waist-up with hands stacked on lap; couch edge left, bright white curtains rear and beige wall right",
        "layer_03_lighting_color_medium_surface": "Warm golden side-window softness; hair, fine knitted sleeve stripes and smooth camel cloth differ; eye proportion is design, rear lighting does not transfer",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#FDFBF6",
              "area_fraction": 0.144
            },
            {
              "hex": "#BC7A45",
              "area_fraction": 0.142
            },
            {
              "hex": "#92663F",
              "area_fraction": 0.138
            },
            {
              "hex": "#4A2B14",
              "area_fraction": 0.136
            },
            {
              "hex": "#593C20",
              "area_fraction": 0.134
            },
            {
              "hex": "#271C11",
              "area_fraction": 0.112
            },
            {
              "hex": "#794C27",
              "area_fraction": 0.109
            },
            {
              "hex": "#E4B379",
              "area_fraction": 0.086
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "M3GAN doll-like large gray-blue eyes, dense lashes, smooth pale face and small closed mouth",
          "hair": "Long center-parted golden-brown soft waves",
          "costume_materials": "Camel-beige sleeveless A-line dress with large front covered buttons; gray-beige thin horizontal-striped long sleeves beneath; large black-gold-cream-red striped neck bow"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "M3GAN doll-like large gray-blue eyes, dense lashes, smooth pale face and small closed mouth; Warm golden side-window softness; hair, fine knitted sleeve stripes and smooth camel cloth differ; eye proportion is design, rear lighting does not transfer",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: M3GAN doll-like large gray-blue eyes, dense lashes, smooth pale face and small closed mouth. Hair: Long center-parted golden-brown soft waves. Costume/materials/accessories: Camel-beige sleeveless A-line dress with large front covered buttons; gray-beige thin horizontal-striped long sleeves beneath; large black-gold-cream-red striped neck bow. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p4-X171",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 4,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Annabelle doll with large circular dark-ringed eyes, raised brows, red cheeks, dark-red grin and rectangular neck joint",
          "hair": "Golden-brown short fringe, two braids with dark-red bows",
          "costume_accessories_materials": "Aged ivory puff-shoulder long-sleeved dress, curved chest ruffle with fine red edge, burgundy rose sash, multiple horizontal hem pleats and pale shoes"
        },
        "layer_02_composition_space": "Full body standing in glass cabinet; exposed bulb above, cabinet frame foreground/glass reflections, upper-left webs and blurred rear lamps",
        "layer_03_lighting_color_medium_surface": "Warm tungsten-yellow/dark-brown cabinet; top-lit face/dress, separate reflective glass layer; old cloth creases are not paper texture",
        "layer_04_text_graphic_frame": "No readable text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#3F2B21",
              "area_fraction": 0.133
            },
            {
              "hex": "#170F10",
              "area_fraction": 0.132
            },
            {
              "hex": "#AA8A6D",
              "area_fraction": 0.132
            },
            {
              "hex": "#8D694F",
              "area_fraction": 0.129
            },
            {
              "hex": "#553F30",
              "area_fraction": 0.127
            },
            {
              "hex": "#6E5744",
              "area_fraction": 0.121
            },
            {
              "hex": "#DCBEA1",
              "area_fraction": 0.114
            },
            {
              "hex": "#281E19",
              "area_fraction": 0.112
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 640,
          "height": 1136,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Annabelle doll with large circular dark-ringed eyes, raised brows, red cheeks, dark-red grin and rectangular neck joint",
          "hair": "Golden-brown short fringe, two braids with dark-red bows",
          "costume_materials": "Aged ivory puff-shoulder long-sleeved dress, curved chest ruffle with fine red edge, burgundy rose sash, multiple horizontal hem pleats and pale shoes"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Annabelle doll with large circular dark-ringed eyes, raised brows, red cheeks, dark-red grin and rectangular neck joint; Warm tungsten-yellow/dark-brown cabinet; top-lit face/dress, separate reflective glass layer; old cloth creases are not paper texture",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Annabelle doll with large circular dark-ringed eyes, raised brows, red cheeks, dark-red grin and rectangular neck joint. Hair: Golden-brown short fringe, two braids with dark-red bows. Costume/materials/accessories: Aged ivory puff-shoulder long-sleeved dress, curved chest ruffle with fine red edge, burgundy rose sash, multiple horizontal hem pleats and pale shoes. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p4-X172",
      "answer_id": "q1-redflag",
      "role": "partner_design",
      "partner_output": "girlfriend",
      "source_page": 4,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Valak gray-white cracked face, yellow-green eyes, broad black sockets/black lips and sharp cheeks",
          "hair": "Black nun veil and white forehead band",
          "costume_accessories_materials": "Long black habit, white chest/shoulder panel, brown cord and brass cross; black/white fabric and metal differ"
        },
        "layer_02_composition_space": "Bust in three-quarter view facing right, gray-olive wall rear",
        "layer_03_lighting_color_medium_surface": "Low-saturation gray-green old-film appearance; one brighter facial side and dark sockets, grain/soft edges; do not omit cross design",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#131610",
              "area_fraction": 0.2
            },
            {
              "hex": "#79745C",
              "area_fraction": 0.158
            },
            {
              "hex": "#E2DEC1",
              "area_fraction": 0.13
            },
            {
              "hex": "#0E120C",
              "area_fraction": 0.116
            },
            {
              "hex": "#5B5744",
              "area_fraction": 0.114
            },
            {
              "hex": "#090E08",
              "area_fraction": 0.104
            },
            {
              "hex": "#989377",
              "area_fraction": 0.102
            },
            {
              "hex": "#1F2319",
              "area_fraction": 0.076
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "face_mask": "Valak gray-white cracked face, yellow-green eyes, broad black sockets/black lips and sharp cheeks",
          "hair": "Black nun veil and white forehead band",
          "costume_materials": "Long black habit, white chest/shoulder panel, brown cord and brass cross; black/white fabric and metal differ"
        },
        "optional": "Held props and pose-dependent decorations are optional when requested or compatible with interaction. Preserve core makeup marks, jewelry and costume text/patterns. Do not copy extra source characters.",
        "discard_with_reason": {
          "source_light_grading_medium": "Person images supply appearance/design only. Q4 controls lighting, filter, paper texture and photographic/cartoon medium.",
          "source_space_pose": "Q2/Q3 control scene, camera composition and interaction.",
          "text_graphics": "Except costume/skin designs, exclude source titles, subtitles, stickers, watermarks, UI and paper frames."
        }
      },
      "brief": "Valak gray-white cracked face, yellow-green eyes, broad black sockets/black lips and sharp cheeks; Low-saturation gray-green old-film appearance; one brighter facial side and dark sockets, grain/soft edges; do not omit cross design",
      "fixed_prompt_fragment": "AI partner appearance/design only. Face/mask: Valak gray-white cracked face, yellow-green eyes, broad black sockets/black lips and sharp cheeks. Hair: Black nun veil and white forehead band. Costume/materials/accessories: Long black habit, white chest/shoulder panel, brown cord and brass cross; black/white fabric and metal differ. Convert this specific design to the selected Q4 medium. Do not inherit source lighting, filter, background, overlaid graphics or pose. Held props remain optional according to interaction."
    },
    {
      "id": "p4-X178",
      "answer_id": "q2-adventure",
      "role": "scene",
      "partner_output": null,
      "source_page": 4,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "No people; stone graves, Celtic crosses and stone angel",
          "hair": "Not applicable",
          "costume_accessories_materials": "Weathered rough stone, leaves/soil and bark; erosion visible, inscriptions unclear"
        },
        "layer_02_composition_space": "Huge cropped cross foreground left; tall crosses/angel middle and arched graves right; grave beds form ground paths; small distant graves/trees fade into mist; upper branches frame view",
        "layer_03_lighting_color_medium_surface": "Black-white photograph; mist raises distant value and lowers contrast while foreground dark; diffuse sky without direct sun; fine leaf/stone texture and progressive depth",
        "layer_04_text_graphic_frame": "Stone inscriptions not readable; do not invent epitaphs",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#464543",
              "area_fraction": 0.142
            },
            {
              "hex": "#262421",
              "area_fraction": 0.133
            },
            {
              "hex": "#1D1B18",
              "area_fraction": 0.131
            },
            {
              "hex": "#151411",
              "area_fraction": 0.126
            },
            {
              "hex": "#616161",
              "area_fraction": 0.125
            },
            {
              "hex": "#34322F",
              "area_fraction": 0.122
            },
            {
              "hex": "#A3A3A5",
              "area_fraction": 0.111
            },
            {
              "hex": "#0C0B09",
              "area_fraction": 0.11
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 1280,
          "height": 1190,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "spatial_layers": "Huge cropped cross foreground left; tall crosses/angel middle and arched graves right; grave beds form ground paths; small distant graves/trees fade into mist; upper branches frame view",
          "scene_objects_materials": "No people; stone graves, Celtic crosses and stone angel; Weathered rough stone, leaves/soil and bark; erosion visible, inscriptions unclear",
          "environment_observation": "Black-white photograph; mist raises distant value and lowers contrast while foreground dark; diffuse sky without direct sun; fine leaf/stone texture and progressive depth"
        },
        "optional": "Retain environmental weather such as mist/overcast as spatial conditions; Q4 controls whole-image monochrome, grading and grain.",
        "discard_with_reason": {
          "medium": "Source environment grading and camera character must not override Q4.",
          "text": "Do not copy or invent blurry inscriptions/incidental text."
        }
      },
      "brief": "No people; stone graves, Celtic crosses and stone angel; Black-white photograph; mist raises distant value and lowers contrast while foreground dark; diffuse sky without direct sun; fine leaf/stone texture and progressive depth",
      "fixed_prompt_fragment": "Environment structure: Huge cropped cross foreground left; tall crosses/angel middle and arched graves right; grave beds form ground paths; small distant graves/trees fade into mist; upper branches frame view. Objects/materials: No people; stone graves, Celtic crosses and stone angel; Weathered rough stone, leaves/soil and bark; erosion visible, inscriptions unclear. Weather observation: Black-white photograph; mist raises distant value and lowers contrast while foreground dark; diffuse sky without direct sun; fine leaf/stone texture and progressive depth. Adopt only space, environmental objects and weather; Q4 controls image-wide medium and grading."
    },
    {
      "id": "p5-X183",
      "answer_id": "q2-fields",
      "role": "scene",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "No people; black scarecrow foreground right and ruined peaked-roof house rear left",
          "hair": "Scarecrow has black hood and straw tufts",
          "costume_accessories_materials": "Dry pale-yellow/gray corn stalks, decayed wooden house, black ragged robe and bare branches"
        },
        "layer_02_composition_space": "Near dry stalks, right-middle outstretched scarecrow and winding path, left-rear house with dark smoke-like cloud above, distant bare trees and gray sky occupying nearly half frame",
        "layer_03_lighting_color_medium_surface": "Gray-blue overcast, dark house/figure and bone-yellow dry stalks; dim coarse soft image; no evidence of orange sunset",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#6B6866",
              "area_fraction": 0.14
            },
            {
              "hex": "#4B463C",
              "area_fraction": 0.133
            },
            {
              "hex": "#A8A9AC",
              "area_fraction": 0.131
            },
            {
              "hex": "#23211B",
              "area_fraction": 0.124
            },
            {
              "hex": "#5C5751",
              "area_fraction": 0.123
            },
            {
              "hex": "#38342A",
              "area_fraction": 0.121
            },
            {
              "hex": "#0F100D",
              "area_fraction": 0.119
            },
            {
              "hex": "#85817E",
              "area_fraction": 0.11
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 563,
          "height": 556,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "spatial_layers": "Near dry stalks, right-middle outstretched scarecrow and winding path, left-rear house with dark smoke-like cloud above, distant bare trees and gray sky occupying nearly half frame",
          "scene_objects_materials": "No people; black scarecrow foreground right and ruined peaked-roof house rear left; Dry pale-yellow/gray corn stalks, decayed wooden house, black ragged robe and bare branches",
          "environment_observation": "Gray-blue overcast, dark house/figure and bone-yellow dry stalks; dim coarse soft image; no evidence of orange sunset"
        },
        "optional": "Retain environmental weather such as mist/overcast as spatial conditions; Q4 controls whole-image monochrome, grading and grain.",
        "discard_with_reason": {
          "medium": "Source environment grading and camera character must not override Q4.",
          "text": "Do not copy or invent blurry inscriptions/incidental text."
        }
      },
      "brief": "No people; black scarecrow foreground right and ruined peaked-roof house rear left; Gray-blue overcast, dark house/figure and bone-yellow dry stalks; dim coarse soft image; no evidence of orange sunset",
      "fixed_prompt_fragment": "Environment structure: Near dry stalks, right-middle outstretched scarecrow and winding path, left-rear house with dark smoke-like cloud above, distant bare trees and gray sky occupying nearly half frame. Objects/materials: No people; black scarecrow foreground right and ruined peaked-roof house rear left; Dry pale-yellow/gray corn stalks, decayed wooden house, black ragged robe and bare branches. Weather observation: Gray-blue overcast, dark house/figure and bone-yellow dry stalks; dim coarse soft image; no evidence of orange sunset. Adopt only space, environmental objects and weather; Q4 controls image-wide medium and grading."
    },
    {
      "id": "p5-X184",
      "answer_id": "q3-laugh",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Michael Myers aged white mask/black sockets and natural skin hands",
          "hair": "Short tousled brown hair",
          "costume_accessories_materials": "Dark-blue high-collar work outfit; hands form heart below face"
        },
        "layer_02_composition_space": "Solo bust with thumbs touching below and index fingers touching above to form heart, remaining fingers naturally curved; gray-cyan ground",
        "layer_03_lighting_color_medium_surface": "Pale warm left and blue-cyan right illumination with mask modeling; soft low-definition/shallow depth; transfer gesture, not face identity or split lighting",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#215473",
              "area_fraction": 0.173
            },
            {
              "hex": "#536C79",
              "area_fraction": 0.156
            },
            {
              "hex": "#05090C",
              "area_fraction": 0.144
            },
            {
              "hex": "#22384F",
              "area_fraction": 0.12
            },
            {
              "hex": "#090A0D",
              "area_fraction": 0.119
            },
            {
              "hex": "#141D28",
              "area_fraction": 0.104
            },
            {
              "hex": "#4C5860",
              "area_fraction": 0.092
            },
            {
              "hex": "#96999A",
              "area_fraction": 0.092
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 505,
          "height": 741,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Solo bust with thumbs touching below and index fingers touching above to form heart, remaining fingers naturally curved; gray-cyan ground"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Michael Myers aged white mask/black sockets and natural skin hands; Pale warm left and blue-cyan right illumination with mask modeling; soft low-definition/shallow depth; transfer gesture, not face identity or split lighting",
      "fixed_prompt_fragment": "Couple interaction only: Solo bust with thumbs touching below and index fingers touching above to form heart, remaining fingers naturally curved; gray-cyan ground. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X185",
      "answer_id": "q3-laugh",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ghostface left and laughing long-haired woman right, additional passersby rear",
          "hair": "Woman has long brown waves",
          "costume_accessories_materials": "Woman in white cropped top, checked waist-tied shirt, shorts, long white socks and canvas shoes; pink cotton candy optional"
        },
        "layer_02_composition_space": "Full-body pair turned toward one another; woman bends knee with foot behind, both raise candy and lean/laugh; large Ferris wheel rear, stall left and rides right; passersby need not transfer",
        "layer_03_lighting_color_medium_surface": "Dark cyan night base, warm strings of lights and pink candy; muted soft old-film grain; bright stall lamps and softer faces",
        "layer_04_text_graphic_frame": "Partly readable TEDDY wording on stall, other signs unclear; black rounded screenshot border/lower-right star excluded",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#1A2023",
              "area_fraction": 0.194
            },
            {
              "hex": "#3A3638",
              "area_fraction": 0.15
            },
            {
              "hex": "#68514E",
              "area_fraction": 0.141
            },
            {
              "hex": "#3A4852",
              "area_fraction": 0.133
            },
            {
              "hex": "#826F6B",
              "area_fraction": 0.122
            },
            {
              "hex": "#C3B3A5",
              "area_fraction": 0.118
            },
            {
              "hex": "#21282D",
              "area_fraction": 0.086
            },
            {
              "hex": "#192830",
              "area_fraction": 0.057
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 735,
          "height": 884,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Full-body pair turned toward one another; woman bends knee with foot behind, both raise candy and lean/laugh; large Ferris wheel rear, stall left and rides right; passersby need not transfer"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Ghostface left and laughing long-haired woman right, additional passersby rear; Dark cyan night base, warm strings of lights and pink candy; muted soft old-film grain; bright stall lamps and softer faces",
      "fixed_prompt_fragment": "Couple interaction only: Full-body pair turned toward one another; woman bends knee with foot behind, both raise candy and lean/laugh; large Ferris wheel rear, stall left and rides right; passersby need not transfer. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X186",
      "answer_id": "q3-safe",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Art white-black clown mask and tiny black hat left; black-fringe red-lipped woman right",
          "hair": "Woman has straight black hair/fringe",
          "costume_accessories_materials": "White-black clown costume and white off-shoulder top; close embrace compresses cloth"
        },
        "layer_02_composition_space": "Tight chest-to-hip pair, torsos touching and cheeks together; woman's hands cradle lower mask/neck, partner arm wraps waist; gray-white curtain rear",
        "layer_03_lighting_color_medium_surface": "Cool subdued frontal-flash appearance, bright front/darker rear, soft grain; white Polaroid frame narrow top/sides, broad lower margin",
        "layer_04_text_graphic_frame": "Lower-frame black slanted brush capitals ART THE CLOWN & I with offset pale-red shadow; star lower right; all recorded but Q3 transfers only interaction",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#1A1B19",
              "area_fraction": 0.151
            },
            {
              "hex": "#E1E1E0",
              "area_fraction": 0.147
            },
            {
              "hex": "#C5C1BE",
              "area_fraction": 0.138
            },
            {
              "hex": "#B7B0AC",
              "area_fraction": 0.133
            },
            {
              "hex": "#A59C98",
              "area_fraction": 0.132
            },
            {
              "hex": "#D9D8D7",
              "area_fraction": 0.102
            },
            {
              "hex": "#797675",
              "area_fraction": 0.1
            },
            {
              "hex": "#323839",
              "area_fraction": 0.097
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 1104,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Tight chest-to-hip pair, torsos touching and cheeks together; woman's hands cradle lower mask/neck, partner arm wraps waist; gray-white curtain rear"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Art white-black clown mask and tiny black hat left; black-fringe red-lipped woman right; Cool subdued frontal-flash appearance, bright front/darker rear, soft grain; white Polaroid frame narrow top/sides, broad lower margin",
      "fixed_prompt_fragment": "Couple interaction only: Tight chest-to-hip pair, torsos touching and cheeks together; woman's hands cradle lower mask/neck, partner arm wraps waist; gray-white curtain rear. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X187",
      "answer_id": "q3-safe",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ghostface front-left and woman across back/shoulder",
          "hair": "Woman has large black waves",
          "costume_accessories_materials": "Both black costume; woman in long lace gloves, pointed heels and silver ankle fasteners"
        },
        "layer_02_composition_space": "Full-body shoulder-carry: partner supports hip/legs, woman draped across shoulder looking toward camera; one leg extends left, one hangs down; hand at mouth; rear circular light pool and same-direction hard pair shadow",
        "layer_03_lighting_color_medium_surface": "Warm-gray spotlight center/dark exterior; clear support/cloth folds and diagonal figure shape; Q3 preserves support, not round spotlight",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#1E1A18",
              "area_fraction": 0.175
            },
            {
              "hex": "#1A1714",
              "area_fraction": 0.15
            },
            {
              "hex": "#594C43",
              "area_fraction": 0.148
            },
            {
              "hex": "#7B6759",
              "area_fraction": 0.142
            },
            {
              "hex": "#151210",
              "area_fraction": 0.115
            },
            {
              "hex": "#090808",
              "area_fraction": 0.099
            },
            {
              "hex": "#372F29",
              "area_fraction": 0.087
            },
            {
              "hex": "#181412",
              "area_fraction": 0.083
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 735,
          "height": 1103,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Full-body shoulder-carry: partner supports hip/legs, woman draped across shoulder looking toward camera; one leg extends left, one hangs down; hand at mouth; rear circular light pool and same-direction hard pair shadow"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Ghostface front-left and woman across back/shoulder; Warm-gray spotlight center/dark exterior; clear support/cloth folds and diagonal figure shape; Q3 preserves support, not round spotlight",
      "fixed_prompt_fragment": "Couple interaction only: Full-body shoulder-carry: partner supports hip/legs, woman draped across shoulder looking toward camera; one leg extends left, one hangs down; hand at mouth; rear circular light pool and same-direction hard pair shadow. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X188",
      "answer_id": "q3-safe",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ghostface white mask with multiple red kiss marks and woman with red lips right",
          "hair": "Woman has long straight center-parted black hair",
          "costume_accessories_materials": "Black robe, white sleeveless top and long crystal earrings"
        },
        "layer_02_composition_space": "Half-body woman leans on partner's chest/side with hand on shoulder; both face camera; giant red moon rear occupies nearly upper half",
        "layer_03_lighting_color_medium_surface": "Red-moon composite behind soft frontal illumination; black robe/white mask versus warm skin/red lips; kiss marks optional interaction decoration",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0E1717",
              "area_fraction": 0.192
            },
            {
              "hex": "#9B4A3F",
              "area_fraction": 0.155
            },
            {
              "hex": "#2F1716",
              "area_fraction": 0.155
            },
            {
              "hex": "#050D0C",
              "area_fraction": 0.117
            },
            {
              "hex": "#B29079",
              "area_fraction": 0.111
            },
            {
              "hex": "#1E2020",
              "area_fraction": 0.105
            },
            {
              "hex": "#952C29",
              "area_fraction": 0.084
            },
            {
              "hex": "#081211",
              "area_fraction": 0.081
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 736,
          "height": 1104,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Half-body woman leans on partner's chest/side with hand on shoulder; both face camera; giant red moon rear occupies nearly upper half"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Ghostface white mask with multiple red kiss marks and woman with red lips right; Red-moon composite behind soft frontal illumination; black robe/white mask versus warm skin/red lips; kiss marks optional interaction decoration",
      "fixed_prompt_fragment": "Couple interaction only: Half-body woman leans on partner's chest/side with hand on shoulder; both face camera; giant red moon rear occupies nearly upper half. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X189",
      "answer_id": "q3-safe",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Strong Ghostface behind woman taking mirror selfie",
          "hair": "Woman has high brown ponytail and long side strands",
          "costume_accessories_materials": "Partner black hood/cloak, exposed muscular arm/black gloves; woman black rib cropped top, hoop earrings, chunky chain crossbody bag and lace-up trouser waist"
        },
        "layer_02_composition_space": "Mirror selfie: user front, partner a head taller behind, rear arm around waist with glove at side; user holds dark-red phone in right hand; red mirror edge right/bottom",
        "layer_03_lighting_color_medium_surface": "Warm red mirror-edge illumination and low-contrast beige wall; phone/frame foreground; skin/cloth share exposure; Q3 must not dictate muscular build",
        "layer_04_text_graphic_frame": "Upper-left AI badge/star is platform overlay; excluded",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#1F0808",
              "area_fraction": 0.181
            },
            {
              "hex": "#986453",
              "area_fraction": 0.153
            },
            {
              "hex": "#140909",
              "area_fraction": 0.135
            },
            {
              "hex": "#A4887A",
              "area_fraction": 0.113
            },
            {
              "hex": "#360C0A",
              "area_fraction": 0.109
            },
            {
              "hex": "#A6342D",
              "area_fraction": 0.109
            },
            {
              "hex": "#0D0505",
              "area_fraction": 0.101
            },
            {
              "hex": "#4A2A28",
              "area_fraction": 0.097
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 757,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Mirror selfie: user front, partner a head taller behind, rear arm around waist with glove at side; user holds dark-red phone in right hand; red mirror edge right/bottom"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Strong Ghostface behind woman taking mirror selfie; Warm red mirror-edge illumination and low-contrast beige wall; phone/frame foreground; skin/cloth share exposure; Q3 must not dictate muscular build",
      "fixed_prompt_fragment": "Couple interaction only: Mirror selfie: user front, partner a head taller behind, rear arm around waist with glove at side; user holds dark-red phone in right hand; red mirror edge right/bottom. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X191",
      "answer_id": "q3-danger",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ghostface left close to woman right with half-closed eyes and lifted chin",
          "hair": "Woman has long black waves/fringe",
          "costume_accessories_materials": "Black robe/gloves, woman in shiny black thin-strap cropped top/skirt"
        },
        "layer_02_composition_space": "Close head-to-hip side-oriented pair, partner fingertips gently support chin, faces almost touching; no neck grip; red curtain rear",
        "layer_03_lighting_color_medium_surface": "Low-light red side/top reflection, black folds retain detail, face/shoulder red highlight, dark-red rear; Q3 does not transfer lighting",
        "layer_04_text_graphic_frame": "No text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0C0B0B",
              "area_fraction": 0.19
            },
            {
              "hex": "#0C0808",
              "area_fraction": 0.15
            },
            {
              "hex": "#723528",
              "area_fraction": 0.135
            },
            {
              "hex": "#080808",
              "area_fraction": 0.131
            },
            {
              "hex": "#1C0C0C",
              "area_fraction": 0.113
            },
            {
              "hex": "#2B0708",
              "area_fraction": 0.109
            },
            {
              "hex": "#060506",
              "area_fraction": 0.097
            },
            {
              "hex": "#2A1412",
              "area_fraction": 0.074
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 720,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Close head-to-hip side-oriented pair, partner fingertips gently support chin, faces almost touching; no neck grip; red curtain rear"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Ghostface left close to woman right with half-closed eyes and lifted chin; Low-light red side/top reflection, black folds retain detail, face/shoulder red highlight, dark-red rear; Q3 does not transfer lighting",
      "fixed_prompt_fragment": "Couple interaction only: Close head-to-hip side-oriented pair, partner fingertips gently support chin, faces almost touching; no neck grip; red curtain rear. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p5-X192",
      "answer_id": "q3-danger",
      "role": "interaction",
      "partner_output": null,
      "source_page": 5,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Ghostface behind and woman leaning back in front",
          "hair": "Woman has long center-parted black waves",
          "costume_accessories_materials": "Woman in short black dress, sheer black stockings, fine gold necklaces and heels; partner black robe"
        },
        "layer_02_composition_space": "Both seated on black satin bed, woman reclining into partner with crossed legs diagonally left; hands rest on thighs/body; lamp/pumpkins/webs left, posters rear and old magazine on bed right",
        "layer_03_lighting_color_medium_surface": "Muted cyan-black bed with warm lamp accent, satin strip highlights, grain/soft film appearance; transfer leaning/diagonals, not bedroom",
        "layer_04_text_graphic_frame": "Rear poster partly reads TITANIC; LHOPSYER-like lettering uncertain and small copy illegible; lower-right speaker/star UI excluded",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#152829",
              "area_fraction": 0.143
            },
            {
              "hex": "#575149",
              "area_fraction": 0.135
            },
            {
              "hex": "#081B1C",
              "area_fraction": 0.135
            },
            {
              "hex": "#112020",
              "area_fraction": 0.129
            },
            {
              "hex": "#06191A",
              "area_fraction": 0.122
            },
            {
              "hex": "#0B1D1E",
              "area_fraction": 0.114
            },
            {
              "hex": "#A48B72",
              "area_fraction": 0.113
            },
            {
              "hex": "#303331",
              "area_fraction": 0.109
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 398,
          "height": 512,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "position_contact_gaze": "Both seated on black satin bed, woman reclining into partner with crossed legs diagonally left; hands rest on thighs/body; lamp/pumpkins/webs left, posters rear and old magazine on bed right"
        },
        "optional": "Cotton candy, kiss marks or a selfie phone are optional when needed by the selected action. Preserve carrying/embrace support and cloth tension.",
        "discard_with_reason": {
          "identities_costumes": "Source faces, body builds and outfits must not override user identity/Q1.",
          "lighting_scene": "Q2/Q4 replace source light, red moon, spotlight circle, park, bed or curtains.",
          "graphics": "Do not transfer source titles, instant-paper frame, credits or UI through Q3."
        }
      },
      "brief": "Ghostface behind and woman leaning back in front; Muted cyan-black bed with warm lamp accent, satin strip highlights, grain/soft film appearance; transfer leaning/diagonals, not bedroom",
      "fixed_prompt_fragment": "Couple interaction only: Both seated on black satin bed, woman reclining into partner with crossed legs diagonally left; hands rest on thighs/body; lamp/pumpkins/webs left, posters rear and old magazine on bed right. Replace source people with user and Q1 partner; rebuild scene through Q2 and lighting/medium through Q4. For the solo heart-hand version, partner retains gesture with user naturally close beside them. Do not transfer identities, costumes, setting or postprocessing."
    },
    {
      "id": "p6-X195",
      "answer_id": "q4-album",
      "role": "photo_treatment",
      "partner_output": null,
      "source_page": 6,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Hugging pair: scarred pale dark-eye character right, natural woman left; identities do not transfer",
          "hair": "Messy medium black hair right, medium brown hair left",
          "costume_accessories_materials": "Ragged brown coat with sheer holes/torn sleeve right, dark-brown outfit left; costume does not transfer"
        },
        "layer_02_composition_space": "Vertical white instant-photo paper, narrow top/sides and clearly broader bottom; inner rectangle includes curtain headroom and mid/lower chest-waist pair; foreground crossed arms/embrace and rear gray vertical curtain",
        "layer_03_lighting_color_medium_surface": "Instant-photo appearance: cool white/cyan-gray, green-gray shadows, muted cream-warm skin; soft near-axis flash, light face/curtain shadows; micrograin/scan softness, low-medium contrast and retained dark-cloth texture; nearly white-gray lightly textured paper",
        "layer_04_text_graphic_frame": "No title/handwriting; lower-right white star removed; paper border is necessary style layer",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#E1E5E6",
              "area_fraction": 0.179
            },
            {
              "hex": "#E4E8E8",
              "area_fraction": 0.143
            },
            {
              "hex": "#BCC0C3",
              "area_fraction": 0.141
            },
            {
              "hex": "#1A1B1C",
              "area_fraction": 0.14
            },
            {
              "hex": "#A7AEB3",
              "area_fraction": 0.14
            },
            {
              "hex": "#828D94",
              "area_fraction": 0.108
            },
            {
              "hex": "#454746",
              "area_fraction": 0.106
            },
            {
              "hex": "#DBDFE0",
              "area_fraction": 0.043
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 374,
          "height": 512,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "composition_optical_and_frame": "Vertical white instant-photo paper, narrow top/sides and clearly broader bottom; inner rectangle includes curtain headroom and mid/lower chest-waist pair; foreground crossed arms/embrace and rear gray vertical curtain",
          "medium_light_color_texture": "Instant-photo appearance: cool white/cyan-gray, green-gray shadows, muted cream-warm skin; soft near-axis flash, light face/curtain shadows; micrograin/scan softness, low-medium contrast and retained dark-cloth texture; nearly white-gray lightly textured paper",
          "intended_typography_layout": "No title/handwriting; lower-right white star removed; paper border is necessary style layer"
        },
        "optional": "Adapt local light sources to Q2 while keeping cold/warm, bright/dark, perspective and material-treatment relationships. Exactly user and one AI partner.",
        "discard_with_reason": {
          "subject_scene": "Source identities, costumes, cast size and specific locations such as elevator do not override Q1/Q2/Q3; retain rendering/spatial relationships.",
          "unrelated_overlays": "Exclude platform icons, sound controls, signatures and independent brand stickers. Creative title, issue block, barcode and paper border must not be removed as watermarks."
        }
      },
      "brief": "Hugging pair: scarred pale dark-eye character right, natural woman left; identities do not transfer; Instant-photo appearance: cool white/cyan-gray, green-gray shadows, muted cream-warm skin; soft near-axis flash, light face/curtain shadows; micrograin/scan softness, low-medium contrast and retained dark-cloth texture; nearly white-gray lightly textured paper",
      "fixed_prompt_fragment": "Use every applicable layer of this single selected style_reproduction_recipe: {\"medium\":\"Photographic instant-print scan; not a distressed-paper poster.\",\"layer_order\":[\"One coherent two-person scene photograph\",\"Cool subdued cyan-gray and low-saturation skin treatment\",\"Fine grain and light scan softness\",\"White-gray instant-paper border with broad lower blank\"],\"layout_3_4\":{\"image_window_xyxy\":[0.07,0.08,0.93,0.82],\"coordinate_note\":\"Suggested normalized generation layout, not an exact measurement of the source; do not stretch faces.\",\"bottom_blank\":\"Broader than the top border, retaining the source instant-print proportions.\",\"text\":\"No creative wording in this version; do not borrow handwritten copy from Q3 X186.\"},\"lighting\":\"Soft near-camera-axis flash, gently bright subjects, light curtain/background shadow; background slightly darker, both figures share illumination.\",\"tone\":\"Neutral-cool white paper, highlights without golden-yellow shift, subdued cyan-gray shadows, pale cream warmth in faces; low-medium contrast with dark cloth folds retained.\",\"texture\":\"Fine even grain, low-amplitude color unevenness and scan softness while retaining eye/brow contours. Paper texture primarily on border; faces must not become dirty cracked paper.\",\"avoid\":[\"Orange-yellow old-photo filter\",\"Heavy scratches\",\"Sharpened digital faces on soft background\",\"Added title\",\"Removed paper border\"]}. Preserve user identity, Q1 design, Q2 setting and Q3 contact. Do not inherit example identities, cast size or specific location.",
      "style_reproduction_recipe": {
        "medium": "Photographic instant-print scan; not a distressed-paper poster.",
        "layer_order": [
          "One coherent two-person scene photograph",
          "Cool subdued cyan-gray and low-saturation skin treatment",
          "Fine grain and light scan softness",
          "White-gray instant-paper border with broad lower blank"
        ],
        "layout_3_4": {
          "image_window_xyxy": [
            0.07,
            0.08,
            0.93,
            0.82
          ],
          "coordinate_note": "Suggested normalized generation layout, not an exact measurement of the source; do not stretch faces.",
          "bottom_blank": "Broader than the top border, retaining the source instant-print proportions.",
          "text": "No creative wording in this version; do not borrow handwritten copy from Q3 X186."
        },
        "lighting": "Soft near-camera-axis flash, gently bright subjects, light curtain/background shadow; background slightly darker, both figures share illumination.",
        "tone": "Neutral-cool white paper, highlights without golden-yellow shift, subdued cyan-gray shadows, pale cream warmth in faces; low-medium contrast with dark cloth folds retained.",
        "texture": "Fine even grain, low-amplitude color unevenness and scan softness while retaining eye/brow contours. Paper texture primarily on border; faces must not become dirty cracked paper.",
        "avoid": [
          "Orange-yellow old-photo filter",
          "Heavy scratches",
          "Sharpened digital faces on soft background",
          "Added title",
          "Removed paper border"
        ]
      }
    },
    {
      "id": "p6-X196",
      "answer_id": "q4-80s",
      "role": "photo_treatment",
      "partner_output": null,
      "source_page": 6,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Main left male profile against right woman's jaw, tightly cropped pair; monster/fang identities are observed content only",
          "hair": "Male dark swept-back hair, woman black curls; large deep-dark hair blocks",
          "costume_accessories_materials": "Male dark formalwear, woman pink clothing and ornate metal necklace; observed color/mass, not Q1 replacement"
        },
        "layer_02_composition_space": "Aged horror-magazine cover; title upper fifth, cream issue card upper left, portrait middle/lower; purple rear/bat silhouettes above; cream barcode block lower left, distressed paper edges, circular sticker and sound UI lower right",
        "layer_03_lighting_color_medium_surface": "Retro horror-image/print cover, painted versus retouched main image uncertain; purple background, cyan-green/cream-yellow faces, magenta title/lips, ink-dark hair and pink clothes; yellow-green midtones, softened blacks, cream-paper highlights; low-definition halftone/grain, ink spread/fading, scratches/cracks/folds and flaked edges; not generic brown-sepia photo",
        "layer_04_text_graphic_frame": "WITCHY in large magenta ragged heavy capitals with uneven widths/heights and dark edge; upper-left 31 in bold black serif on cream, small table text illegible; lower-left vertical barcode; DALMATIAN NATION white arced text/alien circular sticker is added credit; speaker UI excluded. Keep creative title/issue/barcode/bat layout, default WITCHY and 31 unless user supplies replacement copy",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#4C515D",
              "area_fraction": 0.175
            },
            {
              "hex": "#233338",
              "area_fraction": 0.152
            },
            {
              "hex": "#B9AA89",
              "area_fraction": 0.13
            },
            {
              "hex": "#A28D79",
              "area_fraction": 0.125
            },
            {
              "hex": "#313B45",
              "area_fraction": 0.118
            },
            {
              "hex": "#1D2A2F",
              "area_fraction": 0.113
            },
            {
              "hex": "#85666A",
              "area_fraction": 0.105
            },
            {
              "hex": "#97336B",
              "area_fraction": 0.082
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 828,
          "height": 1042,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "composition_optical_and_frame": "Aged horror-magazine cover; title upper fifth, cream issue card upper left, portrait middle/lower; purple rear/bat silhouettes above; cream barcode block lower left, distressed paper edges, circular sticker and sound UI lower right",
          "medium_light_color_texture": "Retro horror-image/print cover, painted versus retouched main image uncertain; purple background, cyan-green/cream-yellow faces, magenta title/lips, ink-dark hair and pink clothes; yellow-green midtones, softened blacks, cream-paper highlights; low-definition halftone/grain, ink spread/fading, scratches/cracks/folds and flaked edges; not generic brown-sepia photo",
          "intended_typography_layout": "WITCHY in large magenta ragged heavy capitals with uneven widths/heights and dark edge; upper-left 31 in bold black serif on cream, small table text illegible; lower-left vertical barcode; DALMATIAN NATION white arced text/alien circular sticker is added credit; speaker UI excluded. Keep creative title/issue/barcode/bat layout, default WITCHY and 31 unless user supplies replacement copy"
        },
        "optional": "Adapt local light sources to Q2 while keeping cold/warm, bright/dark, perspective and material-treatment relationships. Exactly user and one AI partner.",
        "discard_with_reason": {
          "subject_scene": "Source identities, costumes, cast size and specific locations such as elevator do not override Q1/Q2/Q3; retain rendering/spatial relationships.",
          "unrelated_overlays": "Exclude platform icons, sound controls, signatures and independent brand stickers. Creative title, issue block, barcode and paper border must not be removed as watermarks."
        }
      },
      "brief": "Main left male profile against right woman's jaw, tightly cropped pair; monster/fang identities are observed content only; Retro horror-image/print cover, painted versus retouched main image uncertain; purple background, cyan-green/cream-yellow faces, magenta title/lips, ink-dark hair and pink clothes; yellow-green midtones, softened blacks, cream-paper highlights; low-definition halftone/grain, ink spread/fading, scratches/cracks/folds and flaked edges; not generic brown-sepia photo",
      "fixed_prompt_fragment": "Use every applicable layer of this single selected style_reproduction_recipe: {\"medium\":\"Retro horror-magazine cover with aged illustrative/retouched portrait and printed-image characteristics; do not force photographic rendering.\",\"layer_order\":[\"Paper-colored ground and worn edges\",\"Q2 setting simplified into purple dark background and distant silhouettes\",\"User and Q1 partner as aged cover portrait with Q3 interaction\",\"Cyan-green/cream-yellow midtones, deep ink-dark hair/clothes and magenta accents\",\"Print spread, fine halftone/grain and fading\",\"WITCHY title, 31 issue card and barcode\",\"Light full-surface scratches/cracks/folds\"],\"layout_3_4\":{\"title_xyxy\":[0.16,0.02,0.98,0.22],\"issue_box_xyxy\":[0.025,0.025,0.16,0.19],\"main_image_xyxy\":[0.02,0.2,0.98,0.98],\"barcode_xyxy\":[0.035,0.88,0.25,0.985],\"note\":\"Suggested reflow parameters. Do not cover faces with title. Give Q3 action room rather than copying the source kiss.\"},\"typography\":{\"title\":{\"text\":\"WITCHY\",\"shape\":\"Magenta uppercase, extremely heavy irregular cracked strokes, worn edges, slightly unequal character widths/heights, narrow dark outline/shadow.\",\"position\":\"Spans most of the top width.\",\"exact_font\":\"Unknown; do not invent a font-family name.\"},\"issue\":{\"text\":\"31\",\"shape\":\"Large bold black serif numerals on cream rectangle with small grid beneath; do not invent illegible source microcopy.\"},\"barcode\":\"Lower-left yellow-paper block with vertical bars; no claim of a valid encoded barcode.\",\"background_graphics\":\"Black bat silhouettes in purple upper background, adapted to Q2 and kept off faces.\",\"excluded\":\"DALMATIAN NATION alien credit sticker and sound-control UI.\"},\"tone\":\"Purple mainly in background; cyan-green/cream-yellow in portrait print midtones; magenta in title, lips and sparse accents; ink-dark hair/clothes and cream-yellow paper. Preserve regional allocation rather than evenly flooding colors or applying uniform sepia.\",\"texture\":\"Low-definition ink spread softly merges fine detail; halftone/grain smaller than facial features. Sparse folds/cracks cross surface, stronger erosion at edges; keep faces identifiable. A transparent brown-noise overlay alone is insufficient.\",\"avoid\":[\"Removed title\",\"Modern studio-photo medium\",\"Retained UI/credit sticker\",\"Orange-teal cinematic grade\",\"Sepia without purple-green-magenta\",\"Sharp beauty-retouched faces pasted onto aged cover\"]}. Preserve user identity, Q1 design, Q2 setting and Q3 contact. Do not inherit example identities, cast size or specific location.",
      "style_reproduction_recipe": {
        "medium": "Retro horror-magazine cover with aged illustrative/retouched portrait and printed-image characteristics; do not force photographic rendering.",
        "layer_order": [
          "Paper-colored ground and worn edges",
          "Q2 setting simplified into purple dark background and distant silhouettes",
          "User and Q1 partner as aged cover portrait with Q3 interaction",
          "Cyan-green/cream-yellow midtones, deep ink-dark hair/clothes and magenta accents",
          "Print spread, fine halftone/grain and fading",
          "WITCHY title, 31 issue card and barcode",
          "Light full-surface scratches/cracks/folds"
        ],
        "layout_3_4": {
          "title_xyxy": [
            0.16,
            0.02,
            0.98,
            0.22
          ],
          "issue_box_xyxy": [
            0.025,
            0.025,
            0.16,
            0.19
          ],
          "main_image_xyxy": [
            0.02,
            0.2,
            0.98,
            0.98
          ],
          "barcode_xyxy": [
            0.035,
            0.88,
            0.25,
            0.985
          ],
          "note": "Suggested reflow parameters. Do not cover faces with title. Give Q3 action room rather than copying the source kiss."
        },
        "typography": {
          "title": {
            "text": "WITCHY",
            "shape": "Magenta uppercase, extremely heavy irregular cracked strokes, worn edges, slightly unequal character widths/heights, narrow dark outline/shadow.",
            "position": "Spans most of the top width.",
            "exact_font": "Unknown; do not invent a font-family name."
          },
          "issue": {
            "text": "31",
            "shape": "Large bold black serif numerals on cream rectangle with small grid beneath; do not invent illegible source microcopy."
          },
          "barcode": "Lower-left yellow-paper block with vertical bars; no claim of a valid encoded barcode.",
          "background_graphics": "Black bat silhouettes in purple upper background, adapted to Q2 and kept off faces.",
          "excluded": "DALMATIAN NATION alien credit sticker and sound-control UI."
        },
        "tone": "Purple mainly in background; cyan-green/cream-yellow in portrait print midtones; magenta in title, lips and sparse accents; ink-dark hair/clothes and cream-yellow paper. Preserve regional allocation rather than evenly flooding colors or applying uniform sepia.",
        "texture": "Low-definition ink spread softly merges fine detail; halftone/grain smaller than facial features. Sparse folds/cracks cross surface, stronger erosion at edges; keep faces identifiable. A transparent brown-noise overlay alone is insufficient.",
        "avoid": [
          "Removed title",
          "Modern studio-photo medium",
          "Retained UI/credit sticker",
          "Orange-teal cinematic grade",
          "Sepia without purple-green-magenta",
          "Sharp beauty-retouched faces pasted onto aged cover"
        ]
      }
    },
    {
      "id": "p6-X200",
      "answer_id": "q4-weird",
      "role": "photo_treatment",
      "partner_output": null,
      "source_page": 6,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Two masked figures holding Hello Kitty plush toward camera, source identities do not transfer",
          "hair": "Hair or hood on rear pair",
          "costume_accessories_materials": "Black robe/workwear, skeletal gloves and white plush with gray bow; materials observed, prop not mandatory"
        },
        "layer_02_composition_space": "Circular fisheye view of elevator from high angle; broad curved ceiling light above, people mid/rear and large plush foreground; vertical walls bend outward, small shoes below; cyan-black outer vignette; square source does not control 3:4 result",
        "layer_03_lighting_color_medium_surface": "Cool gray-white/pale-lavender walls, cyan-black edges and low saturation; large diffuse top light with darker lower body; fine noise/soft edge, broad spatial focus without creamy bokeh; photographic appearance",
        "layer_04_text_graphic_frame": "Lower-right TikTok icon and @lilcutiedollbaby signature excluded; no creative copy",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#F7F7F9",
              "area_fraction": 0.15
            },
            {
              "hex": "#0A2025",
              "area_fraction": 0.137
            },
            {
              "hex": "#05181D",
              "area_fraction": 0.132
            },
            {
              "hex": "#1A2E36",
              "area_fraction": 0.126
            },
            {
              "hex": "#827F86",
              "area_fraction": 0.122
            },
            {
              "hex": "#424B53",
              "area_fraction": 0.118
            },
            {
              "hex": "#071B21",
              "area_fraction": 0.113
            },
            {
              "hex": "#C5C1C8",
              "area_fraction": 0.103
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 1280,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "composition_optical_and_frame": "Circular fisheye view of elevator from high angle; broad curved ceiling light above, people mid/rear and large plush foreground; vertical walls bend outward, small shoes below; cyan-black outer vignette; square source does not control 3:4 result",
          "medium_light_color_texture": "Cool gray-white/pale-lavender walls, cyan-black edges and low saturation; large diffuse top light with darker lower body; fine noise/soft edge, broad spatial focus without creamy bokeh; photographic appearance",
          "intended_typography_layout": "Lower-right TikTok icon and @lilcutiedollbaby signature excluded; no creative copy"
        },
        "optional": "Adapt local light sources to Q2 while keeping cold/warm, bright/dark, perspective and material-treatment relationships. Exactly user and one AI partner.",
        "discard_with_reason": {
          "subject_scene": "Source identities, costumes, cast size and specific locations such as elevator do not override Q1/Q2/Q3; retain rendering/spatial relationships.",
          "unrelated_overlays": "Exclude platform icons, sound controls, signatures and independent brand stickers. Creative title, issue block, barcode and paper border must not be removed as watermarks."
        }
      },
      "brief": "Two masked figures holding Hello Kitty plush toward camera, source identities do not transfer; Cool gray-white/pale-lavender walls, cyan-black edges and low saturation; large diffuse top light with darker lower body; fine noise/soft edge, broad spatial focus without creamy bokeh; photographic appearance",
      "fixed_prompt_fragment": "Use every applicable layer of this single selected style_reproduction_recipe: {\"medium\":\"Cool gray/cyan-black circular fisheye photograph.\",\"layer_order\":[\"Elevated wide-field Q2 scene\",\"Central slightly rearward pair and larger near objects\",\"Circular fisheye edge curvature\",\"Cool gray/cyan-black treatment and overhead light\",\"Light noise and dark outer ring\"],\"layout_3_4\":{\"circular_field\":\"Place a circular field about 0.95 canvas-width in diameter inside vertical canvas with cyan-black exterior; modest vertical projection extension may retain fisheye relationships, without stretching faces.\",\"heads\":\"Near optical center; feet smaller from elevated perspective; neither face at far edge.\",\"ceiling\":\"A broad upper bright area curves into an arc only where scene motivated.\"},\"lighting\":\"Broad cool-white overhead illumination; brighter head/shoulders, darker lower body; pale gray-cyan wall bounce; exposed skin is not pure white.\",\"tone\":\"Cyan-black shadows/outer field, gray-white/pale-lavender highlights, subdued skin; moderate contrast, readable black clothing.\",\"texture\":\"Fine low-light noise, clear center and slightly soft edges; bright overhead area without paired starbursts from X201.\",\"avoid\":[\"Forced elevator/plush props\",\"Fish-shaped face distortion\",\"Borrowed warm-orange starbursts\",\"Source masks replacing user identity\",\"TikTok signature\"]}. Preserve user identity, Q1 design, Q2 setting and Q3 contact. Do not inherit example identities, cast size or specific location.",
      "style_reproduction_recipe": {
        "medium": "Cool gray/cyan-black circular fisheye photograph.",
        "layer_order": [
          "Elevated wide-field Q2 scene",
          "Central slightly rearward pair and larger near objects",
          "Circular fisheye edge curvature",
          "Cool gray/cyan-black treatment and overhead light",
          "Light noise and dark outer ring"
        ],
        "layout_3_4": {
          "circular_field": "Place a circular field about 0.95 canvas-width in diameter inside vertical canvas with cyan-black exterior; modest vertical projection extension may retain fisheye relationships, without stretching faces.",
          "heads": "Near optical center; feet smaller from elevated perspective; neither face at far edge.",
          "ceiling": "A broad upper bright area curves into an arc only where scene motivated."
        },
        "lighting": "Broad cool-white overhead illumination; brighter head/shoulders, darker lower body; pale gray-cyan wall bounce; exposed skin is not pure white.",
        "tone": "Cyan-black shadows/outer field, gray-white/pale-lavender highlights, subdued skin; moderate contrast, readable black clothing.",
        "texture": "Fine low-light noise, clear center and slightly soft edges; bright overhead area without paired starbursts from X201.",
        "avoid": [
          "Forced elevator/plush props",
          "Fish-shaped face distortion",
          "Borrowed warm-orange starbursts",
          "Source masks replacing user identity",
          "TikTok signature"
        ]
      }
    },
    {
      "id": "p6-X201",
      "answer_id": "q4-weird",
      "role": "photo_treatment",
      "partner_output": null,
      "source_page": 6,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Large central Ghostface mask is source content only",
          "hair": "Gray-black hood",
          "costume_accessories_materials": "Coarse soft gray-black robe; mask edge thickness versus robe fibers"
        },
        "layer_02_composition_space": "Complete circular fisheye with elevated near-large/far-small view; head upper-middle and tiny feet below; warm old elevator, paired side controls/starburst lights, graffiti walls and framed ceiling panels; black outer ring and blue-purple fringe",
        "layer_03_lighting_color_medium_surface": "Amber wood, cream mask, black vignette and orange buttons; overbright point lights with clear rays; side-lit robe edges, sharp center/soft edges and chromatic fringe; no automatic cold cinematic grade",
        "layer_04_text_graphic_frame": "Graffiti not completely readable; small control numbers not individually confirmed; environmental texture rather than invented prominent brand copy",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#0B0E15",
              "area_fraction": 0.179
            },
            {
              "hex": "#997E74",
              "area_fraction": 0.141
            },
            {
              "hex": "#14171D",
              "area_fraction": 0.125
            },
            {
              "hex": "#4D413F",
              "area_fraction": 0.125
            },
            {
              "hex": "#775445",
              "area_fraction": 0.125
            },
            {
              "hex": "#342623",
              "area_fraction": 0.11
            },
            {
              "hex": "#CEBBB3",
              "area_fraction": 0.11
            },
            {
              "hex": "#0B1019",
              "area_fraction": 0.085
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 1280,
          "height": 1280,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "composition_optical_and_frame": "Complete circular fisheye with elevated near-large/far-small view; head upper-middle and tiny feet below; warm old elevator, paired side controls/starburst lights, graffiti walls and framed ceiling panels; black outer ring and blue-purple fringe",
          "medium_light_color_texture": "Amber wood, cream mask, black vignette and orange buttons; overbright point lights with clear rays; side-lit robe edges, sharp center/soft edges and chromatic fringe; no automatic cold cinematic grade",
          "intended_typography_layout": "Graffiti not completely readable; small control numbers not individually confirmed; environmental texture rather than invented prominent brand copy"
        },
        "optional": "Adapt local light sources to Q2 while keeping cold/warm, bright/dark, perspective and material-treatment relationships. Exactly user and one AI partner.",
        "discard_with_reason": {
          "subject_scene": "Source identities, costumes, cast size and specific locations such as elevator do not override Q1/Q2/Q3; retain rendering/spatial relationships.",
          "unrelated_overlays": "Exclude platform icons, sound controls, signatures and independent brand stickers. Creative title, issue block, barcode and paper border must not be removed as watermarks."
        }
      },
      "brief": "Large central Ghostface mask is source content only; Amber wood, cream mask, black vignette and orange buttons; overbright point lights with clear rays; side-lit robe edges, sharp center/soft edges and chromatic fringe; no automatic cold cinematic grade",
      "fixed_prompt_fragment": "Use every applicable layer of this single selected style_reproduction_recipe: {\"medium\":\"Warm old-space circular strong-fisheye photograph.\",\"layer_order\":[\"Narrow deep Q2 spatial perspective\",\"Near central pair with smaller lower limbs\",\"Curved wide-field side lines and dark outer ring\",\"Warm cream/amber and paired bright starburst points\",\"Light blue-purple peripheral color fringe and grain\"],\"layout_3_4\":{\"circular_field\":\"Fit circle approximately 0.95 canvas-width in diameter within 3:4, retaining dark exterior.\",\"perspective\":\"Faces near upper-middle optical center, torso extends down to smaller feet, side walls bend; pair close enough to preserve both identities.\",\"bright_points\":\"One or two scene lamps per side with distinct rays, not a diffuse glowing fog.\"},\"lighting\":\"Small scene-motivated warm lamps on both sides produce cloth rim highlights/starbursts; central faces softly cream-lit; adapt source lamps to selected scene.\",\"tone\":\"Wood-brown/amber, cream subjects, orange points and deep outer black; blue-purple only slight peripheral fringe, not entire faces.\",\"texture\":\"Central coarse cloth weave and mask-edge thickness where applicable; softer edges, mild chromatic fringe; light points crisp without oversharpened faces.\",\"avoid\":[\"Copied elevator graffiti regardless of Q2\",\"Cold-gray X200 treatment\",\"Whole-frame orange glow\",\"Stretched central faces\",\"Q1 source grading leakage\"]}. Preserve user identity, Q1 design, Q2 setting and Q3 contact. Do not inherit example identities, cast size or specific location.",
      "style_reproduction_recipe": {
        "medium": "Warm old-space circular strong-fisheye photograph.",
        "layer_order": [
          "Narrow deep Q2 spatial perspective",
          "Near central pair with smaller lower limbs",
          "Curved wide-field side lines and dark outer ring",
          "Warm cream/amber and paired bright starburst points",
          "Light blue-purple peripheral color fringe and grain"
        ],
        "layout_3_4": {
          "circular_field": "Fit circle approximately 0.95 canvas-width in diameter within 3:4, retaining dark exterior.",
          "perspective": "Faces near upper-middle optical center, torso extends down to smaller feet, side walls bend; pair close enough to preserve both identities.",
          "bright_points": "One or two scene lamps per side with distinct rays, not a diffuse glowing fog."
        },
        "lighting": "Small scene-motivated warm lamps on both sides produce cloth rim highlights/starbursts; central faces softly cream-lit; adapt source lamps to selected scene.",
        "tone": "Wood-brown/amber, cream subjects, orange points and deep outer black; blue-purple only slight peripheral fringe, not entire faces.",
        "texture": "Central coarse cloth weave and mask-edge thickness where applicable; softer edges, mild chromatic fringe; light points crisp without oversharpened faces.",
        "avoid": [
          "Copied elevator graffiti regardless of Q2",
          "Cold-gray X200 treatment",
          "Whole-frame orange glow",
          "Stretched central faces",
          "Q1 source grading leakage"
        ]
      }
    },
    {
      "id": "p6-X202",
      "answer_id": "q4-weird",
      "role": "photo_treatment",
      "partner_output": null,
      "source_page": 6,
      "duplicate_of": null,
      "raw_layer_json": {
        "layer_01_subject": {
          "face_mask_or_objects": "Four game skeletons: very large front-central head and smaller left/middle/right rear heads; extra figures do not transfer",
          "hair": "No hair",
          "costume_accessories_materials": "Yellow bones and black gaps, not photographic skin materials"
        },
        "layer_02_composition_space": "Game-like fisheye selfie, foreground head tilted right and dominating frame with ribs/hands below; three rear skeletons, enclosed green elevator, checker floor and controls/red display; extreme-wide depth/dark corners",
        "layer_03_lighting_color_medium_surface": "Clearly retro low-resolution 3D game appearance: faceted geometry, stairstep pixel edges, low-resolution textures, dither/compression noise; fluorescent cyan-green environment, bone-yellow foreground and black sockets; simplified rough materials rather than real skin or smooth modern CGI; game medium must remain",
        "layer_04_text_graphic_frame": "Red display resembles 14 but low resolution prevents certainty; no readable creative title; wall patterns do not become text",
        "layer_05_measured_color_distribution": {
          "method": "Original embedded image resized within a 240-pixel envelope and adaptively quantized to 8 RGB colors. Approximate area includes background/watermarks; not intrinsic object color or an original grading LUT.",
          "swatches": [
            {
              "hex": "#3D7C50",
              "area_fraction": 0.154
            },
            {
              "hex": "#DCC173",
              "area_fraction": 0.145
            },
            {
              "hex": "#262726",
              "area_fraction": 0.143
            },
            {
              "hex": "#454E37",
              "area_fraction": 0.132
            },
            {
              "hex": "#2F3E30",
              "area_fraction": 0.126
            },
            {
              "hex": "#151615",
              "area_fraction": 0.11
            },
            {
              "hex": "#7AB06E",
              "area_fraction": 0.099
            },
            {
              "hex": "#7B8043",
              "area_fraction": 0.091
            }
          ]
        },
        "layer_06_source_geometry": {
          "width": 1200,
          "height": 1200,
          "destination": "Reflow to 3:4 vertical without stretching; retain relative subject/title/frame visual weights."
        },
        "layer_07_occlusion_and_depth": "Foreground, middle, background, occlusion and cropping follow layer_02. Glass, reflections, paper and screenshot layers follow layers_03/04. Do not invent absent layers.",
        "layer_08_evidence_limits": {
          "camera_metadata": "Focal length, aperture, shutter, ISO, film stock and exact physical light positions cannot be verified from this image; do not invent them.",
          "font_identity": "Describe visible letterforms only; original font file/family unknown.",
          "editing_layers": "Visible-layer analysis cannot recover original PSD/3D project layers, hidden regions or occluded details.",
          "color": "HEX swatches approximate measured quantized RGB, not precise intrinsic character colors. Distinguish illumination color from grading."
        },
        "layer_index": {
          "subject_face": "layer_01_subject.face_mask_or_objects",
          "hair": "layer_01_subject.hair",
          "costume_and_surface": "layer_01_subject.costume_accessories_materials",
          "foreground_middle_background_camera_occlusion": "layer_02_composition_space",
          "illumination_palette_contrast_medium_filter_grain": "layer_03_lighting_color_medium_surface",
          "typography_graphics_frame_and_UI": "layer_04_text_graphic_frame",
          "approximate_measured_palette": "layer_05_measured_color_distribution",
          "original_aspect_ratio_and_reframe": "layer_06_source_geometry"
        }
      },
      "generation_transfer": {
        "keep": {
          "composition_optical_and_frame": "Game-like fisheye selfie, foreground head tilted right and dominating frame with ribs/hands below; three rear skeletons, enclosed green elevator, checker floor and controls/red display; extreme-wide depth/dark corners",
          "medium_light_color_texture": "Clearly retro low-resolution 3D game appearance: faceted geometry, stairstep pixel edges, low-resolution textures, dither/compression noise; fluorescent cyan-green environment, bone-yellow foreground and black sockets; simplified rough materials rather than real skin or smooth modern CGI; game medium must remain",
          "intended_typography_layout": "Red display resembles 14 but low resolution prevents certainty; no readable creative title; wall patterns do not become text"
        },
        "optional": "Adapt local light sources to Q2 while keeping cold/warm, bright/dark, perspective and material-treatment relationships. Exactly user and one AI partner.",
        "discard_with_reason": {
          "subject_scene": "Source identities, costumes, cast size and specific locations such as elevator do not override Q1/Q2/Q3; retain rendering/spatial relationships.",
          "unrelated_overlays": "Exclude platform icons, sound controls, signatures and independent brand stickers. Creative title, issue block, barcode and paper border must not be removed as watermarks."
        }
      },
      "brief": "Four game skeletons: very large front-central head and smaller left/middle/right rear heads; extra figures do not transfer; Clearly retro low-resolution 3D game appearance: faceted geometry, stairstep pixel edges, low-resolution textures, dither/compression noise; fluorescent cyan-green environment, bone-yellow foreground and black sockets; simplified rough materials rather than real skin or smooth modern CGI; game medium must remain",
      "fixed_prompt_fragment": "Use every applicable layer of this single selected style_reproduction_recipe: {\"medium\":\"Retro low-resolution 3D game screenshot with fisheye-selfie perspective; never photographic.\",\"layer_order\":[\"Q2 scene built as low-polygon geometry and low-resolution textures\",\"User and Q1 partner as identifiable game characters\",\"Large near head and smaller rear figure in extreme-wide perspective\",\"Cyan-green environment and bone-yellow/warm-yellow highlight blocks\",\"Stairstep pixel edges, dither/compression noise and dark corners\"],\"layout_3_4\":{\"foreground\":\"Main face near camera and slightly tilted, occupying much of frame; second person behind but clearly identifiable.\",\"background\":\"Back wall, ground grid and side lines communicate wide-angle depth; do not copy three extra skeletons.\",\"crop\":\"Vertical view includes heads/shoulders and some chest/hands; do not turn the user into a skeleton.\"},\"lighting\":\"Broad green environmental reflection, warm-yellow main highlight blocks and black occlusion; simplified faceted lighting rather than cinematic soft skin.\",\"tone\":\"Acid cyan-green/fluorescent green environment and warm bone-yellow source-subject value relationship. Game-transform people with recognizable skin-tone basis and yellow-green treatment; black masses define silhouette.\",\"texture\":\"Low polygon count, visible stairsteps, low-resolution maps, local stepped color/dither. Retain eye-nose-mouth structure; smooth modern renders with film grain do not reproduce this style.\",\"avoid\":[\"Photographic people\",\"Modern detailed PBR/plastic CGI\",\"Creamy bokeh\",\"Fluorescent-green filter alone\",\"Removed pixel edges/facets\",\"Copied four-person cast\"]}. Preserve user identity, Q1 design, Q2 setting and Q3 contact. Do not inherit example identities, cast size or specific location.",
      "style_reproduction_recipe": {
        "medium": "Retro low-resolution 3D game screenshot with fisheye-selfie perspective; never photographic.",
        "layer_order": [
          "Q2 scene built as low-polygon geometry and low-resolution textures",
          "User and Q1 partner as identifiable game characters",
          "Large near head and smaller rear figure in extreme-wide perspective",
          "Cyan-green environment and bone-yellow/warm-yellow highlight blocks",
          "Stairstep pixel edges, dither/compression noise and dark corners"
        ],
        "layout_3_4": {
          "foreground": "Main face near camera and slightly tilted, occupying much of frame; second person behind but clearly identifiable.",
          "background": "Back wall, ground grid and side lines communicate wide-angle depth; do not copy three extra skeletons.",
          "crop": "Vertical view includes heads/shoulders and some chest/hands; do not turn the user into a skeleton."
        },
        "lighting": "Broad green environmental reflection, warm-yellow main highlight blocks and black occlusion; simplified faceted lighting rather than cinematic soft skin.",
        "tone": "Acid cyan-green/fluorescent green environment and warm bone-yellow source-subject value relationship. Game-transform people with recognizable skin-tone basis and yellow-green treatment; black masses define silhouette.",
        "texture": "Low polygon count, visible stairsteps, low-resolution maps, local stepped color/dither. Retain eye-nose-mouth structure; smooth modern renders with film grain do not reproduce this style.",
        "avoid": [
          "Photographic people",
          "Modern detailed PBR/plastic CGI",
          "Creamy bokeh",
          "Fluorescent-green filter alone",
          "Removed pixel edges/facets",
          "Copied four-person cast"
        ]
      }
    }
  ],
  "reference_input_rules": {
    "selfie": "Identity, original skin-tone basis and hair only; exclude source background, pose, lighting and filter.",
    "q1": "Appearance and character design only, including intrinsic garment/makeup patterns and costume text.",
    "q2": "Spatial objects and weather; Q4 controls whole-image medium.",
    "q3": "Contact, support, position and gaze; exclude original build, identity, outfit, lighting and setting.",
    "q4": "Medium, illumination/color, filter/texture, optics, framing and creative typography; preserve necessary style layers, remove unrelated UI/credits.",
    "new_reference": "Analyze the same visible-layer schema and identify role. Only explicit style-reference intent replaces Q4; person-only images must not change Q4."
  },
  "presentation_rules": {
    "language": "English",
    "user_visible_fields": [
      "questions[].question",
      "questions[].options[].label"
    ],
    "internal_only_fields": [
      "id",
      "mapping_label",
      "reference_status",
      "reference_ids",
      "references_by_partner_output",
      "label_only_fallback",
      "reference_profiles",
      "generation_transfer",
      "style_reproduction_recipe"
    ],
    "option_display": "Show clean English option labels only. Do not append parenthetical explanations, mapped scenes/styles, character names, reference IDs or execution notes. Keep these internally for generation.",
    "followup": "Use short natural English requests for missing selfie or boyfriend/girlfriend preference. Do not expose internal JSON or prompts unless explicitly requested.",
    "interaction": "Prefer an interactive choice popup. Use request_user_input_async when available; bundle unanswered questions with clean English labels, await submitted answers, and map them to option IDs. A preselected default is not an answer. Fall back to numbered English options only when no compatible dialog exists."
  }
}
```
