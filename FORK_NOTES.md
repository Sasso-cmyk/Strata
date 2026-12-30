# Strata `gfx1030` TTFT Fork (`v7.4`) — Fork Notes / フォーク概要

> **English summary first, Japanese follows below. / 英語版に続いて日本語版を記載しています。**

---

## English

### Overview & Disclaimer
- **Branch**: `gfx1030-ttft-fork-v74`
- **Upstream base**: [Niko1221/Strata](https://github.com/Niko1221/Strata) **`v0.2.42`** (engine `0.1.94`, commit `64056e7d7`)
- **Target environment**: Personal build tuned and verified on **Windows 11 + AMD Radeon RX 6800 XT (`gfx1030`, 16 GB VRAM) + Ryzen 7 9800X3D (64 GB RAM)** running `Qwen4-35B-A3B` (`q4_lite` geometry) with Engram BF16 and MTP.
- **Disclosure**: I am not a software engineer. Integration, source builds, verification benchmarks, and documentation were carried out with AI assistance (Gemini 4 Neon).
- **Support / Warranty**: This is a **source-only personal fork** provided **AS IS** under the MIT License. No prebuilt binaries are distributed, and individual environment support / issue triage is not provided.

### Credits & Integrated Upstream / Community PRs
Most performance kernels in this fork come from upstream **Strata** and open/closed community PRs — full credit belongs to the original authors:

| Component | Upstream PR / Source | Original Author(s) | Notes in `v7.4` |
| --- | --- | --- | --- |
| Base engine & HIP backend | [Niko1221/Strata](https://github.com/Niko1221/Strata) `v0.2.42` | `@Niko1221` & contributors | Includes `#11268` (`@Szilagyi-Sandor-Matyas`) Windows HIP async verify graph submit |
| W8A8 `v_dot4` dense prompt GEMM (`STRATA_DENSE_I8`) | `#7519`, `#11673`, `#11674` | `@Vop3p`, `@unixyo` (MIT), `@WhatIsMyOldUserName` | Default ON on `gfx1030` (`MIN_N=257`, `ROT_BLOCK=128`, `QV3=1`, `UPMIX=0`) |
| RDNA2 QSA prompt attention (`pa_w32` mode 10) | `#10118`, `#11674` | `@WhatIsMyOldUserName`, `@Vop3p` | Default `STRATA_PROMPT_ATTN_RDNA2=10` (`q_lo` int8 `v_dot4`, ~2^-23 precision); `#10787` (`STRATA_HC_Q8`) intentionally omitted to preserve full BF16 Hyper-Connections |
| Packed-FP16 tiled QSA prompt block scorer | `#11153` | `@Alon-W` | Default `STRATA_SCORES_THREAD_F16=1` |
| Wave32 fused router (`STRATA_ROUTER_FUSED=1`) | `#10818` | `@Alon-W` | Default ON on `gfx1030` (unblocked on HIP without requiring `STRATA_RDNA23=1`) |
| Direct-FP16 prompt path, R16 HC, GDN/combine fusions & `gfx1030` defaults | `#10133` + fork-local tuning | Fork-local (`@Sasso-cmyk` w/ AI) | `STRATA_PF_F16_DIRECT=1`, `STRATA_PF_R16=1`, `STRATA_PREFILL_LAYER_MAJOR=0`, `STRATA_GFX103_DEFAULTS=0`, `STRATA_ZERO_COPY_COMBINE=1`, `STRATA_MTP_SLIM=1`, `STRATA_CONV_CACHE_GDSF=1`, `STRATA_VERIFY_ASYNC_LAUNCH=1` |

### Runtime Opt-out / Override
- All fork defaults only apply on discrete `gfx1030` GPUs and never override explicitly set environment variables.
- Set **`STRATA_TTFT_FORK=0`** to disable all fork defaults and fall back to upstream `v0.2.42` behavior.

### Build (Windows 11 / ROCm 10.2 / `gfx1030` `q4_lite`)
Requires Visual Studio 2022 Build Tools (x64), Ninja, CMake, and Windows ROCm SDK (`rocm[libraries,devel,device-gfx1030]`). Run from a Developer Command Prompt (or call `vcvars64.bat` first) with `HIP_PLATFORM=amd` and `<ROCM_ROOT>\bin`, `<ROCM_ROOT>\lib\llvm\bin`, CMake, and Ninja on `PATH`.

```bat
cmake -G Ninja -S engine -B build-hip-gfx1030-q4lite ^
  -DCMAKE_BUILD_TYPE=Release ^
  -DSTRATA_ENABLE_HIP=ON -DSTRATA_ENABLE_CUDA=OFF ^
  -DSTRATA_BUILD_TESTS=OFF -DSTRATA_BUILD_SPLIT=OFF ^
  -DSTRATA_NATIVE_EXPERTS=ON -DSTRATA_PORTABLE=ON ^
  -DSTRATA_GEOMETRY=q4_lite ^
  -DCMAKE_HIP_ARCHITECTURES=gfx1030 ^
  -DCMAKE_C_COMPILER=<ROCM_ROOT>/lib/llvm/bin/clang.exe ^
  -DCMAKE_CXX_COMPILER=<ROCM_ROOT>/lib/llvm/bin/clang++.exe ^
  -DCMAKE_HIP_COMPILER=<ROCM_ROOT>/lib/llvm/bin/clang.exe ^
  -DCMAKE_HIP_COMPILER_ROCM_ROOT=<ROCM_ROOT> ^
  -DCMAKE_PREFIX_PATH=<ROCM_ROOT> ^
  "-DCMAKE_HIP_FLAGS=--rocm-path=<ROCM_ROOT> --rocm-device-lib-path=<ROCM_ROOT>/lib/llvm/amdgcn/bitcode"

cmake --build build-hip-gfx1030-q4lite --target strata tune_rocblas -j 14
```

### License
- Upstream Strata is licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- The INT8 GEMM kernel includes its original **MIT License** notice in [`engine/src/prefill/LICENSE.unixyo-int8-gemm`](engine/src/prefill/LICENSE.unixyo-int8-gemm).

---

## 日本語

### 概要・免責事項
- **ブランチ**：`gfx1030-ttft-fork-v74`
- **ベース版**：[Niko1221/Strata](https://github.com/Niko1221/Strata) **`v0.2.42`**（エンジン `0.1.94`、コミット `64056e7d7`）
- **対象環境**：**Windows 11 + AMD Radeon RX 6800 XT（`gfx1030`、VRAM 16 GB）+ Ryzen 7 9800X3D（RAM 64 GB）** 上で `Qwen4-35B-A3B`（`q4_lite` 構成、Engram BF16 + MTP）向けに検証・調整した個人用 Fork です。
- **開示**：作成者はソフトウェアエンジニアではありません。PR の統合、ソースビルド、ベンチマーク検証およびドキュメント作成は AI（Gemini 4 Neon）の支援を受けて実施しています。
- **サポート・保証**：**ソースコードのみの公開**です（ビルド済みバイナリの配布は行いません）。MIT License のもと無保証（AS IS）で公開しており、個別環境での動作保証や Issue・サポート対応は行っていません。

### クレジット・取り込み済み PR 一覧
本 Fork の主要カーネルの多くは、Strata 本家およびコミュニティ有志の PR によるものです。各原著者に感謝します。

| 機能・コンポーネント | 参照 PR / 元実装 | 原著者 | `v7.4` での扱い |
| --- | --- | --- | --- |
| エンジン本体・HIP バックエンド | [Niko1221/Strata](https://github.com/Niko1221/Strata) `v0.2.42` | `@Niko1221` & contributors | `#11268`（`@Szilagyi-Sandor-Matyas`）Windows HIP 非同期 verify グラフ送信込み |
| W8A8 `v_dot4` dense prompt GEMM (`STRATA_DENSE_I8`) | `#7519`, `#11673`, `#11674` | `@Vop3p`, `@unixyo` (MIT), `@WhatIsMyOldUserName` | `gfx1030` で既定 ON（`MIN_N=257`, `ROT_BLOCK=128`, `QV3=1`, `UPMIX=0`） |
| RDNA2 QSA prompt attention (`pa_w32` mode 10) | `#10118`, `#11674` | `@WhatIsMyOldUserName`, `@Vop3p` | 既定 `STRATA_PROMPT_ATTN_RDNA2=10`（`q_lo` int8 `v_dot4`、精度 ~2^-23）。BF16 Hyper-Connections を維持するため `#10787`（`STRATA_HC_Q8`）は不採用 |
| Packed-FP16 タイル化 QSA プロンプトブロックスコアラー | `#11153` | `@Alon-W` | 既定 `STRATA_SCORES_THREAD_F16=1` |
| Wave32 融合ルーター (`STRATA_ROUTER_FUSED=1`) | `#10818` | `@Alon-W` | `gfx1030` で既定 ON（`STRATA_RDNA23=1` なしで HIP 有効化） |
| FP16 直接経路・R16 HC・各種融合・`gfx1030` 既定設定 | `#10133` + Fork 独自調整 | Fork 独自（`@Sasso-cmyk` w/ AI） | `STRATA_PF_F16_DIRECT=1`, `STRATA_PF_R16=1`, `STRATA_PREFILL_LAYER_MAJOR=0`, `STRATA_GFX103_DEFAULTS=0`, `STRATA_ZERO_COPY_COMBINE=1`, `STRATA_MTP_SLIM=1`, `STRATA_CONV_CACHE_GDSF=1`, `STRATA_VERIFY_ASYNC_LAUNCH=1` |

### 無効化・環境変数での上書き
- 本 Fork の既定設定は単体 GPU の `gfx1030` でのみ自動適用され、ユーザーが明示的に指定した環境変数を上書きしません。
- 環境変数 **`STRATA_TTFT_FORK=0`** を指定すると Fork 既定設定をすべて無効化し、本家 `v0.2.42` 相当の挙動に戻せます。

### ビルド方法（Windows 11 / ROCm 10.2 / `gfx1030` `q4_lite`）
上記の英語版 Build セクションの CMake コマンドを参照してください（Visual Studio 2022 Build Tools x64 の `vcvars64.bat` 実行後、`HIP_PLATFORM=amd` および `<ROCM_ROOT>\bin`・`<ROCM_ROOT>\lib\llvm\bin`・CMake・Ninja を `PATH` に通して実行します）。

### ライセンス
- Strata 本家は **MIT License** です（[`LICENSE`](LICENSE)）。
- INT8 GEMM カーネルの原ライセンス表記（MIT）も [`engine/src/prefill/LICENSE.unixyo-int8-gemm`](engine/src/prefill/LICENSE.unixyo-int8-gemm) として保持しています。
