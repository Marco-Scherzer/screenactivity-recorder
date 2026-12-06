<p align="center">
  <img src="Ultraworse-Software-Logo0.jpg" width="200">
</p>

<p align="center">
  <strong>Ultraworse Software — Legal Information</strong><br>
  All logos, templates, and documents associated with this work are protected by copyright.<br>
<p align="center">
  <img src="Ultraworse-Software-Logo0.jpg" width="200">
</p>

<p align="center">
  <strong>Ultraworse Software — Legal Information</strong><br>
  All logos, templates, and documents associated with this work are protected by copyright.<br>
  Exclusive author and owner: <strong>Marco Scherzer</strong> — All rights reserved.
</p>

<br>

## Screen Activity Recorder v1.0 preAlpha for Windows x64 and .screenactivity File Format Specification

### This release contains the following Defensive Publication–related files and documents:

- Screen-Activity-Recorder-v1.0-preAlpha-Windows-x64.zip 
sha256: 241c34200a34c04f84e8a69c2f146fad9ecd60b28773b5d43d6a2670ab05b090
System Requirements: Operating System: Microsoft Windows, Architecture: x64

- SPECIFICATION - ScreenActivity File Format, MSRec Recorder and Player - Version 1.2 - EN.md 
sha256: dd28cd9666bb0f80b5210729d63c0bb7e7bc584314b109fe556e8b81888a46c3

- SPECIFICATION - ScreenActivity File Format, MSRec Recorder and Player - Version 1.2 - EN.pdf
sha256: 347d4f01ee9b6a084e05b6f019d14125fed448306b4f16cc026d00a2efc4cd75)

- Defensive Publication License 1.0.txt
sha256: 7dcc2c17176c98468bfc69c5addb4b321aec5d76c60e7623a70d44b17102a3d4
- README.md
sha256: 37cc71a4b7c9a80b1f72902f9fa17b5dca759df2ee0d9b1bbd23994102cd677f

# ------------------------------------------------------------
## Defensive Publication License 1.0
------------------------------------------------------------

License author: Marco Scherzer
Licensor: Marco Scherzer
Project exclusive author: Marco Scherzer, hereinafter referred to as the "author".
Project exclusive owner: Marco Scherzer
Ideas, APIs, nomenclatures & architectures: Marco Scherzer
Copyright © Marco Scherzer. All rights reserved.
Contact Author/Owner/Licensor: fahrservices.1@gmail.com

Created entirely by the author from the very first second, this software (like all works created by the author)
is proprietary and protected by copyright law. This includes, without limitation:

- every class code
- any specification documents
- conceptual descriptions
- code implementations of concepts that did not exist before the author defined them
- all features, architectures, modular architectures
- templates, documents, and artwork or pictures forming part of the author's works

This software, its contents and its repository are a read-only disclosure for defensive publication.
It is not open source and is not intended for any form of use, public collaboration, or external contributions.

General public accessibility serves exclusively to:

- archive these works for proof-of-existence
- establish the state of the art
- prevent others from obtaining rights, patents, or utility models on this creation

Explicit Prohibitions include, without any limitation:

- Any non read-only interaction with this software, its contents, and its repositories is strictly prohibited.
- Any derivation or any use in any other contents and contexts is forbidden.
- Any form of copying, downloading (beyond local personal viewing for archival verification), mirroring, or redistribution is strictly prohibited.
- Any analysis for the purpose of building the same work another way ('Design-Around-Analysis') is strictly forbidden.

No other rights are provided.
Specific written exceptions are granted only to non-exclusive buyers – and solely through a separate, explicitly documented agreement.


Exceptions are listed in the following sections.

------------------------------------------------------------

1. Prior-Art Database Licensees (Patent Offices)

A strictly limited permission is granted to:

- official patent-examination systems
- recognized prior-art databases
- repositories operated by national or international patent offices

This permission exists solely to allow inclusion of this work as a read-only disclosure
mapped to the author's name for patent-examination and prior-art purposes.

No additional rights are granted.
All rights remain exclusively with the author.

------------------------------------------------------------

2. DOI (Digital Object Identifier) Registering Platform Licensees

A strictly limited permission is granted to DOI registering platforms
for DOI registration processes initiated by the author.

This includes metadata processing and all registration, publication and linking steps technically required for DOI assignment.

No additional rights are granted.
All rights remain exclusively with the author.

------------------------------------------------------------

Third-Party Libraries

If there are any third-party software libraries used in this work,
they are provided in subfolders.
These subfolders may be non-existent or empty if there is no use of any such libraries.
The licenses of any possibly used third-party libraries apply strictly,
exclusively and only to those libraries.
They do not extend to the author's works and do not grant any rights
of any kind in the author's works.

------------------------------------------------------------

Disclaimer
(just to complete this text section pro forma. This software is not yet available for download.)

This software is provided "AS IS", without any warranties of any kind, whether express or implied.
No guarantee is made regarding functionality, correctness, reliability, suitability for any purpose,
non-infringement, or the absence of defects.

The entire risk related to the installation, configuration, operation, and use of this software
remains solely with the user.

In no event shall the author be liable for any damages, including but not limited to
direct, indirect, incidental, consequential, special, exemplary, or punitive damages,
loss of data, loss of profits, business interruption, or any other losses
arising from the use or inability to use this software.

There is no obligation to provide support, updates, bug fixes, maintenance,
or continued development.
Use of this software is entirely at your own risk.

------------------------------------------------------------

Hohenneuffen, 04 December 2026

The Author and Owner
Marco Scherzer

## ------------------------------------------------------------

## SPECIFICATION

**SPECIFICATION**

**.screenactivity File Format, MSRec Recorder, MSRecPlayer, and MSRecExtractor**

*Version 1.2 · Implementation-aligned technical specification*

| **Status** | Complete revised edition aligned with the supplied current code baseline |
| --- | --- |
| **Reference date** | 2026-12-05 |
| **Current format** | Container Version 10; first frame Type 6; subsequent changed frames Type 9 |
| **Runtime** | Java 11; Swing/AWT; Robot screen capture; zlib/Deflate |
| **Normative source** | Supplied allFiles.txt containing MSRec.java, MSRecPlayer.java, and MSRecExtractor.java |
| **Author / rights holder** | Marco Scherzer Software Development |
**Copyright © Marco Scherzer Software Development. All Rights Reserved.**

This document describes a proprietary implementation. It is not an IETF publication and does not claim IETF consensus or standards-track status.

# Abstract
This document specifies the current ScreenActivity Version 10 container and the observable behavior of MSRec, MSRecPlayer, and MSRecExtractor. The current writer records full desktop samples, applies a configurable changed-pixel threshold and stability interval, writes the first accepted image as a hierarchical full state, and writes later accepted images as hierarchical deltas. Repeated delta leaves are referenced through an exact, collision-checked delta-layer dictionary. The document separates current normative behavior from historical compatibility and from explicitly future work.
# Status of this document
This is a private implementation specification. RFC-style organization, requirement words, terminology, binary grammar, security considerations, and conformance sections are used for precision. RFC 7322 is used only as a style reference. The supplied Java source remains authoritative when an accidental editorial conflict is found.
# Conventions and requirement language
The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, NOT RECOMMENDED, MAY, and OPTIONAL are to be interpreted as normative requirement terms within this private specification. Numeric multi-byte values are big-endian unless a clause explicitly states otherwise. uint8 and uint16 denote unsigned interpretations of one and two bytes respectively.
# Document scope
The specification covers the .screenactivity byte stream, recorder sampling and filtering, Version 10 full-state and delta coding, dictionaries, reader and extractor behavior, playback timing and navigation, configuration persistence, desktop capture, and user-visible lifecycle behavior. It does not specify audio, input-event capture, encryption, cryptographic authenticity, or a semantic model of applications.
# Implementation corrections relative to the supplied Version 1.1 document
The current writer emits container Version 10, not Version 8.

The first stored frame is Type 6, while later stored changes are Type 9 hierarchical deltas. The writer does not write every later image as a complete Type 6 tree.

Type 9 adds UNCHANGED, DELTA_DEFINITION, and DELTA_REFERENCE operations. Delta definitions contain a changed-pixel bit mask and the exact changed RGB values for one leaf region.

The stability default is 50 ms, is configurable from 1 through 60,000 ms, is shown in the GUI, and is persisted as recording.stabilityMillis.

After the threshold is first reached, the implementation waits until the configured interval has elapsed but does not compare the current sample against a copied pending image. The test is still against the last written image. Thus the current code implements a time gate after threshold detection, not a candidate-image stability equivalence test.

The player and extractor accept Versions 1, 2, 5, 6, 7, 8, 9, and 10. Type 9 is supported.

The extractor supports the Version 10 stream and is not limited to Version 7.

The configuration filename is screenactivity-recorder.properties and includes path, project name, frame rate, minimum changed pixels, and stability milliseconds.
# Table of contents
1. Architecture and data model

2. Capture and filtering

3. Container and frame envelope

4. Type 6 full-state coding

5. Type 9 hierarchical delta coding

6. Dictionary behavior

7. Recorder lifecycle and configuration

8. Reader, player, and extractor

9. Error handling, security, and performance

10. Conformance and future work

Appendix A. Binary grammar

Appendix B. Constants and defaults

Appendix C. Conformance checklist

Appendix D. Code-to-clause traceability

# 1. Architecture and data model
**ScreenActivity is a timestamped sequence of accepted opaque RGB desktop states.**
## Normative requirements
The system MUST treat captured image content as opaque pixel data and MUST NOT infer application semantics, keyboard events, mouse events, window titles, or user intent.

The file extension used by the recorder and file chooser is .screenactivity.

The current writer MUST write container Version 10.

The first accepted state MUST be independently decodable as a Type 6 full-state tree. Later accepted states MUST be written as Type 9 deltas against the immediately preceding written state.
## Implementation reality
MSRec owns capture, session state, persistence, the recording list, and tray controls. MsrcWriter owns threshold evaluation, timing-gate state, full-state and delta serialization, zlib compression, and writer dictionaries. MsrcReader and MSRecExtractor reconstruct image states. MSRecPlayer adds indexing, navigation, timed playback, zoom, panning, overlays, and notices.
## Interoperability and operational consequences
A compatible implementation may use different internal classes, but byte order, field order, state reconstruction, dictionary IDs, timestamps, accepted version set, and failure boundaries must remain observable-equivalent.
## Verification
Write a new file and verify that the header version is 10.

Verify that the first physical frame is Type 6 and the next accepted changed frame is Type 9.
# 2. Pixel model and losslessness
**The stored image is opaque 24-bit RGB reconstructed into Java ARGB with an opaque alpha channel.**
## Normative requirements
Each stored color MUST contain exactly eight bits each for red, green, and blue in R-G-B order.

Alpha MUST NOT be serialized by Types 1, 2, 3, 6, or 9. A reader MUST reconstruct decoded pixels with alpha 0xFF where an ARGB representation is used.

References MUST be accepted only after exact content comparison. Hash equality alone MUST NOT be treated as pixel equality.

Zlib/Deflate is lossless and MUST NOT change the uncompressed payload.
## Implementation reality
Robot capture is converted through BufferedImage.getRGB into int pixels. The writer emits the lower 24 bits as three bytes. Full-state references use two hash values only for lookup and confirm equality with Arrays.equals. Delta references likewise confirm both the bit mask and the color array with Arrays.equals.
## Interoperability and operational consequences
Losslessness applies to accepted captured states. It does not mean every scheduler sample is stored, because threshold and timing decisions can omit samples.
## Verification
Round-trip known RGB patterns including 0x000000, 0xFFFFFF, and mixed channel values.

Force hash candidates with unequal arrays and verify that they are not referenced.
# 3. Capture area and recorder masking
**The recorder captures one rectangular image covering the union of default graphics-device bounds.**
## Normative requirements
The capture width and height in the header MUST equal the dimensions of the union rectangle used for Robot capture.

Negative desktop origins MAY exist but are not stored separately; the container stores one contiguous matrix.

When the recorder window is showing, the writer input MUST replace the recorder window area, expanded by 32 pixels and clipped to the image, with pixels from the last written state.

No masking is possible before the first state because no previous written state exists.
## Implementation reality
screenBounds unions GraphicsDevice default-configuration bounds. getRecorderAreaWithinCapture converts the live window position into capture-relative coordinates and expands all sides by 32 pixels. maskAreaWithRecordedPixels copies the previous written pixels into the current sample before changed-pixel analysis and serialization.
## Interoperability and operational consequences
The mask prevents the recorder interface from creating new recorded differences when the interface is visible. It does not redact other windows and is not a privacy feature.
# 4. Scheduler and concurrency
**Capture is driven by one fixed-rate daemon scheduler and guarded against overlap.**
## Normative requirements
The configured rate MUST be in the range 0.1 through 20.0 frames per second.

The period MUST be max(1, round(1,000,000,000 / fps)) nanoseconds.

The initial capture delay MUST be 300,000,000 nanoseconds.

A capture tick MUST return without work if recording is inactive or if busy.compareAndSet(false,true) fails.

The busy flag MUST be cleared in a finally path.

Writer use, flush, replacement, and close MUST occur under writerLock.
## Implementation reality
The recorder uses a single-thread ScheduledExecutorService named msrc-capture. The busy guard is still meaningful for shutdown and callback overlap. The active writer is rechecked while holding writerLock so a scheduler callback cannot continue writing after pause or close has removed the writer.
## Interoperability and operational consequences
A late tick is skipped rather than queued as a second simultaneous full-screen operation.
# 5. Relevance threshold
**The pixel threshold is a count of exact per-position differences against the last written state.**
## Normative requirements
The configured minimum changed-pixel value MUST be clamped to at least 1 and MAY extend to Integer.MAX_VALUE.

The visible and persisted default MUST be 100 pixels.

If changedPixels is less than the configured threshold, the sample MUST NOT be written and pendingActive MUST be cleared.

If changedPixels is zero, the sample is not counted by FrameResult as an ignored external change. A positive below-threshold difference is counted as ignored.
## Implementation reality
createChangeMap scans the full image and builds an integral count map while also counting all changed positions. The comparison base is previousCapturedPixels, which changes only after a frame is successfully serialized. There is no hidden minimum threshold such as 4096.
## Interoperability and operational consequences
The integral map later gives O(1) changed-pixel counts for rectangular tree nodes, but creation of the map is linear in total image pixels.
# 6. Timing gate called stability
**The current implementation uses a threshold-triggered elapsed-time gate rather than a copied candidate-image stability comparison.**
## Normative requirements
The configured stability interval MUST be clamped to the range 1 through 60,000 milliseconds.

The visible and persisted default MUST be 50 milliseconds.

On the first sample at or above the threshold while pendingActive is false, the writer MUST set pendingActive=true, set pendingSince to that sample time, and write no frame.

While pendingActive is true and time-pendingSince is below the configured interval, the writer MUST write no frame.

When pendingActive is true and the interval has elapsed, the writer MUST serialize the complete current sample as a Type 9 delta against the last written image, using the current sample timestamp.

After a Type 9 write, pendingSince MUST be set to the current timestamp. pendingActive remains true until a later below-threshold sample clears it.
## Implementation reality
The code stores no pending pixel array and performs no second comparison against an original candidate. A changing video can therefore satisfy the timing gate as long as each observed sample remains at or above the threshold relative to the last written state. The term stability is a GUI and configuration name, but the exact semantics are the elapsed-time state machine above.
## Interoperability and operational consequences
This distinction is essential for accurate implementation. A replacement implementation that waits for pixel similarity to a candidate would behave differently and is not conformant to the current code.
## Verification
Set stability to 50 ms. Present an above-threshold sample, then another different above-threshold sample after 50 ms. Verify that the second current sample is written.

Present any below-threshold sample and verify that the pending gate is cleared.
# 7. File header
**Version 10 retains the extended header layout introduced for versions 8 and later.**
## Normative requirements
The header fields MUST be written in this order: MAGIC:int32, VERSION:int32, WIDTH:int32, HEIGHT:int32, FPS:float64, START:int64, BRANDING:modified-UTF, TIMEZONE:modified-UTF.

MAGIC MUST equal 0x4D535243, corresponding to ASCII MSRC.

VERSION MUST equal 10 for the current writer.

BRANDING MUST be written with DataOutputStream.writeUTF. TIMEZONE MUST be the string UTC+00:00 and MUST also be written with writeUTF.

The first frame MUST begin immediately after the second UTF field.
## Implementation reality
DataOutputStream makes all primitive multi-byte fields big-endian. Java modified UTF uses a two-byte unsigned length prefix and is not interchangeable with an arbitrary UTF-8 field without reproducing DataOutputStream semantics.
## Interoperability and operational consequences
Readers of Version 8 and later must derive dataStartPosition after reading both strings. Legacy accepted versions use the fixed 32-byte header position.
# 8. Frame envelope
**Every physical frame uses the same marker, index, timestamp, type, length fields, and compressed payload envelope.**
## Normative requirements
FRAME_MAGIC MUST equal 0x4652414D, corresponding to ASCII FRAM.

INDEX MUST be int64 and the current writer MUST increment it from zero for each physical frame written.

TIMESTAMP MUST be int64 milliseconds supplied from System.currentTimeMillis for the accepted current sample.

TYPE MUST be uint8.

RAW_LENGTH and COMPRESSED_LENGTH MUST be int32. COMPRESSED_LENGTH is the exact number of following bytes.

PAYLOAD MUST be a zlib-wrapped Deflate stream produced with Deflater.BEST_SPEED.

After inflation, the resulting byte count MUST equal RAW_LENGTH.
## Implementation reality
The writer builds an uncompressed payload in memory, closes the payload stream, deflates it, and writes the envelope followed by the compressed bytes. MSRec flushes the writer only when FrameResult.written is true. close also flushes before closing.
## Interoperability and operational consequences
The frame index is read but navigation is based on the reader-generated logical index. Type 7 may expand one physical frame into several logical steps for historical files.
# 9. Type 6 full-state tree
**Type 6 describes an entire image through a deterministic recursive quadtree-like subdivision.**
## Normative requirements
The Type 6 root MUST cover exactly WIDTH by HEIGHT.

Allowed operations are REFERENCE=1, SPLIT=2, and RAW=3.

SPLIT MUST divide w and h as w1=w/2, h1=h/2, w2=w-w1, h2=h-h1 and MUST encode children in top-left, top-right, bottom-left, bottom-right order.

RAW MUST contain uint16 width, uint16 height, then 3*w*h RGB bytes in row-major order.

A writer leaf is RAW when both width and height are at most 32 and no valid reference exists.

REFERENCE MUST contain one int32 full-state dictionary ID.
## Implementation reality
The first frame is Type 6 because no previous written pixels exist. encodeRegion tests an exact dictionary reference before deciding whether to split or emit RAW. Odd dimensions are fully covered by remainder widths and heights.
## Interoperability and operational consequences
Decoders must validate RAW dimensions and reference IDs before applying them.
# 10. Full-state dictionary learning
**Type 6 dictionary learning is implicit and deterministic.**
## Normative requirements
Each spatial tree region is keyed by width, height, hash A, and hash B.

The first unseen key MUST become a candidate if the candidate set is below 250,000 entries.

When the same key is encountered again and is not yet an ID, the exact region pixels MUST be stored if the 192 MiB pixel-memory budget permits.

The assigned ID MUST equal the dictionary list size before insertion.

Only a later occurrence can be encoded as REFERENCE.

Writer and reader learning traversals MUST be equivalent for any Type 6 frame.
## Implementation reality
The budget counts four bytes per stored int pixel, not the three serialized color bytes. Once a region is stored, rememberTree returns for that region and does not recurse into its children for that traversal. Exact Array equality is checked before a stored ID is used by the writer.
## Interoperability and operational consequences
The current Version 10 writer normally invokes this learning path only for the initial Type 6 frame. It still matters for decoding historical and valid streams containing multiple Type 6 frames.
# 11. Type 9 hierarchical delta tree
**Type 9 represents changes from the immediately preceding decoded pixel state.**
## Normative requirements
The Type 9 root MUST cover WIDTH by HEIGHT and MUST be applied to an already initialized pixel state.

Allowed operations are UNCHANGED=4, DELTA_DEFINITION=5, DELTA_REFERENCE=6, SPLIT=2, and RAW=3.

If a rectangular node contains zero changed pixels, the writer MUST emit UNCHANGED and no child payload.

If both axes are at most 32 pixels and the node contains changes, the writer MUST encode a delta leaf as a definition or reference.

Larger changed nodes MUST be split using the same dimensions and child order as Type 6.

RAW is a defensive fallback for a non-splittable changed region and contains complete RGB content for that region.
## Implementation reality
createChangeMap provides an integral image of changed positions relative to previousCapturedPixels. encodeDeltaRegion therefore avoids rescanning every pixel to count changes in every node. Empty branches become one-byte UNCHANGED operations, while only changed leaves carry changed-pixel information.
## Interoperability and operational consequences
Type 9 is lossless because unchanged pixels remain untouched and every changed position receives the exact current RGB value.
# 12. Type 9 delta definitions
**A delta definition stores the geometry-specific change mask and exact new colors for one leaf.**
## Normative requirements
DELTA_DEFINITION MUST begin with opcode 5 and an int32 ID.

The ID MUST equal the current delta-layer list size at definition time.

The definition MUST then contain uint16 width, uint16 height, uint16 maskLength, mask bytes, int32 colorCount, and colorCount RGB triplets.

maskLength MUST equal ceil(width*height/8) for streams emitted by the current writer.

Bit i is mask[i>>>3] bit (i&7), where i advances in row-major order.

Colors MUST appear in the same row-major order as set bits in the mask.
## Implementation reality
For every changed pixel in a leaf, encodeDeltaLeaf sets one mask bit and appends the current pixel lower 24-bit RGB value. Unchanged positions contribute neither a color nor a mask bit. The reader walks the mask, consumes one color for each set bit, and rejects missing or unused colors.
## Interoperability and operational consequences
A delta layer is not a complete tile image. It is a reusable transformation consisting of changed positions plus replacement colors for a leaf of fixed width and height.
# 13. Type 9 delta references
**A delta reference reuses a previously defined, byte-equivalent leaf transformation.**
## Normative requirements
DELTA_REFERENCE MUST begin with opcode 6 followed by one int32 ID.

The ID MUST identify an already defined delta layer.

The referenced layer width and height MUST equal the dimensions of the current leaf node.

Writer lookup MUST include width, height, mask length, color length, two hashes, and exact equality of both mask and color arrays.

Applying a reference MUST perform the same pixel replacements as applying its original definition.
## Implementation reality
DeltaKey hashes the mask and color arrays. deltaIds maps a key to one or more candidate IDs so collisions remain possible without corruption. findDeltaLayer resolves candidates through Arrays.equals for both arrays. The decoder applies the stored mask and colors at the present spatial leaf coordinates.
## Interoperability and operational consequences
The same change pattern and colors can therefore be reused at another leaf of the same dimensions, even though its absolute screen coordinates differ.
# 14. Delta-layer lifetime and memory behavior
**The current delta dictionary is session-long and has no explicit memory bound.**
## Normative requirements
Delta-layer IDs MUST be monotonically assigned from zero in definition order.

Delta definitions and references MUST remain valid until writer close or reader reset.

A reader reset for backward navigation MUST clear all delta layers and reconstruct them by decoding from dataStartPosition.

The current format contains no separate delta dictionary section and no eviction operation.
## Implementation reality
Unlike the full-state region dictionary, deltaLayers and deltaIds have no byte budget or candidate limit in the supplied code. Every distinct changed mask plus color sequence creates a new stored layer. For real video, small pixel differences can therefore keep creating new layers.
## Interoperability and operational consequences
This is an explicit current limitation, not an omitted requirement. A future bounded or externalized dictionary would require a new, precisely specified compatibility design.
# 15. Recorder session lifecycle
**A session owns one file and one writer across record and pause cycles.**
## Normative requirements
Start with no open session MUST create the date directory, a new Version 10 writer, and a new filename.

Pause MUST stop and clear the scheduler but MUST retain the writer, file, dictionaries, counters, and sessionOpen state.

Resume MUST use the same writer and file.

Save MUST pause, close the writer, retain the file, clear session state, show the recorder window, and refresh the recording list.

Cancel MUST require confirmation, pause, close the writer, delete the file if possible, reset counters, and refresh the list.

Exit with an open session MUST ask whether to retain or delete the current recording.
## Implementation reality
Capture settings and project name are disabled while a session is open, including while paused. This prevents a resumed session from silently changing the header frame rate or writer filter values. Save and Cancel share the same close path but differ in retention and counter reset behavior.
# 16. Properties and GUI settings
**Recorder settings are persisted in a UTF-8 properties-like text file.**
## Normative requirements
The file name MUST be screenactivity-recorder.properties in the current working directory.

The recognized keys are screenshot.targetDirectory, recording.projectName, recording.framesPerSecond, recording.minimumChangedPixels, and recording.stabilityMillis.

The defaults MUST be 20.0 fps, 100 changed pixels, 50 ms stability, and project name recording.

The GUI MUST expose frame rate, minimum changed pixels, and stability milliseconds before a session opens.

Changes to these controls MUST be saved through saveGuiSettings.
## Implementation reality
The code parses quoted or unquoted values, clamps numeric ranges, creates the target directory when configured, and rewrites the settings file. The stability control is a JSpinner from 1 through 60,000 ms. It sits beside the other recording controls and is disabled during an open session.
## Interoperability and operational consequences
The document intentionally describes the actual file name and all five keys. Earlier two-key descriptions are obsolete.
# 17. File naming and recording list
**Completed and current recordings use a normalized project prefix and a local-time filename.**
## Normative requirements
The session directory MUST be LocalDate.now().toString under the target directory.

The filename MUST be projectName_yyyy-MM-dd_HH-mm-ss-SSS.screenactivity.

Control characters, backslash, slash, colon, asterisk, question mark, quotation mark, angle brackets, and vertical bar MUST be replaced by underscore in the project name.

Whitespace MUST become underscore, duplicate underscores MUST collapse, and leading or trailing periods, underscores, and spaces MUST be removed.

An empty normalized name MUST become recording.

The recording list MUST recursively find regular .screenactivity files case-insensitively and sort by last-modified time descending.
## Implementation reality
Directory and filename timestamps use local system time. Container timestamps use epoch milliseconds and the player presents them explicitly as UTC. Each list row displays the relative path and size and provides Play and Delete actions.
# 18. Icon and tray behavior
**The recorder optionally loads icon.ico and provides a fallback tray image.**
## Normative requirements
The recorder MUST search for icon.ico in the current working directory.

The ICO directory MUST be interpreted little-endian for reserved, type, count, byte length, and offset fields.

Width or height byte zero MUST mean 256.

The entry with the largest valid width*height area MUST be passed to ImageIO.

If no usable icon is loaded, the tray MUST use the internally drawn fallback image.

Tray controls MUST invoke the same Start/Pause/Resume, Cancel, Save, Show window, and Exit methods as the main window.
## Implementation reality
The tray popup is a Swing JPopupMenu shown through a one-pixel always-on-top JWindow. If SystemTray is unavailable, no tray is configured. If SystemTray.add fails, the tray owner is disposed and trayIcon is cleared.
# 19. Reader version and type compatibility
**Current readers explicitly accept a bounded set of historical container versions.**
## Normative requirements
MsrcReader and MSRecExtractor MUST accept container Versions 1, 2, 5, 6, 7, 8, 9, and 10.

Other versions MUST be rejected with an IOException.

For Version 8 and later, readers MUST read BRANDING and TIMEZONE before frames.

For earlier accepted versions, dataStartPosition MUST be 32 bytes.

The current decoder supports frame Types 1, 2, 3, 6, 7, and 9.

Unknown frame types MUST be rejected.
## Implementation reality
Type 1 is a complete pixel array. Type 2 consists of changed runs. Type 3 contains block-region definitions, references, and runs. Type 6 is the hierarchical full state. Type 7 repeats the existing state logically. Type 9 applies hierarchical deltas. The current writer emits only Types 6 and 9.
# 20. Index construction and logical time
**The player builds a logical timestamp list by scanning physical frame envelopes.**
## Normative requirements
Normal physical frames MUST contribute one timestamp to frameTimes.

A Type 7 payload MUST contain int32 repeat count n, where n is at least 1, and MUST contribute n logical timestamps.

The historical repeat step MUST be max(1, round(1000/capturesPerSecond)) milliseconds.

Without a previous logical timestamp, the first repeat time MUST be timestamp-(n-1)*step.

With a previous logical timestamp, the repeat sequence MUST begin one step after it.

Each generated repeat timestamp MUST be clamped to the physical unit timestamp.
## Implementation reality
The index scan does not inflate ordinary frame payloads, but it does inflate Type 7 to read n. frameCount is the number of logical playback steps. The reader resets the decoder after indexing so first playback starts at dataStartPosition with empty dictionaries.
# 21. Sequential decoding and seeking
**Decoder state is intentionally sequential.**
## Normative requirements
Forward reading MUST decode every intermediate physical or logical step needed to reach the target.

If targetFrame is less than or equal to decodedFrame, the reader MUST reset before decoding again.

Reset MUST seek to dataStartPosition, allocate a fresh pixel matrix, clear historical region states, clear full-state dictionary state, clear delta layers, clear repeat state, and set decodedFrame to -1.

The returned image MUST be a new BufferedImage.TYPE_INT_RGB populated from the current internal pixel matrix.
## Implementation reality
A direct byte seek to an arbitrary Type 6 or Type 9 frame would lack the earlier implicit dictionaries and prior pixel state. The current implementation therefore favors deterministic correctness over fast reverse seeking. The GUI runs seek work on a single background executor and disables relevant controls while seeking.
# 22. Player timing modes
**The player offers action-oriented timing and original-gap emulation.**
## Normative requirements
Action mode delay MUST be max(minimumDisplayMillis, round(1000/speed)) plus a one-time chapter extension when chapterBoost is active.

Original-speed delay MUST be max(minimumDisplayMillis, round(realGap/speed)).

Speed choices MUST be 0.25x, 0.5x, 1x, 2x, 4x, and 8x.

Minimum display time MUST default to 1000 ms, with a range of 50 through 60,000 ms.

The effective speed label MUST show min(selectedSpeed, reference/minimumDisplayMillis), where reference is 1000 ms in action mode and the shortest positive recorded gap in original mode.
## Implementation reality
Changing speed can lower the minimum display time when required. Changing the minimum or mode can reduce the selected speed to the largest available choice that does not violate the minimum. Thus the displayed effective factor reflects the actual lower bound imposed by readability timing.
# 23. Gap notice and chapter extension
**Action mode can replace long idle time with a visible notice.**
## Normative requirements
The default notice threshold MUST be 2.0 seconds.

The default notice duration MUST be 1000 ms and MAY be set to zero to disable the notice.

The notice text MUST be HH:MM:SS without relevant screen changes skipped.

When a notice is displayed, the transition to the next state MUST occur after the notice duration and MUST set chapterBoost for that next state.

The default chapter extension MUST be 1000 ms and MUST be consumed once.
## Implementation reality
Gap notices are absent in original-speed mode. The notice is painted by ImagePanel and cleared before advancing. The chapter extension gives the first visible state after a skipped gap additional display time in action mode.
# 24. Player navigation and image presentation
**Every navigation path targets the same logical-state decoder.**
## Normative requirements
Play MUST not start when there are no frames or when playback is already active.

Pause MUST stop the player scheduler, clear notices, and restore the Play label.

Restart MUST seek logical frame zero.

Previous and Next MUST pause first and clamp the target to the valid logical range.

The timeline MUST range from zero through min(Integer.MAX_VALUE, frameCount-1) and MUST seek only after the user stops adjusting it.

At 100 percent zoom the image MUST be drawn without resampling. Other zoom levels use bicubic interpolation and quality rendering hints.

Zoom control range MUST be 5 through 1600 percent; ImagePanel internally clamps to at least 10 percent.
## Implementation reality
The viewport layout centers images smaller than the viewport and keeps larger images scrollable. Mouse-wheel zoom uses factor 1.12 raised to the negative precise wheel rotation and attempts to preserve the image point under the cursor. Left-button drag pans only when the preferred image size exceeds the viewport on at least one axis.
# 25. Branding and UTC overlay
**The player paints provenance and recording time without modifying decoded pixels.**
## Normative requirements
The overlay MUST be drawn during painting rather than written into the decoded BufferedImage.

The timestamp format MUST be yyyy-MM-dd HH:mm:ss.SSS UTC+00:00 using ZoneOffset.UTC.

Branding MUST originate from the header for Version 8 and later and be an empty string for older accepted versions.

Elapsed time MUST be max(0, frameTime-recordingStartTime), and total duration MUST be based on the final logical timestamp.
## Implementation reality
The player also displays Action N / total, elapsed / total, and the previous gap from the second state onward. Presentation overlays and quality scaling are non-destructive and do not alter extractor output.
# 26. Extractor behavior
**MSRecExtractor expands every supported logical state to a PNG file.**
## Normative requirements
The command line MUST require an input .screenactivity file and an output directory.

Output names MUST follow frame_%012d.png.

The extractor MUST accept Versions 1, 2, 5, 6, 7, 8, 9, and 10 and Types 1, 2, 3, 6, 7, and 9.

Type 7 MUST output one PNG per repetition using frameIndex+repeat.

Type 9 MUST use the same delta definition/reference semantics as the player.

PNG output MUST contain the exact reconstructed RGB state without player overlay or scaling.
## Implementation reality
The extractor maintains historical region states, a hierarchical full-state dictionary, and deltaLayers across sequential frames. It reads the two UTF header fields for Version 8 or later. This makes it compatible with current Version 10 files.
# 27. Structural validation and failures
**Malformed input is rejected rather than silently repaired.**
## Normative requirements
Readers MUST reject incorrect file magic, unsupported version, incorrect frame marker, negative compressed length, inflation length mismatch, unknown type, unknown operation, invalid RAW dimensions, invalid delta definition ID order, absent reference ID, delta size mismatch, missing colors, unused colors, invalid run bounds, or regions outside the image.

EOF is normal only when it occurs between complete physical frame units during sequential extraction or indexing.

Player errors MUST pause playback and present the IOException message.

No heuristic resynchronization is specified.
## Implementation reality
The implementation performs many local checks but does not provide a checksum for each payload and does not cryptographically authenticate the file. A structurally plausible malicious file remains outside any authenticity guarantee.
# 28. Privacy and security considerations
**ScreenActivity stores screen contents and provides compression, not confidentiality or authenticity.**
## Normative requirements
The implementation MUST NOT be described as encrypted, signed, tamper-evident, or automatically redacted.

Access control MUST be provided by the surrounding operating system, file permissions, storage encryption, and capture discipline.

The recorder-window mask MUST NOT be represented as general privacy masking.

A compatible decoder SHOULD validate lengths and dimensions before allocation or copying.
## Implementation reality
Captured screens can contain sensitive data. The format has recognizable markers and lengths but no per-frame digest, hash chain, signature, encryption, or secure deletion. Cancel uses Files.deleteIfExists and does not guarantee physical erasure.
# 29. Performance characteristics
**Current cost is dominated by full-screen capture, full-image comparison, and storage of unique delta layers.**
## Normative requirements
Each sampled capture allocates or obtains a full image and produces a full int array.

Each noninitial sample constructs a full integral change map in O(width*height) time and O((width+1)*(height+1)) integer memory.

Tree node change counts then operate in O(1), while changed leaf encoding touches the leaf pixels.

Deflate is configured for BEST_SPEED rather than maximum compression.

Backward seek requires reconstruction from the beginning.

No normative compression ratio or maximum recording duration is promised.
## Implementation reality
Mostly static application screens benefit from UNCHANGED branches, exact full-state references, and repeated delta references. Large video areas tend to create many changing masks and colors, increasing unique layer count and payload size. The current delta dictionary has no eviction or memory cap.
# 30. Current limits for repeating real video
**The current dictionaries recognize exact region content and exact delta transformations, not an approximate temporal video cycle.**
## Normative requirements
The current implementation MUST be described as exact and lossless; it MUST NOT merge nonidentical video states merely because they appear visually similar.

Full-state references require exact region pixels. Delta references require exact leaf dimensions, mask, and replacement colors.

The current implementation contains no sequence dictionary, cycle detector, approximate state matcher, temporal grammar, or sequence-reference frame type.

Repeated video loops MAY therefore continue to add new delta layers and pixel data.
## Implementation reality
Real decoded video images are not necessarily pixel-identical on every loop. Small differences from decoding, presentation, timing, overlays, or unrelated screen regions alter changed masks or RGB arrays. The current dictionaries still recognize exact repeated regions and exact repeated leaf deltas, but they do not recognize the entire recurring temporal sequence as one reusable object.
## Interoperability and operational consequences
This clause prevents overclaiming the present format. It also explains why further tile refinement alone does not solve whole-loop reuse.
# 31. Future direction: sequence or cycle detection
**The next proposed optimization is temporal reuse above the existing spatial and delta coding layers.**
## Normative requirements
This section is informative and MUST NOT be interpreted as behavior already implemented by Version 10.

A future design should identify recurring sequences over reconstructed or equivalence-classed screen states, not merely split leaves into smaller tiles.

Once a previously known state sequence is recognized again, a future format should be able to store a sequence reference together with timing information instead of storing new pixel payloads for all repeated sequence members.

Any such extension MUST define state identity, allowed tolerance if any, collision protection, sequence boundaries, overlap behavior, timing reconstruction, seeking, memory limits, and backward compatibility.

If sequence references change the byte-stream contract, they require a new format version or an explicitly detectable new frame type.
## Implementation reality
Outlook: Real video frames are not pixel-identical in every loop. Small differences caused by video decoding, rendering, timing, or other screen regions continually create new layers. The current dictionary therefore recognizes many repetitions, but not the complete recurring video sequence. The next necessary step is not further tile refinement, but sequence or cycle detection over the resulting screen states. Once an already known sequence is recognized again, it should be stored only as a sequence reference plus timing information. Only then can another video loop be added with practically no new pixel data.
## Interoperability and operational consequences
The future mechanism must preserve the project’s exact reconstruction guarantees or clearly define a separate equivalence profile. It must not silently reinterpret Version 10.
# 32. Version maintenance
**Format changes are explicit and versioned.**
## Normative requirements
Existing version semantics MUST NOT be changed retroactively.

Changes to header fields, frame envelope, operation values, dictionary synchronization, or delta application require an explicit compatibility decision.

New readers SHOULD list accepted versions and types explicitly.

Optional future structures MUST be self-identifying and length-bounded.

Writer and reader changes MUST be tested together with the extractor.
## Implementation reality
Version 10 is the current write baseline in the supplied code. Versions 8 and 9 remain accepted historical inputs but are not the current output contract. The specification distinguishes container version from document version 1.2.
# 33. Writer conformance
**A conforming Version 10 writer reproduces the observable current byte and state contract.**
## Normative requirements
It MUST emit the Version 10 header and exact frame envelope.

It MUST emit Type 6 for the first accepted state and Type 9 for later accepted changes.

It MUST implement the changed-pixel threshold and elapsed-time gate exactly as specified.

It MUST maintain previousCapturedPixels as the last written image, not the last sampled image.

It MUST assign delta IDs in definition order and confirm exact equality before referencing.

It MUST emit current sample timestamps for written frames.
## Implementation reality
Alternative internal data structures are allowed only when output and decisions remain equivalent for the same sample sequence and configuration.
# 34. Reader conformance
**A conforming reader reconstructs every supported logical state and rejects malformed structures.**
## Normative requirements
It MUST read the correct data start for the container version.

It MUST apply Type 9 against the prior reconstructed pixel state.

It MUST preserve delta definitions until reset and rebuild them by sequential decode after reset.

It MUST validate IDs, dimensions, and color consumption.

It MUST keep presentation overlays separate from decoded pixels.

Unknown versions, types, or operations MUST fail explicitly.
## Implementation reality
For interoperability, output image RGB values and logical timestamps are the primary observable results. Internal object identity and GUI styling are not normative.
# 35. Acceptance tests
**Conformance requires deterministic tests at format, filter, dictionary, and UI boundaries.**
## Normative requirements
A round-trip test MUST compare all RGB positions for the first Type 6 state and multiple Type 9 states.

A delta-reference test MUST cause one definition and a later exact reference and verify identical reconstruction.

A collision-safety test MUST prove unequal arrays are not referenced solely from equal candidate keys.

A timing-gate test MUST distinguish the current elapsed-time gate from candidate-image stability matching.

A backward-seek test MUST match a fresh sequential decode.

An extractor test MUST compare PNG RGB data with player-decoded RGB data before overlays.

A malformed-stream suite MUST cover markers, lengths, IDs, operation values, dimensions, and color counts.
## Implementation reality
Compression size is useful operational evidence but is not a conformance criterion. The decoded state and logical timing are normative.

# Appendix A. Compact binary grammar
ScreenActivity10 = MAGIC:int32 VERSION:int32 WIDTH:int32 HEIGHT:int32 FPS:float64 START:int64 BRANDING:MUTF TIMEZONE:MUTF FRAME*

FRAME = FRAME_MAGIC:int32 INDEX:int64 TIMESTAMP:int64 TYPE:uint8 RAW_LENGTH:int32 COMPRESSED_LENGTH:int32 PAYLOAD:octet[COMPRESSED_LENGTH]

PAYLOAD = zlib-deflate(RAW_PAYLOAD), where len(RAW_PAYLOAD) = RAW_LENGTH

TYPE6 = FULL_NODE(WIDTH, HEIGHT)

FULL_NODE(w,h) = FULL_REFERENCE | SPLIT(FULL_NODE TL, TR, BL, BR) | FULL_RAW

FULL_REFERENCE = 0x01 DICTIONARY_ID:int32

SPLIT = 0x02 child1 child2 child3 child4

FULL_RAW = 0x03 WIDTH:uint16 HEIGHT:uint16 RGB:octet[3*WIDTH*HEIGHT]

TYPE9 = DELTA_NODE(WIDTH, HEIGHT)

DELTA_NODE(w,h) = UNCHANGED | DELTA_DEFINITION | DELTA_REFERENCE | SPLIT(DELTA_NODE TL, TR, BL, BR) | DELTA_RAW

UNCHANGED = 0x04

DELTA_DEFINITION = 0x05 ID:int32 WIDTH:uint16 HEIGHT:uint16 MASK_LENGTH:uint16 MASK:octet[MASK_LENGTH] COLOR_COUNT:int32 RGB:octet[3*COLOR_COUNT]

DELTA_REFERENCE = 0x06 ID:int32

DELTA_RAW = 0x03 WIDTH:uint16 HEIGHT:uint16 RGB:octet[3*WIDTH*HEIGHT]

MUTF = Java DataOutputStream.writeUTF representation
# Appendix B. Constants and defaults


| **Item** | **Value** | **Scope** | **Implementation note** |
| --- | --- | --- | --- |
| File magic | 0x4D535243 | All versions | ASCII MSRC |
| Frame magic | 0x4652414D | All frames | ASCII FRAM |
| Current version | 10 | Writer | int32 |
| First current type | 6 | First state | Hierarchical full state |
| Later current type | 9 | Changed states | Hierarchical delta |
| Leaf size | 32 × 32 max | Types 6 and 9 | Both axes must be <=32 |
| Full dictionary budget | 192 MiB | Type 6 | Four bytes per stored int pixel |
| Full candidate limit | 250,000 | Type 6 | No new candidates after limit |
| Delta dictionary budget | None | Type 9 | Current implementation |
| Default fps | 20.0 | Recorder GUI/properties | Range 0.1 to 20.0 |
| Default changed pixels | 100 | Recorder GUI/properties | Minimum 1 |
| Default stability | 50 ms | Recorder GUI/properties | Range 1 to 60,000 |
| Initial scheduler delay | 300 ms | Recorder | Fixed |
| Recorder mask margin | 32 px | Recorder window | Clipped to image |
| Deflate level | BEST_SPEED | All current payloads | zlib wrapper |
# Appendix C. Conformance checklist
☐ Header magic, Version 10, dimensions, frame rate, start time, Branding, and UTC+00:00 are written in order.

☐ First physical frame is Type 6; subsequent accepted current frames are Type 9.

☐ Frame lengths and inflated lengths are validated.

☐ First image bypasses threshold timing and initializes previousCapturedPixels.

☐ Changed-pixel comparison base is the last written image.

☐ Below-threshold samples clear pendingActive.

☐ Timing gate uses pendingSince and writes the current sample after elapsed time.

☐ Type 6 child order and odd-dimension coverage are correct.

☐ Type 6 references require exact region equality.

☐ Type 9 UNCHANGED branches preserve prior pixels.

☐ Delta definitions validate ID order, dimensions, mask, and color count.

☐ Delta references validate ID and leaf dimensions.

☐ Delta colors are consumed exactly once per set mask bit.

☐ Backward seek clears and rebuilds all implicit state.

☐ Player and extractor accept Versions 1, 2, 5, 6, 7, 8, 9, and 10.

☐ Extractor supports Type 9 and emits overlay-free lossless PNG states.

☐ GUI exposes and persists 50 ms default stability.

☐ No claim of implemented sequence or cycle detection remains in current normative clauses.

☐ Future video-cycle reuse is labeled informative and unimplemented.
# Appendix D. Code-to-clause traceability


| **Source location** | **Specified responsibility** |
| --- | --- |
| MSRec.loadPath / saveProperties | Settings filename, five keys, defaults, ranges, and persistence. |
| MSRec.createGui / updateControls | GUI controls, stability configuration, and open-session disabling. |
| MSRec.record / capture / pause / stopRecording / shutdown | Session lifecycle, scheduler, busy guard, locking, flush, save, cancel, and exit. |
| MsrcWriter.writeFrame | Threshold comparison, pending timing gate, current-sample timestamp, and first-state behavior. |
| MsrcWriter.writeChangedFrame | Type 6 first state, Type 9 subsequent deltas, frame envelope, Deflate, and previous state update. |
| MsrcWriter.encodeRegion / rememberTree | Full-state tree, exact references, candidate learning, limits, and IDs. |
| MsrcWriter.createChangeMap / encodeDeltaRegion / encodeDeltaLeaf | Integral change map, UNCHANGED branches, delta definitions, and references. |
| MsrcReader.open / buildIndex / resetDecoder / decodeNextFrame | Accepted versions, data start, logical timestamps, sequential state, types, and reset. |
| MsrcReader.decodeHierarchicalDelta / applyDeltaLayer | Type 9 validation and reconstruction. |
| PlaybackWindow | Timing modes, notices, chapter extension, navigation, seek concurrency, zoom, and pan. |
| ImagePanel | Lossless 100% display, scaled rendering, notice, Branding, and UTC overlay. |
| MSRecExtractor | Accepted versions and types, sequential decode, repeat expansion, and PNG output. |
# Document conclusion
The current Version 10 implementation is a lossless state recorder with exact spatial full-state reuse and exact hierarchical delta reuse. Its present treatment of repeated video is limited by exact mask-and-color identity and by the absence of temporal sequence recognition. The correct future direction is therefore a separately specified sequence or cycle layer over reconstructed screen states, not an unbounded increase in tile refinement. Such an extension must preserve deterministic reconstruction, timing, seeking, bounded resource behavior, and explicit version compatibility.






