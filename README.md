# PMV
# Current Problems in AI Image Generation

| No. | Problem | Short Meaning | Example |
|---|---|---|---|
| 1 | Prompt not followed | AI ignores some prompt details | Prompt says red umbrella + black bag, but bag is missing |
| 2 | Wrong object position | AI struggles with left/right/under/behind | Cat should be under table, but appears on table |
| 3 | Bad text in image | AI creates broken spellings | `SALE 50% OFF` becomes `SLAE 5O% OF` |
| 4 | Wrong object count | AI cannot count exactly | Prompt says 3 apples, output has 5 |
| 5 | Hand/finger errors | Hands look unnatural | 6 fingers or twisted fingers |
| 6 | Face inconsistency | Same person changes across images | Character face changes in every image |
| 7 | Body shape errors | Human anatomy becomes unrealistic | Extra arm, long neck, bad legs |
| 8 | Poor identity preservation | Reference face changes | Upload your photo, AI changes your face |
| 9 | Bad editing control | AI edits extra areas | Change shirt color, but face also changes |
| 10 | Small details missing | AI ignores minor objects | Watch on left wrist is missing |
| 11 | Logo distortion | Logos become broken | Nike logo looks fake |
| 12 | Complex scene confusion | AI mixes roles/actions | Doctor, nurse, patient roles get mixed |
| 13 | Poor cultural accuracy | Culture details become incorrect | Indian wedding looks mixed with other cultures |
| 14 | Bad physics | Image breaks real-world logic | Floating object or wrong reflection |
| 15 | Lighting inconsistency | Shadows and light do not match | Light from left, shadow goes wrong way |
| 16 | Long prompt issue | AI ignores long prompt parts | Outfit correct, but pose/background wrong |
| 17 | Plastic skin look | Faces look too smooth/fake | No pores, no natural skin texture |
| 18 | AI detection issue | Hard to know real vs AI | Fake photo looks like real iPhone image |
| 19 | Bias | AI reflects data bias | `CEO` mostly becomes older man |
| 20 | Deepfake misuse | Fake image of real person | Person shown doing something they never did |
| 21 | Copyright/style issue | AI may copy artist/brand style | Image too similar to copyrighted work |
| 22 | Data privacy issue | Private images may be used in training | Personal face learned from internet data |
| 23 | Poor evaluation metrics | Hard to measure true quality | Image looks good but prompt match is bad |
| 24 | Low pose control | Exact pose is difficult | Hand-in-pocket pose comes wrong |
| 25 | Multi-character interaction | People interactions get mixed | Boy giving flower to girl, hands overlap badly |

---

# Best Research-Friendly Topics

| No. | Topic | Why It Is Useful |
|---|---|---|
| 1 | Prompt Following | Checks whether image matches prompt |
| 2 | Text in Image | Fixes wrong spelling in generated images |
| 3 | Identity Preservation | Keeps same face/person across images |
| 4 | Image Editing Control | Edits only selected part |
| 5 | AI Image Evaluation | Judges quality and prompt accuracy |
| 6 | Human Anatomy Correction | Fixes hands, fingers, body errors |
| 7 | Cultural Accuracy | Improves correct cultural representation |
| 8 | Bias Detection | Finds unfair or biased outputs |
| 9 | Same Character Generation | Useful for comics, ads, games |
| 10 | Realism/Physics Correction | Makes image look more real |

---

# Best Project Ideas

| Project Name | Problem Solved | Main Features | Tech Stack |
|---|---|---|---|
| VisionJudge AI | AI images look good but may not match prompt | Prompt match, object count, OCR text check, image quality | Python, CLIP, OCR, YOLO, OpenCV, Streamlit |
| TextFix AI | AI writes wrong text in image | Detect wrong text and replace with correct text | Python, OCR, OpenCV, PIL |
| IdentityLock AI | AI changes face from reference image | Preserve same face while changing outfit/background | Python, Stable Diffusion, ControlNet, InsightFace |
| SmartEdit AI | AI changes unwanted areas | Edit only selected masked area | SAM, Stable Diffusion Inpainting, OpenCV |
| LayoutGen AI | AI fails object position | Convert prompt into layout boxes before generation | NLP, ControlNet, Stable Diffusion, Python |
