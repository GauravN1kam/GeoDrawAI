# GeoDrawAI: Milestones and Development Plan

Companion to [REQUIREMENTS.md](REQUIREMENTS.md). Requirement IDs (FR-, NFR-, AC-) refer to that file.

- Team: Gaurav (sole developer) with Claude as pair programmer.
- Deadline: none. Milestones are ordered by dependency, each ends in a working, demoable app.
- Approach: build the deterministic core first (model, validation, export, rendering) with hand-written models, then plug the LLM in. This keeps the LLM swappable and the core fully testable.

## Overview

| # | Milestone | Outcome | Rough size |
|---|---|---|---|
| M0 | Project setup | Xcode project, folder layout, Ollama ready, CI-style test run | 0.5 day |
| M1 | Geometry core | Data model for 5 entities, defaults, validator, `.txt` export, unit tests | 2–3 days |
| M2 | SceneKit rendering | All entities and styles render, four views, axes, auto-fit | 3–4 days |
| M3 | Ollama integration | Text → operations → model, structured JSON, health check, settings | 2–3 days |
| M4 | Chat experience | Chat UI, follow-up edits, clarifying questions, assumptions panel, undo | 2–3 days |
| M5 | Relationships | All six relationships resolved in Swift; brief example passes | 2–3 days |
| M6 | Export and polish | PNG export (single and all views), `.txt` export, error handling, UI polish | 1–2 days |
| M7 | Hardening and demo | Regression prompt set, performance check, offline test, demo script | 1–2 days |
| Future | Extensions | SVG/PDF, constraint solver, image input, new entities, saved sessions | — |

Sizes are focused working days and are only a guide.

---

## M0: Project setup

**Goal:** a clean, buildable skeleton.

Tasks
1. Create a macOS App project in Xcode named `GeoDrawAI` (SwiftUI lifecycle, Swift, macOS 14 target) inside `/Users/gauravnikam/Code/SwiftUI/GeoDrawAI`.
2. Add a unit test target `GeoDrawAITests` (Swift Testing or XCTest).
3. Create the folder groups from REQUIREMENTS §7.4.
4. `git init`, add a Swift `.gitignore`, first commit. (Optional: push to a private GitHub repo.)
5. Install Ollama, `ollama pull qwen3:4b`, confirm `curl http://localhost:11434/api/tags` lists it.
6. Enable the App Sandbox "Outgoing Connections (Client)" entitlement so the app can reach localhost, and "User Selected File: Read/Write" for exports.
7. Move REQUIREMENTS.md and PLAN.md into `Docs/`.

Exit criteria: app launches with an empty window; `⌘U` runs an empty test suite; Ollama answers on localhost.

## M1: Geometry core (no UI, no LLM)

**Goal:** the deterministic heart of the app, fully unit tested.

Tasks
1. `Vec3` with add, subtract, scale, dot, cross, length, normalise, angle, approx-equal; tests.
2. `RepresentationStyle`, `ViewKind`, `Note` (assumption / warning).
3. `GeometryEntity` protocol and the five entities: `PointEntity`, `LineEntity`, `PlaneEntity`, `CylinderEntity`, `ConeEntity` (FR-10…FR-15).
4. `EntityRegistry` and type-erased `AnyEntity` with `Codable` support keyed by `kind`.
5. `Defaults.swift` with the table from REQUIREMENTS §6.4.
6. `Validator`: fill defaults and record assumptions (FR-30…FR-32); detect warnings such as zero vectors, non-positive sizes, unknown references (FR-33).
7. Automatic naming (`Plane_1`, `Cylinder_2`, …) that stays stable across edits.
8. `TextDefinitionExporter` producing the §8 format with deterministic number formatting (FR-62, NFR-2).
9. Golden tests: hand-built models → expected `.txt` strings, one per entity type, plus one for assumptions/warnings.

Exit criteria: all entity types round-trip through JSON; validator and exporter tests pass; brief's example built by hand in a test produces a plausible `.txt`.

## M2: SceneKit rendering

**Goal:** see any `GeometryModel` correctly, in every view and style.

Tasks
1. `GeometryView`: SwiftUI wrapper around `SCNView` (`NSViewRepresentable`) for full control over camera and snapshotting.
2. Scene root with the fixed Z-up → Y-up rotation (REQUIREMENTS §6.1).
3. World axes (red X, green Y, blue Z), origin marker, toggle (FR-45).
4. Renderers per entity and style (FR-42…FR-44):
   - Point: small sphere.
   - Line: thin cylinder or `SCNGeometry` line primitive between two points.
   - Plane: translucent `SCNPlane` (surface), outline (wireframe), grid/corner points (points).
   - Cylinder: `SCNCylinder` (surface); circles + generator lines (wireframe); N circles × M points (points) using custom `SCNGeometry` with `.line` and `.point` primitives.
   - Cone: `SCNCone` (surface) and the same wireframe/points generators with varying radius.
5. Orientation helper: rotate SceneKit's default Y axis onto any model axis direction (quaternion from two vectors); unit tested.
6. `CameraController`: orthographic cameras for XY, XZ, YZ; isometric camera at (1,1,1) direction with orthographic projection; auto-fit to model bounding box (FR-41, FR-48).
7. Orbit/pan/zoom in isometric, "reset view" button (FR-49).
8. Colour palette per entity and labels as billboarded text (FR-46, FR-50); dashed centre lines for axes (FR-47).
9. Debug panel: a JSON text box to paste a model and render it (very useful before the LLM exists).

Exit criteria: the hand-built brief example renders correctly in all four views; every entity renders in all three styles; screenshots checked by eye against expected positions.

## M3: Ollama integration

**Goal:** turn a sentence into model operations reliably.

Tasks
1. `OllamaClient` using `URLSession` and async/await: `health()` via `/api/tags`, `chat(messages:schema:)` via `/api/chat` with `stream: false`, `format: <JSON schema>`, `options: { temperature: 0 }` (FR-70, FR-75).
2. `ModelOperation` enum: `add(entity)`, `update(id, fields)`, `delete(id)`, `setView`, `setStyle(id, style)`, `addRelationship(...)`; plus response shape `{ reply, operations[], questions[] }` (FR-72).
3. `ResponseSchema`: JSON schema generated from the registry so it grows with new entities (FR-15).
4. `PromptBuilder`: system prompt with conventions (§6), units, schema description, 4–6 few-shot examples, current model JSON, last N chat turns (FR-71).
5. Decode, retry once with the error message on failure, then surface an error (FR-73).
6. Startup health check and a friendly "Ollama is not running / run `ollama pull qwen3:4b`" screen (FR-74).
7. Settings view: base URL, model tag, temperature, timeout (FR-75).
8. Cancel support with `Task` cancellation (FR-76).
9. Prompt test harness: a test (skipped unless Ollama is running) that sends ~15 prompts and checks the operations.

Exit criteria: "Create a 200 × 200 plane on XY and a 50 mm diameter, 100 mm long cylinder standing on it" produces the right model end to end; app shows a clear message with Ollama stopped.

## M4: Chat experience

**Goal:** the main UX: describe, see, refine.

Tasks
1. Main window layout: chat on the left, render on the right, toolbar with view picker, style controls, axes/labels toggles, export buttons.
2. `ChatViewModel` (`@Observable`): message list, send, loading state, applies operations through `GeometryBuilder` + `Validator`.
3. Assistant replies include a short summary of what changed (FR-5).
4. Clarifying questions shown as assistant messages; the next user message answers them (FR-4).
5. Assumptions and warnings panel under the render (FR-34).
6. Undo stack of models (FR-6) and "New session" (FR-7).
7. Entity list sidebar or inspector showing each entity's values (read-only in v1).

Exit criteria: AC-6 and AC-7 pass manually; a full conversation of 5+ turns stays consistent.

## M5: Relationships

**Goal:** all six relationships, resolved deterministically.

Tasks
1. `Relationship` model (type, subject, reference, value, optional direction) stored in `GeometryModel` (FR-26).
2. `RelationshipResolver` in Swift: parallel, perpendicular, angular, coaxial, intersecting, distance/offset (FR-20…FR-25), applied in order.
3. Phrase conventions from §6.2 encoded in the resolver and taught in the prompt (LLM emits relationships, Swift computes numbers).
4. Default-direction rules from §6.3, each recording an assumption.
5. Unit tests per relationship with exact expected vectors and points.
6. Run the brief's example end to end; handle the conflicting offsets with an assumption and/or a clarifying question (AC-2).

Exit criteria: AC-1 to AC-4 pass with the real LLM.

## M6: Export and polish

**Goal:** get results out of the app.

Tasks
1. `Exporter` protocol with format enum (PNG now, SVG/PDF placeholders) (FR-64).
2. `PNGExporter`: offscreen `SCNRenderer` snapshot at chosen size and scale, white or transparent background, save panel (FR-60).
3. "Export all views" producing four PNGs (FR-61).
4. `.txt` export with save panel and "copy to clipboard" (FR-62, FR-63).
5. Error messages per NFR-6; keyboard shortcuts (⌘↩ send, ⌘E export, ⌘Z undo).
6. App icon and about box.

Exit criteria: AC-5 passes; exported PNG matches on-screen view.

## M7: Hardening and demo

**Goal:** confidence and a good demo.

Tasks
1. Regression prompt set (≈30 prompts: every entity, every relationship, missing-value cases, follow-ups) with expected `.txt` output; a script or test target to run them against Ollama.
2. Compare 1–2 alternative model tags if accuracy is weak; tune prompt and few-shot examples.
3. Performance check with 50 entities (NFR-4).
4. Offline test with networking off (AC-9, NFR-1).
5. README with setup steps (Ollama install, model pull, build).
6. Demo script: brief's example, a follow-up edit, an ambiguous prompt, exports.

Exit criteria: all AC-1…AC-9 pass; demo runs start to finish without errors.

## Future milestones

| Item | Notes |
|---|---|
| SVG and PDF export (FR-65, FR-66) | Project model edges for orthographic views to 2D paths; PDF with image + definition + assumptions. |
| Constraint solver | Detect contradictions, solve relationship systems instead of applying in order. |
| Reference image input | Ollama vision model; extract entities from a sketch and merge with text. |
| New entities | Sphere, circle, arc, torus, box; via the registry. |
| Editable inspector | Change values directly in a side panel, kept in sync with chat. |
| Saved sessions | Document-based app storing chat + model (FR-8). |
| JSON export | Machine-readable geometry for test tooling. |

## Working agreements

- Each milestone is a branch and ends with tests passing and a short note in `Docs/CHANGELOG.md`.
- Geometry, validation and export code never imports SceneKit or calls the LLM, so it stays unit-testable.
- Any new phrase convention or default is added to REQUIREMENTS §6 at the same time as the code.
