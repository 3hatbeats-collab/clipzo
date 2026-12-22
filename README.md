# CLIPZO MVP

A browser-based video cropping and trimming prototype.

## Run it
1. Unzip the project.
2. Open `index.html` in a current desktop Chrome or Edge browser.
3. Upload a video you own or are authorised to edit.
4. Choose an aspect ratio, adjust crop position, trim start/end, add text/subtitles, and export.

For best results, run from a local static server:
- Python: `python -m http.server 8000`
- Then visit `http://localhost:8000`

## What works in this MVP
- Local video upload.
- Direct video-file URL import when the remote host allows CORS.
- Trim by start and end time.
- 9:16, 16:9 and 1:1 output.
- Adjustable crop position.
- Text/subtitle overlay (burned into the exported video).
- Browser-based WebM export using MediaRecorder.

## Important limitations
- YouTube watch-page URLs are not downloaded or extracted. YouTube does not provide a general-purpose API for downloading arbitrary videos. For videos you own, download an authorised source through YouTube Studio where available, then upload the file.
- Direct URL import requires a direct video file and CORS permission from the hosting server.
- Export is WebM in this prototype. MP4/H.264 export, SRT/VTT subtitle files, multiple subtitle cues, audio controls, cloud rendering, accounts, payments, and production-grade job queues are not included yet.
- Browser support and performance depend on the device and source video. Long/high-resolution videos may exhaust memory.
- This is a prototype, not a production-ready hosted SaaS.

## Suggested production architecture
- Frontend: Next.js + TypeScript + Tailwind.
- Upload: signed multipart uploads to object storage (Cloudflare R2 or S3-compatible storage).
- Processing API: Node.js job API with a queue (BullMQ/Redis).
- Render workers: FFmpeg in isolated containers; generate MP4/H.264 + AAC, thumbnails and downloadable files.
- Database: PostgreSQL for users, projects, render jobs, plans and usage.
- Auth: managed auth provider.
- Payments: Razorpay for India, Stripe where supported for international customers.
- Storage lifecycle: auto-delete source and output files after a defined retention period.
- Security: validate file signatures and codecs, enforce size/duration limits, rate-limit imports, isolate FFmpeg, and never accept arbitrary remote URLs without SSRF protections.

## Recommended next build milestones
1. Add real subtitle cue editor (SRT/VTT import and timed captions).
2. Add crop preview with draggable frame.
3. Add MP4 export via server-side FFmpeg workers.
4. Add user accounts, projects and render history.
5. Add free tier limits and paid plans only after validating repeat usage.
