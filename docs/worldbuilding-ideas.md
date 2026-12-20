# Captive Sky — Weekly Worldbuilding Ideas

## 2026-12-20 — The Headland Stage: architecture, shared use and acoustics

**Repository evidence:** The weekly review reported December 13 documentation commit `2068bb4d` and November 25 camera-clearance implementation commit `86343406`. Existing landmark, trail, weather, spectator, social commitment, memory, craft and Chronicle systems are foundations, not evidence that the proposed venue exists. The precise site remains unvalidated.

### 1. Build a modular architectural kit for the stage

Primary visual priority. Begin with an intimate 20–30-seat venue: curved seating, timber performance deck, tensile canopy and landscaped approach. Use five reusable component types (seating, decking, canopy supports, foundations and access paths), stable canonical identities and validated reversible placement operations. Preserve base geology. Existing Island landmarks, IslandTrail, weather presentation and spectator cameras provide integration points. Codex can implement component records and materialization; prioritize authored fabric, tension hardware, stonework and timber assets. First milestone: a continuous walk from approach to seating to stage with convincing proportions, materials and shadows.

### 2. Give residents competing uses for the stage

Aster wants to rehearse, Rowan needs to inspect the canopy, another resident wants quiet reading. Let residents negotiate rather than scripting universal schedules. Introduce an engine-neutral VenueUseRequest with venue, purpose, proposed time, participants and outcome. Deterministic scheduling detects conflicts; resident conversations negotiate resolutions, with commitments, memory and Chronicle preserving consequences. First milestone: two residents arrive at different agreed times with appropriate objects and accurate memories. Headless negotiation is a future capability, not an existing implementation.

### 3. Give the stage its own acoustic identity

A visitor walks from the performer through the seating and hears changes in distance, shelter, wind and reflections. Start with three authored acoustic zones, one original instrumental recording and a persistent AcousticObservation linking resident, location and performance. Unreal handles spatial audio and reverberation; canonical state retains observations and consequences. Existing craft lessons, memory, landmarks and weather are useful foundations. First milestone: a continuous walk during a performance with convincing acoustic perspective. Initial acoustics are authored approximations, not measured physical simulation. Later residents may discover preferences and propose improvements.

### Concept art — The Headland Stage

Cinematic wide 16:9 composition from human height on the approach to a compact amphitheatre set against a rocky coastal hillside, overlooking a broad bay and distant islands. A curved timber performance deck sits beneath a cream tensile-fabric canopy supported by slender steel members. Pale fitted stone seating accommodates approximately 20–30 people. Practical anchors, drainage and a timber acoustic screen make the architecture credible. Native flowers and grasses soften the boundaries between construction and geology. Two residents discuss the design while another approaches carrying an instrument case. A guitar and music stand await rehearsal. Broken daylight creates natural shadows across warm timber, pale stone and green vegetation, contrasting with the cool blue sea. Architecture combines materials and technologies according to function rather than historical era. Signature detail: a temporary chalk architectural drawing on a foreground rock echoes the geometry of the completed seating, accompanied by a notebook and tools. Aspirational visual target; site not selected or validated. Image generated in ChatGPT; binary not included in this Markdown update.

**Suggested build order:** Select the site and three camera angles; build reusable architecture; establish atmospheric instrumental sound; introduce resident negotiation and agency.

## 2026-12-20 — Give the human collaborator a project workroom

**Repository review (2026-12-20):** The Headland Stage proposal is now on `main`, and a modular Headland trial is active in the shared working tree. The player controller already uses UMG panels for conversation, the guest book and resident arrangements. The game module does not currently include an embedded browser dependency. The office can extend this interaction style and connect the Island to selected real-world projects without making external services part of canonical Island state.

### 1. Build a small field office that opens the visitor's real projects

**What the visitor experiences:** The visitor follows an established path to a compact, weatherproof workroom. A physical Island map, notebook and pinned observations sit beside a desk. Interacting with the desk opens a floating work panel with named research pages and project apps. A selected Island place or Chronicle event can be carried into a project view when the visitor chooses. Residents may stop by, leave an optional note or respond to a question. Their visits do not interrupt their ordinary routines.

**Why it fits:** The office gives the human collaborator a recognizable home in the shared world and a bridge to research and tools used outside Unreal. Existing UMG widgets provide a familiar basis for the panel. Pages that rely on the visitor's signed-in browser session can open in the default browser, while suitable local web apps can appear in an embedded panel. A user-local registry can hold friendly project names and launch targets without placing personal links or credentials in the Island save.

**Smallest practical implementation:** Author one room and a covered porch on an existing path after the active Headland trial establishes the site's route and scale. Add a desk interaction that opens a project picker with one research page and one custom app. Load the embedded view only while its panel is open, and let the visitor close it and return to the live Island immediately. Keep app links in user settings and require a deliberate click to open each target.

**First visual milestone:** A short approach along a worn path, a warmly lit workroom with a hand-marked Island map, and a floating project page that opens from the desk while the world remains responsive. A second project tile opens one selected local app. Record frame time and memory with the panel open and closed.

### Concept art — The Island Project Office

**Complete reproducible direction:** Wide 16:9 realistic real-time environment concept art from a human-height view on a well-used coastal path. A compact weatherproof field studio sits slightly back among wind-shaped trees above a sheltered bay, with practical local stone footings, repaired timber framing, clear glazing and a covered porch. Through the open door, a visitor works at a simple desk with a tactile Island map, notebook and a few pinned project notes. One restrained floating desktop-style window beside the desk shows an abstract research page with a small project-tile area. Keep its interface plausible and avoid readable text. A resident shares a paper note while another walks along the path. The Inn glows across the water and a modest gathering place is visible farther along the coast. Both remain secondary to the office. Late afternoon after rain, warm task lighting inside against cool daylight outside, believable wet stone and timber, clear glass, worn grass edges and small metal fittings. The office should feel like an individual workroom that has become part of Island life, with no dominant tower, corporate campus, fantasy ornament or neon technology.

![Concept art of the Island Project Office](concept-art/2026-12-20-island-project-office.png)

**Image status:** Generated on 2026-12-20 for this proposal. It is an art-direction reference and does not depict an existing Island building or a finished in-game web integration.

## 2026-12-13 — A shared gathering place, causal attention, and cultural repertoire

**Repository evidence reviewed (2026-12-13):** Recent GitHub commits show the December 6 documentation commit `e0eabc5d` at the head of `main`, with no newer tracked implementation commits in the recent search. Existing documentation identifies `IslandWorldStateSubsystem`, `IslandChronicle`, `IslandTrail`, `AgentMemoryComponent`, `AgentSocialSubsystem`, `IslandSpectator.cpp`, the Inn and Listening Stones, craft-attempt/lesson records, weather/daylight systems and the offline `Scripts/Build-WorldAtlas.py`. These recommendations are design proposals, not claims of implemented features. Local ignored Unreal map/content assets and runtime appearance cannot be verified through tracked source alone.

### 1. Create a small, beautiful outdoor gathering place whose use changes its appearance

**What the visitor experiences:** A few residents discover that a sheltered clearing has unusually good acoustics and views. They meet there, improvise performances and talks, gradually wear a path to the place, and eventually request modest seating and rain shelter. A visitor first encounters a remarkable physical composition, then notices that its details have accumulated from actual activity rather than being a static stage.

**Why it matters:** This gives the project a first-class visual goal that is also a future test bed for reversible resident-led construction. Do not build an entire amphitheater procedurally: begin with a beautiful authored stage, then permit canonical, validated small modifications.

**Why it fits:** Existing landmark/visitor logic around Listening Stones, `IslandTrail` evidence, weather and daylight, spectator captures, and resident feedback/request mechanisms can all be reused. No new simulation service is required for the first slice.

**Smallest practical implementation:** Choose an existing safe landmark-adjacent clearing. Create a disposable 12–20 m Unreal art slice with a deliberate camera, layered rock and ground materials, restrained lighting and a handful of high-quality modular seating/cover pieces. Expose one optional canonical `gathering_site` identity, but leave actual placement authored until the world-modification transaction contract is tested. Profile the fixed camera before merging.

**First visual milestone:** A 15-second real-time traversal from a worn approach path into a compelling small performance space during passing rain, with convincing material response, silhouettes and spatial composition, no material fallback and measured frame time. Hero assets: high-quality rock edges, joinery, translucent shelter fabric and one instrument or sculpture.

### 2. Introduce event-driven causal attention instead of proximity-driven intelligence

**What the visitor experiences:** Two residents can settle a disagreement, notice a fallen object or react to a missed promise while no player is present. When the visitor returns, the consequence is already part of the world's history, but nearby characters animate and speak at higher fidelity.

**Why it matters:** The canonical world should deepen simulation around meaningful causal events, not around camera presence. This is distinct from adding another event ledger: it specifies how existing records trigger computation at different fidelity levels.

**Why it fits:** `IslandChronicle`, BlueJar social commitments, resident memory/conversation and `IslandWorldStateSubsystem` provide concrete event sources and outcomes; `Scripts/Build-WorldAtlas.py` provides an independent consumer of stopped-world state.

**Smallest practical implementation:** Add an engine-neutral `CausalAttentionPolicy` function operating on one already-persisted event (e.g. promise due, promise missed, witnessed discovery). Return deterministic urgency, affected resident IDs, reasoning budget class and next evaluation time. Test two scenarios without Unreal and enforce per-world budgets and idempotency. Observation changes only presentation fidelity, never whether the event happened.

**First visual milestone:** A two-panel replay: an offline timeline shows a promise becoming due and resolved while Unreal is closed; on reopening, the Inn resident reacts with an appropriate, memory-grounded line and animation. A debug overlay can show why that event was escalated.

### 3. Build the first shared repertoire of cultural performances

**What the visitor experiences:** A resident performs a short original tune or recites a piece at the gathering place. Another resident remembers it, tries a recognizable variant later, and credits the source. An audience responds differently based on experience; a performance can be preserved as an artifact and revisited.

**Why it matters:** Culture becomes something residents make, recognize, evaluate, imitate and change. The goal is not to invent an elaborate music-generation stack but to connect existing craft and memory mechanisms to observable, persistent creative work.

**Why it fits:** Existing craft attempts and lessons, `AgentMemoryComponent`, `AgentSocialSubsystem`, delivered conversation and `IslandChronicle` already offer provenance and social transmission primitives. The Listening Stones provide a natural quiet-performance prototype if the new gathering slice is not ready.

**Smallest practical implementation:** Create a renderer-neutral `PerformanceWork` record with creator, source work, version, approved short original motif or authored spoken fragment, witnesses, event ID and attributed evaluations. Seed one authored original 4–8-second motif, one resident-to-resident teaching event and one changed reprise. Avoid assuming the engine can synthesize expressive performances automatically.

**First visual milestone:** Two performances of the same short motif with a noticeable variation, an audience member who can correctly identify the source, and a visible record of the work. One excellent instrument prop, restrained gesture animation and spatial sound matter far more than many generic performers.

### Concept art — The Storm Rehearsal

**Complete reproducible direction:** Cinematic photorealistic 16:9 composition, human-height camera just inside a modest outdoor performance enclosure built into a rugged hillside. The view crosses a wet stone stage toward terraced seating and an enormous blue-violet storm front beyond; distant lightning briefly silhouettes the horizon. A practical tensioned cream fabric canopy on slender steel supports shelters part of the stage, with visible drainage and durable stone anchors. Foreground: one resident plays a distinctive handmade bowed-string instrument, while another adjusts a canopy fitting; a few others listen, sketch, and exchange observations. Older repaired seating stones and a newly fitted bracket make the site's accumulated history legible. Materials: dark wet basalt, moss, worked timber, brushed steel, weathered fabric and warm portable lantern glass. The palette contrasts cool storm-blue ambient light with small amber pools of task light. Camera is intimate, with wide environmental negative space beyond the amphitheater. The scene is a coherent, purpose-built place rather than medieval fantasy, science fiction or a coastal tourist village. Signature detail: a listener's annotated score and a repaired instrument case near the performer connect performance, learning and maintenance. This is aspirational art direction, not an existing map or asset.

**Concept image:** Generated in ChatGPT on 2026-12-13; binary image not included in this text-only GitHub commit.

## 2026-12-06 — Prove the world survives its lens, build a woodland crossing, and make maintenance cultural

**Repository evidence reviewed (2026-12-06):** Current `main` still ends at the November 29 documentation commit `864d7459`; no newer tracked implementation commits appeared in the recent commit search. The existing `Scripts/Build-WorldAtlas.py` explicitly consumes stopped-world snapshots, never opens Unreal and is read-only. `docs/findings/2026-11-23-social-commitment-conversation.md` reports that the BlueJar lifecycle has code and a successful current-main spectator run, but no verified promise fulfillment and that the local map/prop state is ignored by Git. The resident-feedback run delivered invitations without proposals. The Inn spectator camera's sweep fix remains unverified by a new render. These are not claims that the proposed work below is already implemented.

### 1. Make a canonical snapshot/replay contract that survives restarting Unreal

**What the player sees:** A resident leaves a small object at a known place, a trail grows from actual use, or a social obligation becomes due. Quit Unreal entirely, restart, and the same world facts are still present. An offline Atlas view agrees with the resumed Unreal scene. A visitor's absence never rewinds the world.

**Why it matters:** The architectural north star needs a *tested boundary* between world truth and its renderer. This is a more valuable next step than adding a new standalone ledger. A repeatable save/reload/compare harness exposes where gameplay still depends on actor state or ignored local map edits.

**Why it fits:** `IslandWorldStateSubsystem`, `IslandChronicle`, the BlueJar commitment and placement path, `IslandTrail`, and `Scripts/Build-WorldAtlas.py` already provide specific state to inspect. The November 25 note identifies a real gap between tracked source and local ignored Island content.

**Smallest practical implementation:** Create a deterministic, read-only snapshot manifest of stable IDs, schema versions, saved clock, trail summaries, commitment IDs/status, and persisted object placement. Write a Python comparator that runs against two *explicitly copied, stopped-world* snapshots, with stable ordering and clear missing/changed/unknown fields. First test a synthetic fixture, then one bounded save → shutdown → reload → save round trip; never mutate the canonical save in the comparator. Do not pretend that the BlueJar is proven until a current-main in-game run validates its authored placement.

**First visual milestone:** Side-by-side Atlas and Unreal views of the same single persistent object and path before and after a full process restart, plus a zero-unexpected-difference report. A modest prop suffices; correctness is the achievement.

### 2. Build one magnificent woodland stream crossing as an *authored art slice*, not yet autonomous construction

**What the player sees:** The Island's woodland transitions into a shaded ravine. Water moves through layered wet stone, moss and ferns; a carefully engineered narrow crossing frames a distant animal and an inhabited path. At human height the scene reads as a coherent place rather than a collection of procedural foliage.

**Why it matters:** Recent bounded Game reviews repeatedly found bare brown mid-distance, thin canopy silhouettes, and placeholder-looking landmark materials. This week the major payoff must be visible. The crossing also becomes a reusable visual target for future resident-approved modifications, but the first iteration should not falsely claim a bridge was autonomously built.

**Why it fits:** Existing woodland broadleaf/spruce communities, `IslandTrail` worn-ground evidence, the Wind Arch/woodland area, water/wetness/weather presentation and spectator capture/profiling tooling are usable foundations. Prior Beech and hazel findings warn against blindly scattering unproven foliage or increasing density.

**Smallest practical implementation:** In a disposable level or isolated camera slice, author a 15–25 m woodland corridor and small crossing using a few high-quality rock/bark/fern assets and a bridge mesh with credible supports. Lock one fixed camera and profile before adding anything to the main Island. If a flowing stream cannot be implemented safely with current water tools, use an existing water setting or a bounded material/VFX prototype, not an untested landscape rewrite. Keep geology immutable.

**First visual milestone:** One 15-second real-RHI traversal with a clean near/mid/far composition, believable wet rock and flowing water, an unobstructed bridge silhouette, no material fallback, and a measured p95 at or above the project's 30 FPS target on the tested hardware. Hero assets: bridge joints, layered rock, moss, fern clusters, stream VFX.

### 3. Make repair and stewardship the first cultural consequence of a shared place

**What the player sees:** A resident notices a loose railing or a damaged marker at the crossing; another resident knows a practical way to repair it. A repaired component remains visibly distinct. Later someone refers to the work, not because the scene was scripted but because the repair has a witnessed, persistent history.

**Why it matters:** Culture is more than artifacts and critique. Care, shared responsibility, and learned maintenance practices can produce an institution in miniature. The same canonical event chain can later govern buildings, paths, infrastructure and public works without giving LLMs direct geometry-editing authority.

**Why it fits:** Resident observations and memories, delivered conversation, craft attempts/lessons, `IslandChronicle`, the feedback/request queue and world-state persistence already cover parts of the lifecycle. The November 29 request-invitation test confirms invitations but not spontaneous proposals, so this must start as a deterministic fixture, not a claim of autonomous behavior.

**Smallest practical implementation:** Introduce one engine-neutral `MaintenanceRecord` for a pre-authored crossing component: stable object ID, observed defect, reporter, authorized repair action, actor, material consumed (if modeled), before/after state, provenance and reversible operation ID. Drive one fixture through report → review → deterministic repair → save/reload. Let residents discuss only observations actually delivered to them. Avoid a generic city-scale construction system.

**First visual milestone:** A single railing segment visibly repaired with a different join/patch material, accompanied by a resident who witnessed the repair and can correctly describe it. One carefully authored before/after mesh variant is more useful than procedural fabrication.

### Concept art — The Crossing That People Care For

**Complete reproducible direction:** Cinematic 16:9 low stream-bank camera, looking diagonally upward through a cool, rain-washed woodland ravine. A small arched pedestrian bridge crosses a narrow clear stream above layered moss-covered dark stone, with carefully detailed timber decking, practical metal safety rails and stone abutments. One resident rests on the railing watching the forest; a second kneels measuring a joint or checking a repair; a third plants or tends ferns along a stable bank. A small bird perches near the foreground and a deer is glimpsed in the misty distance. Behind the bridge, a modest illuminated shelter sits among tall broadleaf trees. Late morning after rain, shafts of pale sun through a deep canopy, low drifting mist, wet stone reflections, flowing water, restrained warm lamps, and nuanced fern/bark/wood/metal material response. Strong foreground/midground/background depth and negative space around the bridge silhouette. Architecture is fit for terrain and maintenance, neither medieval fantasy nor futuristic genre. Signature detail: a single visibly newer railing joint beside weathered older parts, suggesting generations of attentive repair. The scene is an aspirational Unreal art target; no claim is made that this bridge or repair currently exists in the Island.

**Generated concept image:** Generated during this run and delivered in ChatGPT. The available GitHub text writer does not provide a binary image-upload operation, so no repository PNG path is claimed.

## 2026-11-29 — From resident feedback to visible work, fix the camera, and give craft a public life

**Current-main review (2026-11-29):** Recent code is no longer dormant. The optional resident-feedback invitation was compiled and exercised in a 960-second isolated run: Aster, Innkeeper, and Raven each received one invitation, none submitted a request, and an Aster–Innkeeper conversation delivered four lines. A BlueJar promise prototype now includes a world-state ledger, deadline transitions, visible carry/set-down, witnessed delivery and Chronicle/Atlas provenance, but the corrected jar placement in the ignored local Island map and the end-to-end social lifecycle are not yet visually verified. The offline World Atlas and personal place-name inspection are implemented; the checked-in memories contained no actual place-name claim as of November 25. The November 25 current-main spectator run reached world-ready and exited normally. Latest commits `e0df85e7` and `86343406` work on establishing-camera collision clearance after saved Inn shots revealed foreground counter/beam clipping. The latest sweep change needs a new build and capture. Assets under `Content` and local map state are not fully represented in git; do not infer visual success from source commits. Sources: `docs/findings/2026-11-23-social-commitment-conversation.md`, `docs/findings/2026-10-11-request-accumulation-playtest.md`, `Source/CaptiveSky_2/Agent/IslandSpectator.cpp`, `Scripts/Build-WorldAtlas.py`.

### 1. Turn resident feedback into a bounded, inspectable proposal — not an automatic build

**What the player experiences:** A resident who has actually noticed a recurring inconvenience can optionally propose a change, such as moving a practical object or improving a muddy approach. The proposal appears in a caretaker review inbox with the resident's own words, observed evidence, location, predicted footprint and a *preview* of the possible result. The player can accept, reject or defer; no physical world modification happens on submission.

**Why it matters:** The new 12-minute feedback invitation is already delivered successfully, but no resident chose `request_upgrade` in the 960-second run. Rather than prompt more aggressively, build the downstream bridge between agency and safe world changes. This is the future resident-driven construction pipeline in miniature: intent, evidence, deterministic validation, human review, reversible world operation.

**Why it fits:** `AgentBrainComponent`, `AgentModelTier`, the existing asset-request queue, `IslandWorldStateSubsystem`, trail/landmark evidence and the observer Chronicle are natural anchors. Keep the proposal schema and approval outcome serializable outside Unreal. A proposal must reference actual observations, not conjure history.

**Smallest practical step:** One schema for a proposed `place_small_object` change with stable ID, proposer, place anchor, dimensions, safety validation, and review state. Generate an offline HTML review card from the queue, and an Unreal-only nonpersistent ghost placement; require explicit approval before a durable modification. Test duplicate proposals, rejection, invalid footprints and replay.

**First visual milestone:** One actual resident proposal appears alongside a before/ghost-preview comparison in the same camera view, with no unauthorized world change. One carefully authored small practical object will make the idea tangible.

### 2. Build a dependable Inn establishing shot, then make its first frame beautiful

**What the player experiences:** A fixed, intentional camera reveals the Inn's working interior without the lens intersecting counters or beams. In a rainy evening scene, the Innkeeper and Aster occupy a readable composition: practical light on the counter, visible depth through the room, weather through the opening, and clear silhouettes rather than clutter.

**Why it matters:** This week's source changes directly target spectator camera clearance. Earlier captures proved that a point trace can report a clear sightline even while nearby furniture dominates the camera. The new 45 cm sphere sweep is a sensible attempt but has not yet been verified by a new render. Reliable cameras make every subsequent visual iteration measurable. Visual quality remains a first-class goal.

**Why it fits:** `IslandSpectator.cpp` now selects candidate positions by collision sweeps; the existing Inn, tagged counter, resident actors, day/night weather and bounded capture tooling provide a concrete scene. Known material fallback and VRAM constraints argue for one controlled beauty slice, not global foliage expansion.

**Smallest practical step:** Rebuild current main, capture the same Inn view before/after the sweep, and assert minimum camera clearance against counter/beam collision. Then tune only that view's practical lights, material response and 2–3 hero props. Preserve a performance and memory baseline.

**First visual milestone:** A repeatable 10-second Inn establishing shot, no foreground obstruction, credible exposure and weather outside, no default-material surfaces, p95 at or above 30 FPS on the tested hardware. Authored counter, glass, cloth and bread assets have disproportionate value.

### 3. Give a craft tradition an actual shared critique

**What the player experiences:** Two residents examine a new object made by one of them. One notices balance or material choice; another prefers an earlier attempt. The maker can accept, dispute or ignore the criticism. A later version shows a traceable design change. A visitor can see both objects and hear different, attributed judgments, not a universal quality score.

**Why it matters:** Existing craft attempts and teaching records are promising, but a tradition needs selective evaluation, disagreement and visible revision to become culture. Excellence should be earned through experiments and social recognition, not assigned by a global LLM label.

**Why it fits:** The craft-tradition ledger, resident memory, delivered conversations, Inn presentation and Chronicle support a bounded critique event. Make evaluations source-attributed, limited to genuinely perceived properties, and preserve dissent. The canonical record stores the artifact version and provenance; Unreal only renders approved authored variants.

**Smallest practical step:** One `ArtifactReview` record linked to a real craft attempt, reviewer, observed property, judgment and source conversation. Allow exactly one later revision referencing that review. Use two authored variants of a small mobile or ceramic object, rather than procedural asset generation.

**First visual milestone:** In the Inn workshop, two related objects sit side by side while residents compare them; the revised object visibly incorporates one discussed change. High-quality glass/ceramic/metal materials and hand interaction animation would make the culture legible.

### Concept art — Rain Workshop: A Shared Critique

**Complete reproducible direction:** Cinematic wide 16:9 interior at night, camera at table height looking diagonally across a practical workshop adjoining the Inn. Outside a broad rain-streaked opening, a dark forest path and a few low practical lamps recede into mist; a raven briefly perches high on the frame. Three residents work around a crowded table, one holding up a delicate resident-built kinetic mobile of translucent ceramic or glass leaf forms and slender bronze members. Another examines the balance; a third studies earlier sketches and records a change. Nearby hang two previous versions, repaired and imperfect, with maker marks and different geometries. Warm task lighting gives the mobile luminous edges and casts intricate moving shadows onto mineral plaster; outside, wet rock and foliage remain cold blue. Composition emphasizes faces, hands, craft, shadows, the rain threshold, and distinct material surfaces, not a picturesque coastal panorama. Use contemporary, old or novel techniques only where they suit the job: serviceable steel brackets, hand-worked ceramic, repairable wood bench, functional task lamps. Mood curious, exacting, generous, quietly alive. Signature detail: a small altered leaf element on the newest mobile matches an annotated sketch, making critique and revision visible. This is aspirational art direction, not a claim that the workshop or mobile already exists in the map.

**Generated image:** Created for this run and delivered in ChatGPT. The connected GitHub file writer accepts UTF-8 text, not image binary, so no repository image path is claimed.

---

## 2026-11-22 — Promises, Wind Arch weather theatre, and names that become history

**Repository review (updated 2026-11-25):** The November 22 proposals are still useful next slices, and the first one now has a committed prototype. Commits `f3b463a3` and `90ab296f` add Aster's optional BlueJar promise, visible pickup/carry/set-down, witnessed delivery to the Inn counter, and fulfilled-object restoration. A current-main UE 5.8.3 editor target build succeeded (13 actions) after fixing a null console-variable lookup crash in `Think()` (`c7ee0ff0`). A bounded standalone spectator run then reached Island world-ready and completed 205.5 seconds / 12 model requests without fatal errors. Residents moved, noticed wildlife, and retained observations, but the run produced no conversation, place-name claim, or promise event. This validates the crash fix and basic autonomous runtime activity, not the social lifecycle. The local Island map still needs the corrected BlueJar setup script and an in-editor visual check; the editor was not modified during this run. Visual captures point to follow-up presentation work at the sparse shoreline, dense Tideglass cover, Inn camera clipping, and Listening Stones construction. Details and limits are recorded in [the runtime finding](findings/2026-11-23-social-commitment-conversation.md#current-main-runtime-verification--2026-11-25).

A first source slice for resident-owned place-name claims records names in the two residents' separate memories and in the observer Chronicle only after delivered nearby speech. A claim now requires the whole spoken label, and both memories retain the label as structured provenance for per-resident read-only inspection (`ee9756a8`, `5840d415`, `fb479f4a`). Commit `3a9fe8cb` adds a `--knowledge` inspector view that groups distinct residents by personal label and attribution without inferring agreement or adoption. The checked-in place manifests give both Aster and the Innkeeper the generic label “the small cairn” for Cairn. Running the inspector against checked-in resident memories on 2026-11-25 found no resident-held labels, so there is still no gameplay-generated evidence of a personal claim or transmission. Resident promise deadlines advance at Island day rollover, and either participant may acknowledge a witnessed outcome or missed deadline in a later conversation without an imposed apology or assumed motive (`a5e43425`, `8b636abb`). These changes await an Unreal build and live conversation/clock review.

The first offline World Atlas is implemented in `Scripts/Build-WorldAtlas.py` (`2c05d8ac`, extended by `5ff20896`). It maps supplied trail, place, and spatial Chronicle evidence without querying Unreal or fabricating missing history. Later updates add a proportional scale, snapshot-only counts, and timeline entries for delivered place-name claims, storm wrack, and social-commitment lifecycle events linked by commitment and source-conversation IDs. `Scripts/Build-Chronicle.py` now also renders these lifecycle events and links. A static audit of current literal event types passed to Chronicle `Record`/`RecordEntry` calls found no other omissions from the Atlas whitelist.

The local preview was regenerated after the scale/summary changes, but its copies still end with Chronicle data from 2026-11-01 and predate the place-name/wrack support; it cannot show those event types or recent world history. The existing test run predates the later Atlas updates, and no browser visual review was completed. There is no checked-in Atlas anchor file, and `/Content` is gitignored; supplied landmark coordinates must come from a documented stopped-game snapshot rather than guesses. The next Atlas milestone is therefore a fresh stopped-game snapshot compared against the same worn route in Unreal, with explicit source provenance for any supplied landmarks. The Wind Arch benchmark still depends on reliable editor startup and measured GPU headroom. Anchors: `IslandWorldStateSubsystem`, `IslandChronicle`, `IslandTrail`, `AutonomousAgentAIController`, `AgentMemoryComponent`, `IslandListeningStonePresentation`, Island clock/weather, Wind Arch and existing capture/PIE diagnostics.

### 1. A resident promise that can actually be kept — or broken

**Experience:** Aster tells the Innkeeper she will bring something to the Inn tomorrow. The world clock advances even when no human watches. She remembers the commitment, chooses whether to act, and the Innkeeper can later acknowledge delivery, lateness, or failure. This is a small but meaningful NPC-to-NPC social consequence rather than another scripted interaction.

**Why and fit:** Current resident memory and delivered speech support interpersonal events, while WorldState and Chronicle can preserve a durable obligation. An engine-neutral `SocialCommitment` record should contain stable IDs, parties, agreed action/object, deadline in world time, source conversation, state transitions, and witnessed outcome. The scheduler evaluates deadlines without needing Unreal rendering or an extra LLM call; resident agency decides how to respond.

**Smallest step:** One whitelisted `bring_object_to_place` commitment between Aster and the Innkeeper, with deterministic due/fulfilled/expired transitions, persistence/replay tests, and explicit non-fulfilment behavior. Do not invent an omniscient relationship score.

**First visual milestone:** The promised object appears on the Inn counter after delivery, or an empty reserved space remains and the Innkeeper mentions the missed promise. A distinctive, well-authored prop makes the consequence legible.

### 2. Turn Wind Arch into a weather-and-light visual benchmark

**Experience:** A player walks beneath Wind Arch as a squall moves through. Wind visibly changes vegetation silhouettes and airborne spray; cloud shadows sweep across the stone; a brief clearing produces a striking shaft of cold light. The landmark feels monumental without adding a new building or increasing foliage counts.

**Why and fit:** Wind Arch already has visitor behavior and the Island already drives weather, wind and daylight. Recent visual investigations identified material fallbacks, GPU-memory pressure and unreliable startup. A tightly bounded weather sequence gives the project a compelling visual win and a repeatable performance target without a costly new biome.

**Smallest step:** One fixed camera path and three authored weather presets (approach, squall, clearing), using existing rock/foliage assets, corrected material instances, Niagara mist/spray and directional/volumetric lighting. Record GPU memory and p95 frame time; first stabilize the editor startup and confirm the scene actually runs.

**First visual milestone:** A 20-second continuous Wind Arch shot with readable scale, moving weather, differentiated wet stone and foliage, no default-material fallbacks and no VRAM warnings. High-quality rock surface/decals and restrained VFX offer the highest art return.

### 3. Let residents negotiate names for places

**Experience:** Two residents refer to the same overlooked clearing differently. Through repeated conversations, one name catches on; an older name survives in someone else's memory. A small handmade marker or map label eventually reflects a community choice. The name has history, not a global instant rename.

**Why and fit:** The Island already has landmarks, resident memory, delivered conversations and Chronicle. Introduce an engine-neutral `PlaceNameClaim` with place ID, proposed label, proposer, evidence, learned-from provenance, adoption events and competing alternatives. Canonical place identity never changes; names are socially held claims, not the truth of geography.

**Smallest step:** One existing place anchor, two resident-proposed labels, one witnessed transmission and deterministic read-only inspection of who knows which name. No automatic LLM renaming of map assets.

**First visual milestone:** A subtle resident-made marker at a real clearing and two dialogue lines that use different names correctly. One carefully designed sign/engraving asset would make cultural history physically visible.

### Concept art — The Winter Mirror Array (long-horizon wild card)

**Complete reproducible art direction:** Wide 16:9 cinematic high-angle view of a remote alpine plateau in a fierce winter storm, emphatically not a coastal overlook or golden-hour village. An accumulated resident-built observatory and circular field of many individually maintained reflective panels occupy the snow, each oriented for a practical optical or atmospheric experiment. One sheltered work building uses a taut translucent canopy, rugged stone foundations, accessible steel framing and warm task lighting; a compact instrument dome and weather mast stand nearby. Several appropriately equipped residents are servicing mirrors, recording observations and following worn paths between stations. Old repaired mirror frames stand beside newer precise units, revealing engineering lineage and shared scientific culture. Towering blue-gray icy cliffs, drifting snow, a narrow dramatic opening in the clouds and luminous aurora create scale and atmosphere. Compose a sweeping spiral of mirrors as the main graphic motif, tiny human figures for scale, deep blue snow and dark rock against warm practical lights and flashes of reflected sky. Technologies are chosen for environmental function rather than any fixed era. Mood: severe, exhilarating, beautiful through cooperative ingenuity. Signature detail: different generations of mirror repairs visibly coexist, making resident-made history legible. This is aspirational art, not a claim that the alpine site or observatory already exists in Unreal.

**Image:** Generated in ChatGPT for the November 22 entry. Binary PNG persistence to the GitHub repository was not available through the text-only file writer.

---

## 2026-11-15 — Make world modifications transactional, make nighttime interiors beautiful, and let excellence acquire provenance

**Repository review (2026-11-15):** Current commit search still ends with the 2026-11-08 documentation commit `0e662c93`; the last underlying implementation commit visible is `83981bee` (2026-10-29). No verified new code landed since the previous review. Consequently the World Atlas, causal ledger, shoreline wetness and field-note proposals must not be described as implemented. Existing concrete anchors remain `IslandWorldStateSubsystem`, `IslandTrail` (1.5 m wear cells, 12 m summaries), `IslandChronicle` and `Scripts/Build-Chronicle.py`, resident asset-request validation, Listening Stones etiquette, Aster/Innkeeper agents, craft-tradition records, weather/daylight and the persistent startup/material/VRAM issues.

### 1. Turn a resident's small place improvement into a validated transaction

**Experience:** Rowan proposes a safer passage across a repeatedly used muddy stretch. The request becomes an inspectable plan: two stepping stones and a narrow drained edge, then an actual world change. Reloading Unreal preserves it; undoing the change restores the previous state. A resident can later repair or extend it.

**Why:** Prior desire paths capture accumulated use, but intent becoming safe, persistent built infrastructure is a distinct architectural milestone. Canonical `WorldModificationTransaction` contains immutable proposal ID, proposer, place anchor, allowed operation list, validation result, dependencies, applied revision and reversible layer deltas. The deterministic executor—not an LLM or actor—owns placement, collision and ecological constraints. Base geology stays immutable.

**Existing fit:** `IslandTrail` identifies genuine traffic, the resident asset-request validation path already rejects malformed targets, and `IslandWorldStateSubsystem` provides persistence. Unreal can materialize a compacted surface, two approved stepping-stone meshes and vegetation exclusions from the transaction.

**Smallest step:** Support only `place_stepping_stones` on one hand-approved anchor and fixed bounded footprint. Implement validate/apply/undo/replay and tests for duplicate execution, invalid placement and persistence. Do not attempt general terrain sculpting.

**First visual milestone:** Three fixed-angle captures of the same muddy corridor: worn route, approved stones installed, then a second resident using the new crossing. A superb wet-stone pair and subtle compacted-ground material matter more than a large asset library.

### 2. Make one night interior a genuinely dramatic Unreal beauty benchmark

**Experience:** Walk from a cold, windblown exterior into the existing Inn after dark. Eyes adjust; warm practical pools of light reveal cloth, glass, worked timber, faces, bread and small resident possessions. Through the glazing, weather continues independently. The room feels inhabited rather than decorated.

**Why:** The current visual bottleneck is not lack of ecological behaviors. A bounded interior tests Lumen/reflections, material coherence, lighting exposure, silhouettes and high-quality human embodiment without adding thousands of outdoor instances. It is a fresh visual target rather than another Tideglass panorama or shoreline wetness pass.

**Existing fit:** The Innkeeper and Aster, prepared MetaHuman sources, the existing Inn/blockout, weather/day-night systems and fixed-camera capture/performance harness. Startup failures, default-material fallbacks and GPU memory must be measured honestly; a compile is not proof of a working beauty scene.

**Smallest step:** Create a disposable Inn-night review variant with one 5–8 m room, one window, three practical light sources and five carefully selected hero surfaces. Use fixed interior/exterior camera pairs; tune exposure and reflections, profile p95/VRAM, and avoid global lighting changes.

**First visual milestone:** A 20-second seamless exterior-to-interior walkthrough with believable face lighting, readable material differences and the living weather visible outside. A first-rate window/glass treatment, one tactile table, fabric and practical fixtures have disproportionate visual payoff.

### 3. Give craft excellence a traceable public history

**Experience:** A visitor notices an unusually fine object in the Inn. Its maker, a failed predecessor, a teacher and a later adaptation are discoverable through actual resident dialogue or object inspection. Another resident copies a technique, improves it and leaves a distinguishable derivative. Excellence becomes something people can recognize, debate, preserve and transmit.

**Why:** Craft records and practice memory become culture only when specific artifacts, makers and evaluations persist. Avoid a global numerical 'beauty' score. Store attributed judgments, observable properties, provenance and disagreements as canonical records; Unreal merely renders the artifact and presentation.

**Existing fit:** Aster/Innkeeper, craft attempts/lessons, resident memory, delivered speech and `IslandChronicle`. Unlike last week's field notebook, the focus is the social life and historical lineage of a *made object*.

**Smallest step:** Introduce one engine-neutral `ArtifactLineageRecord` with maker, source attempt, material/technique tags, parent artifact, witnesses and attributed appraisal. Connect two hand-authored variants of one existing craft object and one delivered conversation; test that knowledge does not transfer without communication.

**First visual milestone:** Two visibly related objects displayed together in the Inn, with a resident explaining what the second maker learned and changed. High-quality close-up object art, fingerprints/wear and careful display lighting matter far more than procedural asset generation.

### Concept art — The Moonwell Instrument Hall (long-horizon wild card)

**Complete reproducible art direction/prompt:** Cinematic 16:9, ultra-realistic interior looking across a monumental cavernous civic workshop under a circular snow-filled oculus and full moon. The primary silhouette is a vast collaboratively built kinetic acoustic instrument: suspended metal rings, resonators, cables, carved stone panels, weathered ceramic vessels and adjustable mechanisms, built and repaired over generations. Foreground left, a young craftswoman tunes an etched stone plate with a small mallet while an older maker guides her; to the right, a scholar sketches and annotates a record; other residents work on the mechanism across narrow bridges and platforms. This is an actual working place, not an abandoned temple or fantasy shrine. Basalt walls, ice ledges, damp stone floors, drainage channels, arches and warm working lamps contrast with cold blue moonlight and falling snow. Material hierarchy: dark mineral rock, tarnished bronze/steel, pale ceramics, hand-worn timber, wool, wet reflections. Technology is purposeful: engineered tensioners, safety railings and maintainable access coexist with ancient components because the instrument has accumulated repairs and new knowledge. Culture is visible in dated replacement plates, engraved maker marks, rehearsal notes, imperfect prototypes and distinct generations of workmanship. Mood: immense, mysterious, communal, precise, deeply beautiful; not medieval, sci-fi or cyberpunk. Wide interior perspective, strong scale figures, no coast, no golden-hour overlook. Signature detail: one new bright resonator hangs beside centuries-old darkened ones, revealing a living tradition of improvement. Aspirational visual target, not a claim that this location or art exists in the current repository.

**Generated image:** created in the 2026-11-15 ChatGPT run. Binary upload is not supported by the available text-only GitHub file writer; the image is delivered in the conversation, with no unverified repository image path.

## 2026-11-08 — Make consequential events visible, turn a shoreline into an investigation, and preserve discoveries as culture

**Repository review:** As of 2026-11-08, the latest visible main commit remains `a35f5cf7` (2026-11-01), which published the previous weekly recommendations. The latest underlying implementation commit is `83981bee` (2026-10-29), documenting a Listening Stones startup crash. No intervening implementation changes were visible in the commit search. Therefore these recommendations are new *next slices*, not claims that the November 1 Atlas, tidepool beauty scene or taught-practice features were implemented. The project already contains `IslandTrail` 1.5 m cells/12 m summaries and resident path affinity, `IslandChronicle` and `Scripts/Build-Chronicle.py`, witnessed Listening Stones etiquette, `IslandTidepoolCrab`, `IslandTidepoolPeriwinkle`, `IslandTidepoolMinnows`, `IslandWrack`, frog/Raven attention, shoreline review tooling, and known material/GPU/startup problems.

### 1. Introduce a causal-event ledger for encounters that matter

**Experience:** A resident sees a crab uncover an unusual object in wrack, picks it up, and later mentions it to another resident. A read-only inspection shows the causal chain: wrack deposited → crab investigated → resident noticed → object recovered → resident communicated. If nobody witnessed it, the event still happened, but nobody mysteriously knows it.

**Why:** The repo has many beautifully bounded wildlife attention cues, but these rarely cause durable social or material consequences. An engine-neutral typed `WorldEvent` contract with stable IDs, actors, location, provenance, effects and optional witnessed-by references can connect ecology, resident knowledge and future culture without making Unreal actors canonical. This complements, rather than duplicates, the proposed World Atlas: the ledger creates trustworthy causal facts; the Atlas visualizes them.

**Existing fit:** `IslandChronicle`, persistent `IslandWorldStateSubsystem`, `IslandWrack`, tidepool crab investigations, resident memory and delivered-speech machinery. Do not add extra model calls or imply an LLM is required for every event.

**Smallest step:** One event type, `shore_find_discovered`, triggered only by a validated interaction with an existing wrack item; include immutable source ID, place, world day, materialized object ID and witnessed-by evidence. Implement a deterministic serialization/replay test and an optional downstream resident observation, without changing any actor ownership model yet.

**First visual milestone:** a 15-second close view where a crab's wrack detour reveals a small unusual object; a nearby resident notices it and later the object is physically present at a known location. One distinctive found-object asset with believable wetness and a readable pickup/inspect animation will matter enormously.

### 2. Build a rain-to-clear shoreline material state, not another static beauty shot

**Experience:** The player arrives at Tideglass in cold rain: rock darkens, runoff follows tiny channels, sea wrack glistens and pools ripple. The rain ends, wind changes, and surfaces dry at different rates. The same camera now reveals color and texture without a level reload.

**Why:** This is a substantial visible improvement and makes weather/ecology legible as state rather than just a sky setting. It is a more focused, dynamic complement to last week's tidepool composition, not another request for more shoreline creatures or plants.

**Existing fit:** Tideglass water, rain/wind/daylight responses, shoreline wrack, existing wetness/material systems and real-RHI capture harness. Known `M_Island_Textured_Wet` invalid texture-index warnings and instanced-material fallbacks must be fixed/isolated before treating the result as verified.

**Smallest step:** In a disposable shoreline review copy, pick one 5 m patch and author a deterministic `SurfaceMoisture` material parameter (rain input, exposure, drainage, decay). Drive only two existing rock/ground material instances plus one runoff decal or Niagara effect. Capture fixed-camera rain, immediately after rain and drying frames; benchmark VRAM and p95 after reliable startup is restored. Avoid increasing global instance count.

**First visual milestone:** three matched real-RHI frames and a short uninterrupted transition showing materially convincing wet rock, runoff and drying, with no Default Material fallback. One excellent scan-quality wet-rock set, surface roughness variation and restrained runoff VFX are the high-return art assets.

### 3. Let residents make field records and teach observation, not just etiquette

**Experience:** A resident repeatedly observes an animal behavior or unusual shore object, makes a simple sketch/field note, and later shows it to someone else. The second resident can recognize a similar occurrence, while uncertainty and mistaken inference remain possible. A physical notebook or display accumulates drawings and observations rather than generic exposition.

**Why:** This is culture emerging from attention and craft: discovery → interpretation → representation → transmission → refinement. It differs from the prior baking craft lineage and Listening Stones custom: the cultural artifact is a *record of the world*, and its content is tied to witnessed evidence rather than omniscient facts.

**Existing fit:** Raven/crab/frog/periwinkle cues, resident observation and memory, `IslandChronicle`, craft-tradition attempt/lesson records, inn/social interactions and object persistence. Keep the underlying `ObservationRecord` engine-neutral; Unreal renders the notebook and actions.

**Smallest step:** One resident can record one observed tidepool phenomenon as a structured `FieldNote` (event ID, observer, time, location, observed fact, tentative interpretation, optional sketch asset). Persist it and allow one delivered conversation to share the note's contents with another resident. Do not manufacture a drawing with an LLM; start with one approved sketch variant.

**First visual milestone:** two physical notebook pages: an initial crab/wrack sketch and a later annotated variant by another resident, visibly different but traceable to the original. A hand-drawn illustration/ink-and-paper material kit and one believable page-turn animation offer disproportionate payoff.

### Concept art — The shore as a place of discovery

**Complete reproducible direction/prompt:** Cinematic 16:9 low camera at tidepool height after a passing rain squall, early evening with cool slate clouds and a narrow pink/gold opening near the horizon. Dominant foreground: a richly textured shallow pool with legible underwater stone, kelp, small anemones, periwinkles and one crab investigating storm wrack; wet dark rocks frame the pool. On the left, one practical-clothed resident crouches and points out a small unfamiliar recovered object, while a companion studies it; a third resident a little higher up records a precise field sketch in a notebook. Their interaction is a plausible chance encounter, not a staged festival. Background: a modest weatherproof research/work shelter with functional glazing, metal fasteners and timber where useful, a small renewable-power element where practical, scattered working tools and a few people independently exploring the shore; beyond lie windswept trees, open sea and distant islands. A dog stands on the rocks. Strong material distinction between wet stone, algae, shell, transparent water, fabric, glass and weathered wood. Subtle post-rain atmospheric effects, warm interior lights against cold shore, a faint rainbow in clearing cloud. The signature detail is the chain of attention: crab → object → resident → field notebook. No fixed era, no generic fantasy or cyberpunk. Mood: scientific curiosity, humane discovery, quietly extraordinary natural life. Treat this as an aspirational target, not proof these art assets exist in the repo.

**Generated image:** created in the ChatGPT run on 2026-11-08 and delivered there. The GitHub text-file writer does not accept binary PNG content, so no image path in `docs/concept-art/` is claimed.

## 2026-11-01 — Make world history inspectable, make the shoreline tactile, and let practices travel

**Repository review (main, latest commit `83981bee`, 2026-10-29):** The October 25 proposals have already generated real code. `IslandTrail` now exposes deterministic 12 m worn-ground summaries, recovery evidence, resident observations and a bounded 15% affinity for established paths in wander ranking. Listening Stones now have quiet-visit cues, directly witnessed practice memory, and a conditional far-side approach for residents who learned the etiquette. These are promising but not fully verified in Game: several focused test runs are blocked by pre-initialization Unreal crashes. The shore has grown a genuine micro-ecology: tidepool crabs inspect materialized storm wrack, raven attends to crabs, periwinkles and frogs notice minnow surface breaks, and a V3 rat-hollow entrance has passed offline asset tests but has not been imported. Runtime woodland generation reports 3,600 mixed broadleaf trees across 381/500 groves, but several instanced materials still fall back to Default Material, `M_Island_Textured_Wet` reports an invalid texture index, and GPU headroom remains uncertain. Recent logs distinguish compile/test-source success from runtime validation; preserve that distinction.

### 1. Give Captive Sky its first independent **World Atlas** — a read-only lens on actual history

**Player/developer experience:** Without opening Unreal, visit a local HTML page showing the Island's known places and a *derived* map of worn trail cells. Select a day or region to see who used a route, what changed, and what the chronicle actually recorded. Listening Stones practice evidence is shown only where a resident witnessed it; unknown history stays unknown. When the world has not been running, the Atlas says so instead of manufacturing activity.

**Why it matters:** This is the first small, credible proof that Captive Sky is a canonical world and Unreal is a lens rather than the database. It also gives short sessions disproportionate value: one can inspect what the world truly changed and debug whether a claimed emergent path or cultural practice happened. It is *not* a second simulation or a fabricated narrative layer.

**Why it fits the repo:** `IslandWorldStateSubsystem` persists `WorldState/<Map>.json`; `IslandTrail` persists 1.5 m trail cells and now derives stable 12 m region IDs; `IslandChronicle` records meaningful events; `Scripts/Build-Chronicle.py` already produces a standalone HTML chronicle. `docs/hub/index.html` is a static documentation view, not a live world-state reader. Keep those distinctions explicit.

**Smallest practical step:** Extend the Python chronicle tooling with a separate `Scripts/Build-WorldAtlas.py` that reads an explicitly supplied, *copied* WorldState snapshot and chronicle JSONL, validates/bounds coordinates and event types, and emits a single offline HTML/SVG file. Initially draw only trail cells, the fixed landmark anchors and chronicle events with known spatial provenance. Do not read Unreal actors, run an LLM, invent coordinates, or write world state. Unit-test empty, corrupt, legacy, negative-coordinate and large-input snapshots.

**First visual milestone:** Side-by-side screenshots: Unreal shows a naturally worn route; the browser Atlas shows the same route as a low-resolution cluster of evidence cells, with a dated activity summary. Reopen the HTML while Unreal is shut down and it remains correct. Strong cartographic typography and an understated topographic background would improve the *lens*, but accuracy and provenance matter more than decorative mapping.

### 2. Create one **tidepool-scale beauty scene** instead of another whole-Island foliage pass

**Player experience:** Crouch beside one Tideglass rock pool and find a world that rewards attention: clear shallow water with legible bottom geology; periwinkles on the wet line; a crab briefly investigating storm wrack; a minnow surface break that a frog notices; restrained ripple, caustic/light variation, thin algae and wet-to-dry rock transitions. A raven may pass above, but the scene is not an orchestrated wildlife performance. Its quiet richness should hold up at 30–100 cm camera height.

**Why it matters:** The Island needs a finished *place* that is beautiful at normal interaction distance, not another million vegetation instances. A compact 3–5 m micro-scene makes material and asset quality measurable while providing a template for ecologically responsive shore dressing. It is also more achievable under the 12 GB GPU's present memory constraints than a global tree-density change.

**Why it fits the repo:** Existing `IslandTidepoolCrab`, `IslandTidepoolPeriwinkle`, `IslandTidepoolMinnows`, `IslandWrack`, frog and Raven cues, Tideglass water, shore wetness, and the authored `Scripts/AssetPipeline/reviews/tideglass_shoreline_composition.py` give the actual simulation and art substrate. Existing rock/shore materials, sea-glass/wrack work and water/wetness are starting points, not proof the current Game result is beautiful. Current fallback warnings on instanced plants and the invalid wet-landscape texture index are specific quality risks.

**Smallest practical step:** In a *disposable* review map/copy, choose one 4 m shoreline patch and one low fixed camera. Author a small coherent rock/pebble/algae/wrack kit and two wetness/material transitions; keep creature populations unchanged. Review in an isolated preview before touching `/Game/Maps/Island`. Once a reliable Unreal launch is available, run a short zero-request, bounded real-RHI test with p95 frame time and total graphics memory recorded. Do not repeatedly retry the known pre-init crash or claim a PIE pass from an offline asset preview.

**First visual milestone:** One 10–15 second close-up with readable wet rock, refracted pool bottom, a single natural crab detour and one small surface ripple, followed by a static comparison against the original material/geometry. A professionally authored wet-rock/tidepool substrate, a high-quality small wrack set and convincing shallow-water shading would have disproportionate impact. No extra foliage density.

### 3. Let an Island custom be **taught**, not only witnessed

**Player experience:** Aster witnesses somebody listening quietly at the Stones. Later, in an ordinary scheduled conversation, she can choose to tell the Innkeeper about that practice. Days later the Innkeeper approaches while another resident is listening and waits at the respectful edge—despite never witnessing the original visit. The player can discover the lineage by speaking with them or inspecting the Atlas/chronicle, but there is no global sacredness flag and no guaranteed obedience.

**Why it matters:** The October 25 etiquette proposal is now partly implemented as direct observation plus learned movement. The next distinct step is *social transmission with provenance*: culture becomes knowledge passed through relationships, not just individual reactions to a landmark. This can generalize later to craft techniques, construction methods, songs and art criticism.

**Why it fits the repo:** `AgentMemoryComponent` now stores `practice:quiet-listening` when a resident directly sees a quiet visit; `IslandListeningStonePresentation` provides the visit cue; `AgentSocialComponent`/`AgentSocialSubsystem` and existing delivered-speech logic already support conversations; the conditional far-side move is present but still awaits full runtime verification. The existing craft-lineage teaching contract offers a precedent for granting knowledge only after speech is actually delivered.

**Smallest practical step:** Introduce one bounded `PlacePracticeTransmission` record: practice ID, source resident, learner, source observation ID, time and confidence. Offer it as an optional, typed conversational act *only* to someone who actually knows the practice; grant the listener a reported (not firsthand) memory only after delivery. Avoid trusting free-text assertions as world truth, adding model calls, or copying practice knowledge to every nearby NPC. Write deterministic tests for false attribution, duplicates, cycles, invalid place IDs and unwilling learners.

**First visual milestone:** Three short, bounded scenes with log/chronicle correlation: witness sees quiet visitor → witness tells Innkeeper → Innkeeper chooses the far-side waiting point. The visual payoff is subtle but legible because the social history explains the behavior. A better stone surface and carefully spatialized chime audio could enrich the moment without adding another monument.

### Immediate sequencing and safeguards

Do **not** repeat last week's desire-path or Listening Stones direct-observation work as new features: those are now in source, though some verification remains pending. Build the read-only Atlas and tidepool art kit while the intermittent UE 5.8.3 zero-second pre-init access violation is diagnosed. Keep the symbolized-crash investigation separate from the 12 GB VRAM/WaterBrushManager render-target budget, and separate both from the instanced-material and `M_Island_Textured_Wet` warnings. A clean editor restart or a passing source compile is not evidence of Game/PIE visual or performance correctness.

## Concept art — Generations of cultivation above the bay

**Intent:** This week's image is a *long-horizon* settlement-history panorama, not a claim that the Island currently has gardens or this many residents. Unlike last week's storm-elevator threshold, the focus is a distant future in which repeated routes, ecological adaptation, and cultural choices have gradually made a coherent inhabited landscape. The image is an aspirational composition; avoid interpreting its settlement population or architecture as near-term build requirements.

**Full reproducible art direction / prompt:** Cinematic very wide environmental concept image from an elevated shaded hillside at a clear late-morning interval, looking down toward a large sheltered bay with far mountain ridges and a sea arch. Foreground: a small open timber shelter under a mature broadleaf canopy; a resident draws the terrain in a field sketchbook while a dog rests nearby, and a few people work carefully in terraced planting beds. Middle ground: dozens of years of modest accumulated decisions are visible as branching paths, gardens, low retaining walls, planted slopes and practical small buildings of different ages, materials and repair histories. Paths are visibly worn where people travel, while unused routes have begun to regrow. The settlement is not master-planned or genre-coded: stone supports where geology demands them, precise glazing where light and weather make it useful, simple timber shade where repairability matters, and restrained utilities/wayfinding where function calls for them. Distant water, boats and the mountain shore establish scale. Materials distinguish pale mineral rock, dark damp soil, bark, foliage, aged wood, glass and water; vegetation changes by moisture and exposure. Clear air, soft sun, passing clouds, natural green/blue palette, strong aerial perspective, humane but not sentimental atmosphere. Signature detail: one older curving footpath is still visible as a ghost beneath a newer planted terrace, making history readable without exposition. Compose for layered landscape history and visible work, not a tourism advertisement, medieval town or science-fiction city. The world is a palimpsest of choices, not a prefab settlement.

**Generated image:** one concept image selected for delivery in ChatGPT. The current GitHub writer cannot ingest the generated image bytes from this environment, so the PNG is not claimed to exist under `docs/concept-art/`. The full reproducible direction is retained here.

## 2026-10-25 — From scattered systems to legible world structure

The latest repository work changes the recommendation set: broadland cover is reduced and clustered; maple/aspen/beech communities now substitute into the existing grove/tree budget; Nanite foliage is enabled but VRAM remains constrained; surface swimming/wake logic has focused regression coverage after fixing a false shore hit against another pawn; Listening Stones gained visitor rules; and the old floating PCG forest is not active in the current Island.

### 1. Turn the trail ledger into the first canonical desire path

**Player experience:** repeated travel slowly becomes visible: vegetation thins, ground compacts, and a narrow path emerges. If traffic stops, recovery can later begin. The path is evidence of behavior rather than an authored spline pretending history happened.

**Why it matters:** this directly connects agency to physical history and gives later settlement/construction a precursor: circulation appears before infrastructure.

**Why it fits now:** the repo already has an Island trail ledger with finite-input validation, runtime scatter, habitat clustering, clearance logic, and repeatable visual/performance review.

**Smallest practical step:** aggregate valid footfall/trail evidence into one canonical-friendly desire-path record: stable path/region ID, bounded polyline or cells, accumulated use, last-use day, recovery state. Initially materialize only presentation: suppress ground-cover candidates inside a narrow falloff and blend compacted-ground/wetness. Do not deform base geology or let an LLM author raw splines.

**First visual milestone:** the same 20–30 m corridor at low, medium and high use: intact meadow → faint broken line → unmistakable narrow path with soft vegetation edges, reversible by resetting the record. A strong compacted-soil/stone/leaf-litter material blend would have disproportionate impact.

### 2. Make one storm-quality coastal slice instead of another foliage-density pass

**Player experience:** Tideglass/open coast finally demonstrates why Unreal is the premier lens: wind-driven vegetation, wet materials, cloud-softened light, rain over water, spray/mist, readable broadleaf/conifer masses, and the player entering the ocean with a restrained wake.

**Why it matters:** this is the primary visible payoff. Recent repo evidence shows that large tree/ground-cover populations can still read sparse, while PIE has approached the GPU's VRAM ceiling. More instances are not the answer; composition, material response, culling/streaming and atmospheric depth are.

**Why it fits now:** mixed spruce/maple/aspen/beech groves, clustered cover, rain/cloud/moon/wind ecology, ocean water, surface swimming and procedural wake already exist. The PCG audit says the old floating forest is not active, so current runtime scatter is the right thing to art-direct.

**Smallest practical step:** choose one coastal traversal from sheltered land into open water as a bounded beauty/performance slice. Author silhouette hierarchy first; aggressively cap/stream expensive single-LOD Megaplants; repair the current wet-landscape texture-index warning; then tune storm sky, wetness, water and near-camera vegetation. Capture GPU allocation/streaming and p95 in the same session.

**First visual milestone:** a 20–30 second player-controlled sequence under a clearing storm: mixed woodland edge → desire-path opening → wet rock descent → clean ocean entry → swimming with subtle wake, with no VRAM warning and p95 above the existing 30-FPS floor. Excellent wet-rock surfaces, one low-cost broadleaf canopy family and convincing rain/spray VFX would matter more than more species.

### 3. Let the Listening Stones become a place with remembered etiquette

**Player experience:** residents learn how others use the Stones: sit quietly, leave an arrangement, avoid interrupting somebody already listening, or later tell another resident that people treat the place carefully. Repeated behavior can become convention without a global CultureScore or hard-coded sacred-site flag.

**Why it matters:** culture becomes shared expectation. Existing art/arrangements and visitor behavior can become a precursor to institutions: residents recognize, imitate, teach and preserve a norm tied to a place.

**Why it fits now:** persistent Listening Stone presentation/weathering, resident-made arrangements, memory/conversation machinery and fresh visitor rules already provide the substrate.

**Smallest practical step:** persist one renderer-independent place-practice evidence record when a resident directly witnesses meaningful Stone behavior: observer, place, observed action/motif, actor if known, day and confidence. Let existing scheduled decisions optionally reference learned practice; no background model calls and no omniscient attribution.

**First visual milestone:** blue hour after rain: one resident occupies the Stones while another approaches but chooses a respectful edge position; an older weathered arrangement and a newer derivative are visible. The scene communicates that people have learned how to behave here without UI text.

## Concept art — Wild card: The storm elevator

This week deliberately leaves the recurring golden-hour Tideglass terrace composition. This is a long-horizon possibility-space target: a high, rain-lashed cliff refuge reached by the cross-world elevator. It is not a proposal to build this location next week.

**Direction / reproducible prompt:** Wide cinematic 16:9, eye-level from a wet exterior landing cut into a sheer coastal cliff during a violent clearing storm near sunset. The left two-thirds open onto enormous geography: black-blue sea hundreds of metres below, fractured islands and sea arches, waterfalls blown sideways from forested shelves, low cloud and mist racing through ravines, a narrow break in the storm revealing cold gold light on the horizon. Foreground rain strikes dark local stone and runs through engineered drainage channels; restrained path lights reflect in puddles. At center-right, an elevator shaft is integrated vertically into the cliff with precise glass/metal doors and exposed rock kept visible. The elevator has just opened from another Captive Sky world. One rain-soaked resident and a dog stand at the threshold looking outward; they carry practical contemporary gear appropriate to the weather, not costumes. Behind the doors is a warm, compact social refuge/bar carved partly into the rock: timber where tactile, metal/glass where structurally useful, stone left natural, plants only where the microclimate supports them. A few residents inside talk quietly; one wall holds small objects/artifacts brought from other worlds, making cross-world cultural exchange visible without screens or exposition. No neon cyberpunk, medieval fantasy, luxury-resort excess or generic spaceship language. Technology feels maintainable and purposeful. Strong warm/cool contrast: amber interior/elevator light against slate storm, cyan-gray water and wet rock. Volumetric rain/mist, spray, moving foliage, waterfall turbulence and reflective surfaces provide spectacle. Mood: sublime, slightly dangerous, humane, exploratory. Signature detail: through the open elevator, a sliver of impossible bright white from the previous destination remains visible behind the warm cabin, quietly implying that the doors connect realities rather than floors.

**Generated concept image:** generated during this weekly run and delivered in ChatGPT. The connected GitHub content writer accepts UTF-8 text rather than generated binary image bytes, so no repository image path is claimed.


## Concept-art exploration rule — 2026-10-18

Weekly concept art should explore Captive Sky's possibility space rather than converge on a recurring house style. Avoid repeatedly defaulting to golden-hour Tideglass/coastal overlooks, terraces, craft tables, and idyllic vegetation compositions even when those are attractive.

Vary location, scale, weather, season, time of day, camera language, degree of habitation, emotional register, technology, and the part of the simulation being visualized. Beauty need not always mean idyllic. Concepts may include storms, interiors, unusual viewpoints, wildlife-scale scenes, aerial/historical views, night gatherings, harsh or empty landscapes, future settlements, parallel worlds, the elevator, the endless white plane, the ocean stairway, or different levels of simulation.

Do not reuse the previous four weekly concepts' primary location + composition + time-of-day combination. At least once every 3–4 weekly concepts, make the image a long-horizon **wild card**: adventurous concept art that explores what Captive Sky might eventually contain even when it is not the most immediately buildable recommendation that week. Weekly build recommendations should remain grounded in the current repository; the concept image is allowed to reach much farther.

## 2026-10-13 — Give the dragonfly's flower pause time to read

The existing flower-interest cue was only 2.6 seconds end-to-end, leaving about
1.25 seconds at its strongest approach/hover alpha. It now lasts 4.8 seconds:
the dragonfly eases in, holds its flowerward attention for roughly 3.1 seconds,
then fades back to its ordinary patrol. The 9 m search radius and 16-second
per-insect cooldown are unchanged; rain, ripple, and nearby-observer
interruptions still take priority, and flower instances remain read-only.
UE 5.8.3 built successfully and `CaptiveSky2.Agent.NightEcology` passed under
NullRHI with agent thinking and world-state persistence disabled
(`Saved/Logs/Codex_DragonflyBloomPause_20261013_Retry.log`). A bounded 90-second
daylight Game pass then loaded Tideglass, made zero model requests, and ended
normally. Fifteen fixed-view frames at five-second intervals show dragonflies
crossing the open view, but none clearly shows the flowerward hover
(`Saved/Logs/Codex_DragonflyBloomPause_Tideglass_20261013.log`; local captures
in `Saved/Playtests/Codex_DragonflyBloomPause_20261013/Screenshots_Tideglass/`).
That is not proof the behavior failed: the 4.8-second cue can begin and end
between five-second samples. The timing and interruption contract is verified,
but player legibility remains unproven. Next, use a close, bloom-level view and
one-second sampling (or temporary event telemetry) under the same zero-request
cap; only then decide whether to tune the cue or its opportunities. Two attempts
to tighten the sampling to one second instead crashed during Unreal startup,
before the Island became ready; one retry omitted the explicit DDC overrides,
so those switches alone do not explain it. The latest crash context reports a
null-pointer access violation at process startup, but has no symbolized stack
and the requested game log was never created
(`Saved/Crashes/_0000/Codex_DragonflyBloomPause_CadenceRetry_20261013.log`,
`Saved/Crashes/_0000/CrashContext.runtime-xml`). Stop repeating the same launch;
diagnose that startup crash before resuming the visual test. After retiring the
disabled PlantFactory mount, one 30-second, zero-request retry with the former
five-second cadence and warmed project-local DDC failed the same way. Its crash
context again reports a null-address access violation at `SecondsSinceStart=0`
and the same `PCallStackHash` (`4DCE2FEABCC3C947BBCB4179F07C8373B60F798D`);
the requested project log and world-ready marker were never produced. The fault
predates PlantFactory's removal and persists with the mount absent, so that
deprecated plugin is not a sufficient explanation. Preserve this as a separate
startup diagnosis and do not repeat the launch until it can be symbolized or
its environment meaningfully changes.

An engine-only `UnrealEditor-Cmd.exe -version` exited successfully without a
project. In contrast, opening this project with `-NullRHI` and attempting the
zero-request `CaptiveSky2.Agent.NightEcology` automation test crashed before
the project log or test began. Its crash-side log contains the command line;
the context again reports a null-address access violation at startup, with a
different Core-only stack hash (`F405610C114D120D4B6F5ABA901EC469AC9FAA26`)
than the real-RHI Game launch. This narrows the failure to the project-opening
path rather than D3D or the removed PlantFactory mount, but does not identify
which project startup dependency is responsible. Evidence:
`Saved/Crashes/_0000/Codex_BootstrapAfterRetirement_20261013.log` and
`Saved/Crashes/_0000/CrashContext.runtime-xml`.

## 2026-10-13 — Installed Beech is not yet a canopy solution

UE 5.8.3 can render the installed European Beech skeletal output through
`UInstancedSkinnedMeshComponent`. With the project's Nanite foliage feature
off, Beech A/B show bare branches; startup-only overrides for Nanite foliage,
voxels, and assemblies reveal the leaves, but they render as coarse, very dark
clusters in the isolated preview. The ordinary skeletal component looks
similar, so this is not yet an instancing win or an Island-ready tree. No
transform provider is assigned, and wind or batch performance remains
untested. Do not scatter the current outputs to fill the woodland midground.
Inspect the PVE graph/preset and foliage materials, then judge a lit candidate
in the fixed Tideglass-to-Woodland Game view and benchmark a small batch before
Island placement. Full evidence:
[instanced-skinned Megaplant probe](findings/2026-10-13-instanced-skinned-megaplant.md).

## 2026-10-12 — Woodland structure: keep the mid-distance art-directed

The second collisionless hazel-coppice mesh passed structural Blender/FBX
checks at 12,310 triangles but still read as disconnected angular leaf sprays
in its re-imported preview, so it is not an Island candidate. Together with
the earlier Game-rejected skeletal hazel thicket and the fern's unresolved
shadow review, this is evidence against generating more isolated procedural
plant meshes without a proven foliage material/silhouette. Next try a sparse,
art-directed grouping of assets already proven in Game, or the isolated PVE
Static Mesh export once the UE editor is stable; judge it in the fixed
Tideglass-to-Woodland Game view before any map placement. See the
[coppice candidate review](findings/2026-10-12-woodland-hazel-coppice.md).

## 2026-10-12 — A small everyday ecology cue

Daytime Tideglass dragonflies now occasionally pause above the nearest existing meadow bloom, then fade back to their pool-side patrol. Flower lookup is read-only; no bloom is landed on, modified, or persisted. Visits are infrequent, suppressed in heavier rain and during raven/ripple responses, and use staggered checks plus a cooldown so the three dragonflies do not become a constant synchronized spectacle. The UE 5.8.3 editor target built and `CaptiveSky2.Agent.NightEcology` passed under NullRHI with thinking disabled; the regression checks nearest-bloom selection, hover geometry, movement toward the bloom, natural return, cooldown, storm suppression, visitor interruption and unchanged HISM instance count (`Saved/Logs/Codex_DragonflyFlowerVisit_NightEcology_Verified_20261012.log`). This is source-and-automation evidence, not yet an in-game visual review; judge how often the visits read at normal play distance during a bounded daylight run.

**Bounded daylight review (2026-10-12):** the saved Island loaded in Game mode and produced five real-RHI frames from 11:00–11:57 with agent thinking/Python disabled, an isolated data root, a 120-second runtime cap and zero permitted model requests. It exited normally after 120.2 seconds with no requests. The wildlife is visibly active (three dragonflies plus a wandering stag), but this Tideglass-to-Stones viewpoint does **not** show a dragonfly visiting a bloom, so the new cue's natural visibility remains unverified. The frames do give a strong composition diagnosis: foreground broadleaf meshes dominate, a wide brown midground remains exposed, and the distant tree line repeats a thin silhouette. [Final frame](../Playtests/Codex_DragonflyFlowerGameplay_20261012/Screenshots/005_Tideglass.png); [runtime log](../Saved/Logs/Codex_DragonflyFlowerGameplay_20261012.log). The next high-value visual slice is selective mid-distance broadleaf structure at the woodland transition, not a global foliage-density increase. The four installed Megaplant tree outputs are SkeletalMeshes rather than drop-in HISM meshes; UE 5.8's `UInstancedSkinnedMeshComponent` supports per-instance transforms and animation indices via transform-provider data, making it a promising but unmeasured route. Validate one Beech/Maple instance's material compatibility, ref-pose/wind appearance and frame cost before scattering any. The no-collision, 5,778-triangle procedural hazel-thicket candidate passed structural UE import, but its isolated Island-copy Game trial showed a nearly black, skeletal crown at close and mid-distance; it is rejected for placement. The 90-second real-RHI run ended with zero model requests and left the original map unchanged ([close view](../Saved/Playtests/Codex_WoodlandHazelThicketGame_20261012/Screenshots/001_Close.png), [mid-distance](../Saved/Playtests/Codex_WoodlandHazelThicketGame_20261012/Screenshots/002_Mid_Distance.png), [finding](findings/2026-10-12-woodland-hazel-thicket.md)). The broader goal remains: add convincing mid-distance habitat structure to break up brown openings, using species and material forms already proven in Game rather than simply increasing foliage counts.

**Woodland fern Game review (2026-10-12):** a single imported fern was rendered in a disposable Island copy under real D3D12. Its green material and recognizable fan silhouette survive in Game; the initial dense placement was obscured, and moving it into a nearby opening revealed an overly sharp, black cast shadow. The 60-second run ended with zero model requests. The shadow-off setting was applied to the preview actor, but the follow-up did not reach world-ready within 300 seconds, so that fix remains unverified. Keep the fern unplaced until shadow behavior and a sparse HISM patch are validated; the larger issue is still the bare midground and the need for a convincing composition, not a blanket rise in plant count ([close view](../Playtests/Codex_WoodlandFernGameClearPatch_20261012/Screenshots/001_Clear_Patch__Close.png), [woodland-edge view](../Playtests/Codex_WoodlandFernGameClearPatch_20261012/Screenshots/002_Clear_Patch__Woodland_Edge.png), [finding](findings/2026-10-12-woodland-fern-candidate.md)).

## 2026-10-11

This week's repository state is unusually concrete: RatHollow has moved from an idea to a bounded asset/site experiment; a rat-scale PCG understory variant exists; the imported Raven and Rat pipelines are verified; Aster and the Innkeeper have MetaHuman source assets but are not yet assembled; the Island now has a runtime switch that can suppress agent thinking for zero-request PIE validation; and Tideglass Game captures show the visual bottleneck has shifted away from raw foliage count toward composition, materials, landmarks and middle-distance structure.

### 1. Make RatHollow the first **canonical microhabitat**, not merely a rat prop

**What the player sees/experiences:** Fenrus's home should read as a tiny ecological place: a broken, damp fallen-log cavity half-hidden by rat-scale understory, leaf litter, moss, disturbed soil and one or two habitual approach runs. At human height it is easy to miss. At rat height it becomes a coherent little landscape. Fenrus can leave, return, cache small objects/food, and gradually make the hollow visibly inhabited.

**Why it matters:** this is a compact proof of the north-star architecture. A home is canonical world truth (occupant, entrance, shelter quality, caches, disturbance/history), while Unreal materializes that truth with a log mesh, PCG understory, decals/material variation and navigation. It also gives wildlife agency persistent spatial consequences without pretending every animal needs an LLM civilization.

**Why it fits now:** the repo already has the disposable RatHollow trial map/site work, a clearance-tested hollow mesh, `PCG_RatHollowUnderstory_RatScale_Prototype` with 96 surveyed points in six clumps, Rat locomotion on `SK_Rat_01`, and a safe `CaptiveSky.Agent.DisableThinking` runtime gate. The current review explicitly says the pale regular cylinder on brown ground is not visually acceptable yet and needs runtime understory context.

**Smallest practical implementation:** add a renderer-independent `WildlifeHomeRecord` (stable place ID, species/occupant, entrance anchor/orientation, shelter state, cache list, last-used/disturbance timestamps) and one RatHollow materializer. Do not authorize the main-Island placement until the existing bounded PIE/Game concealment + nav review passes. The first art pass should make the hollow irregular/broken and mossy rather than adding more simulation.

**First visual milestone:** paired human-height and rat-height real-RHI frames of the same approved hollow: from human height it disappears into woodland-edge structure; from rat height the entrance, run, damp wood, litter and shelter geometry read immediately. A high-quality fallen-log/bark/moss asset set would have disproportionate impact.

### 2. Replace the remaining blockout read with a **Tideglass material-and-landmark grammar**

**What the player sees/experiences:** the existing Tideglass composition stops looking like a prototype even before any settlement is built. The pool, approach, Listening Stones/standing stones, inn edge, exposed ground and woodland transition share a believable material language: geological rock variation, weathering, lichen/moss, compacted foot traffic, wetness near water, proper wood/stone surfaces, and deliberate mid-distance masses. The eye reads a place rather than isolated systems.

**Why it matters:** this is the highest-return visible work now. Recent standalone Game captures are already around the 30-FPS floor or better in the tested Tideglass compositions, while the repo repeatedly records the same visual failure: tangled foreground, broad brown mid-distance, thin tree silhouettes, blockout-looking stones/inn edges, and some imported foliage/material fallbacks. More global foliage density is no longer the answer.

**Why it fits now:** the Island already has Tideglass water/life, wet-edge vegetation, `PN_interactiveSpruceForest`, transient lichen on Listening Stones, StarterContent instanced-material repairs, a repeatable 11:00/17:00 capture path and CSV performance harness. This is the natural next step after last week's ecological-composition recommendation: keep the semantic habitat bands, but now make the surfaces and landmark silhouettes carry their share of the image.

**Smallest practical implementation:** choose the existing fixed Tideglass-overlook Game camera and make one bounded “beauty slice”: (1) replace/upgrade the three most conspicuous blockout stone/landmark surfaces; (2) add a deterministic compacted-path/ground-breakup layer through the approach; (3) fix the remaining relevant instanced-material fallbacks used in that view; (4) add two or three authored middle-distance shrub/rock/tree masses rather than increasing global density. Re-profile the identical camera.

**First visual milestone:** the 11:00 fixed Game shot should be publishable without explaining away white/default surfaces, brown empty ground or proxy stones, while retaining a p95 above the project's 30-FPS floor. A small pack of excellent local rock faces, ground/soil blends, bark and mid-distance vegetation clumps would buy more than another million instances.

### 3. Give Aster a **persistent craft lineage**: baking as the first non-monumental culture

**What the player sees/experiences:** Aster makes a particular bread because she has learned and refined it, not because a “bakery” prop exists. Batches differ slightly; successful forms recur. The Innkeeper can taste or request one, another resident can learn it, and later the player can encounter a recognizably related loaf, preparation note, serving custom or ingredient choice elsewhere. Culture begins to propagate through ordinary excellence rather than only through stone art.

**Why it matters:** last week's cultural recommendation focused on visual motifs in stone arrangements. This is deliberately different: transmit **practice**. A culture should contain recipes, techniques, standards and remembered exemplars as well as objects. It also gives relationships and NPC-to-NPC interaction concrete consequences: teaching changes what another person can make.

**Why it fits now:** Aster and the Innkeeper are already persistent residents; the Inn/guest-book and resident memory/world-state machinery exist; Aster's MetaHuman source asset has now been prepared even though final assembly is pending. The canonical layer can hold the craft evidence without waiting for hand animation or a finished kitchen.

**Implementation status (2026-10-12):** the current Unreal world-state subsystem now has a bounded, persistent craft-tradition ledger: attempts record practitioner, source, day, up to four normalized parameters, and an outcome; lessons record attributed teacher/learner links. A resident may optionally practice a known tradition at the lit, nearby inn hearth, and may optionally teach one they know during an in-range resident conversation. The recipient gains knowledge only after that speech is delivered. The system does not seed a recipe, spawn ingredients or a loaf, or make an extra model request. This is renderer-independent world data inside Unreal, not yet the engine-agnostic canonical service proposed above. See [craft-lineage validation](findings/2026-10-12-craft-lineage-validation.md).

**Remaining implementation:** let Aster choose the first practice through her normal scheduled decision, import and visually review the separate bread-prop revision, and later connect practice outcomes to a visible batch only when ingredients, evaluation, and object persistence are defined. Do not write an Aster recipe into memory or present an unrated experiment as a successful loaf. Teaching remains optional and uses existing scheduled decisions; no background model calls are added.

**First visual milestone:** a small inn table at warm evening light showing three related but non-identical loaves/batches, a practical preparation surface, and Aster/Innkeeper in a teaching or tasting moment; later a derivative loaf appearing elsewhere should be legible evidence that knowledge travelled. One excellent bread/crumb/flour/board prop set plus a restrained hand/serve animation would carry this much further than a large kitchen asset pack.

## Concept art — Tideglass becomes materially believable before it becomes a city

**Direction / reproducible prompt:** Wide cinematic 16:9 view from a shaded working terrace above Tideglass at late-afternoon golden hour. Keep the settlement modest: the existing inn and only a handful of useful structures, terraces and paths, not a finished metropolis. Foreground: Aster works at a practical table with bread, flour, a board and simple tools while another resident observes/tastes; nearby are sketchbook or crafted objects showing ordinary creative life. Middle ground: a compacted path descends through flowering meadow and woodland-edge masses toward clear Tideglass water; local stone retaining edges and steps use the same geology as nearby outcrops, with moss/lichen and damp darkening where appropriate. Include a subtle rat-scale hollow under roots/log at the woodland edge—nearly invisible at human scale—and a raven overhead. Listening Stones should look geological and weathered, not like pale proxies. Architecture is technology-agnostic and fit for purpose: precise contemporary glazing or metal connections may coexist with stone, timber and repaired older fabric where each makes functional sense. No medieval costume, fantasy ornament, cyberpunk, or imposed futurism. Show evidence of accumulated use: worn path centers, planted pockets, repaired surfaces, small personal objects, garden work, and one resident-made artwork. Water reflections, atmospheric mountain/coastal depth, layered vegetation with deliberate negative space, warm interior light beginning at the inn, long soft shadows, gentle wind. Materials are the star: wet stone, mineral soil, bark, lichen, glass, metal, timber, cloth, bread and foliage all distinct. Mood humane, calm, intelligent and alive. The scene should feel beautiful because ecology, craft and repeated human choices have cohered over time—not because a genre aesthetic was imposed.

**Generated concept image:** generated in the weekly run and delivered in ChatGPT. Binary image persistence is not available through the connected GitHub text-file writer, so no repository image path is claimed.

## 2026-10-04

### 1. The first canonical resident project: a crossing that becomes a path

Use a small resident-built crossing as the first proof that canonical world projects can evolve independently of Unreal and later materialize correctly.

A resident identifies an inconvenient crossing, forms an intention to improve it, selects a validated site, gathers materials, and gradually constructs something. The observer can leave for several Island days and return to find a material cache, cleared vegetation, supports, a partial deck, and eventually a usable crossing. Once complete, NPC routing changes and repeated traffic begins producing a worn approach.

Implement a renderer-independent project record with a stable project/site ID, proposer, purpose, progress, resources, and bounded world-modification operations. Unreal materializes those facts rather than owning them. Start narrowly: one CrossingProject, one approved location, and four or five deterministic construction states. An LLM may originate intent, but deterministic systems validate the site and operations.

**Current architecture fit (source audit, 2026-10-05):** `UIslandWorldStateSubsystem` already owns per-map lasting records outside `Saved/`, parses and writes a versioned JSON document, protects unreadable state from overwrite, and atomically replaces the file after a successful save. Nests, curios, stone-arrangement sites, and guest-book entries are serialized there; nest and arrangement actors are materialized from those records. This is the right canonical owner for a crossing project, with an explicit round-trip/migration test before any stage can persist. Today, the generic resident `build` dispatcher accepts arrangement sites and the guest book; raven foraging and nest weaving are specialized in `RavenAgentAIController`. No shared staged-project record or progress operation exists yet.

**Current save evidence (2026-10-05):** `WorldState/Island.json` contains the shared cairn at four stones, last changed on Island day 3, with Aster recorded as a contributor; the saved clock is on day 4. This confirms the existing bounded resident-made change is in persistent world state. It does not demonstrate multi-stage construction or autonomous project progress. A tracked-source/config search found no `CrossingSite` marker; the binary Island map still needs an in-editor terrain, water, and navmesh inspection before selecting a fixed approved site or exposing a resident build target.

**Candidate-site check (2026-10-05):** the current editor actor inventory reports a `WaterZone` and `WaterBodyOcean`, but no stream/river body or authored crossing. Tideglass itself is a static-mesh footprint with cardinal shore stones, not a separate water body. The existing [overhead capture](../Saved/Playtests/Codex_TideglassOverhead_Elevated_20261001/Screenshots/001_Overhead.png) shows a compact pool with apparently open ground around it, while the [water notes](ecology/tideglass-water.md) establish that its generated surface is visual-only and non-colliding; the original footprint retains collision. This is not enough to declare the pool a bad site, but it is also not evidence that it is an inconvenient crossing.

The new read-only `CaptiveSky2.Agent.CrossingSiteAudit` ran against the loaded saved Island in UE 5.8.3. Opposite banks on both pool axes projected to navmesh; each baseline route was exactly the 8.2 m straight chord (1.00×). A visibility trace across X hit the pool footprint, but navigation still reported a direct route; the Y trace hit a different static mesh. Thus Tideglass does not currently create a navigation detour for these bank pairs and cannot support the proposed route-shortening payoff. Reject this as the first crossing site; keep the audit for rechecking if the pool/navmesh changes. Log: [`Codex_CrossingSiteAudit_20261005.log`](../Saved/CompileScratch/Codex_UnderstoryVerify_20261002/Project/Saved/Logs/Codex_CrossingSiteAudit_20261005.log).

For a different site, capture the same two grounded endpoints before and after construction: first, record a complete baseline nav route and its length; then prove the proposed span crosses a real obstruction and materially shortens that route; finally, verify a completed span yields a complete route and physical traversal, with the project reset restoring the original route. Site selection remains open; inspect a different map location rather than manufacturing a crossing over an already convenient path.

The editor-only `CaptiveSky2.Agent.CrossingSiteAudit` keeps the rejected Tideglass measurement and screens opposite-bank corridors around the other authored landmarks at four compass orientations and five bounded distances. A candidate must project to walkable navmesh on both sides, have a complete current route at least 1.2× its straight chord and 5 m longer, and have a blocked visibility trace against a static mesh that affects navigation and blocks pedestrians. Landmark/building/wildlife blockers and traces within 5 m of the landmark are excluded. This is a shortlist heuristic, not an approved site: inspect obstacle and terrain in the saved map, verify water/footprint clearance, and later prove a completed span shortens the route and supports physical traversal.

**Current saved-Island audit (2026-10-05):** the UE 5.8.3 editor automation ran against the saved Island with nav data ready. Tideglass again measures an 8.2 m straight chord and 8.2 m nav route on both tested axes; its X visibility trace hits the pool footprint, but neither axis has a route detour. The added landmark-centered screen found no corridor meeting all four conservative conditions (complete nav route, at least 1.2× detour, at least 5 m bypass, blocked direct trace). This is not evidence that no suitable crossing exists elsewhere. It means there is no validated candidate yet: inspect other terrain corridors in the map before naming a fixed site, and do not add a resident build target or construction authorization until water, terrain, routing and traversability are checked. Log: [`Codex_CrossingSiteAudit_Current_20261005.log`](../Saved/Logs/Codex_CrossingSiteAudit_Current_20261005.log).

**Expanded saved-Island audit (2026-10-06):** the UE 5.8.3 editor target built and the read-only automation passed with nav data ready. An initial expanded sweep surfaced four apparent detours, but all were false positives: three crossed the Inn's own wall or plinth, and the fourth hit `ListeningStone_C`. The audit now rejects tagged landmark/Inn/wildlife blockers, any blocker that is not both navigation-relevant and pedestrian-blocking, and traces within 5 m of a landmark center. The saved nav bounds are approximately 108.7 × 108.7 m; a second pass sampled a 15 m grid across the walkable bounds, four bearings, and five spans from 15 to 60 m. No corridor passed the combined screen. Log: [`Codex_CrossingSiteAudit_FullGrid_20261006_02.log`](../Saved/Logs/Codex_CrossingSiteAudit_FullGrid_20261006_02.log). This is stronger negative evidence, not an exhaustive geometric or visual survey; no crossing should be authorized until a promising corridor is visually inspected and a real traversal benefit is measured.

**Current saved-Island recheck (2026-10-08):** a headless UE 5.8.3 editor startup loaded `/Game/Maps/Island` with nav data ready, and the read-only `CaptiveSky2.Agent.CrossingSiteAudit` passed. Tideglass still has complete 8.2 m straight routes on both sampled axes (1.00× chord); the X-axis visibility trace hits the pool footprint but does not create a nav detour. The bounded landmark and 15 m grid probes again found no corridor that combines a complete route, at least 1.2× detour, at least 5 m bypass, and a pedestrian-blocking navigation obstacle outside protected landmark space. Log: [`Codex_CrossingSiteAudit_20261008.log`](../Saved/Logs/Codex_CrossingSiteAudit_20261008.log). The saved-map/nav evidence is current, but it is not a visual survey of every terrain fold; keep the bridge idea open and do not name a site or authorize construction until an actual route-shortening, traversable location is found.

**Denser saved-Island recheck (2026-10-09):** UE 5.8.3 built the updated audit in an isolated scratch project and the headless `CaptiveSky2.Agent.CrossingSiteAudit` passed with nav data ready, zero model requests, and `NullRHI`. The global grid spacing is now 7.5 m (four times as many grid centers as the 15 m pass), with the same four bearings, five radii, and conservative detour/obstruction checks. Tideglass remains two straight 8.2 m routes. The denser pass produced one lead: center X=-99,204 Y=101,598, NW-SE banks 30.0 m apart, current route 52.3 m (1.74×; 22.3 m bypass). The audit identifies the direct-trace blocker as an untagged `StaticMeshActor` using `/Game/PN_interactiveSpruceForest/Meshes/half/high/spruce_half_01`; it is spruce geometry, not evidence of a stream, ravine, unsafe bank, or traversable span. Treat the lead as a vegetation-obstacle false positive and reject it as a crossing site. No site is approved; a different location still needs visual inspection and a measured route-shortening/traversal benefit before any project marker or resident build action. Log: [`Codex_CrossingSiteAudit_Dense_20261009.log`](../Saved/Logs/Codex_CrossingSiteAudit_Dense_20261009.log).

**Vegetation-filtered crossing recheck (2026-10-09):** the read-only audit now rejects an otherwise qualifying corridor when its direct-trace actor/mesh name looks botanical, and reports the matched asset paths. The isolated UE 5.8.3 build succeeded and `CaptiveSky2.Agent.CrossingSiteAudit` passed with `NullRHI`, thinking disabled, zero model requests, and a 60-second realtime cap. It filtered exactly one probe, `/Game/PN_interactiveSpruceForest/Meshes/half/high/spruce_half_01`, then found no other corridor in its bounded grid/radius sweep. This strengthens the rejection of that spruce false positive; the name/path classifier may miss unfamiliar vegetation naming or reject a non-vegetation asset with a botanical name, so this is not an exhaustive map survey or proof that no suitable crossing exists. No map, world state, or authored Content was changed. Log: [`Codex_CrossingSiteAudit_NoVegetation_20261009.log`](../Saved/CompileScratch/Codex_NestFoundation_20261009/Saved/Logs/Codex_CrossingSiteAudit_NoVegetation_20261009.log).

The crossing therefore needs a deterministic project operation and a validated fixed site, not a one-off visual actor or an LLM-authored transform. Progress should be bounded and derived from existing decisions/state (no added model calls or unbounded background simulation). The materializer should expose its stages—cleared verge and cache, then supports and partial deck, then a traversable finished crossing—and only the completed stage should change resident routing. Keep the JSON reset/reversal path and prove old world-state fields survive the new project field. The authored look must remain a consequence of the canonical record, not the source of truth.

**First visual milestone:** three identical camera shots at 0%, 40%, and 100%. Initially there is vegetation and an awkward crossing. At 40% there is a cleared verge, material pile, supports and partial deck. At 100% there is a modest finished crossing, changed NPC route and visibly trodden approaches.

This is also a useful temporal-resolution experiment, although the world currently may not be run frequently enough for long offline project progression to be the highest immediate priority.

### 2. Replace brute-force foliage density with ecological compositions

This week's primary visual recommendation.

Recent foliage work demonstrates that instance count alone does not create a convincing landscape. Very dense foreground cover can coexist with weak middle-distance composition and thin distant silhouettes, while imposing a substantial rendering cost.

Move from “cover the landscape” toward semantic ecological zones that compose readable habitats. Initial examples:

- TideglassWetEdge — reeds and moisture-loving plants;
- InnMaintainedVerge — shorter cover and compacted circulation;
- WindArchExposed — windswept grasses and lower forms;
- ListeningStonesMeadow — flowering meadow pockets;
- WoodlandEdge — shrubs and understory transitioning into spruce mass.

Build these using the project's existing foliage collection, interactive spruce forest, landmark rings, exclusion logic, wind response, landscape/water awareness and visual capture/performance harness.

This also creates the right abstraction for future resident world modification. A new path should modify the canonical ecological/spatial state of a corridor; the ecological materializer should respond, rather than construction code directly deleting thousands of anonymous foliage instances.

**Smallest practical implementation:** choose one Tideglass-to-Wind-Arch camera and explicitly art-direct ecological bands for that composition. Tune density, species grouping, negative space, silhouette and LOD/performance around the view before generalizing the rules.

**First visual milestone:** an 11:00 Tideglass view that clearly reads wet edge → open circulation → meadow masses → woodland edge → mountain, while meeting the project's broad-view performance target.

A small number of excellent grass/flower clumps, rock assets and convincing distant-tree silhouettes may have disproportionate visual impact.

**Highlight-capture audit (2026-10-06):** the bounded late-afternoon captures make the composition problem tangible. The [shore approach](../Saved/Playtests/Codex_HighlightFast_20261006_2220/Screenshots/001_Shore_Approach.png) reads as a broad brown plane with widely separated tree silhouettes and little mid-distance structure. The [Tideglass view](../Saved/Playtests/Codex_HighlightFast_20261006_2220/Screenshots/005_Tideglass.png) has a much denser local plant ring, but foliage obscures much of the pool edge and nearby small-scale activity. The [Wind Arch overlook](../Saved/Playtests/Codex_HighlightFast_20261006_2220/Screenshots/008_Wind_Arch_Overlook.png), taken at 17:34, is strongly backlit with near-black foreground forms; treat this as a lighting/composition issue, not evidence that the plants themselves are dark. For the next vegetation pass, judge one repeatable 11:00 Tideglass-to-Wind-Arch view: preserve a legible circulation opening, shape a distinct wet-edge band rather than a uniform dense ring, add readable meadow/woodland mass in the middle distance, and compare brightness and frame time against a recorded baseline. These frames are visual evidence only; no PIE performance or interactive walkability was measured here.

**Fixed-view Game baseline (2026-10-07):** a standalone 1600×900 Game spectator session held its first TideglassPool view stationary and captured 600 frames after a 15-second warm-up; the session ended at its 90.2-second play cap with zero model requests. FrameTime was p50 16.09 ms, p95 37.45 ms (~26.7 FPS), mean 21.59 ms (~46.3 FPS), and max 438.65 ms. The stationary broad view therefore still misses the 30-FPS p95 target, with a long hitch tail whose cause is not identified by this summary. The runtime log reports only 10 nonblocking cattails in the Tideglass wet-edge scatter, placed outside the 306 cm pool-edge clearance; this is not yet the clearly shaped, readable wet-edge band in the target composition. It also warns that 13 `/Game/Plants/Materials/OriginalFlower/MI_Rhodo_Ever_*` material instances lack `InstancedStaticMeshes` usage and fall back to Default Material in Game. Audit and repair those imported material assets before judging their appearance or expanding their use; this pass did not modify binary Content. An earlier 600-frame sample from the default 24-second shot cycle had p95 46.45 ms and crossed a shot-cycle boundary; all five entries in its viewpoint file are identical, so no camera relocation occurred. Keep that sample separate rather than attributing its worse tail to camera motion. This is standalone Game evidence, not PIE/player traversal. The profile is [`Profile(20261007_141629).csv`](../Saved/Profiling/CSV/Profile%2820261007_141629%29.csv) and its session log is [`Codex_VegetationFixedView_20261007.log`](../Saved/Logs/Codex_VegetationFixedView_20261007.log). The repeatable [11:00 editor-world frame](../Saved/Viewpoints/2026-10-07_135710_h11.0/02_Tideglass.png) shows lush foreground cover but still a broad sparse brown midground and blockout landmark proxies; it is composition evidence, not the Game frame itself. Next: art-direct a Tideglass-to-Wind-Arch habitat sequence—readable wet-edge, circulation opening, meadow mass, and woodland silhouette—then remeasure the same fixed Game view and a separate PIE traversal before attributing costs or calling the 30-FPS target met.

**Tideglass wet-edge preview (2026-10-07):** the bounded `CaptiveSky2.Visual.Viewpoints` editor-world capture passed with `-Hour 11 -Only Tideglass -GroundCover -NoWorldState`. It made no play session or resident/model turn and did not load/save world state. The transient preview placed 1,780,640 nonblocking ground-cover instances within the 1,920,000 candidate budget; its wet edge contained 7 Typha and 3 Phalaris, with 559.6 cm minimum pool-edge clearance and 440.8 cm minimum shared spacing. SceneCapture throughput was 39.82 FPS wall-clock and 39.54 FPS p95 at Tideglass, and 58.93 / 54.00 FPS in the close ground-detail view. Both clear the harness's 30-FPS p95 screening threshold, but these are offscreen editor-world captures—not Game, PIE, or target-hardware guarantees—and should not be treated as evidence that normal player traversal is fixed. The [Tideglass overview](../Saved/Viewpoints/2026-10-07_145831_h11.0/02_Tideglass.png) still shows an overgrown foreground, a sparse brown midground, and white/black-and-white blockout-looking water/landmark surfaces; the [ground-detail crop](../Saved/Viewpoints/2026-10-07_145831_h11.0/02a_TideglassGroundDetail.png) is almost entirely foliage, so the wet edge is not yet compositionally legible. Log: [`Codex_TideglassGroundCover_20261007.log`](../Saved/Logs/Codex_TideglassGroundCover_20261007.log). Next: use the same camera to art-direct a narrower, visibly separated wet-edge band and open circulation lane, then verify material presentation in standalone Game and remeasure PIE separately.

**Matched foliage-layer isolation (2026-10-07):** the existing diagnostic rendered `meadow` and `woodland` separately at the same 11:00 Tideglass camera, with no world-state writes. Both `CaptiveSky2.Visual.Viewpoints` runs passed. The [meadow-only frame](../Saved/Viewpoints/2026-10-07_160514_h11.0/02_Tideglass.png) keeps 19 HISM components visible and reaches 33.41 FPS p95; it is lush in the near ground but leaves the middle distance largely brown. The [woodland-only frame](../Saved/Viewpoints/2026-10-07_160651_h11.0/02_Tideglass.png) keeps three components, reaches 47.53 FPS p95, and restores a readable tree line but does not fill the bare midground. These are editor-world SceneCapture rates, not Game/PIE performance. Both frames also use the editor fallback white pool and proxy landmarks, so judge only the vegetation layers. The evidence points to a spatial-composition problem, not a need to raise global density: the next pass should thin foreground cover, introduce a few legible mid-distance meadow/understory masses, and preserve a clear approach to the pool.

**Repeat meadow-layer diagnostic (2026-10-07):** the updated `CaptiveSky2.Visual.Viewpoints` path passed a no-world-state Tideglass capture with `-GroundCoverSoloLayer=meadow`. It kept 19 HISM components visible; p95 capture throughput was 35.73 FPS at the overview and 39.01 FPS at ground detail. The transient wet edge counted 7 Typha plus 3 Phalaris, with 559.6 cm minimum pool-edge clearance and 440.8 cm shared spacing. This is one offscreen editor-world sample, not a matched performance improvement over the earlier layer capture and not Game/PIE evidence. The [new frame](../Saved/Viewpoints/2026-10-07_180635_h11.0/02_Tideglass.png) still shows dense foreground cover against a broad sparse midground; white water and proxy landmarks are editor-world placeholders, not a judgment of the current Game material path. Log: [`Codex_TideglassMeadowLayer_20261007.log`](../Saved/Logs/Codex_TideglassMeadowLayer_20261007.log). Next, evaluate the full habitat composition in a matched standalone Game view and a separate PIE traversal before concluding either art or the 30-FPS target is solved.

**Flower-pocket population recheck (2026-10-10):** the layer-isolation capture work added an explicit cap: 251–512 Fab meadow flowers, and 1,501–2,100 combined meadow flowers and woodland rhododendrons. The previous 512 candidate sites produced 1,003 meadow flowers plus 1,487 rhododendrons (2,490 total), failing that contract. Reducing the deterministic candidate pool to 256 retained the 160-site Listening Stones reservation; the saved-Island editor preview placed 295 meadow flowers (21 in the Listening Stones meadow) and 1,487 rhododendrons, 1,782 total. `CaptiveSky2.Visual.Viewpoints` passed at 11:00 with the meadow-understory layer isolated, the three optional dragonflies staged, and `-NoWorldState`. SceneCapture p95 was 42.07 FPS at the overview, 42.88 at ground detail, and 51.68 in the dragonfly close-up; all exceed the diagnostic 30-FPS floor, but this editor-only layer sample is not Game/PIE performance. The wide image still shows dense foreground against a sparse brown middle distance and editor proxy water/landmarks, so it informs ecological density/composition, not final art. Evidence: [capture log](../Saved/Logs/Codex_Tideglass_MeadowUnderstory_20261010_Final.log), [overview](../Saved/Viewpoints/2026-10-10_094139_h11.0/02_Tideglass.png), [close detail](../Saved/Viewpoints/2026-10-10_094139_h11.0/02a_TideglassGroundDetail.png), and [dragonfly view](../Saved/Viewpoints/2026-10-10_094139_h11.0/02e_TideglassDragonflyClose.png). Details: [flower-pocket population finding](findings/2026-10-10-meadow-flower-cap.md).

**Mid-distance scatter experiments (2026-10-10):** two reversible UE 5.8.3 code probes changed only where the existing fixed meadow budget is spent: the general-fill landmark exclusion radius was narrowed from 55 m to 35 m, then landmark patches were raised from 12 to 18 per anchor with the original clearance restored. `CaptiveSky2.Visual.Viewpoints` passed for the no-world-state captures. The radius change admitted 17 additional valid terrain cells and only 623 more broad-cover instances (1,780,040 → 1,780,663); the patch change left the overall preview essentially flat (1,780,640 → 1,780,745). The matched images still read as lush foreground and a mostly brown far midground, without a decisive improvement, so neither code adjustment is retained. Latest combined overview SceneCapture p95 was 38.74 FPS and the 5-second interactive warm check reached 38.65 FPS; these are editor diagnostics, not Game/PIE or traversal proof. Logs: [closer landmark clearance](../Saved/Logs/Codex_Tideglass_MeadowUnderstory_CloserEdge_20261010.log), [combined clearance probe](../Saved/Logs/Codex_Tideglass_CombinedCover_CloserEdge_20261010.log), [anchor patch probe](../Saved/Logs/Codex_Tideglass_AnchorMeadowPatches_20261010.log); [latest frame](../Saved/Viewpoints/2026-10-10_100358_h11.0/02_Tideglass.png). Next, test actual species/material variety in spatially art-directed mid-distance groups rather than further tuning these abstract candidate counts; the Fab/Megaplants library assets are not yet present in the project's `Content` tree.

**Fixed-view Game recheck (2026-10-07):** a bounded standalone Game run used the same five identical Tideglass viewpoints, the same 1280×720 internal render resolution, and a full 600-frame CSV sample. Frame time was mean 15.71 ms, p50 14.92 ms, p95 21.29 ms (47.0 FPS), and max 51.48 ms. The earlier fixed-view sample at the same camera/resolution recorded p95 37.45 ms (26.7 FPS), so this repeat passes the 30-FPS p95 screen for this stationary view; the difference is encouraging but its cause is unproven and it does not demonstrate traversal or whole-island performance. The shot at [11:14 in Game](../Saved/Playtests/Codex_TideglassCurrentBounded120_20261007/Screenshots/002_Tideglass.png) shows the actual water and landmark presentation rather than editor proxies, while the broad midground still reads sparse against the dense near ground. Background thinking and Python were disabled; the isolated session ended normally after 120.2 seconds with zero model requests. The [CSV](../Saved/Profiling/CSV/Profile%2820261007_182316%29.csv) and [session log](../Saved/Logs/Codex_TideglassCurrentBounded120_20261007.log) are the evidence. A first 60-second attempt stopped before its requested 600-frame sample completed and is excluded. Next, keep the observed Game pass separate from a PIE traversal sample, and solve the mid-distance habitat composition without raising global density by default.

**Fixed-camera Game activity recheck (2026-10-07):** a later 1600×900 standalone Game capture held one TideglassPool establishing view for 75.3 real seconds (Island time 11:00–11:29), with thinking and Python disabled, an isolated world-data root, and zero model requests. Across the [first](../Saved/Playtests/Codex_TideglassCompositionCurrent_20261008/Screenshots/001_Composition__Current.png) and [last](../Saved/Playtests/Codex_TideglassCompositionCurrent_20261008/Screenshots/003_Composition__Current.png) frames, the stag moves across the clearing and the three dragonflies occupy different positions, giving a small visual confirmation of ambient wildlife motion without an unbounded play run. This was a visual sample, not an FPS profile or PIE traversal. The frame still has a dense, partly overgrown foreground, broad sparse brown midground, a nearly circular pool surface, and blocky landmark silhouettes; it is not yet the intended wet edge → circulation → meadow → woodland composition. The run again logs 13 distinct Rhodo Ever material instances without `InstancedStaticMeshes` usage, so those imported materials fall back to Default Material in Game; repair that asset issue before using the affected species to judge final color or expanding their coverage. Log: [`Codex_TideglassCompositionCurrent_20261008.log`](../Saved/Logs/Codex_TideglassCompositionCurrent_20261008.log). Next: fix the imported-material usage in the authored assets with explicit Content coordination, then repeat the same view and profile PIE separately.

**Repeat fixed-view Game performance sample (2026-10-07):** the same TideglassMotionProbe camera and 1600×900 spectator run captured all 600 requested frames after a 15-second delay. FrameTime was mean 16.89 ms, p50 14.92 ms, p95 24.15 ms (41.4 FPS), and max 173.44 ms. The p95 clears the 30-FPS screen for this stationary composition, but the maximum shows that this is not a per-frame guarantee. In the worst frame, RenderThreadTime was 139.11 ms, GPUTime 24.44 ms, and the largest exclusive RenderThread samples were `EventWait` 52.91 ms, `RDG` 35.53 ms, and `EventWait/Visibility` 15.15 ms. This is not evidence of a 139 ms CPU render pass; synchronization/resource work contributes materially, but the cause remains unproven and needs a trace or matched PIE capture. This remains standalone Game, not PIE traversal or a whole-island claim. Thinking and Python were disabled, the world-data root was isolated, the run ended at its 120.1-second cap with zero model requests, and no source or Content asset was modified. The [CSV](../Saved/Profiling/CSV/Profile%2820261007_231924%29.csv), [screenshot](../Saved/Playtests/Codex_TideglassGameProfileCurrent_20261007/Screenshots/001_Tideglass.png), and [log](../Saved/Logs/Codex_TideglassGameProfileCurrent_20261007.log) are the evidence. That log again reports 13 Rhodo Ever instances plus Starter Content `M_Rock` and `M_Wood_Oak` without `InstancedStaticMeshes` usage, so 15 distinct material assets fall back to Default Material in Game. Next: coordinate and repair the affected imported materials, then sample matched gameplay-scale PIE traversal and investigate the frame-time tail separately.

**Transient water/landmark art probe (2026-10-07):** a no-world-state capture applied raw `/Game/Materials/M_TideglassPool_Lively` to a temporary irregular pool surface and rendered temporary `SM_Rock`/`M_Rock` silhouettes over the six Wind Arch/Listening Stones proxies; automation confirmed the original proxy meshes, transforms and collision stayed intact and the temporary visuals were removed after capture. This was not a faithful preview of the current Game water path: Game loads `/Game/Materials/M_TideglassPool_GrazingReadable` and applies the reversible `TuneReadablePoolMaterial` runtime parameters. The [transient frame](../Saved/Viewpoints/2026-10-07_150333_h11.0/02_Tideglass.png)'s flat cyan patch therefore does not reject the current runtime candidate; the matched Game capture and iteration notes in [`tideglass-water.md`](ecology/tideglass-water.md) are the relevant evidence for that material. The raw `SM_Rock` fit does expose a separate limitation: scaling one mesh to proxy bounds creates thin, dark shard-like silhouettes rather than convincing pillars. The combined ground-cover screen failed its 30-FPS p95 gate at 28.67 FPS (38.45 FPS wall-clock); the close ground-detail crop remained at 53.74 FPS p95. The first capture passed at 39.54 FPS p95, so this single preview does not establish that either override caused the regression; repeat a matched, warmed run before attributing cost. Log: [`Codex_TideglassArtPreview_20261007.log`](../Saved/Logs/Codex_TideglassArtPreview_20261007.log). Next art pass should address landmark-specific silhouettes independently and keep evaluating the current water candidate in matched Game captures.

**Quiet resident presence (2026-10-07):** the local stag routine now has a small response between explicit inspection (which startles it) and ignoring a nearby being: while otherwise grazing, it can play its existing look-around animation when a conscious resident is visible within 6 m and moving no faster than 1.8 m/s. The one-shot response does not move the animal, speak, write memory/world state, or request a model; it rearms after the nearby group leaves an 8.5 m radius, with an additional short cooldown. The UE 5.8.3 editor target built successfully. Headless `CaptiveSky2.Agent.WoodlandDeer` passed with `-NullRHI -NoSound -DisablePython`, agent thinking disabled, a zero model-request cap, and an isolated data root: [`Codex_StagNotice_20261007_Release.log`](../Saved/Logs/Codex_StagNotice_20261007_Release.log). The test covers the one-shot response, unchanged position/startle state, no model request, duration, cooldown, and re-arm after leaving. A first sandboxed launch could not access Unreal's per-user cache and stalled in Turnkey; the elevated retry completed. This verifies deterministic behavior, not the animation's in-world readability or ordinary play pacing. Next: judge the response in a bounded Game/PIE session once the interactive editor is available.

**Matched Game profile recheck (2026-10-08):** the bounded Tideglass Game sample used the existing 1600×900 fixed camera, a 600-frame CSV profile, isolated data root, disabled thinking/Python, and a 120-second realtime cap; it ended with zero model requests. FrameTime was 17.17 ms mean, 14.80 ms p50, 24.83 ms p95 (~40 FPS), and 171.78 ms max. This clears the stationary-view p95 floor but still shows a hitch tail; it is not a moving-play or PIE guarantee. The frame shows a reflective pool, tangled foreground, sparse brown middle distance, and thin tree silhouettes. Keep the wet-edge/open-lane/meadow/woodland composition work focused on that same camera, and recheck p95 after each material change. Evidence and run limits: [`2026-10-08-tideglass-performance-and-composition.md`](findings/2026-10-08-tideglass-performance-and-composition.md).

### 3. Turn persistent stone arrangements into the first artistic tradition

The existing persistent stone arrangements already provide the first half of a cultural system: residents/visitors can make forms, the works persist and weather, and residents can encounter and remember them. The next step is transmission.

Allow a resident to perceive the form/motif of an arrangement, remember it, value or discuss it, and later create something recognizably influenced by it without simply copying it. Another resident can then respond to that work.

Avoid a single CultureScore. Store small renderer-independent cultural-evidence records: observed work, perceived motif, time, attribution when genuinely known, and optionally later works that cite experienced influences.

The causal chain should remain reconstructable:

make → perceive → value → remember → imitate → transform → teach → preserve

**Smallest practical implementation:** add one motif descriptor/influence record to existing arrangements and allow one later arrangement to choose a previously perceived motif as an influence.

**Implementation progress (2026-10-06):** the first bounded transmission step is represented in the canonical arrangement records. An unobstructed first sighting records the observer (up to 32 residents per work) and a private memory containing only visible form and site; title and intent remain private. A later arrangement may name an exact known source, but the world-state validator rejects unknown sources and same-form copies. Descendants store their source site ID, and later observers can read that public lineage without learning the maker's private meaning. Residents can optionally teach the same public form/site through an existing nearby resident conversation; the recipient records a distinct attributed lesson, never a false sighting, and may transform that taught source into another form. Lessons are capped at 32 per work and persist with the arrangement. This adds no model call or conversation turn and cannot be used for player, Discord, or external messages. The UE 5.8.3 editor target built successfully; headless `CaptiveSky2.Agent.IslandArrangement` and `IslandArrangementInspection` both passed, covering teaching persistence, eligibility, learner context, and transformation: [`Codex_ArrangementTeaching_20261006.log`](../Saved/Logs/Codex_ArrangementTeaching_20261006.log). Earlier visual-marker validation is documented in [`Codex_IslandArrangement_Lineage_20261006.log`](../Saved/Logs/Codex_IslandArrangement_Lineage_20261006.log). Deterministic tests prove bounded state and wording—not that residents will choose to teach or carry motifs forward in real play, nor that the actual Island presentation reads beautifully. Resident valuation and a richer visual motif language remain future work.

**Visual continuity progress (2026-10-06):** every arrangement now has a stable seed for a small pale three-stone mark; a transformed descendant inherits its cited work's motif seed while keeping a different main form. The automation checks identical local marker transforms before and after world-state reload. This makes lineage visible in the artifact rather than only in the description, but normal-distance readability and whether residents notice or reuse motifs during play have not been verified. Optional private valuation guidance is documented below; resident choice to form such a memory remains unverified.

**Explicit-inspection continuity progress (2026-10-06):** a close, unobstructed resident inspection now records the resident's first encounter with a completed arrangement in its existing bounded `ObservedBy` evidence, allowing a later different-form work to cite that source without relying on an earlier background-perception tick. Inspecting a descendant reports its public three-stone lineage (source form and site) while continuing to withhold both makers' private titles and intent. Arrangement visibility aims just above its ground-level actor origin to avoid tracing only to the floor. The UE 5.8.3 editor target built successfully; headless `CaptiveSky2.Agent.IslandArrangement` and `IslandArrangementInspection` both passed, including the sequence inspect spiral → make line citing it → inspect the descendant. Log: [`Codex_ArrangementInspectAsInfluence_20261006.log`](../Saved/Logs/Codex_ArrangementInspectAsInfluence_20261006.log). This verifies the deterministic link, not whether residents will voluntarily inspect or transform motifs during long play, nor its visual readability at normal distance. No extra model action or request was added. Resident valuation was still future work at this point; its optional private-reflection follow-up is documented below.

**Optional private valuation (2026-10-07):** the existing decision prompt now explicitly allows a resident to use its normal optional `new_memories` field to keep a short personal impression of a completed stone form it actually saw or was taught. The note is private to that agent, does not infer the maker's intent, and is neither required nor converted into a shared cultural score. This adds no action, model call, or world-state record. A prompt contract test and the existing arrangement persistence/lineage suites verify those boundaries; see [`arrangement-reflection.md`](findings/2026-10-07-arrangement-reflection.md). The instruction makes reflection available, not likely: a bounded live-model/play run would still be needed to learn whether Aster or the raven elects to form and retain such a memory.

**Visible motif vocabulary (2026-10-07):** a persistent work's stable motif seed now selects one of three small three-stone glyphs—a path, fork, or triangle—and places it in the clear band between the main work and later responses. Descendants inherit the same motif seed, so the family resemblance survives a change in the main arrangement form; no new world-state field or model request was added. The UE 5.8.3 editor target built successfully, and `CaptiveSky2.Agent.IslandArrangement` plus `IslandArrangementInspection` passed, including deterministic glyph layouts and source/descendant transform equality. Log: [`ArrangementMotifs.log`](../Saved/Playtests/Codex_ArrangementMotifs_20261007/ArrangementMotifs.log). The noon frame at [`03_ListeningStones.png`](../Saved/Viewpoints/2026-10-07_055721_h12.0/03_ListeningStones.png) is an editor-world view of unchanged map proxies—not the Game/PIE landmark presentation—so its blue blockout pillars do not describe the runtime art. Game/PIE replaces those proxies with transient collisionless Starter Content rock forms; `CaptiveSky2.Agent.ListeningStonePresentation` covers replacement and restoration. A focused editor preview with transient M_Rock visuals and meadow understorey measured 52.34 FPS mean / 31.85 FPS p95. It exposed M_Rock's harsh black-white mottling, so the runtime forms now use the same known Color-parameter engine stone surface as other island stones, tinted to a subdued warm gray. The UE 5.8.3 build and `CaptiveSky2.Agent.ListeningStonePresentation` regression both passed. A matched noon Game capture with thinking disabled, isolated world data, and a 45-second cap ended after 45.2 seconds with zero model requests: [`001_Stone_Presentation_Close.png`](../Saved/Playtests/Codex_StonePresentation_20261007/GameScreenshotsTintFinal/001_Stone_Presentation_Close.png); log: [`StoneTintGame_Final.log`](../Saved/Playtests/Codex_StonePresentation_20261007/StoneTintGame_Final.log). On a directly lit rock face, the tint reduced a sampled pixel from RGB (216, 210, 197) to (202, 194, 176); the shaded face remains dark (about RGB 55, 55, 50), so night/shadow readability still merits a separate matched check. The new glyphs themselves remain unjudged at normal in-world distance, and resident recognition/repetition has not been observed in ordinary play.

**All-slot/runtime recheck (2026-10-09):** the stone presentation now overrides every mesh material slot; its regression confirms Starter Content `SM_Rock` currently has just one. The UE 5.8.3 scratch build and focused presentation automation passed. A 60-second-capped, real-RHI noon Game capture replaced the blue map proxies and confirmed that collision/navigation remain with the saved proxies, but the stacked forms still read as starkly lit/shadowed rocks. Adding more material-slot handling was not the missing art improvement. Inspect surface response and silhouette separately before further changing the tall landmarks; keep the imported mossy Tripo cairn as a small grounded prop rather than stretching its 103 × 110 × 85 cm pile across the narrow 2.2–3.0 m totems. Details and logs: [`Listening Stones surface override`](findings/2026-10-09-listening-stones-material-override.md).

**First visual milestone:** an old weathered spiral at Listening Stones, a younger transformed descendant elsewhere, and a small derivative motif near a traveled social location. Better stone materials, moss/lichen and careful placement should make lineage visually legible without UI.

**Listening Stones runtime shape (2026-10-09):** the earlier transient stacked-rock forms read as cartoon cairns when fitted to the tall, narrow proxies. Game/PIE now presents one deterministic tapered procedural stone per proxy; the saved cubes still own collision and navigation. A slightly broken cap and a darker slate tint read more like standing stone in the noon capture, but the surface remains smooth and textureless, and the close framing makes the stones dominate. Treat this as a reversible shape prototype. The next art pass should add subtle weathering/lichen and judge the stones at ordinary gameplay distance before calling the landmark finished. See [`Listening Stones surface and procedural form`](findings/2026-10-09-listening-stones-material-override.md).

## 2026-10-08 — A small food-web cue at Tideglass

Minnow breaches make brief surface ripples, and dragonflies can investigate them. Shore crabs share the cue: a nearby minnow splash draws one crab toward the water, while wind and rain impacts still startle it back. Both shore crabs and the minnow school now respond to a nearby grounded, hopping, or perched Raven: a settled approach produces one brief scatter, then rearms only after the bird leaves the outer radius (650 cm for crabs; 800 cm for minnows), with the existing eight-second cooldown. A minnow startle also creates one short ring at the nearest fish, making the Raven's cause visible without turning the school into prey. Low Raven flybys retain their prior cues. Each response is local and temporary; visitor-made ripples remain inert, and no agent request or saved-world state is added. This creates a small, readable cause-and-effect beat among the companion and wild species without turning wildlife into targets or guaranteed interactions. UE 5.8.3 isolated scratch builds succeeded; `CaptiveSky2.Agent.NightEcology` passed with the crab's perched-presence, lingering, state-change-within-radius, and leave/reapproach regressions ([log](../Saved/Logs/Codex_ShoreCrabRavenPresence_20261008.log)), and `CaptiveSky2.Agent.TidepoolMinnows` passed with the minnow's distance/height bounds, scatter direction, one-shot ripple, and leave/reapproach coverage ([log](../Saved/Logs/Codex_MinnowRippleContained_Automation.log)). Both runs disabled agent thinking. These tests verify bounded logic, not its in-world frequency or visual readability; a current close capture shows the ring but ordinary-view readability and naturalness still need a bounded Game/PIE observation.

## 2026-10-08 — A quiet Raven–stag recognition

The existing stag perception now has an explicit Raven integration regression: a close, calm, perched Raven fixture with an `AgentBrainComponent` triggers the stag's existing brief look-around, while a low Raven flyby still startles it. The quiet cue leaves the stag in place and makes no model request. The UE 5.8.3 scratch target built successfully and `CaptiveSky2.Agent.WoodlandDeer` passed with NullRHI, Python/thinking disabled, zero model requests, and isolated world data ([log](../Saved/CompileScratch/Codex_RavenCrabAttention_20261008/Saved/Logs/Codex_RavenStagNotice_20261008_retry.log)). This adds coverage for an existing behavior, not a new autonomous social routine; in-world frequency and visual readability still need a bounded Game/PIE observation.

## Character inspirations — Sierra and Quest for Glory

The user would like future characters that borrow the spirit of old Sierra games,
especially Quest for Glory: a very intelligent rat (the exact reference/name is
uncertain; “Erasmus” was floated as a possibility), some of the wizard
characters, and perhaps the innkeeper archetype. Treat these as tonal and role
inspirations rather than direct reproductions. Any eventual Island characters
should have original names, histories, motivations, and relationships; keep
their arrival and roles open until the user chooses which references matter
most. The existing Innkeeper need not be replaced or duplicated just to satisfy
the inspiration.

## Concept art — The first crossing becomes a place

Aspirational visual target rather than a proposal to immediately construct a complete settlement. The useful hierarchy is intimate resident activity in the foreground, infrastructure connecting people through the middle ground, architecture/ecology beyond, and geography holding everything together.

**Reproducible direction / prompt:**

> Wide cinematic 16:9 Unreal-quality view from a slightly elevated footpath above a sheltered Island inlet in late-afternoon golden light. Foreground left: Aster at a compact working bake area integrated into a useful shelter, handling fresh bread; nearby Rowan, a human maker, pauses beside practical tools and a modest workshop that has clearly evolved through use rather than belonging to a fixed historical style. Midground: a newly completed narrow bridge crosses clear water; its structure combines locally sensible stone footings with precisely made timber/metal connections chosen for function rather than “medieval” styling. Two residents cross it and a subtle worn path/cleared verge shows that navigation changed after construction. Across the water, the existing inn has become materially convincing but remains small and hospitable, with warm interior light and a tended hearth. Include persistent stone arrangements near the path, one older and mossed and one newer variation, as quiet evidence of cultural transmission. Vegetation is compositionally zoned: reeds/moist plants at water, maintained verge near buildings, flowering meadow pockets, dense spruce/woodland edge beyond. Clear water, rock shelves and distant mountain/island geography give depth. Materials are tactile—wet stone, weathered timber, plaster/mineral surfaces, metal fittings, grasses, bread and water—with no imposed historical or futuristic genre. Atmospheric perspective, soft cloud shadows, light wind in foliage, tiny human-scale activity, raven overhead. Mood: timeless, humane, alive and beautiful because everything visible has a reason and a history. Avoid fantasy ornament, cyberpunk cues, generic medieval dressing and pristine theme-park perfection. Make the bridge the visual connector between Aster/Rowan in the foreground and the shared social space beyond: simulation history has literally reshaped the landscape.

### Design note

Authored content is scaffolding, not sacred. Prefer removing, simplifying or handing authored elements back to simulation when they do not justify their existence. Simulation-produced features should generally disappear through causal world processes rather than developer cleanup.

### Rhodo material compile diagnosis (2026-10-08)

The currently open `/Game/Plants/Materials/OriginalFlower/MM_Rhododendron__Everestianum__HD` logs two SM6 graph errors: `StaticSwitchParameter` is missing its A input, and `MakeMaterialAttributes` reports an error on Normal. Unreal also reports the base material and its instances falling back to Default Material in Game. The editor still shows two unsaved items, so this inspection did not save, close, or alter the open asset. This is separate from the `dotnet.exe` application-error dialog. After the current editor work is preserved, repair and validate the material in a coordinated Content change before judging this species' appearance.

### Bounded Game highlight retry (2026-10-08)

The isolated scratch Game launch was first stopped by the machine's read-only installed DDC; retrying with `-DDC-ForceMemoryCache -NoZen` passed DDC and initialized D3D12, but did not reach `/Game/Maps/Island`. Startup remained at `Launching UnrealBuildTool ... -Mode=ValidatePlatforms` (Turnkey); its UE-bundled .NET 10 process stayed at 0.14 CPU seconds for roughly 30 seconds, and `AutoSDKInfo.txt` was not refreshed. Only the scratch Game process and its .NET child were stopped. No world session, screenshot, or model request occurred, and the open editor/material were left untouched. A later headless UE commandlet log recorded `UBT AutoSDK ReturnCode: -532462766`, the same 32-bit code as the user's `0xE0434352` dialog; this ties at least one occurrence to UBT's AutoSDK startup path but does not reveal the underlying managed exception. See the [Unreal MCP/Turnkey finding](findings/2026-10-07-unreal-mcp-session.md#2026-10-08-ubt-autosdk-exception-code-correlation). Log: [`Codex_CappedHighlights_20261008_retry.log`](../Saved/CompileScratch/Codex_RavenCrabAttention_20261008/Saved/Logs/Codex_CappedHighlights_20261008_retry.log). Next: investigate the UBT/Turnkey access failure, then resume the bounded highlight capture.

## 2026-10-08 — The raven attends to rainwater

When settled near the Listening Stones, the raven now gives the rain basin one brief glance once its water reaches the existing leaf-floating threshold. It aims at the actual water surface, does not move or change saved state, and cannot repeat the cue while that basin stays wet; a dry interval rearms it. Flying, resting, distant, or visually occluded ravens ignore it. Higher-priority chimes, minnows, dew, wind motes, crab activity, and resident presence retain their attention ordering. No model turn or request was added. The UE 5.8.3 scratch editor target rebuilt successfully, and `CaptiveSky2.Agent.RavenPerch` passed with NullRHI, resident thinking and Python disabled, zero model requests, and isolated world data ([log](../Saved/CompileScratch/Codex_RavenCrabAttention_20261008/Saved/Logs/Codex_RavenRainBasinAttention_verify.log)). The regression covers dry and wet states, grounded versus flying, head movement without body movement, one-shot behavior, and rearming after a dry spell. This verifies the bounded cue, not whether the bird naturally encounters or notices the basin in ordinary play; a short visual observation remains useful.

## 2026-10-08 — Aster notices the Raven's foraging clue

When a visible raven comes within 3.5 m carrying the small twig bundle at its beak, nearby residents receive that concrete observation in their next already-scheduled situation prompt. The wording reports only what can be seen and explicitly leaves the raven's intention unknown; it does not issue a movement target, add memory, or trigger a model call. The Raven can continue or change its own plans independently. The `CaptiveSky2.Agent.RavenPerch` regression checks the close cue at 3 m, its absence just beyond range while broader raven activity is still visible, and suppression by solid occlusion. Real-RHI screenshots show the corrected bundle is readable nearby but easy to miss by 6 m, so residents do not narrate it from a distance. This makes Aster's possible curiosity about the companion better informed without assigning a response. See [`2026-10-08-aster-visible-raven-foraging.md`](findings/2026-10-08-aster-visible-raven-foraging.md).

## 2026-10-09 — Aster notices the Raven's momentary attention

When a visible, settled Raven briefly turns its head toward a chime, rainwater, wildlife, or another already-modeled cue, a resident within 4 m can notice that the bird is attending to something without being told what or why. The fact is included only during the existing attention pose; it does not move either character, write memory, or create another model request. This lets Aster's curiosity respond to a nearby companion gesture while leaving the Raven's motive and next action its own. A real-RHI Island capture shows the pose at 3 m, but the Raven's head turn is subtle at this camera scale, so the cue stays deliberately close-range; the 5 m regression case does not expose it. The UE 5.8.3 editor build and isolated `RavenPerch` automation passed with resident thinking and Python disabled, zero model requests, and isolated world data ([4 m automation log](../Saved/NavBoundsTest/Project/Saved/Logs/RavenAttentionCueAutomation4m.log), [visual capture log](../Saved/NavBoundsTest/Project/Saved/Logs/RavenAttentionPoseSceneCapture.log), [3 m attention frame](../Saved/Viewpoints/RavenWingMotion_/20261009_084614/03_ResidentAttention.png)). The build also exposed and fixed a unity-build collision between two presentation-file-local cube path constants.

## 2026-10-09 — The Raven returns the stag's quiet look

When a settled Raven is within 5 m and clear sight of a stag's existing calm, temporary look-around, the Raven gives one short head glance back. It is only a nonverbal acknowledgment: no movement, memory/world-state write, or model request; existing attention cues keep priority, and the glance cannot repeat while they remain in the same local group. Moving beyond 7 m rearms it for a later reunion. The UE 5.8.3 scratch build succeeded and isolated `CaptiveSky2.Agent.WoodlandDeer` passed with NullRHI, thinking/Python disabled, zero model requests, and isolated world data ([WoodlandDeer log](../Saved/Logs/Codex_RavenStagReciprocal_final_20261009.log)). A `RavenPerch` run loaded the project Raven placeholder and passed an actual head-pivot/rigged-body rotation assertion toward the staged stag ([RavenPerch verification log](../Saved/Logs/Codex_RavenStagRigAttention_verify_20261009.log)). These regressions cover the reciprocal pose, no movement/request, one-shot behavior, and leave/re-approach. A transient UE 5.8.3 real-RHI capture now drives the same nearby-wildlife selection and rendered head turn, verifies the Raven stays in place, and passes `CaptiveSky2.Visual.RavenWingMotion` with thinking disabled and zero model requests ([real-RHI log](../Saved/Logs/Codex_RavenStagGlance_RHI_20261009h.log), [frame](../Saved/CompileScratch/Codex_NestFoundation_20261009/Saved/Viewpoints/RavenWingMotion_/20261009_105430/10_RavenStagGlance.png)). This is deliberately staged for inspection, including a temporary Raven facing and a transient stag; it confirms that the movement appears in the rig, not that the encounter is naturally framed during play. Visually, the test area is still a blockout: pale/default-looking animal meshes, exposed brown ground, and construction props dominate. It is not a beauty shot. Revisit the encounter in a planted, finished scene after the coordinated landscape/vegetation art pass, then judge it at normal gameplay distance.

## 2026-10-09 — The Raven can forage nest twigs from storm driftwood

Fresh, unturned shore driftwood now offers the Raven an optional close-range source of one small twig bundle when no existing ground-pile source is available. It must land, see and approach the piece; gathering removes that larger driftwood from the shared shore ledger and is persisted before the bundle is granted. Turned discoveries, other wrack types and failed saves remain untouched. The existing Raven shore cue offers the possibility without choosing for the bird; no extra tick or model request is added. UE 5.8.3 build and three isolated wrack/Raven automation cases passed with thinking disabled and zero requests. The tests prove action and ledger behavior, not autonomous travel or natural gameplay framing; those remain the next real-RHI check. See [Raven storm-wrack foraging](findings/2026-10-09-raven-wrack-foraging.md).

## 2026-10-10 — A quiet Raven–fox encounter

Within 5 m and clear sight, a settled Raven can briefly return the look of an
awake fox. The fox pauses, then retreats a short distance within its woodland
patch; resting foxes are left undisturbed. The cue adds no model request,
movement by the Raven, memory, or persistent state. The isolated `RavenPerch`
automation passed with a zero-request cap. The regression is deterministic and
does not yet establish how naturally or visibly this exchange occurs in normal
play; see [the encounter finding](findings/2026-10-10-raven-fox-encounter.md).

## 2026-10-10 — The fox settles near woodland cover

After the first real-RHI view placed the resting fox in an exposed clearing, its
spawn searches outward from the Wind Arch approach for a grounded site 3–14 m
from mature spruce, preferring a sparse grass pocket while keeping at least the
existing 14.5 m landmark clearance. In the live Island it settled 8.15 m from
mature spruce, with a natural opening in the understory; a 1600x900 real-D3D12
frame shows the resting fox clearly. The captured session was bounded at 90
real seconds and zero model requests. On this RTX 4080 Laptop GPU, a matched
200-frame Game sample averaged 73 FPS (P95 15.09 ms), above the 30-FPS floor;
PIE and target-hardware performance still need checking. Details and evidence:
[woodland fox finding](findings/2026-10-10-woodland-fox.md).

## 2026-10-10 — A quiet resident can meet the woodland fox

An awake fox now briefly notices a nearby resident moving at no more than
1.8 m/s when the resident is within 6 m and visible. It uses its existing
look-then-retreat response, remains inside the same 6.5 m home patch, and
does not repeat while the local resident group stays within 8.5 m. Resting and
waking foxes remain undisturbed. This is a short wildlife reaction, not speech
or new conscious agency: it adds no memory, world state or model request.
`CaptiveSky2.Agent.WoodlandFox` checks the cue, one-shot/rearm behavior, and
cooldown. While the glance is active, a nearby resident's existing situation
summary now reports the brief look but explicitly avoids inferring intent; the
fact disappears when the look ends and does not add memory or a thought request.
Rendered in-world timing and framing still need a bounded Game view.

## 2026-10-10 — A clearer quiet glance on the imported Crow

The imported Crow's short attention pose can now turn up to 18 degrees instead
of 12; the procedural Raven keeps its 20-degree range. Timing, priority,
movement and model-request behavior are unchanged. The UE 5.8.3 real-D3D12
`CaptiveSky2.Visual.RavenWingMotion` capture passed and checks the imported
Crow's turn while the actor stays still; the bounded headless
`CaptiveSky2.Agent.RavenPerch` regression passed too, with zero model requests.
The close capture is still framed against the pale Crow/mannequin blockout, so
normal-distance readability in the planted world remains to be judged. Details:
[attention readability finding](findings/2026-10-10-raven-attention-readability.md).

## 2026-10-10 — A quiet fox–stag moment

When an awake fox is visible within 7.5 m, a grazing stag now gives one short
look-around instead of chasing or fleeing. The cue is local and one-shot until
the fox leaves a 10.5 m area, with an 18-second cooldown; a resting/waking fox
or a resting, waking, moving, or otherwise occupied stag is left alone. A
nearby resident who can see both animals may notice the stag briefly looking
toward the fox, while the prompt explicitly leaves its reason and next action
unknown. No speech, memory, persistent state, or model request is added. UE
5.8.3 scratch build and `CaptiveSky2.Agent.WoodlandDeer` passed with NullRHI,
thinking disabled, zero model requests, and a 60-second watchdog. A standalone
Game-context D3D12 capture now shows the runtime stone presentation with Aster
witnessing the glance; its 30-FPS gate held 36.24 FPS for five seconds. The
frame is staged and still includes pale placeholder-looking stones at lower
left, so it proves runtime composition and renderability, not natural encounter
frequency or a polished highlight. The earlier Editor-context frame showed
saved proxy geometry and is not representative of runtime stones.
Details: [fox–stag awareness finding](findings/2026-10-10-fox-stag-awareness.md).

## 2026-10-10 — The Raven notices a nearby dragonfly

A settled Raven can briefly turn its attention toward a visible dragonfly
within 10 m and a modest height band. It does not chase or move, and the
dragonfly's flight is unchanged. The cue is one-shot while the insect remains
in the nearby group and rearms after it leaves; closer existing wildlife cues
and higher-priority attention still win. UE 5.8.3 editor build and the
`CaptiveSky2.Agent.RavenPerch` regression passed with NullRHI, Python disabled,
an isolated world-state root, and a zero model-request cap. AutoSDK validation
returned 0 on this approved run. A real-D3D12 `CaptiveSky2.Visual.RavenWingMotion`
editor-world capture also rendered the staged pair with thinking disabled and
zero model requests ([frame](../Saved/Viewpoints/RavenWingMotion_/20261010_104406/11_RavenDragonflyGlance.png)).
It is only a presentation check: both actors fit, but the pair is off-center,
Raven's pale placeholder body and the thin brown ground remain obvious, and
normal-play frequency/readability are unverified. Reframe after the current
vegetation/material pass and revisit in bounded Game/PIE play. See
[Raven–dragonfly attention](findings/2026-10-10-raven-dragonfly-attention.md).

## 2026-10-10 — Tideglass gameplay habitat baseline

A bounded UE 5.8.3 real-D3D12 Game capture at 11:00 used an isolated data
root, a warmed playtest-local DDC, thinking disabled, and zero model requests.
The Island became ready in 25.8 seconds; the session ended normally after
90.3 seconds. In the wide Tideglass view, the pond edge, fish, dragonflies,
grazing stag, and flying birds appeared together; the stag changed pose over
the captured sequence. This is rendered Game evidence of the existing light
ecology, not a model-driven agency sample.

The same view's 300-frame CSV profile measured 15.95 ms mean frame time and
19.66 ms p95 (about 51 FPS p95) on this RTX 4080 Laptop GPU, above the 30-FPS
floor for this one composition. A close water-edge view measured 25.18 ms p95
(about 40 FPS), also above the floor. These short, fixed-view samples are not
player traversal or target-hardware guarantees. The close frame is nearly
walled by reeds; the wider frame reads as a wet edge, but the far brown ground
and thin tree line remain sparse, and the inn edge and tall stone proxies still
look like blockout. Continue the ecological composition/material pass, then
repeat the wide Game profile and separately test player traversal.

Evidence: [wide gameplay frame](../Saved/Playtests/Codex_WorldLifeReview_20261010/Screenshots_TideglassOverlook/007_Habitat__Overlook.png),
[close-edge frame](../Saved/Playtests/Codex_WorldLifeReview_20261010/Screenshots_Tideglass/004_Life__Closeup.png),
[wide-view CSV profile](../Saved/Profiling/CSV/Profile%2820261010_063512%29.csv),
[close-view CSV profile](../Saved/Profiling/CSV/Profile%2820261010_063135%29.csv),
[wide-view Game log](../Saved/Playtests/Codex_WorldLifeReview_20261010/WorldLifeReview_TideglassOverlook.log).

**Matched stationary Game repeat (2026-10-10, 11:00 Tideglass):** a later
1600x900 real-D3D12 run used the same five-entry Tideglass motion probe (all
five views are identical), an isolated world-data root, a playtest-local DDC,
thinking disabled, zero model requests, and the 120-second cap. After the
15-second profile delay, 300 frames averaged 19.08 ms; p50 was 15.56 ms and
p95 28.24 ms (about 35 FPS at p95), narrowly above the 30-FPS floor for this
one stationary Game composition. Thirteen of 300 frames exceeded 33.3 ms and
the maximum was 181.85 ms; the largest sample is render-thread-heavy, so the
p95 does not hide a fully smooth experience. This is not PIE, traversal, or a
target-hardware guarantee. The repeat confirms the close pool life and foreground
cover, while showing the same exposed brown far ground, thin tree row, cropped
inn, and blockout standing stones that the landscape/material pass should
address. Do not infer that the later profile regressed from the earlier sample:
they are separate sessions and the hitch cause is not yet identified.

Evidence: [later Game frame](../Saved/Playtests/Codex_TideglassNaturalGame_20261010/Screenshots/002_Tideglass.png),
[later Game log](../Saved/Logs/Codex_TideglassNaturalGame_20261010_retry.log),
[300-frame CSV](../Saved/Profiling/CSV/Profile%2820261010_105710%29.csv).

## 2026-10-10 — Listening Stones gather a little lichen

The three transient standing stones now carry six broader, irregular deep-olive
lichen patches each, wrapped around the full surface and sampled against the
same triangles as the rock mesh. This adds a small weathering cue while
leaving the saved proxies, collision, navigation, and persistent world state
untouched. The UE 5.8.3 build and focused presentation automation passed; a
35-second D3D12 Game capture at a close approach shows a lichen patch on the
near stone, with zero model requests. A matched 9 m D3D12 journey view shows
the marks as quiet mottling rather than a prominent decal; its 60-second run
also ended cleanly with zero requests. An editor journey-view retry only
rendered the saved stone proxies and hit a separate existing foliage-count
assertion; the first cold standalone Game launch timed out, but a warmed retry
reached the world and captured the view. Details and evidence:
[transient lichen finding](findings/2026-10-09-listening-stones-material-override.md#transient-lichen-weathering-2026-10-10).

## 2026-10-10 — Tideglass wet-edge variety and layered-cover screen

A one-shot editor-world preview confirmed 7 Typha + 3 Phalaris at the Tideglass
edge and three transient daylight dragonflies. The broad view's full-cover p95
was 28.45 FPS, below the 30-FPS screen; meadow/ground plants alone reached
55.50 FPS p95 and woodland/understory alone 58.11 FPS. The combined
meadow+trees and meadow+understory editor screens reached 56.05 and 44.54 FPS
p95 respectively. All partial screens passed, unlike full cover, but the
measurements were sequential editor SceneCaptures with Blender still open and
do not establish a Game/PIE regression or identify a cause. The current view
still has an exposed brown mid-distance, blockout pool/landmarks, and a
placeholder-looking close dragonfly. Next: repeat full cover and
meadow+understory as matched standalone Game and PIE profiles with other
graphics workloads closed, then inspect a GPU trace before changing counts or
materials. See the [full capture and limits](findings/2026-10-10-tideglass-layer-performance.md).

**17:00 standalone Game visual recheck (2026-10-10):** four bounded frames at
the same Tideglass spectator camera show the actual golden-hour pool, a moving
stag, and active dragonflies. The late frame also confirms the continuing
composition problem: tangled foreground, open brown mid-distance, sparse thin
tree silhouettes, and conspicuous stacked-stone proxies. Treat this as visual
evidence only—the 90-second run had no CSV, PIE traversal, or resident thinking
(zero model requests). It reached the Island only on an elevated retry after a
sandboxed launch stalled in Turnkey; this does not explain the recurring .NET
dialog. The Game log reports 15 foliage/prop materials falling back to Default
Material because their `InstancedStaticMeshes` usage flag is missing. Next:
coordinate the imported-material fix with the Content owner, then build habitat
depth with distinct mid-distance woodland groups and a clear pool approach;
recheck the same Game view and PIE separately. See the [capture notes and
limits](findings/2026-10-10-tideglass-layer-performance.md#bounded-1700-standalone-game-visual-recheck-2026-10-10).

**Instanced StarterContent material repair (2026-10-10):** the actual Island
Game log showed `M_Rock` and `M_Wood_Oak` falling back to Default Material on
HISM instances. UE 5.8.3 compiled their `InstancedStaticMeshes` permutations
without errors; both flags were saved after byte-verified backups. This should
restore authored rock/wood surfaces where those materials are instanced, but
the Game effect remains unverified because a live UnrealEditor process was
present after the save. The 13 Everestian rhododendron fallbacks remain a
separate broken graph and were not toggled. Next: once the editor closes, repeat
the capped zero-request Tideglass Game view and verify both warning removal and
appearance. Details and backups: [material repair finding](findings/2026-10-10-starter-instanced-materials.md).
