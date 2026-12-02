# K-VIDEO | Video Production & Storyboard Lifecycle Protocol
Version: 1.0.0 | Date: 2026-12-02 | Status: Approved for publication
Scope: All video production workflows; cross-chat deployment and operational verification tracked separately.

## 1. Purpose
Make videos reviewable, reproducible, version-controlled and recoverable. The storyboard is both the pre-production review artifact and the permanent visual reference for archival and future edits.

## 2. Initiation
Define audience, objective, deliverable, resolution/aspect ratio, duration, audio, playback/loop behavior, platform, visual standards, source permissions and acceptance criteria. Distinguish proposed features from committed requirements. Link the project and task records.

## 3. Storyboard before rendering — mandatory gate
Create a versioned scene register with stable scene IDs, exact on-screen text, narration if applicable, individual visual previews, start/end times, durations, transitions, animation and audio instructions. Show a contact sheet for orientation and each slide individually at readable size; never require video playback to review or edit the storyboard. Provide editable text for precise revisions. Distinguish reference imagery from final render-ready artwork. Archive the review package before requesting approval.

## 4. Review and controlled changes
Allow review, approval and revision by scene. Preserve unchanged scene assets byte-for-byte whenever possible; never silently redesign them. For text-only edits, prefer precise editable layers or local text replacement; if a necessary change affects other artwork, disclose it and obtain approval. Track version, scene IDs, change requests, approval evidence and superseded revisions. Re-present changed scenes individually and the complete storyboard when requested. Require explicit approval of the final scene sequence, wording, visuals, timing and audio/animation plan before final MP4 production. Concept approval alone does not approve replacement artwork.

## 5. Production
Render from the approved assets and timing manifest. Retain a separate source package, without storyboard review labels in final output unless requested. Match the approved graphics, wording, numbering, aspect ratio, motion and audio; report any deviations instead of silently substituting. For loops, test the end-to-start transition and playback settings. No external publication without authorization.

## 6. Quality assurance
Inspect every rendered scene, including opening/closing frames and transitions, for readability, clipping, spelling, timing, contrast, consistency and approved rule accuracy. Check actual codec, resolution, frame rate, duration, audio streams and file integrity with media inspection tools. Compare final frames with approved references; verify unchanged graphics and validate animations actually implemented. Test target-device readability and repeat playback where access permits. Record passed, failed and untested checks separately. Do not claim completed animation or seamless playback without evidence.

## 7. Backup and archive — mandatory gate
On each substantive revision, save the available storyboard originals, individual slides, exact script, timing/transition manifest, source graphics or editable project files, and review/approval metadata to the authorized private GitHub project folder. Preserve immutable versions, with a current pointer/index to the latest approved version. Keep prior drafts distinguishable from approved and rendered states. On final rendering, add representative frames, final video metadata and checksum, QA report and the final MP4 or durable authorized storage link. For large binaries, use a supported Git LFS or approved private asset store with explicit links; never commit private assets to a public repository. Archive actual bytes, not merely filenames or references. Label recovered frames and reconstructed contact sheets as such; do not equate flattened artwork with editable source. Record missing originals explicitly.

## 8. Verification and recovery
Read back repository artifacts, verify paths, file sizes/checksums or Git blob identities and version links, and test restoration of the storyboard. Update project register and context links where applicable. If binary transfer fails, preserve an actual portable ZIP with manifest, provide it to the user, record a pending GitHub upload and retry idempotently when supported. A text-only commit does not satisfy binary archival. Do not overwrite unrelated files.

## 9. Lifecycle and definition of done
Draft -> storyboard review -> approved storyboard -> rendered -> QA verified -> archive verified -> published (only if requested).
Report partial completion if any gate remains open. K-DOCE governs controlled document approval; K-CONTEXT governs durable private context capture and verification. A new material revision returns to storyboard review. Keep final MP4 production distinct from storyboard approval and from publishing.

## 10. Standard folder structure
video-production/<video-id>/versions/<version>/{storyboard.md, storyboard.json, contact-sheet, slides/, source-assets/, approvals.md, render-manifest.json, qa.md}
video-production/<video-id>/current.json
video-production/index.json
Use stable IDs and descriptive filenames. Store binary files with their native extensions. Prefer lossless originals, not compressed thumbnails.

## 11. Governance integration and change log
- [K-DOCE](k-doce-protocol.md) governs controlled document review, metadata and approval; K-VIDEO governs the video-specific storyboard and render gates.
- [K-CONTEXT](k-context-project-protocol.md) governs incremental private capture, checkpoint indexing and recovery. Neither protocol waives actual binary archival or verification.
- 2026-12-02 — v1.0.0: User explicitly approved v0.1.0 for publication and reciprocal governance integration. No substantive production requirements changed.
