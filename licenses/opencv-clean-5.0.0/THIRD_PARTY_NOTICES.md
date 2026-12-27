# cv2 package notices

This cv2 package was built locally from OpenCV 5.0.0 for FilmClean.
It was configured with FFmpeg, video I/O and GUI modules disabled, and with
static linking into the Python extension.

Included third-party code and licenses:

- OpenCV — Apache-2.0 — `LICENSE-OpenCV.txt`
- protobuf (Google) — BSD-3-Clause — `LICENSE-protobuf.txt`
- zlib — zlib license — `LICENSE-zlib.txt`
- KleidiCV 26.03 — Apache-2.0 — `LICENSE-KleidiCV.txt`
- FlatBuffers — Apache-2.0 — `LICENSE-flatbuffers.txt`
- Carotene / tegra HAL (NVIDIA and contributors) — BSD-3-Clause — `LICENSE-carotene.txt`

Build options and hashes are recorded in `build-info.txt` in the vendor
directory (not shipped in the app). Full OpenCV source:
https://github.com/opencv/opencv/tree/5.0.0
