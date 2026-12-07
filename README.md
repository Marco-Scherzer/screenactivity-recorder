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
sha256:f623f8cb52cbc772924d45c89090d04153ab4c2065bbdf00721937a2a32f8a85 
System Requirements: Operating System: Microsoft Windows, Architecture: x64

- SPECIFICATION - ScreenActivity File Format, MSRec Recorder and Player - Version 1.3 - EN.md 
sha256: 8f439a32580692edeb2252b883a286c6a17c193ca290538aa31abe5a68ab4ecd

- SPECIFICATION - ScreenActivity File Format, MSRec Recorder and Player - Version 1.3 - EN.pdf
sha256: 2d1df75a6bda4e53f97471c6df1f1498fa8caf03c303b15aa61112a968a862fe

- Defensive Publication License 1.0.txt
sha256: 7dcc2c17176c98468bfc69c5addb4b321aec5d76c60e7623a70d44b17102a3d4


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

.screenactivity File Format, MSRec Recorder, MSRecPlayer, and MSRecExtractor

Version 1.3 · Complete implementation-aligned technical specification



| **Status** | Complete consolidated edition aligned with the supplied current code baseline and the final pixel-tolerance preservation change. |
| --- | --- |
| **Document version** | 1.3 |
| **Current format** | Container Version 10; first accepted state Type 6; later accepted states Type 9. |
| **Runtime** | Java 11; Swing/AWT; Robot screen capture; Java data streams; zlib/Deflate. |
| **Normative source** | Supplied allFiles.txt with MSRec.java, MSRecPlayer.java, and MSRecExtractor.java. |
| **Author / rights holder** | Marco Scherzer Software Development |
Copyright © Marco Scherzer Software Development. All Rights Reserved.

# Abstract
This specification defines the current ScreenActivity Version 10 byte stream and the complete observable behavior of MSRec, MSRecPlayer, and MSRecExtractor. It consolidates the extensive clause coverage of Version 1.0 with the corrected Version 10 grammar and implementation alignment introduced in Version 1.2.

Version 1.3 incorporates the current pixel-tolerance behavior: channel differences at or below the configured tolerance are classified as unchanged, and before an accepted delta is serialized those positions are restored from the immediately preceding written state. Consequently tolerated drift is neither serialized nor allowed to enter previousCapturedPixels. Positions outside tolerance retain their current RGB values and form the Type 9 delta mask.
# Normative status
The supplied current Java source is the authoritative implementation baseline. This document states that behavior in independent, testable form. If an accidental editorial conflict remains, conformance is determined by the supplied code until the document is corrected.

The words MUST, MUST NOT, SHOULD, SHOULD NOT, MAY, and OPTIONAL express requirement strength within this private specification. They do not claim standards-body status.
# Version 1.3 change summary
Current writer version: 10. Current frame coding: Type 6 for the first accepted image and Type 9 for later accepted changes. Current accepted reader versions: 1, 2, 5, 6, 7, 8, 9, and 10.

Pixel tolerance is now documented as both a comparison rule and state-preservation rule. A tolerated sampled value is replaced by the corresponding previous written value before Type 9 encoding and before previousCapturedPixels is updated. This keeps the stored state, the writer comparison base, and the reader reconstruction identical.

The configuration inventory includes recording.pixelTolerance and recording.overlayEnabled in addition to path, project name, frame rate, minimum changed pixels, and stability milliseconds.
# Reading guide
Clauses 1–40 define architecture, capture, filtering, and state. Clauses 41–75 define the Version 10 byte stream and compression. Clauses 76–100 define lifecycle, persistence, player, and extractor behavior. Clauses 101–120 define failure handling, performance, conformance, and traceability. Appendices provide a compact grammar, constants, test vectors, and a code-to-clause matrix.

# Table of contents
1

Open in Microsoft Word and update the field to refresh page numbers if needed.

# 1. Document scope and authority
## Normative requirements and current behavior
This clause specifies document scope and authority for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for document scope and authority.

# 2. System purpose
## Normative requirements and current behavior
This clause specifies system purpose for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for system purpose.

# 3. Normative terminology
## Normative requirements and current behavior
This clause specifies normative terminology for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for normative terminology.

# 4. Product boundary
## Normative requirements and current behavior
This clause specifies product boundary for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for product boundary.

# 5. Component responsibilities
## Normative requirements and current behavior
This clause specifies component responsibilities for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for component responsibilities.

# 6. Java 11 runtime profile
## Normative requirements and current behavior
This clause specifies java 11 runtime profile for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for java 11 runtime profile.

# 7. Opaque pixel-state model
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.

# 8. File extension and media identity
## Normative requirements and current behavior
This clause specifies file extension and media identity for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for file extension and media identity.

# 9. Byte order
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 10. Primitive field types
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 11. Modified UTF strings
## Normative requirements and current behavior
This clause specifies modified utf strings for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for modified utf strings.

# 12. Time base and UTC presentation
## Normative requirements and current behavior
This clause specifies time base and utc presentation for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for time base and utc presentation.

# 13. Virtual desktop geometry
## Normative requirements and current behavior
This clause specifies virtual desktop geometry for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for virtual desktop geometry.

# 14. Multi-monitor union rectangle
## Normative requirements and current behavior
This clause specifies multi-monitor union rectangle for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for multi-monitor union rectangle.

# 15. Robot capture
## Normative requirements and current behavior
This clause specifies robot capture for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for robot capture.

# 16. Recorder-window masking
## Normative requirements and current behavior
This clause specifies recorder-window masking for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for recorder-window masking.

# 17. Capture-relative coordinates
## Normative requirements and current behavior
This clause specifies capture-relative coordinates for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for capture-relative coordinates.

# 18. Scheduler rate
## Normative requirements and current behavior
This clause specifies scheduler rate for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for scheduler rate.

# 19. Initial scheduler delay
## Normative requirements and current behavior
This clause specifies initial scheduler delay for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for initial scheduler delay.

# 20. Busy guard
## Normative requirements and current behavior
This clause specifies busy guard for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for busy guard.

# 21. Writer synchronization
## Normative requirements and current behavior
This clause specifies writer synchronization for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for writer synchronization.

# 22. Sampling counters
## Normative requirements and current behavior
This clause specifies sampling counters for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for sampling counters.

# 23. Project naming
## Normative requirements and current behavior
This clause specifies project naming for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for project naming.

# 24. Session date directory
## Normative requirements and current behavior
This clause specifies session date directory for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for session date directory.

# 25. Recording filename
## Normative requirements and current behavior
This clause specifies recording filename for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for recording filename.

# 26. First-state acceptance
## Normative requirements and current behavior
This clause specifies first-state acceptance for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for first-state acceptance.

# 27. Comparison base
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.

# 28. Pixel-difference channel rule
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.
## Exact code-alignment note
pixelDifferent compares each RGB channel independently and uses a strict greater-than test.

# 29. Pixel-tolerance range and default
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.
## Exact code-alignment note
The configured default is 1; valid persisted and GUI range is 0 through 255.

# 30. Tolerance classification
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.
## Exact code-alignment note
Equal-to-tolerance differences are unchanged. Only greater-than-tolerance differences are changed.

# 31. Preservation of tolerated pixels
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.
## Exact code-alignment note
The preservation pass runs only after threshold and elapsed-time acceptance, immediately before writeChangedFrame.

# 32. Prevention of tolerated drift
## Normative requirements and current behavior
This clause specifies prevention of tolerated drift for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for prevention of tolerated drift.
## Exact code-alignment note
The writer never advances its internal base to an unsaved tolerated sample value.

# 33. Minimum changed-pixel threshold
## Normative requirements and current behavior
A channel is different only when abs(Ra-Rb), abs(Ga-Gb), or abs(Ba-Bb) is greater than pixelTolerance.

pixelTolerance defaults to 1, is clamped from 0 through 255, is exposed in the recorder GUI, and is persisted as recording.pixelTolerance.

createChangeMap compares the current sample with previousCapturedPixels and builds a full integral count map.

Before an accepted noninitial state is encoded, preserveToleratedPixelsFromPreviousCapture replaces every position not marked changed with the corresponding previousCapturedPixels value.

Only positions outside tolerance enter the Type 9 mask and colors array. The preserved current array is cloned into previousCapturedPixels after serialization.
## Implementation consequences
Tolerance affects which sampled values become part of the accepted stored state. It does not quantize changed values: any position classified as changed stores its exact current lower 24-bit RGB value.

The mapping is position-preserving against the immediately preceding written state. No approximate search over historical images or unrelated regions is performed.
## Verification requirements
Use per-channel differences exactly equal to tolerance and verify that the stored and subsequent comparison value remains the previous written RGB value.

Use a difference of tolerance+1 in one channel and verify that the current exact RGB value is included in the delta and reconstructed by both player and extractor.

Repeat tolerated fluctuations around a stable base and verify that no cumulative drift appears in previousCapturedPixels.
## Exact code-alignment note
minimumChangedPixels defaults to 100 and is clamped from 1 through Integer.MAX_VALUE.

# 34. Below-threshold behavior
## Normative requirements and current behavior
This clause specifies below-threshold behavior for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for below-threshold behavior.

# 35. Pending state entry
## Normative requirements and current behavior
This clause specifies pending state entry for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for pending state entry.

# 36. Elapsed-time stability gate
## Normative requirements and current behavior
This clause specifies elapsed-time stability gate for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for elapsed-time stability gate.

# 37. Pending-state reset
## Normative requirements and current behavior
This clause specifies pending-state reset for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for pending-state reset.

# 38. Accepted-state timestamp
## Normative requirements and current behavior
This clause specifies accepted-state timestamp for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for accepted-state timestamp.

# 39. Writer state update
## Normative requirements and current behavior
This clause specifies writer state update for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for writer state update.

# 40. Losslessness profile
## Normative requirements and current behavior
This clause specifies losslessness profile for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for losslessness profile.

# 41. Container Version 10 header
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 42. File magic
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 43. Container version field
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 44. Width and height fields
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 45. Capture rate field
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 46. Recording start field
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 47. Branding field
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 48. Timezone field
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 49. Dynamic data-start position
## Normative requirements and current behavior
This clause specifies dynamic data-start position for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for dynamic data-start position.

# 50. Frame sequence and EOF
## Normative requirements and current behavior
This clause specifies frame sequence and eof for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for frame sequence and eof.

# 51. Frame magic
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 52. Physical frame index
## Normative requirements and current behavior
This clause specifies physical frame index for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for physical frame index.

# 53. Frame timestamp
## Normative requirements and current behavior
This clause specifies frame timestamp for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for frame timestamp.

# 54. Frame type field
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 55. Raw and compressed lengths
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 56. Deflate wrapper
## Normative requirements and current behavior
This clause specifies deflate wrapper for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for deflate wrapper.

# 57. Type 6 overview
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 58. Type 6 REFERENCE
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 59. Type 6 SPLIT
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 60. Type 6 RAW
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 61. Type 6 child geometry
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 62. Type 6 leaf criterion
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 63. Region hashing
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 64. Full-state candidate learning
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 65. Full-state dictionary insertion
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 66. Full-state exact equality
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 67. Full-state memory budget
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 68. Full-state candidate limit
## Normative requirements and current behavior
The first accepted image is encoded as Type 6 over the complete image.

Operations are REFERENCE=1, SPLIT=2, and RAW=3. Child order is top-left, top-right, bottom-left, bottom-right.

References are found by width, height, two hashes, and exact int-array equality. Candidate and dictionary learning remain deterministic between writer and reader.
## Implementation consequences
The full-state dictionary is bounded to 192 MiB of four-byte int pixels and 250,000 candidates.
## Verification requirements
Round-trip odd and even image dimensions.

Verify that hash equality without array equality never produces a reference.

# 69. Type 9 overview
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
Type 9 is emitted only after the initial Type 6 state exists.

# 70. Type 9 UNCHANGED
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
UNCHANGED is exactly one opcode byte and carries no dimensions or colors.

# 71. Type 9 SPLIT
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
The split formula uses integer halves and remainder dimensions in fixed TL, TR, BL, BR order.

# 72. Type 9 RAW fallback
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
RAW is a defensive branch for a changed region that cannot be split; it replaces the complete region.

# 73. Type 9 delta leaf mask
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
maskLength is ceil(width*height/8); local bit order is least-significant-bit first within each byte.

# 74. Type 9 DELTA_DEFINITION
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
A new delta definition ID must equal deltaLayers.size() before insertion.

# 75. Type 9 DELTA_REFERENCE
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.
## Exact code-alignment note
A delta reference carries only int32 ID and retains the current leaf coordinates.

# 76. Delta-key hashing
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.

# 77. Delta collision protection
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.

# 78. Delta-layer lifetime
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.

# 79. Delta-layer memory profile
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.

# 80. Type 9 application semantics
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.

# 81. Reader state initialization
## Normative requirements and current behavior
This clause specifies reader state initialization for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for reader state initialization.

# 82. Reader accepted versions
The current MsrcReader and MSRecExtractor MUST accept container Versions 1, 2, 5, 6, 7, 8, 9, and 10. Every other version MUST be rejected with an IOException. Versions 8 and later contain the two modified-UTF header fields; earlier accepted versions use the fixed 32-byte data start.
## Normative requirements and current behavior
This clause specifies reader accepted versions for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for reader accepted versions.

# 83. Reader accepted frame types
The current decoder MUST accept Types 1, 2, 3, 6, 7, and 9. The current writer emits only Type 6 for the first accepted state and Type 9 for later accepted states. Unknown frame types MUST fail explicitly.
## Normative requirements and current behavior
This clause specifies reader accepted frame types for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for reader accepted frame types.

# 84. Legacy 32-byte data start
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 85. Index construction
## Normative requirements and current behavior
This clause specifies index construction for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for index construction.

# 86. Type 7 logical repeats
## Normative requirements and current behavior
This clause specifies type 7 logical repeats for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for type 7 logical repeats.

# 87. Repeat timestamp reconstruction
## Normative requirements and current behavior
This clause specifies repeat timestamp reconstruction for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for repeat timestamp reconstruction.

# 88. Sequential decode
## Normative requirements and current behavior
This clause specifies sequential decode for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for sequential decode.

# 89. Backward seek reset
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 90. Player seek executor
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 91. Player play and pause
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 92. Single-step navigation
## Normative requirements and current behavior
This clause specifies single-step navigation for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for single-step navigation.

# 93. Timeline behavior
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 94. Action-mode timing
## Normative requirements and current behavior
This clause specifies action-mode timing for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for action-mode timing.

# 95. Original-speed timing
## Normative requirements and current behavior
This clause specifies original-speed timing for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for original-speed timing.

# 96. Speed selection
## Normative requirements and current behavior
This clause specifies speed selection for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for speed selection.

# 97. Minimum display time
## Normative requirements and current behavior
This clause specifies minimum display time for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for minimum display time.

# 98. Gap notice
## Normative requirements and current behavior
This clause specifies gap notice for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for gap notice.

# 99. Chapter extension
## Normative requirements and current behavior
This clause specifies chapter extension for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for chapter extension.

# 100. Zoom range
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 101. Anchor-based zoom
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 102. Panning
## Normative requirements and current behavior
This clause specifies panning for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for panning.

# 103. Centered viewport
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 104. 100-percent rendering
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 105. Scaled rendering quality
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 106. Branding overlay
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 107. UTC recording-time overlay
## Normative requirements and current behavior
Playback uses logical frame indices and sequential decoder state.

Backward or equal-index reads reset all dictionaries and decode again from dataStartPosition.

Presentation overlays, notices, zoom, and bicubic scaling do not modify decoded pixel arrays.
## Implementation consequences
UI styling is non-normative; reconstructed RGB and logical time are normative.
## Verification requirements
Compare backward-seek output with a fresh sequential decode.

At 100 percent zoom verify direct drawing without resampling.

# 108. Elapsed and total time
## Normative requirements and current behavior
This clause specifies elapsed and total time for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for elapsed and total time.

# 109. Extractor command line
## Normative requirements and current behavior
MSRecExtractor accepts versions 1, 2, 5, 6, 7, 8, 9, and 10 and frame Types 1, 2, 3, 6, 7, and 9.

It maintains sequential region, hierarchy, and delta state and emits frame_%012d.png.
## Implementation consequences
Type 7 emits one PNG per repetition using frameIndex+repeat.
## Verification requirements
Compare every extractor PNG with the player's decoded RGB before overlays.

# 110. Extractor PNG naming
## Normative requirements and current behavior
MSRecExtractor accepts versions 1, 2, 5, 6, 7, 8, 9, and 10 and frame Types 1, 2, 3, 6, 7, and 9.

It maintains sequential region, hierarchy, and delta state and emits frame_%012d.png.
## Implementation consequences
Type 7 emits one PNG per repetition using frameIndex+repeat.
## Verification requirements
Compare every extractor PNG with the player's decoded RGB before overlays.

# 111. Extractor Type 7 expansion
## Normative requirements and current behavior
MSRecExtractor accepts versions 1, 2, 5, 6, 7, 8, 9, and 10 and frame Types 1, 2, 3, 6, 7, and 9.

It maintains sequential region, hierarchy, and delta state and emits frame_%012d.png.
## Implementation consequences
Type 7 emits one PNG per repetition using frameIndex+repeat.
## Verification requirements
Compare every extractor PNG with the player's decoded RGB before overlays.

# 112. Extractor Type 9 parity
## Normative requirements and current behavior
The Type 9 root covers WIDTH by HEIGHT and modifies the immediately preceding reconstructed state.

Allowed operations are SPLIT=2, RAW=3, UNCHANGED=4, DELTA_DEFINITION=5, and DELTA_REFERENCE=6.

Leaves at most 32 by 32 store a row-major bit mask and exact replacement colors; repeated masks and color sequences may use an existing delta-layer ID after exact array checks.
## Implementation consequences
UNCHANGED preserves prior pixels. A definition or reference replaces only set-bit positions.
## Verification requirements
Round-trip multiple delta definitions and references.

Reject missing IDs, wrong dimensions, missing colors, unused colors, and unknown operations.

# 113. Structural validation
## Normative requirements and current behavior
This clause specifies structural validation for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for structural validation.

# 114. Malformed length handling
## Normative requirements and current behavior
Multi-byte primitive values use Java big-endian data-stream order.

The current header order is MAGIC, VERSION, WIDTH, HEIGHT, FPS, START, BRANDING, TIMEZONE.

Frames use FRAM, int64 index, int64 timestamp, uint8 type, int32 raw length, int32 compressed length, then exactly compressedLength bytes.
## Implementation consequences
The two writeUTF strings make the Version 8+ data-start position variable.
## Verification requirements
Parse a writer-produced stream independently and verify every offset after the modified-UTF fields.

Reject incorrect markers, unsupported versions, negative compressed lengths, and inflate-length mismatches.

# 115. Dictionary-ID validation
## Normative requirements and current behavior
This clause specifies dictionary-id validation for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for dictionary-id validation.

# 116. Region-bound validation
## Normative requirements and current behavior
This clause specifies region-bound validation for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for region-bound validation.
## Exact code-alignment note
The performance-sensitive structures remain the integral change map, sparse Type 9 tree, exact delta dictionary, and BEST_SPEED Deflate.

# 117. Privacy limitations
## Normative requirements and current behavior
This clause specifies privacy limitations for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for privacy limitations.

# 118. Authenticity limitations
## Normative requirements and current behavior
This clause specifies authenticity limitations for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for authenticity limitations.

# 119. Performance profile
## Normative requirements and current behavior
This clause specifies performance profile for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for performance profile.
## Exact code-alignment note
A compression ratio is informative, never a conformance criterion. State reconstruction is decisive.

# 120. Compression characteristics
## Normative requirements and current behavior
This clause specifies compression characteristics for the current Version 10 implementation.

Observable behavior MUST remain equivalent when an alternative internal implementation is used.
## Implementation consequences
This behavior is part of the current implementation profile when it changes bytes, reconstructed RGB, logical timing, lifecycle state, or visible controls.
## Verification requirements
Exercise the positive, boundary, and malformed cases for compression characteristics.

# Appendix A. Compact binary grammar
ScreenActivity10 = MAGIC:int32 VERSION:int32 WIDTH:int32 HEIGHT:int32 FPS:float64 START:int64 BRANDING:MUTF TIMEZONE:MUTF FRAME*

FRAME = FRAME_MAGIC:int32 INDEX:int64 TIMESTAMP:int64 TYPE:uint8 RAW_LENGTH:int32 COMPRESSED_LENGTH:int32 PAYLOAD:octet[COMPRESSED_LENGTH]

PAYLOAD = zlib-deflate(RAW_PAYLOAD), len(RAW_PAYLOAD)=RAW_LENGTH

TYPE6 = FULL_NODE(WIDTH,HEIGHT)

FULL_NODE = REFERENCE | SPLIT(TL,TR,BL,BR) | RAW

REFERENCE = 0x01 ID:int32

SPLIT = 0x02 child1 child2 child3 child4

RAW = 0x03 WIDTH:uint16 HEIGHT:uint16 RGB:octet[3*WIDTH*HEIGHT]

TYPE9 = DELTA_NODE(WIDTH,HEIGHT)

DELTA_NODE = UNCHANGED | DELTA_DEFINITION | DELTA_REFERENCE | SPLIT | RAW

UNCHANGED = 0x04

DELTA_DEFINITION = 0x05 ID:int32 WIDTH:uint16 HEIGHT:uint16 MASK_LENGTH:uint16 MASK COLOR_COUNT:int32 RGB[COLOR_COUNT]

DELTA_REFERENCE = 0x06 ID:int32

MUTF = Java DataOutputStream.writeUTF representation

# Appendix B. Constants, defaults, and ranges


| Item | Value | Scope | Code-aligned note |
| --- | --- | --- | --- |
| File magic | 0x4D535243 | All files | ASCII MSRC |
| Frame magic | 0x4652414D | All frames | ASCII FRAM |
| Writer version | 10 | Header | int32 |
| First type | 6 | Initial state | Full tree |
| Later type | 9 | Accepted changes | Hierarchical delta |
| Leaf maximum | 32 × 32 | Types 6/9 | Both axes <=32 |
| Pixel tolerance default | 1 | Recorder | Range 0–255 |
| Minimum changed default | 100 | Recorder | Minimum 1 |
| Stability default | 50 ms | Recorder | Range 1–60,000 |
| FPS default | 20.0 | Recorder | Range 0.1–20.0 |
| Dictionary budget | 192 MiB | Type 6 | Four bytes per int pixel |
| Candidate limit | 250,000 | Type 6 | No new candidates after limit |
| Delta budget | None | Type 9 | Session-long |
| Deflate | BEST_SPEED | Payload | zlib wrapper |
# Appendix C. Pixel-tolerance state-transition examples
## Previous 100/100/100; current 101/101/101; tolerance 1
Classification: Unchanged

Current is replaced by 100/100/100 before serialization and state update.
## Previous 100/100/100; current 102/100/100; tolerance 1
Classification: Changed

Exact 102/100/100 is written for that position.
## Repeated tolerated drift 100→101→102 with tolerance 1
Classification: No accumulation

Because 101 never becomes the writer base, 102 is compared with 100 and is changed.
## Mixed leaf: one changed pixel and 1023 tolerated pixels
Classification: Sparse delta

Only the changed position is set in the mask; tolerated positions retain prior values.

# Appendix D. Complete conformance checklist
☐ Header order and magic

☐ Version 10 writer

☐ Type 6 first state

☐ Type 9 later states

☐ Strict per-channel tolerance comparison

☐ Preservation of tolerated pixels

☐ No tolerated-drift accumulation

☐ Threshold and pending gate

☐ Type 6 geometry and dictionary

☐ Type 9 masks and exact colors

☐ Delta collision checks

☐ Player and extractor parity

☐ Backward seek rebuild

☐ All seven settings keys

☐ Java 11 compilation

☐ Malformed-stream failures

# Appendix E. Code-to-clause traceability


| Source | Specified responsibility |
| --- | --- |
| MSRec.loadPath/saveProperties | settings, defaults, ranges, all seven keys |
| MSRec.createGui/updateControls | recording controls and session disabling |
| MsrcWriter.writeFrame | masking, tolerance map, threshold, timing gate, preservation |
| preserveToleratedPixelsFromPreviousCapture | restoration of unchanged/tolerated positions |
| MsrcWriter.writeChangedFrame | Type 6/9 selection, envelope, state clone |
| encodeRegion/rememberTree | Type 6 and full dictionary |
| createChangeMap/encodeDeltaRegion/encodeDeltaLeaf | Type 9 sparse delta coding |
| MsrcReader | versions, indexing, decode, reset |
| PlaybackWindow/ImagePanel | timing, navigation, presentation |
| MSRecExtractor | sequential decode and PNG export |
# Appendix F. Version history and superseded statements
Document Version 1.0 provided the broad clause inventory but described an earlier format baseline and contained mixed-language editorial defects. Document Version 1.2 corrected the main Version 10 format and implementation behavior. Document Version 1.3 supersedes both as the complete current specification and adds the final pixel-tolerance preservation semantics and the complete seven-key settings inventory.

Container Version 10 is distinct from specification document Version 1.3.







