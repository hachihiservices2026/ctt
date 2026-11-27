# CHANGELOG — HACHIHI COUNTER-STRIKE (Map Pack Architecture)

## [1.0.0 - Map Pack Refactor] - 2026-11-26
- Tách kiến trúc bản đồ thành các module độc lập tại `client/src/maps/`:
  - `MapRegistry.js`: Tự động quét, chống trùng ID, lọc theo môi trường/tên và hỗ trợ `refreshMaps()`.
  - `MapValidator.js`: Xác thực `map.json` (semver, ID, đường dẫn an toàn) và `spawns.json`.
  - `MapLoader.js`: Tải `spawns.json`, `lighting.json`, `scene.glb`, `collision.glb` và giải phóng geometry/material/texture khi chuyển map.
  - `MapManager.js`: Điều phối vòng đời map (`loadMap`, `unloadCurrentMap`, `getCurrentMap`, `getSpawnPoint`, `setQuality`).
  - `MapEnvironment.js`, `MapCollision.js`, `MapSpawnManager.js`.
- Bổ sung các Map Pack mẫu `map-desert`, `map-warehouse`, `map-forest` và khuôn mẫu `map-template`.
- Thêm `client/tools/build-catalog.js` sinh `catalog.json` cho môi trường web/build.
- Bổ sung tài liệu `MAP-PACK-SDK.md`.
