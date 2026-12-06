# GeoDrawAI: Requirements

AI-assisted geometry visualization and definition generator for macOS.
Source brief: Hackathon 2026, Problem Statement 2, "AI-Assisted Geometry Visualization and Definition Generator" (Umesh Tiwari).

Status: v1 draft, 2026-12-06. Decisions recorded from Gaurav's answers are marked **[Decided]**. Assumptions that were not explicitly answered are marked **[Assumed]** and should be confirmed.

---

## 1. Problem summary

Metrology and geometry algorithm teams explain their work with diagrams of points, lines, planes, cylinders and cones in varied positions and orientations. Today these diagrams are drawn by hand in CAD tools, and the same geometry is re-typed by hand as structured data for algorithm test cases.

GeoDrawAI lets a user describe the geometry in plain English. A local LLM turns the description into a structured geometry model. Deterministic Swift code then validates the model, renders it in 3D, and exports a PNG image and a geometry definition text file.

Logical flow from the brief:

```
Text input → Parse (LLM) → Structured geometry → Validate + defaults → Render → Image + Export
```

Core principle: **the LLM is only used for understanding the text. All geometry construction, maths and drawing is done by deterministic code**, so the same model always produces the same picture and the same export.

## 2. Platform and technology

| Item | Decision |
|---|---|
| Platform | **[Decided]** macOS only, native SwiftUI app |
| Minimum OS | **[Assumed]** macOS 14 Sonoma (for the `@Observable` macro and current SwiftUI APIs) |
| Language | Swift 5.10+ / Swift 6 toolchain, Xcode 16+ |
| UI | **[Decided]** SwiftUI |
| 3D rendering | **[Decided]** SceneKit, embedded via `SceneView` or an `NSViewRepresentable` wrapper around `SCNView` |
| LLM runtime | **[Decided]** Ollama on the same Mac at `http://localhost:11434` |
| LLM model | **[Decided]** Qwen, 4B size. **[Assumed]** Ollama tag `qwen3:4b`; the tag is a setting so it can be changed |
| Connectivity | **[Decided]** Must run fully offline. No cloud APIs, no telemetry, no network calls other than to localhost |
| Third-party packages | **[Assumed]** None required. Networking with `URLSession`, JSON with `Codable` |

## 3. Scope

### 3.1 In scope for v1

- Chat-style interface for describing and refining geometry **[Decided]**.
- All five entity types: point, line, plane, cylinder, cone **[Decided]**.
- All six relationship types: parallel, perpendicular, angular, coaxial, intersecting, distance/offset (resolved into explicit positions and directions, see §6).
- Four views: XY, YZ, XZ (orthographic) and isometric.
- Three representation styles per entity: surface, wireframe, points.
- Ambiguity handling: detect missing values, apply defaults, list assumptions and warnings, and ask the user follow-up questions.
- Export: PNG image **[Decided, focus]** and geometry definition `.txt` file.
- An extensible entity architecture so new entity types can be added later without rewriting the pipeline **[Decided]**.

### 3.2 Planned in the pipeline, not built in v1

- SVG and PDF export **[Decided: in the pipeline, PNG is the focus]**. The export layer must have a format abstraction so these can be added.
- JSON export of the geometry model (the internal model is already JSON, so this is cheap to add later).

### 3.3 Out of scope for v1 (future)

- Constraint solving and contradiction detection (for example "parallel and perpendicular to the same axis") **[Decided: future]**. v1 resolves relationships in the order given and only reports obvious problems such as a zero-length axis.
- New entity types beyond the five (sphere, circle, torus, etc.) **[Decided: future]**.
- Reference image or sketch input. The brief lists it as optional. **[Assumed]** deferred, since a 4B text model is the chosen LLM. A vision model (for example a Qwen vision variant in Ollama) could be added in a later milestone.
- iPadOS, iOS, Windows or web versions.
- Multi-user, sync or cloud storage.

## 4. Users and use cases

Primary users: metrology and geometry algorithm engineers, plus people writing requirements, designs and documentation for them.

| ID | Use case |
|---|---|
| UC-1 | Describe a geometry setup in plain English and see it rendered. |
| UC-2 | Refine the geometry through chat ("make the tertiary cylinder 200 mm long", "show the XZ view"). |
| UC-3 | Answer the assistant's follow-up questions when the description is incomplete. |
| UC-4 | Switch view and representation style without re-typing the description. |
| UC-5 | Export the image as PNG for documentation. |
| UC-6 | Export the geometry definition `.txt` for algorithm test cases. |

## 5. Functional requirements

Priority: **M** = must have for v1, **S** = should have, **C** = could have.

### 5.1 Chat and input

| ID | Requirement | Pri |
|---|---|---|
| FR-1 | The app shall accept free-form natural language; no fixed syntax is required. | M |
| FR-2 | The app shall present a chat transcript with user messages and assistant replies. | M |
| FR-3 | Each user message shall be interpreted against the current geometry model, so follow-ups can add, change or remove entities and change view or style. | M |
| FR-4 | When required information is missing, the assistant shall either apply a default (and say so) or ask a specific follow-up question. Asking is preferred when no sensible default exists (for example, no diameter given for a cylinder that is the main subject). | M |
| FR-5 | The assistant reply shall summarise what changed in the model in plain language. | M |
| FR-6 | The user shall be able to undo the last change to the model. | S |
| FR-7 | The user shall be able to start a new session (clear model and chat). | M |
| FR-8 | Sessions (chat plus model) shall be saved to and opened from disk as a document. | C |

### 5.2 Geometry entities

All dimensions in millimetres. All entities have a unique name (for example `Plane_1`, `Cylinder_2`) and an optional user label ("primary plane").

| ID | Entity | Defining data | Pri |
|---|---|---|---|
| FR-10 | Point | position (x, y, z) | M |
| FR-11 | Line | either start + end point, or point + direction + length | M |
| FR-12 | Plane | origin (centre), unit normal, width × height, in-plane "up" direction for orientation of the rectangle | M |
| FR-13 | Cylinder | radius, length, axis midpoint, unit axis direction | M |
| FR-14 | Cone | base radius, top radius (0 for a full cone, > 0 for a frustum), length, axis midpoint, unit axis direction | M |
| FR-15 | Entities shall be implemented behind a common protocol (§7.3) so new types can be added later by adding one type, one renderer and one exporter. | M |

### 5.3 Relationships

Relationships are expressed by the user in words. In v1 they are resolved into explicit positions and directions at parse/build time, in the order given. The resolved relationships are also kept in the model so they can be shown and, later, solved by a constraint solver.

| ID | Relationship | Meaning in v1 | Pri |
|---|---|---|---|
| FR-20 | Parallel | Entity direction equals the reference direction (axis, normal or line direction). | M |
| FR-21 | Perpendicular | Entity direction is orthogonal to the reference direction. If the choice is not unique, pick the default in §6.3 and record an assumption. | M |
| FR-22 | Angular | Entity direction is at a given angle to the reference direction, rotated about a stated or default axis. | M |
| FR-23 | Coaxial | Entity shares the reference axis line (same direction, axis passes through the reference axis). | M |
| FR-24 | Intersecting | Entity axis or line passes through a point on the reference entity; default point is the reference centre. | M |
| FR-25 | Distance / offset | Entity is moved by a given distance from the reference along a stated or default direction. "Below/above a plane" means along −/+ the plane normal. | M |
| FR-26 | The model shall store each relationship as data (type, subject, reference, value) for display and future solving. | S |

### 5.4 Ambiguity handling

| ID | Requirement | Pri |
|---|---|---|
| FR-30 | The validation step shall detect missing dimensions, positions and orientations for every entity. | M |
| FR-31 | Missing values shall be filled from the defaults table (§6.4). | M |
| FR-32 | Every default applied shall be recorded as an **assumption** with entity name, field and value, for example "Cylinder_2: length not given, using 100 mm". | M |
| FR-33 | Problems that cannot be fixed by a default shall be recorded as **warnings**, for example a zero-length direction, a negative radius, or a reference to an entity that does not exist. | M |
| FR-34 | Assumptions and warnings shall be shown in the UI next to the render and in the assistant reply. | M |
| FR-35 | Assumptions shall be included as comments in the `.txt` export. | S |

### 5.5 Rendering

| ID | Requirement | Pri |
|---|---|---|
| FR-40 | Render the model in 3D with SceneKit. | M |
| FR-41 | Provide four views: XY (top, looking down −Z), XZ (front), YZ (side) as orthographic cameras, and isometric. | M |
| FR-42 | Each entity shall have a representation style: surface, wireframe or points. The style can be set from chat or from a UI control. | M |
| FR-43 | Wireframe style for cylinders and cones shall support N circles spaced along the axis plus axis-parallel generator lines. Points style shall support N circles with M equally spaced points each (as in the brief's example: two circles 30 mm apart with nine points each). | M |
| FR-44 | Planes shall render as a translucent rectangle (surface), rectangle outline (wireframe) or corner/grid points (points). | M |
| FR-45 | Show the world axes (X red, Y green, Z blue) and an origin marker. Axes can be toggled. | M |
| FR-46 | Show entity labels (name or user label) in the view. Labels can be toggled. | S |
| FR-47 | Show cylinder and cone axes as dashed centre lines. | S |
| FR-48 | The camera shall auto-fit to the bounding box of the whole model when the model or view changes. | M |
| FR-49 | In isometric view the user may orbit, pan and zoom; a "reset view" button returns to the standard view. | S |
| FR-50 | Each entity gets a distinct colour from a fixed palette, stable across renders. | S |
| FR-51 | Optional 2×2 layout showing all four views at once. | C |

### 5.6 Export

| ID | Requirement | Pri |
|---|---|---|
| FR-60 | Export the current view as PNG with a save panel. Default size 1920 × 1080 at 2× scale, white or transparent background (setting). | M |
| FR-61 | Export all four views as four PNG files in one action (named `<name>_XY.png`, etc.). | S |
| FR-62 | Export the geometry definition as a `.txt` file in the format in §8. | M |
| FR-63 | Copy the `.txt` definition to the clipboard. | S |
| FR-64 | The export layer shall use a format abstraction (`Exporter` protocol) so SVG and PDF can be added later. | M |
| FR-65 | SVG export of orthographic views. | Future |
| FR-66 | PDF export (image plus definition and assumptions). | Future |

### 5.7 LLM integration

| ID | Requirement | Pri |
|---|---|---|
| FR-70 | Call Ollama's `/api/chat` endpoint at `http://localhost:11434` with `stream: false` and the `format` parameter set to the JSON schema of the model-change response, so output is structured JSON. | M |
| FR-71 | Send a system prompt describing the schema, conventions (§6), units and examples, plus the current model as JSON and the recent chat history. | M |
| FR-72 | The LLM shall return either (a) a list of model operations (add, update, delete, set view, set style) plus a short reply, or (b) one or more clarifying questions. | M |
| FR-73 | The app shall decode the response with `Codable`; on invalid JSON it shall retry once with the decode error included, then show an error. | M |
| FR-74 | On startup the app shall check that Ollama is reachable and that the model tag is installed (`/api/tags`), and show a clear message with the `ollama pull` command if not. | M |
| FR-75 | Settings: Ollama base URL, model tag, temperature (default 0 for repeatability), request timeout. | M |
| FR-76 | Show a progress indicator while the model is thinking and allow cancelling a request. | M |
| FR-77 | The LLM output shall never be rendered directly; it always passes through the deterministic builder and validator. | M |

## 6. Conventions and defaults

### 6.1 Units and axes **[Decided: yes to fixed conventions]**

- Length unit: millimetres only. Angles in degrees in the UI and the export.
- Right-handed coordinate system, **Z up**. XY is the horizontal "ground" plane.
- SceneKit is Y-up, so the scene root applies one fixed rotation (−90° about X) to map Z-up model coordinates into SceneKit. The model and export always use Z-up.

### 6.2 Phrase conventions

| Phrase | Meaning |
|---|---|
| "on the XY plane" | plane normal (0,0,1), origin (0,0,0) unless given |
| "on the XZ plane" / "YZ plane" | normal (0,1,0) / (1,0,0) |
| "above / below plane P by d" | move by +d / −d along P's normal, measured from P's origin to the entity's axis midpoint or position |
| "offset by d from X" (no direction) | move along the first world axis that is perpendicular to the entity's own axis and to X's axis; record an assumption |
| "axis parallel to the plane normal" | axis direction = plane normal |
| "sits on / stands on plane P" | axis along P's normal, with the base touching P (midpoint at length/2 above P) |
| "length" of a cylinder/cone | along its axis |
| "size W × H" of a plane | W along the plane's local X, H along local Y |

### 6.3 Default directions

- Perpendicular with no further direction: choose the first of world X, Y, Z that is perpendicular to the reference; if none is exact, use the normalised cross product with world Z (or X if parallel to Z).
- Plane in-plane "up" direction: projection of world Y onto the plane, or world X if that projection is zero.

### 6.4 Default values

| Field | Default |
|---|---|
| Position / origin / axis midpoint | (0, 0, 0) |
| Plane size | 100 × 100 |
| Plane normal | (0, 0, 1) |
| Cylinder radius | 10 |
| Cylinder / cone length | 50 |
| Cylinder / cone axis direction | (0, 0, 1) |
| Cone base radius / top radius | 20 / 0 |
| Line length (point + direction form) | 100 |
| Representation style | surface (points for Point entities) |
| Wireframe circles | 2 (at both ends) |
| Points per circle | 8 |
| View | isometric |

Defaults live in one Swift file so they can be changed in one place.

## 7. Architecture

### 7.1 Layers (from the brief's suggested approach)

1. **Input layer**: chat UI, sends message + current model to the LLM client.
2. **Parse layer**: `OllamaClient` + `PromptBuilder` + `ResponseDecoder`. Output: a list of `ModelOperation`s or clarifying questions.
3. **Processing layer**: `GeometryBuilder` applies operations and resolves relationships into explicit numbers; `Validator` fills defaults and produces assumptions and warnings.
4. **Rendering layer**: `SceneBuilder` turns the `GeometryModel` into an `SCNScene`; `CameraController` sets the four views.
5. **Output layer**: `PNGExporter`, `TextDefinitionExporter`, later `SVGExporter`, `PDFExporter`.

### 7.2 Data model (sketch)

```swift
struct GeometryModel: Codable {
    var entities: [AnyEntity]          // ordered
    var relationships: [Relationship]  // kept for display and future solving
    var view: ViewKind                 // .xy, .yz, .xz, .isometric
    var assumptions: [Note]
    var warnings: [Note]
}

struct Vec3: Codable { var x, y, z: Double }

enum RepresentationStyle: Codable {
    case surface
    case wireframe(circles: Int, spacing: Double?)
    case points(circles: Int, pointsPerCircle: Int, spacing: Double?)
}
```

### 7.3 Extensibility **[Decided]**

```swift
protocol GeometryEntity: Codable {
    static var kind: String { get }          // "cylinder"
    var id: String { get }                   // "Cylinder_1"
    var label: String? { get }
    var style: RepresentationStyle { get set }
    mutating func applyDefaults(into notes: inout [Note])
    func validate(into warnings: inout [Note])
    func boundingBox() -> (min: Vec3, max: Vec3)
}

protocol EntityRenderer { func node(for entity: any GeometryEntity) -> SCNNode }
protocol DefinitionWriter { func line(for entity: any GeometryEntity) -> String }
```

An `EntityRegistry` maps `kind` strings to the type, renderer and writer. Adding a new entity means registering one new set; the LLM schema is generated from the registry.

### 7.4 Suggested project layout

```
GeoDrawAI/
  App/            GeoDrawAIApp.swift, AppState.swift
  Chat/           ChatView.swift, ChatViewModel.swift, Message.swift
  LLM/            OllamaClient.swift, PromptBuilder.swift, ResponseSchema.swift, ModelOperation.swift
  Geometry/       Vec3.swift, Entities/*.swift, Relationship.swift, GeometryModel.swift,
                  GeometryBuilder.swift, Validator.swift, Defaults.swift, EntityRegistry.swift
  Rendering/      SceneBuilder.swift, Renderers/*.swift, CameraController.swift, GeometryView.swift
  Export/         Exporter.swift, PNGExporter.swift, TextDefinitionExporter.swift
  Settings/       SettingsView.swift
GeoDrawAITests/   unit + golden tests
Docs/            REQUIREMENTS.md, PLAN.md
```

## 8. Geometry definition `.txt` format

Based on the brief's example, one line per entity, followed by assumptions and warnings as comments. Numbers use up to 3 decimals; vectors are unit vectors for directions.

```
# GeoDrawAI geometry definition
# Units: mm, right-handed, Z up
Point_1: position: (0,0,0)
Line_1: start: (0,0,0), end: (100,0,0)
Plane_1: size: 200 x 200, origin: (0,0,0), normal: (0,0,1)
Cylinder_1: radius: 25, length: 100, axis_midpoint: (0,0,50), axis_direction: (0,0,1)
Cone_1: base_radius: 20, top_radius: 0, length: 50, axis_midpoint: (0,0,0), axis_direction: (0,0,1)
# Assumptions:
# - Cylinder_1: position not given, base placed on Plane_1
# Warnings:
# - none
```

Optional `style:` and `label:` fields may be added at the end of a line. The format is stable so test tooling can parse it.

## 9. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | Fully offline. The only network traffic is to the configured Ollama host (localhost by default). |
| NFR-2 | Determinism: the same `GeometryModel` always produces the same render and the same `.txt` byte for byte. LLM temperature defaults to 0. |
| NFR-3 | Accuracy: positions, sizes and directions in the render and export match the model to within 0.001 mm / 0.01°. |
| NFR-4 | Responsiveness: re-rendering after a model change takes under 200 ms for up to 50 entities. LLM latency depends on hardware; the UI never freezes while waiting. |
| NFR-5 | Target hardware: Apple Silicon Mac with 16 GB RAM running `qwen3:4b`. |
| NFR-6 | Errors from Ollama (not running, model missing, timeout, bad JSON) are shown in plain language with a next step. |
| NFR-7 | Privacy: no data leaves the Mac. |
| NFR-8 | Code quality: geometry, validation and export logic are covered by unit tests and do not depend on the LLM or SceneKit. |

## 10. Acceptance criteria

The brief's example prompt is the main acceptance test:

> Create a 200 mm × 200 mm primary plane on the XY plane. Add a secondary cylinder with a 50 mm diameter and 100 mm length, such that its axis is parallel to the plane normal. Add a tertiary cylinder with a 30 mm diameter and 150 mm length, whose axis is perpendicular to the secondary cylinder axis and offset by 100 mm from it. Position the tertiary cylinder 75 mm below the primary plane and 50 mm offset from the secondary cylinder. Display the geometry in isometric view and planar views. Represent the primary plane and secondary cylinder as surfaces, while representing the tertiary cylinder in wireframe form with two circles spaced 30 mm apart, each containing nine equally spaced points.

| ID | Criterion |
|---|---|
| AC-1 | The example produces three entities: a 200 × 200 plane with normal (0,0,1), a cylinder of radius 25 and length 100 with axis (0,0,1), and a cylinder of radius 15 and length 150 with an axis perpendicular to (0,0,1). |
| AC-2 | The tertiary cylinder's axis midpoint is 75 mm below the plane (z = −75). The two offset phrases ("100 mm" and "50 mm") conflict; the app applies one interpretation, records it as an assumption, and/or asks the user which is meant. |
| AC-3 | Plane and secondary cylinder render as surfaces; the tertiary cylinder renders as wireframe with two circles 30 mm apart and nine equally spaced points on each. |
| AC-4 | Isometric, XY, XZ and YZ views are available and correct. |
| AC-5 | PNG export and `.txt` export work and match §8. |
| AC-6 | A prompt with missing values (for example "add a cylinder with 40 mm diameter") produces a cylinder plus an assumption for the missing length and position. |
| AC-7 | A follow-up such as "make the secondary cylinder 200 mm long" changes only that entity. |
| AC-8 | Every entity type and relationship type has at least one passing golden test (model → `.txt`) and one LLM regression prompt. |
| AC-9 | With Wi-Fi turned off the full flow works. |

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| A 4B model misreads complex spatial descriptions | Keep the LLM's job small (extract operations, not compute coordinates); do relationship maths in Swift; structured output with a JSON schema; few-shot examples in the prompt; a regression prompt set to compare model tags. |
| Invalid or partial JSON | Ollama `format` with JSON schema, one automatic retry with the error, clear error otherwise. |
| SceneKit's Y-up and orthographic camera quirks | Single fixed root rotation; camera helper with unit tests for the four views; auto-fit from model bounding box. |
| Ambiguous or conflicting phrases (as in the brief's example) | Documented phrase conventions (§6.2), assumptions list, and the chat can ask the user. |
| Scope creep | Constraint solver, image input, SVG/PDF and new entities are explicitly future work. |

## 12. Open questions

1. Minimum macOS version: is macOS 14 fine?
2. Exact Ollama tag: `qwen3:4b`, or another 4B Qwen build you have pulled?
3. Reference image input: confirm it is deferred to a later milestone.
4. For the brief's example, which reading of the two offsets ("100 mm from it" and "50 mm offset from the secondary cylinder") should be the default?
