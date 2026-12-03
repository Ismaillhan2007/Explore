# Explore (`RoomVR`) — Comprehensive Repository & Architecture Analysis

> **Repository:** `https://github.com/Ismaillhan2007/Explore`  
> **Scope:** Full analysis of commit history (56 commits / 18 PRs, Nov 5–8, 2026), Markdown documentation (11 files), end-to-end functionality, contributor responsibilities, the 7-step image-to-scene algorithm, and the core code chunks powering the architecture.

---

## 1. Detailed Functionality

**Explore — Room Walkthrough VR** is a 72-hour hackathon project (Alkek Immersion Studio, Texas State) built on **Unity 6000.6.7f1** (Universal Render Pipeline, OpenXR, XR Interaction Toolkit 3.7) targeting **Meta Quest 3S**, paired with a local **Python 3.12 computer-vision pipeline** and **procedural Blender room builders**.

### Core Capabilities

1. **Walkable VR Rooms with Baked Radiance & Independent Physics**
   - Four Unity scenes live in `Assets/_Project/Scenes/`:
     - **`RenderedRoom.unity`** (Room 1, 4.2 × 5.6 × 3.5 m, first build scene): Photo-inspired bedroom/studio with bed, sofa, bookcase, desk, chair, coffee table, bedside table, and **3 pickables** (`mug`, `lamp`, `book`).
     - **`LivingRoomSofa.unity`** (Room 2, 4.2 × 4.8 × 2.7 m): Grey 3-seat sofa, posters, curtained window, brass floor lamp (static), ribbed walnut drum coffee table, hourglass side table, knitted pouf, and **3 pickables** (`mug` & `book` on coffee table, `lamp` on side table).
     - **`LivingRoomTV.unity`** (Room 3, 4.6 × 5.0 × 3.0 m with 2.75 m coffered beams): Slatted oak TV wall with 65" TV & cabinet, niche shelves, swivel armchair, accent chair, tiered coffee table, brass side table, and **3 pickables** (`book` on coffee table, `mug` on side table, `lamp` on TV cabinet).
     - **`TestRoom.unity`**: Minimal XR sandbox with teleport floor, table, and 3 `PickableCube` prefabs.
   - **Locomotion & Interaction:** Uses XRI Starter Assets for tracked walking, teleportation (restricted to floor colliders on interaction layer bit 31), snap turning (to prevent motion sickness), and near/far grabbing.
   - **Pickable Physics:** Every pickable prefab (`mug`, `book`, `lamp`, `PickableCube`) carries a `Collider`, `Rigidbody` (`Interpolate` + `ContinuousDynamic`), and `XRGrabInteractable` (`useDynamicAttach = true`) so objects can be lifted, moved, and dropped onto tables without tunneling.
   - **Baked Static Scenery + Tintable Walls:** Room architecture and static furniture are modeled procedurally in Blender and baked in Cycles into 4096 px (`Furnishings.png`) and 2048 px (`Architecture.png`) radiance atlases, rendered in Unity with `Universal Render Pipeline/Unlit` (zero runtime GI cost). Walls (`Architecture`) are kept as a separate mesh and material so `_BaseColor` can tint wall color without affecting furniture.

2. **Photo-to-VR Pipeline & In-Unity Editor Workflow (`RoomVR → Photo to VR`)**
   - Users pick either a **Unity render** of a built room (e.g., `docs/demo/sofa-moved-unity.png` or `docs/demo/tv-moved-unity.png`, where objects have been moved to layouts the algorithm has never seen) or a **real photograph** (`pipeline/photos/living_room_tv.jpg`).
   - Clicking **Run algorithm** launches `pipeline/.venv/bin/python run_pipeline.py` asynchronously with live 7-step progress tracking, optional **Offline** mode (`HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`), and displays the resulting `detections.png` overlay and placed 3D coordinates.
   - Clicking **Open room & Play (generated result)** opens the room scene and enters Play mode; `PickableSceneLoader` automatically removes the room's default pickables and spawns the pipeline's detected pickables at their computed positions, rotations, and scales.
   - **Non-destructive by design:** Exiting Play mode clears `SessionState` (`RoomVR.PipelineSceneJson`), so scenes on disk are never mutated.

3. **Desktop Testing vs. Standalone Meta Quest 3S Deployment**
   - **Without a headset:** Every scene includes the **XR Device Simulator** prefab for keyboard/mouse walking, teleporting, and grabbing inside the Unity Editor.
   - **Headset build:** `ConfigureQuest.cs` enforces Android IL2CPP, ARM64, Vulkan, and OpenXR Meta Quest features; **RoomVR → Build Quest APK** (`BuildQuest.cs`) outputs `Builds/RoomVR.apk`. Because the ~1.6 GB ML models run on the laptop, **Copy to StreamingAssets (headset build)** copies the generated JSON to `Assets/StreamingAssets/pipeline/<Room>.json`, which standalone builds load at runtime via `PickableSceneLoader.LoadFromStreamingAssets(...)`.

4. **Headless Verification, Demo Generation & Automated Testing**
   - **Python test suite (40 unit tests):** Geometry, camera intrinsics, focal correction, Step 4 filtering, Step 5/6 placement/scaling, and Levenberg–Marquardt camera alignment — all runnable in seconds with zero ML weights downloaded.
   - **Unity EditMode & PlayMode tests:** Validate prefab components, scene integrity, table-surface alignment, automated XR walk/boundary collision, automated grab → lift → release → settle physics across all 3 rooms, and `PickableSceneLoader` runtime behavior.
   - **Headless Visual Preview & Smoke Tests:** `PipelineScenePreview.cs` renders any scene JSON from a room's reference (or solved photo) camera without saving; `PhotoToVRWindow.Smoke()` runs the entire Python-to-Unity pipeline in batch mode.

---

## 2. Commit History & Evolution

The repository spans **56 commits** across **18 merged PRs** over a 4-day sprint (**Nov 5 – Nov 8, 2026**):

| Phase | Dates | PRs / Commits | Key Deliverables |
|---|---|---|---|
| **1. Bootstrap & Quest Foundation** | Nov 5–6 | `570d623`..`59a8523` | Unity 6000.6.7f1 project, URP + OpenXR + XRI 3.7, Git LFS + `UnityYAMLMerge` (`tools/setup-git.sh`), `TestRoom`, Quest Android/Vulkan settings & APK builder, GitHub Actions CI, `PLAN.md`, `TEAM.md`, `CLAUDE.md`. |
| **2. Pickable Assets & Room 1** | Nov 6–7 | PR #1, #4, #5, #6, #7, #10, #13 | `mug.prefab`, `book.prefab`, `lamp.prefab`; procedural Blender + Unity `RenderedRoom`; replacing baked bedside lamp with grabbable `lamp.prefab`; integrating `book.prefab` into `RenderedRoom` and `BuildRenderedRoom.cs`; EditMode/PlayMode grab tests. |
| **3. Pipeline Skeleton & Steps 1–3** | Nov 7 | PR #3, #8, `827d179` | 7-step architecture, `datatypes.py`, `model_library.json`, `validate_scene.py`; Step 1 (intrinsics/EXIF), Step 2 (Depth Anything V2 Metric-Indoor + focal correction), Step 3 (RANSAC floor/ceiling/walls/scale); measurements of two real living-room photos. |
| **4. Two Living Rooms** | Nov 7 | PR #9, #11 | `LivingRoomSofa` (4.2×4.8×2.7 m) and `LivingRoomTV` (4.6×5.0×3.0 m) built in Blender & Unity from Step 3 measurements, each with 3 pickables and full EditMode/PlayMode test suites. |
| **5. Pipeline Steps 4–6 & Camera Alignment** | Nov 7–8 | PR #12, #14, #15, #16 | Step 4 (Grounding DINO + SAM + box-based 3D size check + CLIP); Step 5 (ray-plane & table-relative placement); Step 6 (prefab matching + viewing-angle scale); `align_camera.py` (LM solver); `PipelineScenePreview.cs`; portrait focal-length bugfix; `make_demo.py`. |
| **6. Unity Photo-to-VR Integration & Runbook** | Nov 8 | PR #17, #18 | `PickableSceneLoader`, `PickableRegistry`, `PickableRegistryBuilder`, `PhotoToVRWindow`; moved-object demo layouts; `docs/PHOTO_TO_VR.md` and `docs/CODEX_RUNBOOK.md`. |

---

## 3. Team Roles & Individual Responsibilities

[TEAM.md](../TEAM.md) defines three planned roles (**Role A**: XR/Unity Engineer, **Role B**: 3D Pipeline & Photo Algorithm, **Role C**: Integration, UI, Demo & Repo). In git history, four contributors delivered the codebase as follows:

### 1. Ismailkhan / Ismaillhan2007 — **42 commits** (30 feature/fix + 12 PR merges)
*Acted as lead architect spanning Role A (Unity/XR), Role B (CV pipeline & Blender rooms), and documentation.*
- **Unity & Quest Infrastructure:** Initialized Unity 6000.6.7f1, URP, OpenXR, XRI 3.7, `TestRoom`, `ConfigureQuest.cs`, `BuildQuest.cs`, `ImportXRSamples.cs`, `.gitattributes` (LFS + UnityYAMLMerge), `tools/setup-git.sh`, and `.github/workflows/unity-ci.yml`.
- **Procedural 3D Rooms:** Authored all three Blender generation/baking scripts (`tools/room/build_room.py`, `build_living_room_sofa.py`, `build_living_room_tv.py`) and their Unity scene builders (`BuildRenderedRoom.cs`, `BuildLivingRoomSofa.cs`, `BuildLivingRoomTV.cs`).
- **End-to-End CV Pipeline:** Built the pipeline skeleton, `datatypes.py`, `model_library.json`, `validate_scene.py`, `evaluate.py`, `run_pipeline.py`, `make_demo.py`, Steps 1–7 (`step1_camera.py` through `step7_export.py`), `align_camera.py`, landmarks, demo layouts, and all 40 Python unit tests.
- **Unity Runtime & Editor Bridge:** Built `PickableRegistry.cs`, `PickableSceneLoader.cs`, `PickableRegistryBuilder.cs`, `PhotoToVRWindow.cs`, `PipelineScenePreview.cs`, and all EditMode/PlayMode test suites.
- **Documentation:** Authored `README.md`, `PLAN.md`, `TEAM.md`, `CLAUDE.md`, `pipeline/README.md`, and all `docs/*.md` guides.

### 2. Esther Par — **6 commits** (PR #1, PR #6, `pipeline-steps-1-2`)
*Owned core pickable 3D prefabs and early CV pipeline prototyping (Role B).*
- **`90a2ebe` (PR #1):** Created `Assets/_Project/Prefabs/Pickables/mug.prefab`, imported the Coffee Mug OBJ/MTL asset (`Coffee Mug by Michael Fuchs - eYH-QqBybgU`), and initialized `Assets/_Project/Models/CREDITS.md` with CC-BY attribution.
- **`8c795cd`, `d757a2b`, `20a62d4`, `b4a9dbc` (PR #6):** Created `Assets/_Project/Prefabs/Pickables/lamp.prefab`; initially imported a downloaded lamp FBX, then replaced it with a custom `Assets/_Project/Models/BedsideLamp/bedside_lamp.obj` matching Room 1's bedside lamp dimensions from `build_room.py`, and cleaned up the unused downloaded model, material, and credit entry.
- **`827d179` (`origin/pipeline-steps-1-2`):** Implemented the initial version of pipeline Steps 1–2 (`step1_camera.py` camera intrinsics and `step2_depth.py` depth estimation with debug depth map rendering on `pipeline/photos/room_a.png`).

### 3. kevdidit — **3 commits** (PR #5, PR #10, merged PR #12)
*Owned the pickable book asset, Room 1 book integration, and pipeline PR review (Role B / C).*
- **`0a60eb5` (PR #5):** Built `Assets/_Project/Prefabs/Pickables/book.prefab` along with its URP materials (`Assets/_Project/Materials/Book_brown.mat` and `Book_Pages.mat`), wired with collider, Rigidbody, and `XRGrabInteractable`.
- **`572b558` (PR #10):** Placed `book.prefab` into `Assets/_Project/Scenes/RenderedRoom.unity` and updated `Assets/_Project/Tests/EditMode/RenderedRoomTests.cs` to validate three pickables instead of two.
- **`aef9d64`:** Reviewed and merged PR #12 (`pipeline-step-4`).

### 4. elgorythme — **5 commits** (PR merges #7, #13, #16, #17, #18)
*Owned PR review and `main`-branch gatekeeping (Role C).*
- Reviewed and merged 5 critical pull requests into `main` (`swap-bedside-lamp`, `room1-book-in-builder`, `fix-tv-lamp-and-focal-correction`, `photo-to-vr`, `codex-runbook`), enforcing the `CLAUDE.md` rule that a human reviews and clicks merge so `main` stays green.

---

## 4. Markdown Documentation Inventory

| File | Responsibility |
|---|---|
| `README.md` | 15-minute developer onboarding, exact Unity version (`6000.6.7f1`), Git LFS + `setup-git.sh`, scene ownership rules, XR Device Simulator, and Quest APK build instructions. |
| `PLAN.md` | 72-hour hackathon plan: concept, tech stack, timeline, Must/Should/Nice-to-Have criteria, risk mitigations, pitch outline, and organizer questions. |
| `TEAM.md` | Role split (A/B/C), folder ownership map, working agreements, and the B-to-A Scene JSON Contract. |
| `CLAUDE.md` | Team & AI-reviewer guardrails: no AI-attribution commit trailers, pickable component requirements, separate tintable walls, no hand-editing Unity YAML, LFS rules, and PR checklist. |
| `pipeline/README.md` | Full technical specification of the 7-step CV algorithm, coordinate conventions, JSON contract, `model_library.json` schema, CLI commands, accuracy benchmarks, and camera alignment analysis. |
| `docs/PHOTO_TO_VR.md` | Live demo guide for **RoomVR → Photo to VR**, 2-minute judge script, offline model warmup, StreamingAssets headset deployment, and honest scope limits. |
| `docs/CODEX_RUNBOOK.md` | Step-by-step runbook for a coding agent to run Python tests, CV pipeline runs, Unity EditMode/PlayMode/Smoke batch tests, and prepare the editor for demo. |
| `docs/RENDERED_ROOM.md` | Room 1 (`RenderedRoom`) build commands, Cycles baking limits, pickables, and test verification. |
| `docs/LIVING_ROOM_SOFA.md` | Room 2 (`LivingRoomSofa`) build commands, furnishings, 3 pickables, and Step 3 measurements. |
| `docs/LIVING_ROOM_TV.md` | Room 3 (`LivingRoomTV`) build commands, furnishings, 3 pickables, and Step 3 measurements. |
| `Assets/_Project/Models/CREDITS.md` | 3D asset licensing & attribution (Coffee Mug by Michael Fuchs, CC-BY). |

---

## 5. System Architecture

```mermaid
flowchart LR
    subgraph Offline["Offline Authoring (Blender -> Unity)"]
        B["tools/room/build_*.py<br/>(Blender + Cycles Bake)"] --> FBX["Assets/_Project/Models/<br/>(FBX + 4K/2K Radiance Atlases)"]
        FBX --> EB["Assets/_Project/Editor/Build*.cs<br/>(Scene Builders)"]
        EB --> SC["Assets/_Project/Scenes/<br/>RenderedRoom / LivingRoomSofa / LivingRoomTV"]
    end

    subgraph Pipeline["Photo -> Scene Python Pipeline (pipeline/)"]
        IMG["Photo or Unity Render"] --> RUN["run_pipeline.py<br/>(Steps 1 -> 7)"]
        LIB["model_library.json<br/>(Rooms, Surfaces, Models, Cameras)"] --> RUN
        LM["landmarks/*.json + align_camera.py<br/>(LM Camera Solver)"] --> LIB
        RUN --> VAL["validate_scene.py --strict"]
        VAL --> JSON["scene_*.json<br/>(Version 1 Contract)"]
    end

    subgraph Unity["Unity 6 VR App (Assets/_Project/)"]
        WIN["PhotoToVRWindow.cs<br/>(Editor UI)"] -->|spawns Python| RUN
        WIN -->|SessionState / StreamingAssets| LOAD["PickableSceneLoader.cs<br/>(Runtime)"]
        REG["PickableRegistry.asset<br/>(from model_library.json)"] --> LOAD
        SC --> LOAD
        JSON --> LOAD
        LOAD --> VR["Walkable VR Room<br/>(XRI 3.7 + OpenXR / Quest 3S)"]
    end
```

### Shared Contracts & Coordinate System
- **Single Source of Truth (`pipeline/model_library.json`):** Stores every room's `size_m`, `camera`, `spawn`, `default_tint`, static `surfaces` (circle/box centers, dimensions, `top_y`), solved `photo` camera + `surface_pixels`, and every pickable model's `height_m`, `plausible` 3D filter bounds, `footprint_m`, and `scale_from` rule. Unity mirrors the model entries into `Assets/_Project/Resources/PickableRegistry.asset` via `PickableRegistryBuilder.cs`.
- **Coordinate Conventions:** Camera space (right-handed, Y-down, +Z forward) maps to Unity world space (left-handed, **+Y up**, +Z away from camera, origin at room floor center `y = 0`). Blender Z-up/Y-forward maps to Unity by swapping Y and Z.
- **Scene JSON Contract (`version: 1`):**
  ```json
  {
    "version": 1,
    "room": "RenderedRoom",
    "wallColor": "#ffffff",
    "objects": [
      { "label": "mug", "model": "mug", "position": [0.80, 0.49, 0.68], "rotationY": 0, "scale": 1.0 }
    ]
  }
  ```

---

## 6. How the Image → Scene Algorithm Works

Orchestrated by `pipeline/run_pipeline.py` using typed dataclasses in `pipeline/steps/datatypes.py`, the pipeline executes 7 steps in ~15–20 s on Apple Silicon MPS using ~1.6 GB of open-weight Hugging Face models:

```mermaid
flowchart TD
    S1["Step 1: Camera Intrinsics<br/>step1_camera.py"] --> S2["Step 2: Metric Depth + Focal Fix<br/>step2_depth.py"]
    S2 --> S3["Step 3: Room Geometry & Scale<br/>step3_room.py"]
    S3 --> S4["Step 4: Detect + Segment + Size + CLIP<br/>step4_detect.py"]
    S4 --> S5["Step 5: 3D Surface Placement<br/>step5_place.py"]
    S5 --> S6["Step 6: Prefab Match & Scale<br/>step6_match.py"]
    S6 --> S7["Step 7: JSON Export & Validation<br/>step7_export.py + validate_scene.py"]
```

1. **Step 1 — Camera Intrinsics (`step1_camera.py`):** Loads & EXIF-transposes the photo, downscales to `MAX_LONG_SIDE = 1024`, and computes pinhole `(fx, fy, cx, cy)` with priority: `--hfov` > EXIF `FocalLengthIn35mmFilm` (`f35 / 36 * long_side`) > 26 mm phone equivalent on the long side.
2. **Step 2 — Metric Depth (`step2_depth.py`):** Runs `depth-anything/Depth-Anything-V2-Metric-Indoor-Small-hf`, applies portrait-safe focal correction normalized by the **short side**, and back-projects pixels into a 3D camera-space point cloud.
3. **Step 3 — Room Geometry (`step3_room.py`):** RANSAC-fits the floor plane (bottom 45% of image, normal within 50° of up), calibrates scale (known camera height > 2.7 m ceiling prior > metric depth), detects ceiling as the densest 10 cm band above the camera, RANSAC-fits 2D floor-plan walls requiring mid-height presence (1.0–1.6 m and 1.6–2.2 m) to reject furniture, axis-aligns yaw, and builds the 4×4 `cam_to_world` transform.
4. **Step 4 — Detection, Segmentation & Filtering (`step4_detect.py`):** Runs **Grounding DINO tiny** at full resolution (`"book . mug . table lamp ."`, score ≥ 0.30, per-label NMS IoU 0.5) → **SAM base** pixel masks (eroded 2 px) → box-based 3D size & base-height check against `model_library.json` `plausible` ranges → **CLIP ViT-B/32** second-opinion classifier (≥ 0.35) against curated look-alikes (plant pots, candles, drinking glasses).
5. **Step 5 — 3D Surface Placement (`step5_place.py` + `align_camera.py`):**
   - **Built-room renders (`--render` / `--answers`):** Pure ray-plane geometry using the room's reference camera (no depth distortion) → **1–6 cm accuracy** (3/3 Sofa, 3/3 TV, 2/2 Room 1, 0 false positives).
   - **Real photos (`rooms.<room>.photo`):** Uses Levenberg–Marquardt landmark-aligned photo cameras (`align_camera.py`) and places each object **relative to its table's marked center pixel**, compensating for ~0.5 m hand-modeling offsets in furniture placement.
   - **Unknown rooms:** Falls back to Step 4's depth-based center projected into Step 3's room frame.
6. **Step 6 — Prefab Match & Viewpoint-Aware Scale (`step6_match.py`):** Maps labels to available prefabs and computes scale relative to real-world height/width while compensating for camera depression angle (`height * cos(a) + depth * sin(a)`), clamped to `[0.7, 1.4]`.
7. **Step 7 — Export & Strict Validation (`step7_export.py` + `validate_scene.py`):** Rounds coordinates to 2 decimals and yaw to integer degrees, writes the JSON, and fails the run if `validate_scene.py --strict` detects out-of-bounds positions, invalid scales, or unknown models.

---

## 7. Core Code Chunks Powering the Architecture

Below are the exact code chunks that implement the most critical architectural decisions in the repository.

### Chunk 1 — Portrait-Safe Monocular Depth Focal Correction
**File:** `pipeline/steps/step2_depth.py` (lines 20–34)  
Depth Anything V2's processor always resizes the **short side** of any image to 518 px. Normalizing focal length by `min(width, height)` instead of `width` eliminated a 4/3 depth bias on portrait photos/renders (cutting depth-only height errors from +76%/+59%/+24% to +31%/+21%/−7%):

```python
TRAIN_HFOV_DEG = 60.0
TRAIN_SIZE = (1024, 768)

def focal_correction(cam: Camera) -> float:
    """Multiply the model's depth by this to account for a lens wider/narrower than training."""
    import math
    train_fx = (TRAIN_SIZE[0] / 2) / math.tan(math.radians(TRAIN_HFOV_DEG) / 2)
    train = train_fx / min(TRAIN_SIZE)                          # fx / short side at training: 1.155
    return (cam.fx / min(cam.width, cam.height)) / train
```

### Chunk 2 — Camera-to-World Transform Construction
**File:** `pipeline/steps/step3_room.py` (lines 268–272)  
Turns the RANSAC floor-aligned basis `(r, u, f)`, the axis-aligned wall yaw `Ryaw`, the calibrated metric `scale`, and the room-center origin `(-ox, cam_h, -oz)` into a single 4×4 matrix mapping camera-space depth points directly into Unity world space:

```python
Rcw = np.stack([r, u, f])                  # camera -> floor frame (before yaw)
Ryaw = np.array([[cy, 0, -sy], [0, 1, 0], [sy, 0, cy]])
M = np.eye(4)
M[:3, :3] = Ryaw @ Rcw * scale
M[:3, 3] = [-ox, cam_h, -oz]
```

### Chunk 3 — Robust Box-Based 3D Size & Base-Height Filter
**File:** `pipeline/steps/step4_detect.py` (lines 176–198)  
Measuring a mask's 3D points directly failed because monocular depth blurs at small object edges (a 10 cm mug measured 28 cm wide). Taking **one median depth** inside the eroded SAM mask and projecting the 2D bounding box through the focal length gives accurate physical dimensions and base heights, rejecting floor lamps, sconces, and high shelf decor:

```python
def measure(det: Detection, points: Any, room: Any, cam: Any) -> dict | None:
    p = points[det.mask]
    if len(p) < 10:
        return None
    z = float(np.median(p[:, 2]))
    x0, y0, x1, y1 = det.box
    s = room.scale
    M = room.cam_to_world
    u, v = (x0 + x1) / 2, y1
    bottom_cam = np.array([(u - cam.cx) / cam.fx * z, (v - cam.cy) / cam.fy * z, z])
    bottom = M[:3, :3] @ bottom_cam + M[:3, 3]
    centre = np.median(p @ M[:3, :3].T + M[:3, 3], axis=0)
    height_m, width_m = (y1 - y0) * z / cam.fy * s, (x1 - x0) * z / cam.fx * s
    return {"height_m": height_m, "width_m": width_m, "aspect": height_m / max(width_m, 1e-6),
            "base_m": float(bottom[1]), "center": [float(c) for c in centre]}
```

### Chunk 4 — Dual-Mode Ray-Plane & Table-Relative 3D Placement
**File:** `pipeline/steps/step5_place.py` (lines 90–151)  
This is the heart of the algorithm's accuracy. For built-room renders (`place_with_camera`), pure ray-plane intersection replaces noisy monocular depth, using depth only to disambiguate surface height (`±20 cm`). For real photos (`place_relative_to_photo`), the object's offset `(dx, dz)` from its table center in the solved photo camera is transferred onto the Unity model's table:

```python
# Exact built-room render placement (1-6 cm error):
for name, s in surfaces.items():
    hit = ray_at_height(origin, direction, s["top_y"] + h / 2)
    if hit is None or not inside(hit[0], hit[1], s, SURFACE_MARGIN_M):
        continue
    base_ok = measured_base is None or abs(measured_base - s["top_y"]) <= BASE_TOLERANCE_M
    options.append((not base_ok, hit[2], name, s, hit))     # prefer base match, then nearest hit

# Real-photo table-relative placement:
so, sd = pixel_ray(su * kx, sv * ky, cam, width, height)
table = ray_at_height(so, sd, s["top_y"])                    # table centre in photo geometry
obj = ray_at_height(origin, direction, s["top_y"] + h / 2)   # object if resting on this table
dx, dz = obj[0] - table[0], obj[1] - table[1]
x, z = clamp_onto(s["center"][0] + dx, s["center"][1] + dz, s, half)
```

### Chunk 5 — Landmark Camera Alignment (Levenberg–Marquardt)
**File:** `pipeline/steps/align_camera.py` (lines 58–77)  
Solves the 6-DOF pose + vertical FOV `(x, y, z, yaw, pitch, vfov)` of a real room photograph against hand-marked 3D/2D architectural landmarks (`landmarks/LivingRoomTV.json`, `LivingRoomSofa.json`), regularized by soft priors on Step 3 camera height and room bounds:

```python
def solve(points, pixels, width, height, start, iters: int = 200, priors: dict | None = None):
    p = np.array(start, float); lam = 1e-2
    r = residuals(p, points, pixels, width, height, priors); cost = r @ r
    steps = np.array([1e-3, 1e-3, 1e-3, 1e-2, 1e-2, 1e-2])
    for _ in range(iters):
        J = np.stack([(residuals(p + np.eye(6)[i] * steps[i], points, pixels, width, height, priors) - r) / steps[i] for i in range(6)], 1)
        A = J.T @ J; g = J.T @ r
        while True:
            dp = -np.linalg.solve(A + lam * np.diag(np.diag(A) + 1e-9), g)
            new = p + dp; new[5] = min(max(new[5], 20), 120)
            r_new = residuals(new, points, pixels, width, height, priors); c_new = r_new @ r_new
            if c_new < cost:
                p, r, cost, lam = new, r_new, c_new, max(lam / 3, 1e-7); break
            lam *= 4
            if lam > 1e8: break
```

### Chunk 6 — Viewpoint-Aware Prefab Scaling
**File:** `pipeline/steps/step6_match.py` (lines 19–33)  
Corrects apparent bounding-box height for downward viewing angle `a` (since looking down at a mug or lamp reveals its top surface) and switches to horizontal width for flat objects like books:

```python
def expected_box(p: Placement, m: dict) -> tuple[float, float]:
    fp = m.get("footprint_m", [m["height_m"], m["height_m"]])
    if m.get("scale_from") == "width":
        return p.size[0], (max(fp) + math.hypot(*fp)) / 2
    a = math.radians(p.view_down_deg)
    return p.size[1], m["height_m"] * math.cos(a) + min(fp) * math.sin(a)
```

### Chunk 7 — Runtime Scene JSON Loader & Pivot-Independent Placement
**File:** `Assets/_Project/Scripts/Pipeline/PickableSceneLoader.cs` (lines 48–116)  
Decouples Unity scenes from the Python pipeline. Automatically intercepts Play-mode scene loads via `RuntimeInitializeOnLoadMethod(AfterSceneLoad)`, replaces existing `XRGrabInteractable` objects, fits each prefab by renderer bounds (`heightM * scale / b.size.y`), rests the collider/mesh bottom 5 mm above surface `y`, and enables smooth continuous grabbing:

```csharp
[RuntimeInitializeOnLoadMethod(RuntimeInitializeLoadType.AfterSceneLoad)]
static void Init()
{
#if UNITY_EDITOR
    if (string.IsNullOrEmpty(PendingJsonPath))
        PendingJsonPath = UnityEditor.SessionState.GetString(PendingKey, "");
#endif
    SceneManager.sceneLoaded -= OnSceneLoaded;
    SceneManager.sceneLoaded += OnSceneLoaded;
    TryApplyPending(SceneManager.GetActiveScene());
}

public static void Place(GameObject go, PickableRegistry.Entry entry, PipelineSceneObject o)
{
    go.transform.SetPositionAndRotation(Vector3.zero, Quaternion.Euler(0, o.rotationY, 0));
    var scale = o.scale > 0 ? o.scale : 1f;
    var b = BoundsOf(go);
    if (entry.fitToHeight && entry.heightM > 0 && b.size.y > 0)
        go.transform.localScale *= entry.heightM * scale / b.size.y;
    else
        go.transform.localScale *= scale;
    b = BoundsOf(go);
    var p = new Vector3(o.position[0], o.position[1], o.position[2]);
    go.transform.position += new Vector3(p.x - b.center.x, p.y + DropHeight - b.min.y, p.z - b.center.z);
    var body = go.GetComponent<Rigidbody>();
    if (body) { body.interpolation = RigidbodyInterpolation.Interpolate; body.collisionDetectionMode = CollisionDetectionMode.ContinuousDynamic; }
    var grab = go.GetComponent<XRGrabInteractable>();
    if (grab) grab.useDynamicAttach = true;
}
```

### Chunk 8 — Editor-to-Python Subprocess & Non-Destructive Play-Mode Bridge
**File:** `Assets/_Project/Editor/PhotoToVRWindow.cs` (lines 45–50, 165–180)  
Bridges the Unity Editor UI to `pipeline/.venv/bin/python` with offline Hugging Face flags, streams stdout into a thread-safe `ConcurrentQueue<string>` to drive the 7-step progress bar, and clears `SessionState` automatically on `EnteredEditMode` so room scenes are never dirtied:

```csharp
[InitializeOnLoadMethod]
static void ClearAfterPlay() => EditorApplication.playModeStateChanged += s =>
{
    if (s == PlayModeStateChange.EnteredEditMode)
    {
        SessionState.EraseString(PickableSceneLoader.PendingKey);
        PickableSceneLoader.PendingJsonPath = null;
    }
};

public static ProcessStartInfo PipelineProcess(string repo, string photo, string room, bool render, bool offline)
{
    var python = Path.Combine(repo, "pipeline", ".venv", "bin", "python");
    var args = $"run_pipeline.py \"{photo}\" --name ui_{room} --room {room}" + (render ? " --render" : "");
    var psi = new ProcessStartInfo(python, args)
    {
        WorkingDirectory = Path.Combine(repo, "pipeline"), UseShellExecute = false,
        RedirectStandardOutput = true, RedirectStandardError = true, CreateNoWindow = true,
    };
    psi.Environment["PYTHONUNBUFFERED"] = "1";
    if (offline) { psi.Environment["HF_HUB_OFFLINE"] = "1"; psi.Environment["TRANSFORMERS_OFFLINE"] = "1"; }
    return psi;
}
```

### Chunk 9 — Baked Radiance & Independent Collision Proxy Assembly
**File:** `Assets/_Project/Editor/BuildRenderedRoom.cs` (lines 28–74; same pattern in `BuildLivingRoomSofa.cs` and `BuildLivingRoomTV.cs`)  
Imports Blender's `Architecture` and `Furnishings` FBX meshes with `URP/Unlit` baked Cycles radiance materials (keeping `Architecture` separately tintable), rotates 180° around Y to match Unity handedness, disables runtime shadow casting/receiving on baked meshes for Quest performance, and generates clean box/cylinder collision proxies matching `model_library.json` surfaces.

---

## 8. Gaps vs. Original Hackathon Plan

- **Exceeded `PLAN.md`:** Shipped **3** full walkable rooms (instead of 2), an end-to-end 7-step CV pipeline with 1–6 cm placement accuracy on renders, landmark camera alignment for real photos, an integrated **Photo to VR** Unity Editor window, and 40 Python + Unity EditMode/PlayMode automated tests.
- **Remaining / deferred items:**
  - **In-VR UI (`Assets/_Project/Scripts/UI/`):** Scene switcher, wall-color picker (walls are already tintable via `_BaseColor`, and `PickableSceneLoader.LoadFromStreamingAssets` is ready), and grab audio/haptics.
  - **Web upload page (`web/`):** Superseded in practice by `PhotoToVRWindow.cs`.
  - **Physical Quest 3S on-device testing:** APK builds cleanly, but on-headset testing was blocked by studio Quest Developer Mode access.
