# DHASH Data Collection Guideline

**A Community-Centric Framework for Digitizing Asia-Pacific Cultural Heritage**
Digital Humanities Asia/And Science Hub (DHASH)
*Version 1.0 · General Guideline for Scalable, Collaborative Implementation*

![Aerial view of Candi Jago temple, Malang, Indonesia](images/hero_jago_aerial.jpg)
*Candi Jago, Malang, Indonesia—drone capture from the UB pilot (2024)*

**Grounded in three pilot projects:**

- Institute of Engineering, Tribhuvan University (IOE-TU)—Sarangi sound / VST plugin, Nepal
- Keio University (Keio)—DHASH platform design and creation, Japan
- Universitas Brawijaya (UB)—3D temple archiving, Malang, Indonesia
- Universitas Syiah Kuala (USK)—Mixed-reality tombstone archive, Banda Aceh, Indonesia

**Contributors**

- IOE-TU—Sushant Chalise, Santosh Giri
- Keio—Alinuer Yimin, Eliko Akashi, Goki Miyakita, Keiko Okawa
- UB—Agung Setia Budi, Eko Setiawan
- USK—Maya Fitria, Rahmad Dawood

---

## 1. Introduction

This guideline sets out the basic principles for collecting, documenting, and registering cultural-resource data within the DHASH (Digital Humanities Asia/And Science Hub) platform. DHASH is built on the premise that digitization is not merely a technical process of capturing data, but also a process of cultural interpretation and knowledge creation, sharing, and mutual understanding. It therefore values the narratives, contexts, and people behind each object as highly as the digital files themselves.

Designed to support participation by a wide range of actors, including researchers, university students, partner institutions, and local communities, the framework enables sustainable, collaborative data collection across diverse heritage contexts in the Asia-Pacific region (APAC). It is positioned as a general draft guideline, intended to be adapted into local guidelines that reflect each site's culture, history, and customs.

Informed by three pilot projects, launched in 2024 and still ongoing, covering a stone monument (USK), a built monument (UB), and an intangible musical tradition (TU), the guideline demonstrates that a single framework can accommodate diverse forms of cultural heritage.

These pilots also reveal a common documentation lifecycle, including preparation, acquisition, processing, archiving, and sharing, despite requiring different tools, expertise, and ethical safeguards. They highlight the importance of a shared framework that is sufficiently flexible to accommodate local contexts and practices, making local adaptation a fundamental design requirement of DHASH.

## 2. Background and Concept

DHASH aims to build a Community-Centric Digital Humanities Platform for the cultural resources of APAC, with the lived narratives of local societies at its core. Rather than relying on Western-centric digital-archive models, DHASH pursues an "APAC-originated" platform rooted in the region's cultural diversity and local knowledge systems, and community perspectives.

In the digitization of cultural resources, recording and preservation alone are not enough. Comprehensive documentation must also capture the community's perspective, the cultural context, and the historical background, and the relationships that give meaning to cultural resources. Accordingly, this guideline gives equal importance to technical data-collection methods and to the recording and sharing of this contextual information.

This document is intentionally designed as a general guideline. Given the diversity of cultures, histories, social practices, and heritage types across APAC, no single methodology can adequately represent all contexts. Instead, it provides a common framework for local adaptation, enabling each site to develop its own guideline reflecting its cultural and community context.

In this way, DHASH seeks to balance interoperability with local relevance, enabling cultural resources to be documented, preserved, and shared while respecting the diversity of communities across APAC.

![The DHASH documentation lifecycle](images/fig_lifecycle.png)
*Figure 1. The DHASH documentation lifecycle shared by all three pilots, adapted from the ALLEA FAIR data lifecycle for the humanities (ALLEA 2020).*

## 3. Purpose

This guideline is intended to:

- present a standard approach to collecting and organizing cultural-resource data;
- establish a data-collection process designed for participation by diverse actors;
- promote documentation that reflects the perspective of the local community;
- enable smooth registration and sharing of data on the DHASH platform.

## 4. DHASH Data Collection Principles

Five principles underpin every stage of work on DHASH. The pilot projects showed that all five are needed in practice.

### 4.1 Community-centric: research with communities, not on them

The community is the subject of the work, not its object. Close collaboration with local stakeholders is essential: without it, access to knowledge, sites, and consent cannot be secured. In the pilots, USK worked with MAPESA (Masyarakat Peduli Sejarah Aceh, a volunteer community organization dedicated to caring for Aceh's historical remains) and BPK Wilayah I (Balai Pelestarian Kebudayaan Wilayah I, the regional Cultural Preservation Office of Indonesia's Ministry of Culture, covering Aceh) to access restricted burial sites and local historical knowledge; UB collaborated with the Centre for Cultural Preservation Region XI and local authorities; and TU partnered with the UNESCO Nepal Cultural Unit and the Gandharva community, whose heritage the Sarangi represents. Consent, attribution, and benefit-sharing must be ensured for the communities involved.

### 4.2 3D-centered, multimodal documentation

Three-dimensional and spatial capture should anchor documentation, complemented by images, audio, video, and text. This does not mean a resource must be natively three-dimensional: what matters is that it can be documented in, or converted into, a 3D or spatial digital artifact. "3D" is therefore interpreted broadly: a photogrammetric temple model (UB), a scanned tombstone combined with a 360° VR scene (USK), and even the spatial-tonal capture of an instrument's sound (TU) are all multimodal records of a resource that a single medium could not fully convey.

### 4.3 Narrative documentation: Metadata + Paradata

Every decision and discussion during the process should be recorded with its reasoning and its date. The "how," "why," and "when" of digitization matter as much as the "what": physical artifacts deteriorate and evolve over time, so each capture and each decision must be anchored to the moment it was made. Narrative documentation captures the internal discussions, trade-offs, and cultural context that are invisible in the final file but essential for reinterpretation, transparency, and long-term understanding. In the metadata literature this process-side record is known as *paradata*, the documentation of the digitisation process itself (see Section 10), and DHASH treats it as an integral layer of documentation. In this sense, digitization is itself a form of storytelling, and should be treated with corresponding care.

### 4.4 Asia-Pacific cultural diversity

Methods and metadata should be adapted to the resource, not the other way around. A standard imposed from outside can misrepresent local meaning, as TU found when traditional Nepali note names such as "AROHA" conflicted with the international C–D–E system, and when recording notes outside the customary scale ran against folk-music convention. The framework provides shared structure; local guidelines supply the culturally accurate detail.

### 4.5 Open Science: FAIR + CARE

Data, methods, and outputs should be shared openly and reusably. All three pilots published under open licenses (Creative Commons CC BY 4.0 for the visual archives; GNU GPL for the TU plugin source code) and created public websites. Openness includes transparent, machine-readable metadata, without which archived objects remain effectively invisible and inaccessible.

At the same time, openness is balanced with community rights. DHASH pairs the FAIR principles (Findable, Accessible, Interoperable, Reusable) with the CARE principles for community-oriented data governance (Collective benefit, Authority to control, Responsibility, Ethics), so that making data open does not override a community's right to govern its own heritage (see Section 11).

## 5. Who This Guideline Is For

Target audience: This guideline is primarily intended for students and faculty at SOI partner universities, who are expected to lead the documentation and digitization of cultural resources.

As DHASH expands, it is intended to be extended to a broader range of stakeholders, including cultural institutions and local community members, each contributing to cultural-resource documentation in different ways, as outlined below.

| Audience | How they use this guideline |
|---|---|
| Researchers | Frame research design, ensure methodological rigor and transparent documentation. |
| University students | Learn hands-on digitization skills; act as ambassadors who carry the practice forward. |
| Partner universities | Adapt the general guideline into a local guideline for their site and heritage type. |
| Cultural institutions | Provide expertise, historical records, access permissions, and stewardship. |
| Community members | Give consent, contribute narratives and context, and share in the benefits of the archive. |
| Creative practitioners | Integrate digital artifacts into new creative, educational, or commercial work (e.g., music production, exhibitions, tourism), under the applicable licenses and community agreements. |

**It provides guidance on:**

- selecting cultural resources;
- collecting digital data (3D, image, audio, video);
- documenting narratives and context;
- describing data with metadata;
- addressing ethics and community consent; and
- registering and sharing materials on the DHASH platform.

## 6. Types of Cultural Data in DHASH

DHASH accommodates several complementary data types. Most resources are documented through a combination of them rather than a single format.

| Data type | Description | Pilot example |
|---|---|---|
| 3D data | Scanned or photogrammetric models of objects and structures (e.g., .glb, .obj). | UB temple models; USK scanned tombstones |
| Image | High-resolution stills capturing texture, inscriptions, and detail; 360° imagery. | USK Insta360 VR scene; UB handheld texture shots |
| Audio | Lossless recordings of intangible sonic heritage. | TU Sarangi note library (.wav) |
| Video | Moving-image records of technique, process, and context. | TU tuning/playing demo; UB capture process |
| Narrative documentation | Historical, cultural, and process context tied to each object. | USK tombstone histories; cross-site method notes |
| Basic information | Core descriptive fields: name, GPS location, date, creator, etc. | All sites (metadata schema) |

## 7. Selecting Cultural Resources

Selection involves value judgements and should be made together with the community. The pilots suggest a consistent set of criteria:

- **Cultural and historical significance.** Prioritize resources that carry social, political, or religious narrative value, as with the Aceh royal tombstones, whose inscriptions document the spread of Islam in Nusantara.
- **Preservation urgency.** Favor resources threatened by weathering, climate, or human activity. UB's temples (from AD 760 onward) and many tombstones already show erosion, discoloration, and cracking.
- **Risk of loss of living knowledge.** Intangible heritage may be endangered by the decline of its practitioners. TU prioritized the Sarangi precisely because the tradition, passed down within specific families, is fading.
- **Expert and community input.** Use specialist assessment to judge condition and value, and let stakeholders shape priorities, as USK did with MAPESA and BPK Wilayah I.
- **Feasibility.** Confirm that access, permissions, logistics, and the available technology make high-quality capture realistic within the project timeline.

**Record the selection reasoning.** The rationale for selecting (or deferring) each resource (who proposed it, which criteria applied, who was consulted, and why it was prioritized) should itself be documented and kept as part of the resource's paradata (see Section 10), so that selection remains transparent and can be revisited as circumstances change.

A self-assessment sheet based on these five criteria is provided in [Appendix A](#appendix-a-cultural-resource-selection-self-assessment-sheet), with a fill-in Word version available in the [appendix/](appendix/) folder.

## 8. Data Collection Methods

This section gives medium-specific, field-tested procedures drawn from the three pilots. Treat them as adaptable templates; always run trials and tune the method to the specific object, site, and equipment. The procedures are worked examples: the devices and software named are placeholders for any equivalent tool, and each numbered sequence should be read as a general pattern (prepare and plan, capture systematically with sufficient coverage and overlap, verify on site, back up immediately) to be adapted to local equipment and conditions.

Because DHASH is 3D-centered, two capture routes are described in full, close-range 3D scanning and photogrammetry, followed by audio recording as a supplementary method for intangible sonic heritage. The two 3D routes are complementary and can be combined on the same resource.

| 3D capture route | Best suited for | Pilot | Typical equipment |
|---|---|---|---|
| Close-range 3D scanning | Movable or human-scale objects requiring fine surface detail: tombstones, statues, inscriptions, artefacts. | USK | Handheld 3D scanner, laptop, portable power, sunshade |
| Photogrammetry | Buildings and large monuments; fragile or restricted structures where non-contact aerial coverage is needed. | UB | Drone with camera; handheld mirrorless camera for detail and fill-in |

![Two 3D digitization routes and the supplementary audio workflow](images/fig_routes.png)
*Figure 2. Two 3D digitization routes (USK scanning / UB photogrammetry) and the supplementary audio workflow (IOE-TU), converging on the DHASH platform.*

### 8.1 General preparation (all media)

1. Secure permissions and access from the relevant authorities and heritage bodies before any fieldwork.
2. Survey the site to identify key features, obstacles, fragile areas, and any sacred or restricted zones.
3. Plan the capture (flight paths, scan sections, note ranges) and choose a time/condition window that suits the medium.
4. Check and calibrate equipment; carry spare batteries and storage; confirm backup workflow.
5. Agree, in advance, the file-naming convention and the metadata to be recorded on site.

### 8.2 3D scanning of objects: USK (tombstones)

USK used a Creality CR-Scan Ferret 3D scanner for the tombstones and an Insta360 X3 camera for a 360° VR scene of the site. Outdoor stone scanning is highly light-sensitive, so timing and shading are critical.

1. Install the scanner software and connect the scanner; verify USB detection before fieldwork.
2. Prepare for mobility and shade: use portable power and a sunshade to prevent overheating and sensor glare.
3. Scan during soft light (early morning, late afternoon, or overcast) to avoid harsh shadows; run a quick test scan to confirm conditions.
4. Calibrate in the same lighting as the scan.
5. Capture at a consistent distance, working methodically around the object in manageable sections; use landmarks to aid later alignment.
6. Monitor continuously and reposition as light shifts; re-scan incomplete areas.
7. Post-process on site: merge, align, clean, fill holes, then save and export the model.

*For the 360° VR scene: mount the Insta360 on a tripod/monopod, shoot at the highest resolution (5.7K–8K), film during golden hours, keep subjects away from lens seams, stay out of frame, and export in a VR-ready format.*

| ![Field 3D scanning of a tombstone](images/usk_scanning.jpg) | ![Preparing 360-degree capture at the tombstone site](images/usk_site.jpg) |
|---|---|

*Figure 3. Handheld 3D scanning of a tombstone with live capture on the laptop (left), and preparing the 360° capture among the royal tombstones in Banda Aceh (right) (USK pilot).*

### 8.3 Drone photogrammetry of structures: UB (temples)

UB combined a drone-mounted camera with a handheld mirrorless camera. Flight planning must protect fragile architecture and respect sacred zones.

1. Pre-planning: obtain drone permissions, survey for obstacles (trees, wires), design a flight path covering vertical, oblique, and horizontal angles, and pick stable weather.
2. Drone setup: calibrate GPS/IMU, set a high-resolution camera (ISO, shutter, white balance to conditions), fully charge and carry spare batteries.
3. Image capture: fly automated, overlapping passes (60–80% overlap; e.g., a circular path shooting every 5 seconds), keep a consistent altitude for wide views and fly closer for carvings and inscriptions, covering domes, walls, and corners from multiple angles while avoiding shadows and reflections.
4. Safety and compliance: maintain line of sight, avoid sacred/restricted zones unless explicitly permitted, and follow local altitude and no-fly rules.
5. Post-flight: review on site for blur or gaps and back up immediately.
6. Ground-level fill-in: use a handheld camera for shadowed, intricate, or drone-inaccessible areas and detailed textures.
7. Prepare for modeling: organize images with systematic naming and metadata (location, date, angle) and confirm resolution/overlap meet photogrammetry requirements.

| ![Aerial drone photograph of Candi Badut](images/ub_drone_aerial.jpg) | ![Ground-level photograph of Candi Badut](images/ub_ground_detail.jpg) |
|---|---|

*Figure 4. Aerial drone capture (left) and ground-level detail photography (right) at Candi Badut, Malang (UB pilot).*

### 8.4 Audio recording of intangible heritage: TU (Sarangi) [supplementary]

TU recorded a professional, studio-built Sarangi tuned to G, played by maestro Bharat Nepali, at Mach Records Studio. The aim was a clean, authentic sample set for a VST plugin.

1. Choose an acoustically treated, soundproofed studio and a skilled session player; document the tuning method for future reference.
2. Plan the capture matrix: all 12 notes of the scale, with and without vibrato (gamak), at three dynamic levels, plus unique artefacts and two instrumental pieces.
3. Record with a Rode NT1-A condenser mic (low noise, wide tonal range), a Focusrite Scarlett 4i4 interface, and Beyerdynamic DT 770 Pro monitoring headphones; tune mic position and distance to the room and instrument by trial.
4. Capture into Ableton Live 12; also film the distinctive technique (the Sarangi is bowed and stopped with the fingernails) as a documentation video.

> **Why record variations.** Vibrato captures the instrument's expressive, emotional range; non-vibrato takes give a pure tone suited to teaching and technical reference; the three dynamic levels document how timbre changes with intensity. Expressive playing is partly subjective, so it is best documented as demonstration of the instrument's possibilities rather than as a fixed standard.

| ![Sarangi maestro recording in the studio](images/tu_session_player.jpg) | ![Team processing samples at the studio](images/tu_studio.jpg) |
|---|---|

*Figure 5. Maestro Bharat Nepali recording the Sarangi (left) and sample processing at Mach Records Studio (right) (TU pilot).*

## 9. Data Processing and 3D Reconstruction

Raw capture is only the starting point. This section walks through, step by step, how each pilot turned raw data into a finished, platform-ready model or sample set. As in Section 8, the pilot workflows are reference implementations of a general pattern (import and align, clean and optimize, texture, validate, export to a platform-compatible format), and the specific tools named (Blender, Meshroom, Metashape, Ableton Live) can be replaced by equivalents. Crucially, the rationale for what is kept, discarded, or corrected should itself be documented.

At every processing step, record the paradata (who did the work, when, with which tools and settings, and what decisions were taken), and treat each derivative produced along the pipeline (raw captures, meshes, texture sets, optimized web models) as a digital object in its own right, with its own metadata record and, where appropriate, its own licensing conditions (see Section 10).

### 9.1 Scanner route: from raw scans to 3D model (USK)

USK processed the tombstone scans in Blender, in the following sequence:

1. Import the scan files: navigate to the folder containing the exported scans and import them into the scene.
2. Align and merge: use the Transform tools (Move, Rotate, Scale) to align the scan pieces manually, using Snap for precise matching of overlapping points; then join all pieces into a single object.
3. Clean the model: remove noise, fill holes, and smooth surfaces.
4. Optimize: reduce the polygon count with the Decimate modifier without significantly affecting detail; recalculate normals to fix shading issues; apply transformations so the model is properly oriented.
5. Texture: create a UV map in the UV Editing workspace, build a material, and connect texture maps to the relevant nodes (Base Color, Normal); if texture maps must be generated from raw scan data, use Blender's Bake feature.
6. Validate: run the 3D Print Toolbox to check for non-manifold edges, intersecting geometry, or holes; inspect the model in Solid and Rendered views from all angles.
7. Export in a platform-compatible format (e.g., .glb), keeping the high-quality original for research and an optimized derivative for web display.

To build the companion 360° VR scene:

1. Export the 360° images from the camera in equirectangular format and organize them.
2. In Blender, delete the default objects and set the render engine (Eevee or Cycles).
3. Add a UV Sphere, invert its normals in Edit Mode, and scale it to form the environment.
4. In the Shading workspace, load the equirectangular image as an Image Texture and connect it to an Emission shader for even lighting.
5. Optionally insert 3D objects or annotations inside the sphere to enrich the scene.
6. Add a camera set to Panoramic → Equirectangular at the sphere's centre.
7. Render at high resolution (e.g., 4096 × 2048) and export as a VR-ready image or video.

![Unity editor showing tombstone AR model organization](images/usk_unity_ar.jpg)
*Figure 6. Developing the mixed-reality presentation in Unity: organizing the tombstone AR models and their descriptive panels (USK pilot).*

![Unity editor showing VR scene and 3D model library](images/usk_unity_vr.png)
*Figure 7. The interactive VR scene of the tombstone site in Unity, with the library of processed 3D tombstone models (USK pilot).*

### 9.2 Photogrammetry route: from photos to 3D model (UB)

UB reconstructed the temples with two photogrammetry tools, Meshroom (open-source) and Metashape (commercial), using the full drone-plus-handheld image set in both, and documented the comparison so future sites can choose with confidence.

#### (a) Meshroom workflow

1. Prepare the images: confirm high resolution, systematic naming, a single organized folder, 60–80% overlap, and full coverage of all angles.
2. Open Meshroom and drag-and-drop the image folder into the interface.
3. Check the default pipeline in the graph editor: Feature Extraction → Image Matching → Structure from Motion → Meshing.
4. Click Start and monitor progress: features are detected, points matched across overlapping images, the scene structure reconstructed, and a 3D mesh generated; make sure no stage fails.
5. Texture the 3D model once the mesh is generated.
6. Export to .obj (Meshroom cannot export the .glb format required by the Voyager viewer).
7. Post-process in Blender: import the .obj, apply the texture, retouch or crop the region of interest, and export to .glb.

#### (b) Metashape workflow

1. Import the photos by using Add Photos or dragging the folder into the project workspace.
2. Align Photos (Workflow menu), choosing alignment accuracy (e.g., Medium or High) to match your hardware; a sparse point cloud is created.
3. Build Dense Cloud, adjusting quality settings to the dataset size.
4. Build Mesh from the dense cloud, selecting the surface type (e.g., Arbitrary for complex geometry) and mesh density.
5. Build Texture, selecting a mapping mode (e.g., Generic or Adaptive Orthophoto) for photo-realistic surfaces.
6. Refine and export: clean noise and artefacts with the built-in tools, then export the final model as .glb for visualization in Voyager.

| Aspect | Meshroom (open-source) | Metashape (paid) |
|---|---|---|
| Cost / access | Free, open-source | Commercial license |
| Direct .glb export | No; export .obj, finish in Blender | Yes; exports .glb directly |
| Typical use | Budget-conscious, flexible pipelines | Streamlined, production workflows |

### 9.3 Supplementary: digitizing sound (TU)

As DHASH is 3D-centered, audio digitization is presented as a supplementary method; the TU pilot nevertheless offers a complete, reusable workflow for intangible sonic heritage:

1. Record clean source samples in an acoustically treated studio (see 8.4) so that noise is minimized at the source rather than repaired later.
2. Trim the session recordings in a DAW (Ableton Live 12) to isolate individual notes; here, one octave of the G-major scale, including naturals and sharps.
3. Remove unwanted artefacts: iZotope RX 11 (AI-assisted) eliminates the "first-touch" transient where the bow contacts the string, inaudible live but conspicuous in electronic production.
4. Verify visually with a logarithmic spectrogram to confirm the transient bursts are gone and the harmonic content is intact.
5. Name and file each sample with the structured convention (`[SessionID]_[Note]_[Articulation]_[VolumeLevel]_[Distance].wav`) and record its metadata.
6. Optionally, build a playable instrument: map the samples to MIDI notes and implement an ADSR (Attack, Decay, Sustain, Release) envelope in C++/JUCE, so the same samples can sound like a soft pad or a percussive pluck depending on genre.

### 9.4 Using AI tools responsibly

AI-assisted tools are already part of the DHASH toolchain: the TU pilot used AI-powered noise removal (iZotope RX 11), and photogrammetry, mesh cleanup, translation, and metadata suggestion increasingly rely on machine learning. DHASH supports the use of these tools under the following conditions:

1. **Document every AI use in the paradata**: the tool, its version, its purpose, and the steps it was applied to.
2. **Keep a human in the loop**: AI output must be reviewed and approved by someone who understands the cultural material, and the reviewer recorded.
3. **Distinguish enhancement from generation**: enhancement (noise removal, hole-filling, upscaling) must be clearly separated from generation (synthesized textures, extrapolated geometry, imagined reconstructions). AI-generated or AI-reconstructed content must never be presented as documentation, and any generated element must be labelled as such.
4. **Protect community rights**: do not submit culturally sensitive materials to third-party AI services without community consent, and check each tool's terms for whether uploaded data may be retained or used for model training (see Sections 11 and 12.3).

## 10. Metadata and Data Description

Metadata is what holds the archive together: without it, objects cannot be found, verified, coordinated among collaborators, or migrated to future platforms; a stable, systematic schema also protects an archive from obsolescence. The schema is not yet fully standardized across DHASH, so the fields collected by the pilots below should be treated as a working baseline to converge on.

Metadata should be designed into the workflow from the start ("FAIR by design") rather than added as a publication-time exercise after the assets are produced. Every record should also carry its own provenance: how, when, by whom, and on what sources the record was created or modified, so that changes remain traceable over time.

### 10.1 Metadata and paradata: two connected layers

DHASH distinguishes, and links, two layers of documentation:

- **Metadata** describes the cultural resource itself: its dating, authorship, technique, materials, dimensions, condition, and cultural significance.
- **Paradata** describes the digitisation process: the actors involved, the dates of each acquisition and processing step, the instruments and settings used, and the decisions taken during modelling, post-processing, and publication. This is the formal counterpart of DHASH's narrative documentation (Section 4.3).

Paradata also has a role in recording the limits of digitisation. Every step in the workflow involves decisions about what to capture and what to leave aside, and some dimensions of cultural meaning do not carry over into the digital object. Where this is known, for example when sensory qualities were not captured (Cameron 2007; Latour and Lowe 2011), when meaning depends on context or living practice (Taylor 2003; Ngata, Ngata-Gibson and Salmond 2012), or when participants chose not to share certain knowledge (Christen 2012), this can be noted in the paradata record. Recording an absence or restriction does not capture the missing dimension, but it makes clear what the digital object does and does not hold.

The two layers have different provenance, different update cycles, and may require different licensing conditions, so they should be kept distinct but connected. Likewise, each digital object generated across the workflow (raw captures, derived meshes, texture sets, optimized derivatives) should be treated as a first-class object with its own metadata record and, where appropriate, its own license.

![Diagram of metadata and paradata layers](images/fig_meta_layers.png)
*Figure 8. The two connected documentation layers, and the per-derivative record principle.*

### 10.2 Baseline descriptive fields

| Field | Notes |
|---|---|
| ID / Title | Unique identifier, using persistent identifiers (PIDs) wherever possible, and a human-readable title. |
| Creator / Contributors | Including session artists and community contributors. Write personal names in their original writing system, and add a persistent identifier (e.g., ORCID) for unambiguous identification. |
| Date & place of creation | Of the original resource and of digitization. |
| Language(s) | Language of the resource and language of each metadata record, declared with standard ISO 639 codes. |
| Description | Historical, cultural, and societal background and significance, ideally in the local language and English. |
| Keywords / Subject | Multilingual keywords; draw on multilingual vocabularies and thesauri (e.g., Wikidata) where possible. |
| Physical description | Structure, size, shape, and current condition (e.g., weathering). |
| Location / GPS | Current location and coordinates. |
| Format | File format(s) and technical specs; one record per derivative (raw, mesh, web-optimized). |
| Related resources | Links between originals, derivatives, translations, and companion records (e.g., VR scenes, demo videos). |
| Rights / License | e.g., CC BY 4.0; GPL for source code. May differ per derivative; record consent status alongside. |
| Provenance of the record | Who created or modified this metadata record, when, and based on what sources. |

### 10.3 Multilingual metadata

DHASH archives are inherently multilingual: resources, communities, and users span many APAC languages and writing systems. Following COAR's good-practice advice for multilingual repository content, contributors should:

- declare the language of the resource at item level, and the language of each metadata record, using standard ISO 639 language codes;
- use UTF-8 and the original alphabet/writing system wherever possible (Acehnese, Javanese, Nepali/Devanagari, Japanese, and so on); if transliteration is necessary, use recognised standards (e.g., ISO) and keep the original script alongside;
- write personal names in the writing system used in the source materials, paired with persistent identifiers for disambiguation;
- provide keywords in multiple languages, at minimum the local language and English, drawing on multilingual vocabularies to improve discoverability;
- when content is translated, record the translator, the translation relationship, and links between the original and translated records rather than overwriting one language with another;
- where the platform interface allows, offer the user interface in the native language(s) of the target community alongside English.

Multilingual support is a basic design requirement. An English (or other widely used language) version broadens reach, but the original-language record in its native script remains the authoritative one. Records should exist in parallel (local language plus English), with neither overwriting the other, and the DHASH platform should facilitate this parallel entry and display.

### 10.4 Medium-specific extensions

USK adds, for example, inscription text, inscription language and writing style, and (for Islamic tombstones) typological fields. TU maintains two linked tables, one for the instrument (tuning, accessories, colour, image/video) and one for the audio (instrument source, format, duration, bit rate, sample rate, number of channels, creation date), together with a structured file-naming convention:

```
[SessionID]_[Note]_[Articulation]_[VolumeLevel]_[Distance].wav → e.g., S01_G_Vibrato_Mid_Close.wav
```

A consistent naming convention like this makes files self-describing and dramatically simplifies sorting, retrieval, and verification. UB applied the same logic at folder level, organizing images by device and then by location.

### 10.5 From spreadsheets to interoperable data

The pilots, like most cultural heritage projects, record their metadata in spreadsheets. That is a legitimate starting point, but spreadsheets should be structured with future interoperability in mind: one row per object or derivative, consistent column names, controlled values rather than free text where possible, and explicit identifiers. Well-structured tables can later be mapped ("crosswalked") to standard schemas and Linked Data formats such as RDF, following documented workflows developed for GLAM collections.

> **Crosswalks are research decisions.** Mapping local fields to a standard schema involves interpretive choices about what a field means and what may be lost in translation. Record the mapping decisions and their reasoning as part of the project's paradata, so the transformation remains transparent, reversible, and reusable by other DHASH sites.

## 11. Ethics and Community Consent

Ethical responsibility in digital heritage work goes beyond compliance: it is a continuous practice that shapes every decision, from how we enter a site to how we publish what we find. The pilots reinforced this clearly: good intentions are not enough without structures that genuinely protect people, places, and the living cultures attached to them. Every decision (what to document, how to categorise it, who can access it, and on whose terms) reflects existing structures of power and, if left unexamined, risks reproducing them. This is especially true across the Asia-Pacific region, where many communities have long seen their histories shaped and interpreted by outside actors. Working ethically here means asking not just how to digitise, but for whom, and who decides.

This position aligns with current international practice in the digital humanities. The DARIAH #dariahTeach course *Social Justice in the Digital Humanities*, developed with DARIAH's working group on Ethics and Legality in the Digital Arts and Humanities (ELDAH), frames ethically aware digital scholarship around restorative values such as inclusion, responsibility, reparation, and healing, and stresses that projects involving marginalized or Indigenous communities demand heightened sensitivity to ethics, privacy, and intellectual property. Two complementary frameworks anchor this practice: the FAIR principles (Findable, Accessible, Interoperable, Reusable) for open, reusable data, and the CARE principles (Collective benefit, Authority to control, Responsibility, Ethics), which assert communities' right to govern data about their own heritage, a concept known as Indigenous (or community) data sovereignty. DHASH adopts both: FAIR governs how we share; CARE governs whether and on whose terms we share.

Ethical practice runs through every stage of the workflow. The pilots point to several recurring obligations:

- **Informed consent and stakeholder engagement.** Local communities, local historians, and cultural authorities are partners, not merely informants or data sources. This means involving them before planning begins, not after. Consent must be specific and ongoing: it covers what is captured, how it is stored, who can access it, and for what purposes. A signed form at the start is not a substitute for sustained, honest dialogue throughout.
- **Respect for sacred and restricted space.** Not every site should be documented, and not every part of a documentable site should be scanned. Some aspects carry spiritual or customary restrictions that digital access would violate just as much as physical trespass. Flight paths, scan positions, and access routes should be designed with those boundaries in mind from the start, and where contact-free methods such as drones or photogrammetry reduce physical interference with fragile or restricted areas, they should be preferred.
- **Legal and regulatory compliance.** Permits for drone operations, photography, and site access vary significantly across the region and must be secured in advance. Heritage-conservation laws are complex; consulting legal experts is essential to avoid inadvertently undermining the protections that exist.
- **Honest representation and the limits of the copy.** A digital surrogate extends but does not replace the original. TU's work with the VST was explicit about this: the system can evoke the atmosphere of Gandharva music, but it cannot replace the practice. Overstating what a digital surrogate can do risks misrepresenting the original, enabling extractive commercialization, and ultimately undermining the communities we intend to support.
- **Rights, attribution, and benefit-sharing.** When copyright and access rights are unresolved, as for the Gandharva community, the appropriate response is caution. Proceeding conservatively (e.g., a demo release) until proper representation is established and formal agreements are in place is the responsible course. Any long-term use of community heritage materials should include clear attribution and, where appropriate, mechanisms for the community to benefit from that use.

These aspects reflect what the pilots navigated and found important to share in reflection. Data ownership was a central concern throughout: not just a technical matter, but something with real consequences for how communities govern their own heritage, innovate on top of it, and articulate identity through it, contributing to a growing conversation among researchers, practitioners, and communities worldwide. Following the FAIR and CARE principles guided how materials were collected, categorised, stored, interpreted, and made expandable over time. Whose interpretation matters, who creates knowledge, and who controls access are questions we kept present at every stage as ongoing responsibilities. In that spirit, the pilots aimed to be responsible actors for the communities we partnered with, grounding each decision in respect and care.

> **Practical resources.** For teams preparing consent and rights procedures, the DARIAH/ELDAH ecosystem offers directly usable tools: the ELDAH Consent Form Wizard generates GDPR-compliant consent forms for research and events; the *Social Justice in the Digital Humanities* "Toolkit" unit collects resources on consent and licenses, data ethics, identity and accessibility, and ethical research practices; and Mukurtu CMS demonstrates how a platform can implement community-defined, graduated access to Indigenous cultural heritage.

With deeper and further practice, new ethical challenges will emerge. The goal of this guideline is to keep addressing those challenges, reflect on our practice, and share the exploration of how to do ethical digitisation.

## 12. Data Organization, Storage, Sharing, and Access

Managing the large volumes produced by 3D scanning, high-resolution imagery, and audio is a challenge common to every project. A clear organization and storage plan should be defined before collection begins.

### 12.1 Organization and storage

- Centralize capture on a dedicated device, then transfer to processing machines; back up to secure external storage and cloud (e.g., Google Drive/Cloud).
- Organize systematically (UB by device then location; TU by session and recording type), using the agreed naming convention throughout.
- Keep high-quality originals for research while preparing optimized derivatives for public display.

### 12.2 Sharing and access

All three pilots published openly and built public access points: USK's histech.id (English and Indonesian) with interactive 3D and VR; UB's Malang Cultural Heritage site with a map and 3D viewers; and TU's hosted demo plus a GitHub repository for the plugin and source code. Visual archives use CC BY 4.0; the TU source code uses GPL.

Licenses and access levels should be decided together with the community concerned rather than applied by default, including, where culturally appropriate, graduated or restricted access for sensitive materials, applying CARE alongside FAIR (see Section 11).

> **Access is more than visibility.** Users must be able to find and meaningfully interact with resources, which depends on rich metadata and on offering content in both local and international languages so the archive reaches beyond its immediate community. Multilingual metadata practice (Section 10.3), covering language declarations, original scripts, and multilingual keywords, is what makes non-English content discoverable to aggregators and search engines rather than invisible to them.

### 12.3 Handling sensitive data

Not all data can or should be equally open. In DHASH's context, sensitive data typically includes: culturally restricted knowledge (sacred imagery, ritual detail, materials a community shares only under conditions) and personal data of contributors and community members (names, faces, contact details, consent records). Practical measures:

- **Classify sensitivity at collection time**, together with the community, and record the classification in the metadata (see the rights/consent fields in Section 10.2).
- **Apply graduated access**: an open derivative for public sharing, restricted originals for approved research, and community-only materials where required (cf. the Mukurtu-style access levels noted in Section 11).
- **Store consent forms and personal data separately** from the public archive, under access control; never commit them to public repositories.
- **Review every item against these rules before publication**, as part of the final verification step in Section 13.

General rules, however, do not cover every situation: some materials call for individual, case-by-case handling. The TU pilot is an instructive example: questions around recording and publishing the Sarangi performance were resolved through close, sustained communication with the performer and his community, until an agreement both sides trusted was reached. When a resource requires this kind of individually negotiated handling, document the process and the agreement (as part of the paradata and consent records), and share it with the DHASH community: such examples will be added to future versions of this guideline as case studies, so that future revisions reflect actual practice.

## 13. Uploading Data to the DHASH Platform

### 13.1 The platform at a glance

The DHASH platform is currently designed and developed by the team at Keio University. In the current version, uploading data to the platform and editing content on it are handled by the Keio team: partner sites prepare their materials following the checklist in 13.2 and hand them over for registration. A separate, more detailed platform manual will follow as the platform matures.

Although contributors do not need to operate the platform themselves, it helps to know what it is built on. The platform adopts open-source software and open technical standards so that DHASH data remains interoperable and portable rather than locked into a proprietary system:

- **Voyager**: the Smithsonian's open-source web viewer for interactive 3D models (glTF/.glb); DHASH 3D models are displayed through it.
- **IIIF (International Image Interoperability Framework)**: a set of open APIs for delivering high-resolution images (and audio/video) over the web, enabling deep zoom, annotation, and viewing of DHASH images in any IIIF-compatible viewer across institutions.
- **TEI (Text Encoding Initiative)**: an XML-based standard for encoding textual sources, used for transcriptions of inscriptions, narratives, and other text materials so their structure and meaning stay machine-readable.
- **LOD (Linked Open Data)**: metadata is published as machine-readable linked data using standard vocabularies, allowing DHASH records to be referenced from and connected to global knowledge bases such as Wikidata (see Section 10.5).
- **Omeka (Omeka S)**: an open-source publishing platform for digital collections with structured, linked metadata, underpinning collection presentation.

**Low-bandwidth access is a core design requirement.** Network conditions vary widely across the APAC region, and an archive that only works on fast connections would exclude many of the communities DHASH serves. The platform therefore serves lightweight interfaces and optimized derivatives (progressively loaded IIIF image tiles and compressed web models rather than full-resolution originals), so that browsing and viewing remain practical over constrained connections, in keeping with SOI Asia's long-standing mission of making education and research resources accessible under limited network conditions. For 3D models, the viewer holds multiple quality levels per object (e.g., a 1–2 MB low-poly version alongside the standard ~8 MB model) and automatically delivers the lightweight version to slow connections and data-saver browsers.

### 13.2 Registration checklist

When registering a resource on DHASH, contributors should:

1. confirm the resource is processed, validated, and exported in a platform-compatible format (e.g., .glb for 3D, .wav for audio);
2. complete the baseline metadata fields and any medium-specific extensions;
3. declare the language(s) of the resource and of the metadata (ISO 639), and attach persistent identifiers for the resource and its contributors;
4. attach narrative documentation and paradata (historical context, process notes, and the reasoning behind key decisions);
5. specify the license and any access conditions;
6. link related derivatives (e.g., optimized web models, VR scenes, demo videos) to the master record;
7. verify that all links, attributions, and consents are in place before publishing.

## 14. Challenges and Lessons Learned

Synthesizing the three pilots, recurring challenges cluster into three areas, each with practical responses.

| Challenge area | What it looked like | How sites responded |
|---|---|---|
| Technology & skills | Demanding 3D/audio tools; complex geometry; high data volume; equipment limits. | Training sessions, repeated trials, multi-angle capture, high-capacity storage, spare batteries, handheld fill-in. |
| Missing source knowledge | Undocumented tombstones; declining living tradition; conflicting note systems. | Expert consultation (MAPESA, BPK, UNESCO, ethnomusicologist); strong player–engineer communication. |
| Transparency & metadata | Need to justify every decision; large metadata volumes. | Systematic metadata schema; recorded reasoning; standardized naming. |

The shared lessons are consistent: communication and community involvement are decisive; technology choice and skill determine quality; and digitization is inherently multidisciplinary, requiring respectful collaboration across academia, government, communities, technical experts, and legal and conservation specialists.

## 15. Expected Outputs and Outcomes

### 15.1 Outputs

- Practice of digital recording and preservation of cultural resources by local actors.
- Systematic collection, organization, and accumulation of cultural-resource data.
- Sharing and use of data on DHASH for education, research, and tourism.
- Digital archives that reflect local narratives and cultural context.

### 15.2 Outcomes

- A resilient society in APAC grounded in its cultural resources.
- Community-led inheritance and active use of cultural heritage.
- Knowledge co-creation through collaboration between academia and local society.
- Open-science-based sharing and reuse of cultural data.
- Sustained, continuous accumulation of data and embedding of practice.

## 16. Future Development and Sustainability

Sustainability rests on people, technology, and transparency. Engaging students builds a continuous pool of skilled practitioners and cultural-heritage ambassadors, while scalable, cloud-based systems support growing data and access needs. Long-term durability also depends on a stable and well-structured metadata scheme, which enables data to remain usable and transferable across changing technologies.

The framework is deliberately replicable. The pilots already point to extensions (more temples and tombstones, permanent repositories, richer interactive interfaces, and additional instruments such as the tungna), and the same workflow can be applied to other SOI Asia community. Each site is encouraged to take this general guideline and develop it into a local version that preserves the shared structure while reflecting its own cultural context.

![Workshop session at Tribhuvan University](images/tu_workshop.jpg)
*Figure 9. Capacity building in practice: the three-day audio-plugin development workshop (C++/JUCE) at IOE-TU that prepared the Sarangi project team.*

## References

1. ALLEA Working Group E-Humanities (2020). Sustainable and FAIR Data Sharing in the Humanities: Recommendations of the ALLEA Working Group E-Humanities. Berlin: ALLEA. https://doi.org/10.7486/DRI.tq582c863
2. Barzaghi, S., Bordignon, A., Gualandi, B., Heibi, I., Massari, A., Moretti, A., Peroni, S., & Renda, G. (2024). A Proposal for a FAIR Management of 3D Data in Cultural Heritage: The Aldrovandi Digital Twin Case. Data Intelligence, 6(4), 1190–1221. https://doi.org/10.3724/2096-7004.di.2024.0061
3. Cameron, F. (2007). Beyond the Cult of the Replicant—Museums and Historical Digital Objects: Traditional Concerns, New Discourses. In F. Cameron & S. Kenderdine (Eds.), Theorizing Digital Cultural Heritage: A Critical Discourse (pp. 49–75). Cambridge, MA: MIT Press. https://doi.org/10.7551/mitpress/9780262033534.003.0004
4. Carroll, S. R., Garba, I., Figueroa-Rodríguez, O. L., Holbrook, J., Lovett, R., Materechera, S., Parsons, M., Raseroka, K., Rodriguez-Lonebear, D., Rowe, R., Sara, R., Walker, J. D., Anderson, J., & Hudson, M. (2020). The CARE Principles for Indigenous Data Governance. Data Science Journal, 19(1), 43. https://doi.org/10.5334/dsj-2020-043
5. Christen, K. (2012). Does Information Really Want to Be Free? Indigenous Knowledge Systems and the Question of Openness. International Journal of Communication, 6, 2870–2893.
6. COAR Task Force on Supporting Multilingualism and non-English Content in Repositories (2023). Good Practice Advice for Managing Multilingual and non-English Language Content in Repositories, Version 2. Confederation of Open Access Repositories (COAR). https://doi.org/10.5281/zenodo.10053918
7. Council of Europe (n.d.). Understanding the Impact of Digitisation on Culture. https://www.coe.int/en/web/culture-and-heritage/culture-and-digitisation (accessed 31 August 2026)
8. DARIAH-EU Working Group ELDAH (2020). DARIAH ELDAH Consent Form Wizard (CFW). https://consent.dariah.eu (accessed 31 August 2026)
9. Huurdeman, H., & Piccoli, C. (2021). 3D Reconstructions as Research Hubs: Geospatial Interfaces for Real-Time Data Exploration of Seventeenth-Century Amsterdam Domestic Interiors. Open Archaeology, 7(1), 314–336. https://doi.org/10.1515/opar-2020-0142
10. Khan, I. R., Jadresin Milic, R., Su, B., & Vadász, V. (2024). Learning from practice in the digital age: ‘Digitalisation of heritage in New Zealand.’ Architectural Science Review, 67(6), 503–517. https://doi.org/10.1080/00038628.2024.2371057
11. Latour, B., & Lowe, A. (2011). The Migration of the Aura, or How to Explore the Original through Its Facsimiles. In T. Bartscherer & R. Coover (Eds.), Switching Codes: Thinking through Digital Technology in the Humanities and the Arts (pp. 275–298). Chicago: University of Chicago Press. https://doi.org/10.7208/9780226038322-017
12. Moretti, A. (2026). Semantic Data Enhancement of Galleries, Libraries, Archives, and Museums: A Metadata Crosswalk Workflow Blueprint. Doctoral dissertation, University of Bologna / University of Helsinki. Dissertationes Universitatis Helsingiensis 322/2026. http://hdl.handle.net/10138/633681
13. Ngata, W., Ngata-Gibson, H., & Salmond, A. (2012). Te Ataakura: Digital Taonga and Cultural Innovation. Journal of Material Culture, 17(3), 229–244. https://doi.org/10.1177/1359183512453807
14. Pierce, R. (2024). Sustainability and Swedish Women’s History: Digitizing Photographs from the KvinnSam Archives. Digital Humanities Quarterly, 18(3). https://www.digitalhumanities.org/dhq/vol/18/3/000746/000746.html
15. Schreibman, S., Kuzman Šlogar, K., Ping Huang, M., & Scholger, W. (Eds.) (2024). Social Justice in the Digital Humanities. #dariahTeach open educational resource, DARIAH-EU. https://teach.dariah.eu/course/view.php?id=82 (accessed 31 August 2026)
16. Schreibman, S. (2025). Social Justice in the Digital Humanities: A #dariahTeach course. DARIAH Spotlight Publication, March 2025. https://www.dariah.eu/activities/spotlight/social-justice-in-the-digital-humanities-a-dariahteach-course/
17. Sotirova, K., Peneva, J., Ivanov, S., Doneva, R., & Dobreva, M. (2012). Digitization of Cultural Heritage – Standards, Institutions, Initiatives. In K. Ivanova, M. Dobreva, P. Stanchev, & G. Totkov (Eds.), Access to Digital Cultural Heritage: Innovative Applications of Automated Metadata Generation (pp. 25–67). Plovdiv: Plovdiv University Publishing House “Paisii Hilendarski”.
18. Taylor, D. (2003). The Archive and the Repertoire: Performing Cultural Memory in the Americas. Durham, NC: Duke University Press.
19. Wilkinson, M. D., Dumontier, M., Aalbersberg, I. J., et al. (2016). The FAIR Guiding Principles for scientific data management and stewardship. Scientific Data, 3, 160018. https://doi.org/10.1038/sdata.2016.18
20. Zerbi, A., & Mikolajewska, S. (2022). Digitization of Cultural Heritage: The Farnese Theatre in Parma. In F. M. Ugliotti & A. Osello (Eds.), Handbook of Research on Implementing Digital Reality and Interactive Technologies to Achieve Society 5.0 (pp. 416–447). Hershey, PA: IGI Global. https://doi.org/10.4018/978-1-6684-4854-0.ch018

## Appendix A. Cultural Resource Selection Self-Assessment Sheet

*Appendix to Section 7 (Selecting Cultural Resources) · shared score anchors for consistent assessment*

Selection is itself a value judgement and should be made with the community, not for it. This sheet turns the five criteria of Section 7 into a 1–10 self-assessment: score each criterion together with community representatives, plot the scores on the pentagon radar chart, and record the reasoning.

> 📄 A fill-in Word version of this sheet is available at [appendix/DHASH_Appendix_Selection_Sheet_v1.0.docx](appendix/DHASH_Appendix_Selection_Sheet_v1.0.docx).

### A.1 Resource information

| Field | Entry |
|---|---|
| Resource name/type | |
| Proposed by | |
| Assessed with (incl. community participants) | |
| Date of assessment | |

### A.2 Scores (1 = low / 10 = high)

| Criterion | Guiding question (from Section 7) | Score |
|---|---|---|
| Cultural and historical significance | Does the resource carry social, political, or religious narrative value — as with the Aceh royal tombstones, whose inscriptions document the spread of Islam in Nusantara? | /10 |
| Preservation urgency | Is the resource threatened by weathering, climate, or human activity? UB's temples (from AD 760 onward) and many tombstones already show erosion, discoloration, and cracking. | /10 |
| Risk of loss of living knowledge | Is intangible heritage endangered by the decline of its practitioners? TU prioritized the Sarangi precisely because the tradition, passed down within specific families, is fading. | /10 |
| Expert and community input | Have specialists assessed condition and value, and are stakeholders shaping priorities, as USK did with MAPESA and BPK Wilayah I? | /10 |
| Feasibility | Do access, permissions, logistics, and the available technology make high-quality capture realistic within the project timeline? | /10 |

### A.3 Plot your scores

![Blank pentagon radar chart for plotting the five scores](images/radar_selection.png)

Mark each score on its axis and connect the five points.

**How to read the shape.** There is no pass/fail threshold: the pentagon's shape is a discussion tool. A resource with high urgency but low feasibility signals "secure partnerships, permits, or funding first"; low community input signals "consult before deciding" rather than "reject."

### A.4 Reasoning

| Criterion | Notes / evidence |
|---|---|
| Cultural and historical significance | |
| Preservation urgency | |
| Risk of loss of living knowledge | |
| Expert and community input | |
| Feasibility | |

### A.5 Additional information

You may optionally include images or other media in this section.
