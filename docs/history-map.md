# Commit 編號對照（2026-11-29 倉庫整理）

2026-11-29 公開整理倉庫時改寫了 Git 歷史，移除了僅供本機使用的工作檔與提交尾註。所有 commit 的時間都沒有改變，
但 commit 編號因此改變。本檔列出舊文件引用的舊編號所對應的新 commit。

- 其他變動：同時從歷史移除了 `docs/restore-from-backup.md`（現改為[公開短檔](restore-from-backup.md)）與
  `docs/incidents/2026-10-16-mac-heavy-lock-rust-hnsw-text-6.md`。
- 驗證：以 author 時間、committer 時間加標題配對 129 組 commit，沒有重複配對；除上述變動外，檔案內容逐位元相同。
- 沒有對應新 commit 的 8 個 commit，只改了被移除的工作檔。
- 2026-11-28 的最後一個 commit 也改了標題，所以不在上述配對中：舊 `1337140` 對應新 `5f7bb73`，兩者的時間與檔案內容完全相同。
  沒有文件引用這個舊編號。

下表是公開檔案（decision、`docs/`、`results/` 的 README 與報告、`activeperception/seal.py`）引用的 23 個舊編號，
全部有一對一的新 commit。其中 4 個也是封存報告 `git_commit` 欄位的值：`results/test-v1/report.json`（`3dd52b9`）、
`results/holdout/report.json`（`e450414`）、`results/nav-b0c/b0_report.json`（`1a973b2`）、`results/nav-b0d/b0_report.json`（`76e431d`）。
引用處都保留原來的舊編號：decision 不改寫，`results/` 的報告與 README 也已釘進 `SEALED.sha256`。標題過長的以 … 截短。

| 舊 | 新 | 標題 | 引用處 |
| --- | --- | --- | --- |
| `0b26e44` | `f7d1a18` | decision 022 appendix A: occupied-location radius 0.06 m (dev check, before formal data) | decision [023](decisions/023-r0b-result.md) |
| `1478c71` | `bc4d3fc` | H-P development report tooling (decision 037 appendix A): … | [`docs/hp-development.md`](hp-development.md) |
| `1a973b2` | `25baae4` | nav: record git commit and runs dir in B0 analysis reports | [`results/nav-b0c/README.md`](../results/nav-b0c/README.md)；[`results/nav-b0c/b0_report.json`](../results/nav-b0c/b0_report.json) 的 `git_commit` |
| `3191947` | `416fc71` | v3 formal data (decision 025): v3 and v3-dx, 160 episodes each, split v3-eval … | decision [026](decisions/026-v3-formal-result.md) |
| `364f5b0` | `81f0d9b` | decision 020: R0 scope + R0a protocol (pre-registered) and image selection | decision [021](decisions/021-r0a-result.md) |
| `3c67bbd` | `40691c7` | results(v5): formal run once (decision 034) - X1-X4 pass … | decision [035](decisions/035-v5-formal-result.md) |
| `3d40ae3` | `d7953bb` | v5 formal episode sets (decision 034): rendered and labelled after the freeze … | decision [035](decisions/035-v5-formal-result.md) |
| `3dd52b9` | `1e0b3c0` | feat(M5): frozen v1 config and one-shot formal test runner (dryrun on val verified) | decision [010](decisions/010-core-test-result-and-gate.md)、[014](decisions/014-core-closure.md)；[`results/test-v1/README.md`](../results/test-v1/README.md)；[`results/test-v1/report.json`](../results/test-v1/report.json) 的 `git_commit`；[`activeperception/seal.py`](../activeperception/seal.py) |
| `4955086` | `708e9c9` | NEXT: B2 run steps (nav-b2 specs written, teleport render running) | decision [019](decisions/019-b2-result-and-advanced-b-closure.md)；[`results/nav-b2/README.md`](../results/nav-b2/README.md) |
| `57cf876` | `c30d8eb` | decision 037 appendix A: H-P development protocol (approved by the user; written before any run) … | decision [037](decisions/037-d3p0-diagnosis-and-proposal.md)；[`docs/hp-development.md`](hp-development.md) |
| `65c1fcb` | `560fa40` | v5 formal specs (decision 034): v5 and v5-dx, 160 episodes each, split v5-eval … | decision [035](decisions/035-v5-formal-result.md) |
| `69ed3b7` | `edbf47c` | Freeze v4 (decision 031): nav-pose-v4 … | decision [032](decisions/032-v4-and-d3-formal-result.md) |
| `76e431d` | `1d67587` | nav: specs_by_id includes nav-b0d … | [`results/nav-b0d/README.md`](../results/nav-b0d/README.md)；[`results/nav-b0d/b0_report.json`](../results/nav-b0d/b0_report.json) 的 `git_commit` |
| `7a253e5` | `7febbdc` | v4 + D3 formal run once (decision 031): W1-W6 and D1 pass … | decision [032](decisions/032-v4-and-d3-formal-result.md) |
| `7a9bfb6` | `bc1c97a` | v4 formal episode sets (decision 031): rendered and labelled after the freeze … | decision [032](decisions/032-v4-and-d3-formal-result.md) |
| `91d56f1` | `cd760d0` | feat(M2): Gazebo Harmonic verified on Mac arm64; world gen-v2 (fire hydrant); depth/label sensing | decision [001](decisions/001-environment-and-platform.md) |
| `a1b3ae0` | `a9a178d` | results(v3): formal run once (decision 025) - V1, V2, V3, V5 pass; V4 (D2xL2) fails … | decision [026](decisions/026-v3-formal-result.md) |
| `a92b440` | `aebf454` | Freeze v5 (decision 034): frozen v4 + see-v5 (bracketed, k = 14) … | decision [035](decisions/035-v5-formal-result.md) |
| `ad84251` | `b8b673c` | A: dev selection (decision 027 §4) - all three configs eligible, base selected … | decision [030](decisions/030-detector-v2-result.md) |
| `af89a24` | `95a1a41` | feat(nav): decision 016 pose refinement + pose-robust see-through, frozen on nav-b0 dev data | [`results/nav-b0c/README.md`](../results/nav-b0c/README.md) |
| `b23b6c8` | `e6c57c1` | decision 025 frozen: v3 = see-through-v3 + nav-pose-v3 … | decision [026](decisions/026-v3-formal-result.md) |
| `e450414` | `78e07a8` | results(v2): pilot checks with frozen v2 - ROS 2 live runs match replay 168/168 | decision [013](decisions/013-holdout-v1-v2-result.md)、[014](decisions/014-core-closure.md)；[`results/holdout/README.md`](../results/holdout/README.md)；[`results/holdout/report.json`](../results/holdout/report.json) 的 `git_commit`；[`activeperception/seal.py`](../activeperception/seal.py) |
| `f55da19` | `88a785b` | v4 formal specs (decision 031): v4 and v4-dx, 160 episodes each, split v4-eval … | decision [032](decisions/032-v4-and-d3-formal-result.md) |
