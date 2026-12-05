<p align="center">
  <img src="Ultraworse-Software-Logo0.jpg" width="200">
</p>

<p align="center">
  <strong>Ultraworse Software — Legal Information</strong><br>
  All logos, templates, and documents associated with this work are protected by copyright.<br>
  Exclusive author and owner: <strong>Marco Scherzer</strong> — All rights reserved.
</p>

<br>

Screen-Activity-Recorder-v1.0-preAlpha-Windows-x64

## System Requirements

- Operating system: Microsoft Windows
- Architecture: x64
- Java installation: Not required

### This repository additionally contains the following Defensive Publication–related documents:
- SPECIFICATION - ScreenActivity File Format, MSRec Recorder and Player - Version 1 - EN.md
- SPECIFICATION - ScreenActivity File Format, MSRec Recorder and Player - Version 1 - EN.pdf
- Defensive Publication License 1.0.txt

Defensive Publication License 1.0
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

**.screenactivity File Format, MSRec Recorder, and MSRecPlayer – Version 1.0**

*Formal Overall Technical Specification*



| **Purpose Profile** **Lossless screen states · only relevant, stable screen actions for work logs · two-stage lossless compression · specialized action-oriented playback** |
| --- |


| **Document Status** | Complete formal initial edition of the overall technical contract |
| --- | --- |
| **Reference Date** | December 4, 2026 |
| **Format Profile** | ScreenActivity Version 8 / current writer: Type 6 |
| **Implementation** | Java 11, Swing/AWT, Deflate |
| **Author and Rights Holder** | Marco Scherzer Software Development |
**Copyright © Marco Scherzer Software Development. All Rights Reserved.**

# Table of Contents
The following specification clauses are deliberately numbered individually. Each clause separates the subject, normative requirement, implementation reference, and implications for compatible implementations.

**01. Document Status, scope and normative basis**

**02. Purpose of the Overall System**

**03. Normative Terms and Keywords**

**04. Product Scope**

**05. System Components and Responsibilities**

**06. Runtime Profile and Java Compatibility**

**07. File Identity and Media Designation**

**08. Byte Order and Primitive Data Types**

**09. String Encoding of the Version 8 Header**

**10. Pixel Model and Losslessness**

**11. Time Base and UTC Semantics**

**12. File Header Version 8**

**13. Header Field MAGIC**

**14. Header Field VERSION**

**15. Header Fields WIDTH and HEIGHT**

**16. Header Field CAPTURES_PER_SECOND**

**17. Header Field RECORDING_START_TIME**

**18. Header Field BRANDING**

**19. Header Field TIMEZONE**

**20. Frame Sequence and End of File**

**21. Frame-Magic**

**22. Frame Index**

**23. Frame Timestamp**

**24. Frame Type**

**25. Raw Length and Compressed Length**

**26. Deflate Wrapper**

**27. Frame Type 6: Overview**

**28. SPLIT-Node**

# Table of Contents (continued)
**29. RAW-Node**

**30. REFERENCE-Node**

**31. Hierarchical Partitioning Invariants**

**32. Region Keys and Hashing**

**33. Dictionary Learning States**

**34. Deterministic Dictionary Synchronization**

**35. Dictionary Memory Limit**

**36. Candidate Limit**

**37. First Image of a Session**

**38. Changed-pixels Count**

**39. Effective Relevance Threshold**

**40. Pending State**

**41. Stability Check**

**42. Semantics of Relevant Screen Actions**

**43. Recorder Window Masking**

**44. Multi-Monitor Capture Area**

**45. Capture Scheduler**

**46. Busy Guard**

**47. Writer Synchronization**

**48. Flush Behavior**

**49. Recorder Session Model**

**50. Start and Resume**

**51. Pause**

**52. Save**

**53. Cancel**

**54. Program Termination**

**55. Configuration File**

**56. Project Name and File Safety**

# Table of Contents (continued)
**57. Storage and Filename**

**58. Recording List**

**59. Application Icon icon.ico**

**60. ICO Read Logic**

**61. System-Tray Functionality**

**62. Player Opening and Indexing Phase**

**63. Player Version Compatibility**

**64. Player Indexing Algorithm**

**65. Repeat Time Reconstruction**

**66. Decoder State**

**67. Forward Decoding**

**68. Backward Seek**

69. Compatibility Type 1

70. Compatibility Type 2

71. Compatibility Type 3

72. Compatibility Type 7

**73. Player Window and Always-on-Top Behavior**

**74. Player: Play, Pause, and Restart**

**75. Player: Single-Step Navigation**

**76. Player: Timeline**

**77. Player: Seek Concurrency**

**78. Playback Mode Action Mode**

**79. Playback Mode Emulate Original Speed**

**80. Speed Control**

**81. Minimum Display Time**

**82. Time-Gap Notification**

**83. Chapter Extension**

**84. Time and Action Indicators**

# Table of Contents (continued)
**85. Branding and UTC Overlay**

**86. Automatic Fit**

**87. Zoom Control**

**88. Anchor-Based Zoom**

**89. Pan**

**90. Rendering Quality**

**91. CenteredViewportLayout**

**92. Corrupted Files and Early Terminations**

**93. Extractor**

**94. Privacy and Access Protection**

**95. Integrity and Evidentiary Value**

**96. Recorder Performance Profile**

**97. Player Performance Profile**

**98. Writer Conformance**

**99. Reader Conformance**

**100. Round-Trip Acceptance**

**101. Filter Acceptance**

**102. Player Acceptance**

**103. Version Maintenance**

**104. Future Compatibility Non-Goals**

**105. Final Overall Requirements**

# 1. Document Status, scope and normative basis


| **Subject** **Defines the scope, binding force, and normative basis of this specification.** |
| --- |
## Normative Requirements
Defines the scope, binding force, and normative basis of this specification. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the normative basis comprise the specified here defined file format, the described state models, algorithms, user functions and error conditions.

the specified writer creates ScreenActivity Version 8 and Frame-Type 6.

the specification describes all for Format, Recorder, Player and Extractor required rules immediately and without assumed supplementary documents.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 2. Purpose of the Overall System


| **Subject** **Describes ScreenActivity and MSRec as local System for lossless, action-oriented screen logs.** |
| --- |
## Normative Requirements
Describes ScreenActivity and MSRec as local System for lossless, action-oriented screen logs. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Recorded are relevant, stable screen states instead of of a continuous video stream.

the main purpose is the later traceability of work steps, decisions, visible results and error states.

compression reduces recurring image regions without loss the stored RGB-values.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 3. Normative Terms and Keywords


| **Subject** **Defines the interpretation of MUST, MUST NOT, SHOULD, SHOULD and MAY within this specification.** |
| --- |
## Normative Requirements
Defines the interpretation of MUST, MUST NOT, SHOULD, SHOULD and MAY within this specification. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

MUST and MUST NOT designate requirements the described file contract.

SHOULD and SHOULD designate strong recommendations for compatible implementations.

MAY describes optional implementation freedom without change the byte-stream semantics.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 4. Product Scope


| **Subject** **Distinguishes the work-log system of Video-, Streaming-, Audio- and event recording from.** |
| --- |
## Normative Requirements
Distinguishes the work-log system of Video-, Streaming-, Audio- and event recording from. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

ScreenActivity is no general Multimedia-Container.

the Format contains no audio track.

keyboard- and mouse events are not semantically logged; only visible follow can in stored states appear.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 5. System Components and Responsibilities


| **Subject** **Assigns Recorder, writer, Player, reader, image display and Extractor clearly to.** |
| --- |
## Normative Requirements
Assigns Recorder, writer, Player, reader, image display and Extractor clearly to. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

MSRec controls recording, session, Storage, list, Tray and writer-lifecycle.

ScreenActivityWriter makes the relevance decision and serializes accepted states.

MSRecPlayer and ScreenActivityReader index, decode, schedule and display recordings.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 6. Runtime Profile and Java Compatibility


| **Subject** **Documents Java 11, Swing, AWT, Robot, JDK-data streams and Deflate as technical basis.** |
| --- |
## Normative Requirements
Documents Java 11, Swing, AWT, Robot, JDK-data streams and Deflate as technical basis. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the source baseline uses no language features above Java 11.

AWT Robot captured the virtual screen rectangle.

Swing provides Recorder- and player interface available; background work runs outside the EDT.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 7. File Identity and Media Designation


| **Subject** **Defines file extension, Magic, Version and basic recognition rules.** |
| --- |
## Normative Requirements
Defines file extension, Magic, Version and basic recognition rules. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

file extension:.screenactivity.

Magic: 0x53435241, correspondingly ASCII SCRA.

a different Magic MUST as not-MS​​RC-File rejected are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 8. Byte Order and Primitive Data Types


| **Subject** **defines Big Endian, int32, int64, float64, uint8 and uint16 fest.** |
| --- |
## Normative Requirements
defines Big Endian, int32, int64, float64, uint8 and uint16 fest. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Java DataOutputStream and RandomAccessFile use for multibyte values Big Endian.

Frame-types and Opcodes are as individual unsigned bytes interpreted.

RAW-widthn and -heightn are with writeShort/readUnsignedShort transmitted.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 9. String Encoding of the Version 8 Header


| **Subject** **Specifies Branding and time zone identifier as Java Modified UTF-8 with 16-bits-length prefix.** |
| --- |
## Normative Requirements
Specifies Branding and time zone identifier as Java Modified UTF-8 with 16-bits-length prefix. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the fields are by writeUTF written and readUTF read.

the data start is therefore not as fixed byte position assumed.

reader must the file pointer after two UTF-Fieldern as dataStartPosition use.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 10. Pixel Model and Losslessness


| **Subject** **Defines the stored image content as opaque 24-bits-RGB without lossy quantization.** |
| --- |
## Normative Requirements
Defines the stored image content as opaque 24-bits-RGB without lossy quantization. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Internal Java-pixels are as 0xAARRGGBB before.

in the Payload are R, G and B each with eight bits written; Alpha is not stored.

the Decoder reconstructs Alpha as 0xFF; stored RGB-values remain exactly.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 11. Time Base and UTC Semantics


| **Subject** **Defines recording start time and Frame Timestamp as milliseconds since Unix-epoch.** |
| --- |
## Normative Requirements
Defines recording start time and Frame Timestamp as milliseconds since Unix-epoch. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Version 8 writes additionally the string UTC+00:00.

Frame Timestamp are with System.currentTimeMillis captured.

the Player formats the time explicitly in ZoneOffset.UTC with milliseconds.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 12. File Header Version 8


| **Subject** **Specifies the complete field sequence the current Containers.** |
| --- |
## Normative Requirements
Specifies the complete field sequence the current Containers. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

field sequence: Magic, Version, width, height, Captures-per-second, recording start time, Branding, time zone.

width and height describe the entire virtual capture area.

after the time zone field follow immediately the frame units.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 13. Header Field MAGIC


| **Subject** **Defines 0x53435241 as mandatory 32-bits-identifier.** |
| --- |
## Normative Requirements
Defines 0x53435241 as mandatory 32-bits-identifier. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the identifier is first written and first validated.

It serves the rapid type check, not the cryptographic integrity.

A reader may when invalid identifier no additional ScreenActivity-Interpretation attempt.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 14. Header Field VERSION


| **Subject** **Defines the current write version 8 and the readable by the Player readable historical versions.** |
| --- |
## Normative Requirements
Defines the current write version 8 and the readable by the Player readable historical versions. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the current writer MUST the int32-value 8 write.

the current Player accepts 1, 2, 5, 6, 7 and 8.

not listed versions are with IOException rejected.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 15. Header Fields WIDTH and HEIGHT


| **Subject** **Defines image dimensions and their use when allocation and region validation.** |
| --- |
## Normative Requirements
Defines image dimensions and their use when allocation and region validation. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

both values are int32.

the pixel count is with Math.multiplyExact calculates.

all decoded regions must within the resulting image matrix are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 16. Header Field CAPTURES_PER_SECOND


| **Subject** **If differs planned sampling rate of the number actually gespeicherter states.** |
| --- |
## Normative Requirements
If differs planned sampling rate of the number actually gespeicherter states. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the value is float64.

It serves when historical Repeat-units for synthetic time reconstruction.

It guarantees not, that per second correspondingly many frame units stored are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 17. Header Field RECORDING_START_TIME


| **Subject** **Defines the session start as int64 UTC milliseconds.** |
| --- |
## Normative Requirements
Defines the session start as int64 UTC milliseconds. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the Player calculates elapsed time relative to this value.

total duration is time the last logical Frames minus recording start time.

Negative results are in the display to null clamped.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 18. Header Field BRANDING


| **Subject** **Documents the stored provenances- and rights notice.** |
| --- |
## Normative Requirements
Documents the stored provenances- and rights notice. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the writer stores the constant branding text.

the Player displays Branding as Overlay, without the recorded pixels to alter.

legacy files without Field provide a empty string.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 19. Header Field TIMEZONE


| **Subject** **Defines the current string field UTC+00:00.** |
| --- |
## Normative Requirements
Defines the current string field UTC+00:00. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the current reader reads and discards the field content technically.

the player display uses independently of it explicitly UTC.

the Field is part the Version-8-Headers and may during parsing not omitted are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 20. Frame Sequence and End of File


| **Subject** **Defines the File as sequential sequence self-describing frame envelopes until EOF.** |
| --- |
## Normative Requirements
Defines the File as sequential sequence self-describing frame envelopes until EOF. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

There exists in the current contract no embedded end index.

the file pointer for next unit yields itself from header size and compressedLength.

EOF after a completely gelesenen unit terminates the indexing normal.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 21. Frame-Magic


| **Subject** **Defines 0x4652414D as 32-bits-Marker each frame unit.** |
| --- |
## Normative Requirements
Defines 0x4652414D as 32-bits-Marker each frame unit. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the Marker equals ASCII FRAM.

a deviation is as corrupted File treated.

the Marker enables structural synchronization check, replaced however no checksum.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 22. Frame Index


| **Subject** **Defines the int64-Index in the frame header.** |
| --- |
## Normative Requirements
Defines the int64-Index in the frame header. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the writer counts from null ascending.

the current reader reads the Field, uses for navigation but its logical Index.

when Repeat-units can physicalr and logical step differ.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 23. Frame Timestamp


| **Subject** **Defines the int64-capture time each physical state.** |
| --- |
## Normative Requirements
Defines the int64-capture time each physical state. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Confirmed Pending-states retained the original capture time.

the Player builds from it frameTimes to.

time gaps are as difference adjacent logical timestamps calculates.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 24. Frame Type


| **Subject** **Defines the uint8-Field for selection the Payload-Decoders.** |
| --- |
## Normative Requirements
Defines the uint8-Field for selection the Payload-Decoders. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the current writer writes exclusively Type 6.

the Player decoded Type 1, 2, 3, 6 and 7.

unknown values must to a explicit termination lead.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 25. Raw Length and Compressed Length


| **Subject** **Specifies the two int32-length fields and their validation requirements.** |
| --- |
## Normative Requirements
Specifies the two int32-length fields and their validation requirements. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

rawLength is the expected length the uncompressed Payloads.

compressedLength determines exactly the from the File to read byte count.

after Inflate MUST the actuallye length rawLength match.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 26. Deflate Wrapper


| **Subject** **Defines Zlib/Deflate as second lossless compression stage.** |
| --- |
## Normative Requirements
Defines Zlib/Deflate as second lossless compression stage. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the writer uses Deflater.BEST_SPEED.

the reader uses InflaterInputStream.

compression ratio is not normative; the decompressed Payload is normative.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 27. Frame Type 6: Overview


| **Subject** **Specifies the current hierarchical complete-state tree.** |
| --- |
## Normative Requirements
Specifies the current hierarchical complete-state tree. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the tree describes after decoding the complete screen image.

Node consist from REFERENCE, SPLIT or RAW.

the root covers always width times height the Headers.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 28. SPLIT-Node


| **Subject** **Defines Opcode 2 and the recursive spatial partitioning.** |
| --- |
## Normative Requirements
Defines Opcode 2 and the recursive spatial partitioning. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

w1=w/2, h1=h/2, w2=w-w1, h2=h-h1.

child order is top-left, top-right, bottom-left, bottom-right.

Odd dimensions remain by the remaining dimensions completely covered.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 29. RAW-Node


| **Subject** **Defines Opcode 3, region dimensions and RGB-order.** |
| --- |
## Normative Requirements
Defines Opcode 3, region dimensions and RGB-order. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Payload: uint16 width, uint16 height, then row-wise RGB-triplets.

decoded dimensions must exactly the readable by the tree erwarteten dimensions match.

the writer uses RAW, if both axes at most 32 pixels large are and no reference exists.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 30. REFERENCE-Node


| **Subject** **Defines Opcode 1 and Dictionary-ID.** |
| --- |
## Normative Requirements
Defines Opcode 1 and Dictionary-ID. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Payload is a int32-ID.

the ID MUST to a already synchron learned region matching Dimension display.

Missing or outside the list located IDs are format error.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 31. Hierarchical Partitioning Invariants


| **Subject** **Formalizes coverage, order and termination the recursion tree.** |
| --- |
## Normative Requirements
Formalizes coverage, order and termination the recursion tree. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

child rectangles may itself not overlap and must the parent rectangle completely abdecken.

when positive initial size terminates the halving an a RAW-capable leaf.

writer and reader must identical partitioning rules use.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 32. Region Keys and Hashing


| **Subject** **Describes the two 64-bits-hash values together with width and height.** |
| --- |
## Normative Requirements
Describes the two 64-bits-hash values together with width and height. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the key consists from w, h, Hash A and Hash B.

hash values serve only for candidate lookup.

the writer confirms a reference additionally with Arrays.equals and remains thereby against hash collisions content-wise safe.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 33. Dictionary Learning States


| **Subject** **Defines the transition unknown to candidate to Dictionary-entry.** |
| --- |
## Normative Requirements
Defines the transition unknown to candidate to Dictionary-entry. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

First occurrence is as candidate remembered.

On the next same occurrence is the region captured, provided that the budget permits.

Only later occurrence can as REFERENCE encoded are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 34. Deterministic Dictionary Synchronization


| **Subject** **Specifies the implicit mirroring without separate Dictionary-section.** |
| --- |
## Normative Requirements
Specifies the implicit mirroring without separate Dictionary-section. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

after each Type-6-state lead writer and reader same tree traversal from.

ID is the current list size zum capture time.

Abweichende learning rules would all subsequent references unusable machen.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 35. Dictionary Memory Limit


| **Subject** **Defines 192 MiB as maximum pixel budget for stored regions.** |
| --- |
## Normative Requirements
Defines 192 MiB as maximum pixel budget for stored regions. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

budget calculation is w times h times four bytes.

is the budget exceeded, is performed no additional recording this region.

the decodability remains preserved, because RAW/SPLIT still possible are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 36. Candidate Limit


| **Subject** **Defines 250.000 as maximum number remembered, not yet not learned key.** |
| --- |
## Normative Requirements
Defines 250.000 as maximum number remembered, not yet not learned key. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

after reaching the limit are additional candidates not added.

Existing Dictionary-entries remain usable.

the limit protects the running process before unbounded metadata growth.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 37. First Image of a Session


| **Subject** **Defines the first accepted state as immediately to written complete state.** |
| --- |
## Normative Requirements
Defines the first accepted state as immediately to written complete state. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the number changed pixels equals the entiren image area.

stability waiting period is during first image not applied.

the state initializes previousCapturedPixelss and the Dictionary-learning sequence.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 38. Changed-pixels Count


| **Subject** **Specifies countChanged as exact comparison all positions.** |
| --- |
## Normative Requirements
Specifies countChanged as exact comparison all positions. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Two pixels are considered as different, if their int-values differ.

the count compares the current sample state with the last written state.

It is a relevance metric, no spatial segmentation.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 39. Effective Relevance Threshold


| **Subject** **Defines max(user value, 4096) as effective tolerance.** |
| --- |
## Normative Requirements
Defines max(user value, 4096) as effective tolerance. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the visible Default the user is 100 pixels.

the internallye minimum tolerance prevents in the current baseline a effective threshold below 4096.

changes below the tolerance are not written and clear a Pending-candidates.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 40. Pending State


| **Subject** **Defines the provisional recording a greateren change.** |
| --- |
## Normative Requirements
Defines the provisional recording a greateren change. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

A new candidate is copied as a complete int array.

pendingSince and pendingCaptureTime preserved the sample time.

the candidate is not yet no Frame and can by additional instability replaced are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 41. Stability Check


| **Subject** **Defines 500 ms minimum stability before the write.** |
| --- |
## Normative Requirements
Defines 500 ms minimum stability before the write. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

If differs itself the next Sample readable by the candidates by more as the tolerance, starts the waiting period again.

remains the difference within the tolerance, runs the waiting period continues.

after at least 500 ms is the pending state with its original timestamp written.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 42. Semantics of Relevant Screen Actions


| **Subject** **Assigns the filtering the logging purpose to.** |
| --- |
## Normative Requirements
Assigns the filtering the logging purpose to. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Relevance is not from input devices, window titles or application classes derived.

Relevant means in the current Algorithmus: sufficiently large and sufficiently stable visible change.

Short animations, cursor movements and transient menus are thereby typically not as separate state confirms.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 43. Recorder Window Masking


| **Subject** **Defines the neutralization sichtbarer self-generated changes the recorder.** |
| --- |
## Normative Requirements
Defines the neutralization sichtbarer self-generated changes the recorder. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Ist the window visible, is its region relative for capture area determines.

the region is by 32 pixels expanded and to the image boundaries clipped.

current pixels are there before comparison and encoding by pixels the last written state replaced.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 44. Multi-Monitor Capture Area


| **Subject** **Defines the bounding union rectangle all Default-graphics configurations.** |
| --- |
## Normative Requirements
Defines the bounding union rectangle all Default-graphics configurations. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Negative desktop coordinates are possible.

the Container stores a single contiguous image matrix.

Physical monitor boundaries and individual scaling values are not separately serializes.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 45. Capture Scheduler


| **Subject** **Specifies fixed Rate, initial delay and thread profile.** |
| --- |
## Normative Requirements
Specifies fixed Rate, initial delay and thread profile. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

period is rounded 1.000.000.000/fps nanoseconds, at least 1 ns.

initial delay is 300 ms.

the Single-thread-scheduler uses a daemon thread screenactivity-capture.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 46. Busy Guard


| **Subject** **Defines the prevention overlapping full-screen processing operations.** |
| --- |
## Normative Requirements
Defines the prevention overlapping full-screen processing operations. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

capture starts only after successful compareAndSet(false,true).

A concurrent Tick returns back, instead of work to queue.

finally sets busy independently readable by the result back.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 47. Writer Synchronization


| **Subject** **Defines writerLock for generation, write and closing.** |
| --- |
## Normative Requirements
Defines writerLock for generation, write and closing. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

the active writer is within the lock validated.

after Pause or Shutdown may no already scheduled capture run continues write.

closing sets the Field writer to null, before close executed is.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 48. Flush Behavior


| **Subject** **Defines immediate Flush after each actually written Frame.** |
| --- |
## Normative Requirements
Defines immediate Flush after each actually written Frame. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

FrameResult.written controls the Flush.

Ignored Samples trigger no Flush from.

close results also flush and then close from.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 49. Recorder Session Model


| **Subject** **Specifies Ready, Recording, Paused and Finished.** |
| --- |
## Normative Requirements
Specifies Ready, Recording, Paused and Finished. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

running describes active scheduler operation.

sessionOpen describes a not yet open File and writer-session.

Pause terminates only the scheduler; Save or Cancel terminates the session.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 50. Start and Resume


| **Subject** **Defines generation a new File only when closed session.** |
| --- |
## Normative Requirements
Defines generation a new File only when closed session. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Start creates daily folder and writer.

Resume uses same File, same writer and the existing Dictionary-state.

during openr session remain frequency, threshold and Project Name disabled.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 51. Pause


| **Subject** **Defines Pause as recording stop without completion.** |
| --- |
## Normative Requirements
Defines Pause as recording stop without completion. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

running is false.

the current scheduler is shutdownNow terminates.

File, writer, already stored Frames and sessionOpen remain preserved.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 52. Save


| **Subject** **Defines Save as successful session completion.** |
| --- |
## Normative Requirements
Defines Save as successful session completion. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

recording is pauses, writer closed and File retained.

Status changes to Recording completed.

window and Recording List are updated.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 53. Cancel


| **Subject** **Defines Cancel as confirmation-required discarding.** |
| --- |
## Normative Requirements
Defines Cancel as confirmation-required discarding. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

before the deletion appears a Yes/No-prompt.

when confirmation is writer closed and Files.deleteIfExists executed.

counters are to null set; secure physical data destruction is not guaranteed.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 54. Program Termination


| **Subject** **Defines the prompt when openr session and the terminal cleanup path.** |
| --- |
## Normative Requirements
Defines the prompt when openr session and the terminal cleanup path. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

without open session is directly cleaned up.

when openr session decides save prompt between retained and deletion.

TrayIcon is removes, writer closed and JFrame freelygegeben.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 55. Configuration File


| **Subject** **Specifies screen-recorder.properties and their two key.** |
| --- |
## Normative Requirements
Specifies screen-recorder.properties and their two key. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

screenshot.targetDirectory stores the target path.

recording.projectName stores the normalized project name.

Missing values lead to recordings or recording.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 56. Project Name and File Safety


| **Subject** **Defines the normalization the project part in the file name.** |
| --- |
## Normative Requirements
Defines the normalization the project part in the file name. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

control characters and \/:*?"<>| are by underscore replaced.

whitespace is to underscore; follow are collapsed.

leading and trailing periods, leading and trailing underscores and leading and trailing spaces are removes; empty yields recording.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 57. Storage and Filename


| **Subject** **Defines daily folder and timestamped file name.** |
| --- |
## Normative Requirements
Defines daily folder and timestamped file name. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

daily folder equals LocalDate.toString.

Filename: Projekt_yyyy-MM-dd_HH-mm-ss-SSS.screenactivity.

time for directory and name is local system time; container timestamps are UTC milliseconds.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 58. Recording List


| **Subject** **Specifies recursive seek, sorting and actions.** |
| --- |
## Normative Requirements
Specifies recursive seek, sorting and actions. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Files.walk finds regular files with extension.screenactivity without regard the case.

sorting is performed descending after last change.

each row provides Play and Delete as well as a size display.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 59. Application Icon icon.ico


| **Subject** **Defines provenance, selection, use and fallback behavior the Application Icons.** |
| --- |
## Normative Requirements
Defines provenance, selection, use and fallback behavior the Application Icons. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

MSRec seeks to icon.ico in the current working directory.

the ICO-Parser selects the entry with the largestn image area and passes its data an ImageIO.

The image is used as the window and tray icon; if it is absent or fails to load, an internally drawn fallback icon remains in use.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 60. ICO Read Logic


| **Subject** **Documents the implemented Little-Endian-evaluation the ICO-directory.** |
| --- |
## Normative Requirements
Documents the implemented Little-Endian-evaluation the ICO-directory. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Header must reserved=0 and type=1 contain.

widthn- or heightnbyte 0 means 256.

Offset and length are validated; the largest valid entry is read.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 61. System-Tray Functionality


| **Subject** **Specifies Start/Pause/Resume, Cancel, Save, Show window and Exit.** |
| --- |
## Normative Requirements
Specifies Start/Pause/Resume, Cancel, Save, Show window and Exit. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

labels and enabled states follow the recorder state.

Duplicate control paths from window and Tray call same methods to.

Tray is only configured, if SystemTray supports is.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 62. Player Opening and Indexing Phase


| **Subject** **Defines Opening, index building and error handling before the display.** |
| --- |
## Normative Requirements
Defines Opening, index building and error handling before the display. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

MSRecPlayer.open creates ScreenActivityReader and calls buildIndex to.

when indexing error is the reader closed and the IOException propagated.

Only after successful index building is PlaybackWindow creates.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 63. Player Version Compatibility


| **Subject** **Specifies the accepted Container-versions.** |
| --- |
## Normative Requirements
Specifies the accepted Container-versions. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

versions 1, 2, 5, 6, 7 and 8 are allowed.

Legacy-versions use dataStartPosition 32.

Version 8 determines dataStartPosition after Branding and time zone.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 64. Player Indexing Algorithm


| **Subject** **Defines the sequential Erfassung logical timestamps.** |
| --- |
## Normative Requirements
Defines the sequential Erfassung logical timestamps. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Normale frame units create a frameTimes-entry.

Type 7 can multiple logische entries create.

frameCount is daher number logical Wiedergabeschritte, not zwingend number physicalr frame envelopes.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 65. Repeat Time Reconstruction


| **Subject** **Specifies the time sequence historischer Type-7-units.** |
| --- |
## Normative Requirements
Specifies the time sequence historischer Type-7-units. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

step size is max(1, round(1000/capturesPerSecond)).

without previous Frame is backward readable by the unit timestamp gerechnet.

with previous Frame starts the sequence a step later; values are to the unit timestamp clamped.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 66. Decoder State


| **Subject** **Defines pixel matrix, legacy region states, hierarchisches Dictionary and Repeat-counters.** |
| --- |
## Normative Requirements
Defines pixel matrix, legacy region states, hierarchisches Dictionary and Repeat-counters. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

all state-dependent structures are when Reset cleared.

the file pointer returns to dataStartPosition back.

decodedFrame is to -1 set.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 67. Forward Decoding


| **Subject** **Defines readFrame as sequential decoding until zum target.** |
| --- |
## Normative Requirements
Defines readFrame as sequential decoding until zum target. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

is the target after decodedFrame, are intermediate states completely processed.

The result is copied into a new BufferedImage of type TYPE_INT_RGB.

the internallye pixel state remains for the next forward step preserved.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 68. Backward Seek


| **Subject** **Defines Reset and againe decoding as correct Seek-Weg.** |
| --- |
## Normative Requirements
Defines Reset and againe decoding as correct Seek-Weg. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

target less or equal to decodedFrame triggers resetDecoder from.

A direct seek in Type-6-data would be because of implicit Dictionary not reliable.

correctness is against maximum seek speed prioritized.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 69. Compatibility Type 1


| **Subject** **Specifies complete keyframes.** |
| --- |
## Normative Requirements
Specifies complete keyframes. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Payload starts with int32 pixel count.

the count MUST width times height match.

RGB triplets for all pixels follow in linear order.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 70. Compatibility Type 2


| **Subject** **Specifies run-based deltas.** |
| --- |
## Normative Requirements
Specifies run-based deltas. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Payload starts with int32 runCount.

each Run contains int32 start, int32 length and length RGB-triplets.

Start and length must within the pixel matrix are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 71. Compatibility Type 3


| **Subject** **Specifies region definitions, references, and final runs.** |
| --- |
## Normative Requirements
Specifies region definitions, references, and final runs. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

block grid uses 256-pixels-base blocks.

Definitions speichern block index, stateId, dimensions, pixel count and RGB.

references address previously stored states over block index and stateId.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 72. Compatibility Type 7


| **Subject** **Specifies repetition of the current pixel state.** |
| --- |
## Normative Requirements
Specifies repetition of the current pixel state. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Payload contains int32 repeat count n.

n MUST at least 1 its.

the current writer creates Type 7 not; reader and Extractor support it for older files.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 73. Player Window and Always-on-Top Behavior


| **Subject** **Defines title, size, position and foreground behavior.** |
| --- |
## Normative Requirements
Defines title, size, position and foreground behavior. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

title contains file name and rights notice.

window size is to 95 percent the screen clamped.

setAlwaysOnTop(true) keeps the Player over the recorder window.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 74. Player: Play, Pause, and Restart


| **Subject** **Specifies the basic playback sequence.** |
| --- |
## Normative Requirements
Specifies the basic playback sequence. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Play starts only when existing Frames and not already laufender playback.

Pause terminates the scheduler, removes notifications and sets the label back.

Restart seeks to Frame 0.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 75. Player: Single-Step Navigation


| **Subject** **Defines previous and next logical step.** |
| --- |
## Normative Requirements
Defines previous and next logical step. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

single step pauses first.

target is to the valid region clamped.

Dekodierung is performed over same Seek-Pfad wie the Timeline.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 76. Player: Timeline


| **Subject** **Specifies JSlider mapping and triggering.** |
| --- |
## Normative Requirements
Specifies JSlider mapping and triggering. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

region is 0 until frameCount-1, clamped to Integer.MAX_VALUE.

Seeking is triggered only after the user is no longer actively adjusting the slider.

Internal updates are with internallyalTimeline against feedback protected.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 77. Player: Seek Concurrency


| **Subject** **Defines Single-thread-Executor, seekBusy and UI-lock.** |
| --- |
## Normative Requirements
Defines Single-thread-Executor, seekBusy and UI-lock. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

seek operations block not the Swing-EDT.

during the seek are relevant controls disabled.

after successful display is a previously laufende playback again scheduled.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 78. Playback Mode Action Mode


| **Subject** **Defines action-oriented instead of time-accurate display.** |
| --- |
## Normative Requirements
Defines action-oriented instead of time-accurate display. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

base duration je state is max(minimum, round(1000/speed)).

Long real gaps are not completely waited out.

Optional notification makes the skipped time visible and chapterMillis extends the following state once.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 79. Playback Mode Emulate Original Speed


| **Subject** **Defines delay from real Gap and speed factor.** |
| --- |
## Normative Requirements
Defines delay from real Gap and speed factor. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Delay is max(minimum, round(gap/speed)).

gap notifications the Action-mode are not displayed.

minimum frame display time can a exactly proportional speed-up limit.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 80. Speed Control


| **Subject** **Specifies 0.25x, 0.5x, 1x, 2x, 4x and 8x.** |
| --- |
## Normative Requirements
Specifies 0.25x, 0.5x, 1x, 2x, 4x and 8x. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

speedBox returns the numeric factor.

when conflict with minimum is je after change minimum time or speed adjusted.

Effective displays min(requested, reference/minimum).
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 81. Minimum Display Time


| **Subject** **Defines minMillis with Default 1000 ms, Minimum 50 ms and Maximum 60000 ms.** |
| --- |
## Normative Requirements
Defines minMillis with Default 1000 ms, Minimum 50 ms and Maximum 60000 ms. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

It clamped the shortest planned state duration.

It supports readability when high speeds.

It can dazu lead, that the effective factor below the selected factor is.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 82. Time-Gap Notification


| **Subject** **Defines threshold, text and display duration in the Action-mode.** |
| --- |
## Normative Requirements
Defines threshold, text and display duration in the Action-mode. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

default threshold is 2.0 seconds.

text reads HH:MM:SS without relevant screen changes skipped.

default notification duration is 1000 ms; when 0 is no notification shown.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 83. Chapter Extension


| **Subject** **Defines chapterMillis as one-time extension after a Gap-notification.** |
| --- |
## Normative Requirements
Defines chapterMillis as one-time extension after a Gap-notification. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

The default is 1000 ms.

chapterBoost is after use reset.

the function gives the first state of a new visible work section additional reading time.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 84. Time and Action Indicators


| **Subject** **Specifies Action N/total, elapsed/total and previous Gap.** |
| --- |
## Normative Requirements
Specifies Action N/total, elapsed/total and previous Gap. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Action counts from 1 for the visible state.

time format is HH:MM:SS.

Prev. gap appears from the second state.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 85. Branding and UTC Overlay


| **Subject** **Defines the not destructive player display bottom right.** |
| --- |
## Normative Requirements
Defines the not destructive player display bottom right. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Overlay consists from semi-transparent black background and light text.

There displays Branding and frame time in the Format yyyy-MM-dd HH:mm:ss.SSS UTC+00:00.

Overlay is during Paint creates and modifies the decodierte BufferedImage not.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 86. Automatic Fit


| **Subject** **Specifies fitting an the Viewport without upscaling over 100 percent.** |
| --- |
## Normative Requirements
Specifies fitting an the Viewport without upscaling over 100 percent. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Fit is Minimum from widthn- and heightnquotient.

lower limit the control is 5 percent.

after window resize is the calculation per 120-ms-Swing-Timer delayed.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 87. Zoom Control


| **Subject** **Defines editable percentwerte, limitations and mouse-wheel factor.** |
| --- |
## Normative Requirements
Defines editable percentwerte, limitations and mouse-wheel factor. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

presets range of 25 until 200 percent; freelye input is possible.

control clamped to 5 until 1600 percent, ImagePanel internally to at least 10 percent.

mouse-wheel factor is 1.12 to the power of negative precise wheel movement.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 88. Anchor-Based Zoom


| **Subject** **Specifies preservation the image points below the mouse pointer.** |
| --- |
## Normative Requirements
Specifies preservation the image points below the mouse pointer. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

before scaling is the anchor position in image coordinates converted.

after Revalidate is the ViewPosition so set, that same image point as closely as possible am same location remains.

target position is to the valid scroll range clamped.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 89. Pan


| **Subject** **Defines Panning with left mouse button when oversized image.** |
| --- |
## Normative Requirements
Defines Panning with left mouse button when oversized image. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Pan is only possible, if preferred image size the Viewport in at least a axis exceeds.

initial mouse- and initial viewport position are stored.

during Pan is MOVE_CURSOR uses; position remains within the image boundaries.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 90. Rendering Quality


| **Subject** **Defines pixel-accurate 100-percent-display and quality interpolation otherwise.** |
| --- |
## Normative Requirements
Defines pixel-accurate 100-percent-display and quality interpolation otherwise. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

when Zoom 1.0 is drawImage without Resampling uses.

Other zoom levels use bicubic Interpolation and VALUE_RENDER_QUALITY.

so that remains text when 100 percent exactly, during scaling readable smoothed are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 91. CenteredViewportLayout


| **Subject** **Specifies centering less images and scrollability large images.** |
| --- |
## Normative Requirements
Specifies centering less images and scrollability large images. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

view size is at least the viewport size.

ImagePanel calculates drawX and drawY for centering.

For large images, the view position is clamped to the permitted limits.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 92. Corrupted Files and Early Terminations


| **Subject** **Summarizes mandatory structural validations together.** |
| --- |
## Normative Requirements
Summarizes mandatory structural validations together. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Invalid Magic, Version, Marker, types, dimensions, Runs, Dictionary-IDs or Inflate-lengths lead to IOException.

the Player pauses and displays ScreenActivity playback error.

the Implementation attempts no silent repair or heuristic continuation.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 93. Extractor


| **Subject** **Specifies the command-line tool for PNG output.** |
| --- |
## Normative Requirements
Specifies the command-line tool for PNG output. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Invocation expects input file and output directory.

file name follow frame_%012d.png.

the current Extractor accepts 1, 2, 5, 6 and 7, but not Version 8 with extended Header.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 94. Privacy and Access Protection


| **Subject** **Documents limitations the Formats in the handling with sensitive image content.** |
| --- |
## Normative Requirements
Documents limitations the Formats in the handling with sensitive image content. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

ScreenActivity performs no automatic redaction or content classification before.

compression is no encryption.

Protection must over capture selection, Filesystem and if applicable encrypted storage medium be provided.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 95. Integrity and Evidentiary Value


| **Subject** **Distinguishes structural validations of cryptographic integrity from.** |
| --- |
## Normative Requirements
Distinguishes structural validations of cryptographic integrity from. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Magic, Marker and lengths detect various corruption.

There exist no hash chain, signature or authenticity guarantee.

The file is a technical work log, not a tamper-evident evidence container.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 96. Recorder Performance Profile


| **Subject** **Describes dominant costs and limitations.** |
| --- |
## Normative Requirements
Describes dominant costs and limitations. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Each sample captures the entire virtual image area and creates an int array.

pixel comparison is linear in the image area.

Large, frequently changing video content are less suitable as predominantly static development interfaces.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 97. Player Performance Profile


| **Subject** **Describes indexing, forward playback and backward seeks.** |
| --- |
## Normative Requirements
Describes indexing, forward playback and backward seeks. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

On the Opening is the entire frame structure read.

Forward playback uses continuous Decoder State.

backward seeks bauen state and Dictionary from start of the file again to.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 98. Writer Conformance


| **Subject** **Defines minimum requirements an a compatible Version-8-generation.** |
| --- |
## Normative Requirements
Defines minimum requirements an a compatible Version-8-generation. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Header and frame envelopes must exactly in specified order written are.

Type-6-tree, learning rule, IDs and Deflate-Payload must the contract match.

timestamp and image dimensions must consistent and decodable its.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 99. Reader Conformance


| **Subject** **Defines minimum requirements an a compatible decoding.** |
| --- |
## Normative Requirements
Defines minimum requirements an a compatible decoding. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

reader must Header, lengths and structure validate.

Type-6-Dictionary must deterministically mirrored are.

unknown versions or types may not as known structures misinterpreted are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 100. Round-Trip Acceptance


| **Subject** **Defines pixel-accurate Validation the current write- and read path.** |
| --- |
## Normative Requirements
Defines pixel-accurate Validation the current write- and read path. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Synthetic states are written and again decoded.

all RGB-values must position-identical its.

additionally are timestamp, Branding, data start and frame count to validate.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 101. Filter Acceptance


| **Subject** **Defines deterministic validations for Relevance and stability.** |
| --- |
## Normative Requirements
Defines deterministic validations for Relevance and stability. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

change below effective threshold creates no Frame.

Unstable candidate sets its waiting period back.

A 500 ms stabiler candidate is with original capture time stored.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 102. Player Acceptance


| **Subject** **Defines validations the user functions and timing models.** |
| --- |
## Normative Requirements
Defines validations the user functions and timing models. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

forward playback, Backward Seek, Slider, single step and Restart must same target state provide.

Action- and Originalmodus must different Delay-Semantik display.

Zoom, Anchor-Based Zoom, Pan, centering, Branding and UTC-display are separately to validate.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 103. Version Maintenance


| **Subject** **Defines rules for futuree changes the bytestromvertrags.** |
| --- |
## Normative Requirements
Defines rules for futuree changes the bytestromvertrags. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

changes an Header, frame envelope, tree operations or learning rule require a new format version.

Neue optional sections must unambiguously recognizable and length-bounded its.

Existing versions may not retroactively semantically redefined are.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 104. Future Compatibility Non-Goals


| **Subject** **Prevents implicit extensions without explicit contract.** |
| --- |
## Normative Requirements
Prevents implicit extensions without explicit contract. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

Audio, encryption, signature or end index may not invisibly in Version 8 inserted are.

A reader should actually implemented versions explicitly list.

Neue Profile must their impact to Seek, Dictionary and losslessness document.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# 105. Final Overall Requirements


| **Subject** **Summarizes the binding overall baseline this specification together.** |
| --- |
## Normative Requirements
Summarizes the binding overall baseline this specification together. The following statements are normative for the documented implementation baseline wherever they describe an actually written or read field, an algorithm, a state transition, or a visible user function. Explanatory statements of purpose do not modify the byte-level contract.

ScreenActivity Version 8 is a lossless, compressed state container for relevant screen actions.

MSRec controls local recording, stability filter, session, Storage, list, Tray and icon.ico.

MSRecPlayer provides compatible decoding, Index, Action- and Originalmodus, gap notifications, navigation, Zoom, Pan, Branding and UTC.
## Implementation Reference
The reference implementation implements this clause in the MSRec, ScreenActivityWriter, MSRecPlayer, ScreenActivityReader, ImagePanel, or MSRecExtractor classes. An independent compatible reader or writer may use a different internal design, but MUST preserve the same observable values, ordering, state transitions, and error boundaries wherever this clause affects the file-format contract.
## Interoperability Implications
A deviation is format-relevant if it produces a different byte sequence, spatial reconstruction, dictionary-ID sequence, or logical time index. Pure presentation and user-interface variations are permitted provided they do not alter the decoded RGB image, stored timing information, or defined navigation behavior.
## Verification Guidance
Positive test: A valid state or valid file is processed without information loss.

Boundary test: Minimum, maximum, and transition values are handled deterministically.

Negative test: Invalid markers, dimensions, IDs, lengths, or states produce an explicit error rather than silent misinterpretation.

# Appendix A. Compact Binary Grammar
the following notation is a compact formal summary. all mehrbyteigen integers and float64-values are Big Endian. UTF denotes Java DataOutput Modified UTF-8 with uint16-byte count.

`ScreenActivity8 = MAGIC:int32, VERSION:int32, WIDTH:int32, HEIGHT:int32, FPS:float64, START:int64, BRANDING:UTF, TIMEZONE:UTF, FRAME*`

`FRAME = FRAME_MAGIC:int32, INDEX:int64, TIMESTAMP:int64, TYPE:uint8, RAW_LENGTH:int32, COMPRESSED_LENGTH:int32, PAYLOAD:octet[COMPRESSED_LENGTH]`

`PAYLOAD = zlib-deflate(RAW_PAYLOAD), where len(RAW_PAYLOAD) = RAW_LENGTH`

`TYPE6 = NODE(width=WIDTH, height=HEIGHT)`

`NODE(w,h) = REFERENCE | SPLIT(children TL,TR,BL,BR) | RAW(w,h)`

`REFERENCE = 0x01, DICTIONARY_ID:int32`

`SPLIT = 0x02, NODE(w1,h1), NODE(w2,h1), NODE(w1,h2), NODE(w2,h2)`

`RAW = 0x03, WIDTH:uint16, HEIGHT:uint16, RGB:octet[3*WIDTH*HEIGHT]`

# Appendix B. Field Register


| **Level** | **Field** | **Type** | **Meaning** | **Validation** |
| --- | --- | --- | --- | --- |
| File | MAGIC | int32 | ScreenActivity identifier | 0x53435241 |
| File | VERSION | int32 | format version | 8 for the writer |
| File | WIDTH/HEIGHT | int32 | image matrix | multiplyExact |
| File | FPS | float64 | sampling rate | greater than 0 in the recorder |
| File | START | int64 | UTC milliseconds | Time Base |
| File | BRANDING | UTF | provenance | readUTF |
| File | TIMEZONE | UTF | UTC+00:00 | readUTF |
| Frame | FRAME_MAGIC | int32 | Frame marker | 0x4652414D |
| Frame | INDEX | int64 | physical index | writer starting at 0 |
| Frame | TIMESTAMP | int64 | UTC milliseconds | index time |
| Frame | TYPE | uint8 | payload type | known type |
| Frame | RAW_LENGTH | int32 | uncompressed length | exact match |
| Frame | COMPRESSED_LENGTH | int32 | on-disk length | non-negative |
| Typee 6 | OP | uint8 | node type | 1, 2, or 3 |
# Appendix C. Conformance Checklist
☐ Magic, Version and byte order correct

☐ Version-8-UTF-fields completely read

☐ dataStartPosition dynamically determines

☐ Frame-Marker and lengths validated

☐ Inflate-length exactly validated

☐ Type-6-child order TL, TR, BL, BR

☐ RAW-dimensions against expected region validated

☐ Dictionary-learning rule identical

☐ Dictionary-ID-order deterministically

☐ RGB pixel-identical

☐ Zeitindex including Repeat correct

☐ backward seeks sets Decoder completely back

☐ Action- and Originalmodus separately

☐ Zoom 100 percent without Resampling

☐ icon.ico with fallback documents

☐ Extractor-limit Version 8 clearly identified





