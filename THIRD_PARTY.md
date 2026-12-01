# 제3자 라이선스 (Third-party notices)

MD Editor 에 들어가는 크레이트·글꼴·사전 목록. `cargo tree -e normal` 로 만들었다(웹: `wasm32-unknown-unknown`, exe: `x86_64-pc-windows-msvc`).

- GPL·LGPL 만으로 된 의존성은 없다. `self_cell` 은 Apache-2.0 / GPL-2.0 이중 라이선스이고 Apache-2.0 으로 쓴다.
- `spellbook`(MPL-2.0)은 exe 의 영문 철자 검사에만 들어가고, 고치지 않고 쓴다. 웹판에는 없다.
- madi 크레이트(맞춤법)는 exe 에만 들어간다.

## 글꼴·데이터

| 무엇 | 어디에 | 라이선스 |
|---|---|---|
| Noto Sans KR (Regular base·rare, Bold base 조각 — modu-converter 의 WOFF2) | 웹 | SIL OFL 1.1 (`assets/fonts/OFL-NotoSansKR.txt`) |
| egui 기본 글꼴 (Ubuntu Light, Hack, Noto Emoji, emoji-icon-font) — `epaint_default_fonts` | 웹·exe | OFL 1.1 · Ubuntu Font Licence 1.0 · MIT/Apache-2.0 |
| KaTeX 수식 글꼴 — `ratex-katex-fonts` | 웹·exe | MIT |
| 코드 문법·색 테마 — `syntect` 기본 묶음 (Sublime Text 문법, InspiredGitHub·Solarized·base16 테마) | 웹·exe | 각 원본의 라이선스 (Sublime 'Packages' 저장소, 테마는 MIT 계열) — syntect 저장소 `assets/` 참고 |
| Windows 글꼴 (맑은 고딕, Segoe UI, Consolas) | exe | 사용자 PC 에 깔린 것을 읽기만 한다(함께 배포하지 않음). PDF 에는 쓰인 글자만 부분 집합으로 들어간다 |
| 영어 사전 en_US Hunspell(SCOWL)·기술 용어 목록 — madi-spell 안에 포함 | exe | SCOWL 라이선스, cSpell 사전 MIT, SymSpell 빈도표 MIT |
| madi 맞춤법 모델 (madi.dict, knlm.bin) | exe 밖 (함께 배포하지 않음) | CC BY-SA 2.0 KR |

## 크레이트

| 크레이트 | 라이선스 | 웹 | exe | 저장소 |
|---|---|---|---|---|
| ab_glyph v0.2.32 | Apache-2.0 | ○ | ○ | https://github.com/alexheretic/ab-glyph |
| ab_glyph_rasterizer v0.1.10 | Apache-2.0 | ○ | ○ | https://github.com/alexheretic/ab-glyph |
| accesskit v0.25.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/AccessKit/accesskit |
| accesskit_consumer v0.39.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/AccessKit/accesskit |
| accesskit_windows v0.35.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/AccessKit/accesskit |
| accesskit_winit v0.34.2 | Apache-2.0 |  | ○ | https://github.com/AccessKit/accesskit |
| adler2 v2.0.1 | 0BSD OR MIT OR Apache-2.0 | ○ | ○ | https://github.com/oyvindln/adler2 |
| ahash v0.8.15 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/tkaitchuck/ahash |
| aho-corasick v1.1.5 | Unlicense OR MIT | ○ | ○ | https://github.com/BurntSushi/aho-corasick |
| alloc-no-stdlib v3.0.0 | BSD-3-Clause | ○ |  | https://github.com/dropbox/rust-alloc-no-stdlib |
| allocator-api2 v0.2.22 | MIT OR Apache-2.0 |  | ○ | https://github.com/zakarumych/allocator-api2 |
| anyhow v1.0.105 | MIT OR Apache-2.0 |  | ○ | https://github.com/dtolnay/anyhow |
| arboard v3.7.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/1Password/arboard |
| arrayref v0.3.9 | BSD-2-Clause | ○ | ○ | https://github.com/droundy/arrayref |
| arrayvec v0.7.9 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/bluss/arrayvec |
| ash v0.38.0+1.3.281 | MIT OR Apache-2.0 |  | ○ | https://github.com/ash-rs/ash |
| base64 v0.22.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/marshallpierce/rust-base64 |
| base64 v0.23.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/marshallpierce/rust-base64 |
| bincode v1.3.3 | MIT | ○ | ○ | https://github.com/servo/bincode |
| bit-set v0.10.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/contain-rs/bit-set |
| bit-set v0.8.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/contain-rs/bit-set |
| bit-vec v0.8.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/contain-rs/bit-vec |
| bit-vec v0.9.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/contain-rs/bit-vec |
| bitflags v1.3.2 | MIT/Apache-2.0 | ○ | ○ | https://github.com/bitflags/bitflags |
| bitflags v2.13.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/bitflags/bitflags |
| block-buffer v0.10.4 | MIT OR Apache-2.0 |  | ○ | https://github.com/RustCrypto/utils |
| brotli-decompressor v6.4.1 | BSD-3-Clause/MIT | ○ |  | https://github.com/dropbox/rust-brotli-decompressor |
| bumpalo v3.20.4 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/fitzgen/bumpalo |
| bytemuck v1.25.2 | Zlib OR Apache-2.0 OR MIT | ○ | ○ | https://github.com/Lokathor/bytemuck |
| bytemuck_derive v1.12.1 | Zlib OR Apache-2.0 OR MIT | ○ | ○ | https://github.com/Lokathor/bytemuck |
| byteorder v1.5.0 | Unlicense OR MIT |  | ○ | https://github.com/BurntSushi/byteorder |
| byteorder-lite v0.1.0 | Unlicense OR MIT | ○ | ○ | https://github.com/image-rs/byteorder-lite |
| bytes v1.12.2 | MIT | ○ | ○ | https://github.com/tokio-rs/bytes |
| cfg-if v1.0.5 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/cfg-if |
| clipboard-win v5.4.3 | BSL-1.0 |  | ○ | https://github.com/DoumanAsh/clipboard-win |
| codespan-reporting v0.13.1 | Apache-2.0 | ○ | ○ | https://github.com/brendanzab/codespan |
| color v0.3.3 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/color |
| color_quant v1.1.0 | MIT | ○ | ○ | https://github.com/image-rs/color_quant.git |
| conv-core v0.1.0 | MIT | ○ | ○ | https://github.com/p14jeffwest/modu-converter |
| conv-md-to-docx v0.1.0 | MIT | ○ | ○ | https://github.com/p14jeffwest/modu-converter |
| conv-md-to-hwpx v0.1.0 | MIT | ○ | ○ | https://github.com/p14jeffwest/modu-converter |
| core_detect v1.0.0 | MIT/Apache-2.0 |  | ○ | https://github.com/thomcc/core_detect |
| core_maths v0.1.1 | MIT | ○ | ○ | https://github.com/robertbastian/core_maths |
| cpufeatures v0.2.17 | MIT OR Apache-2.0 |  | ○ | https://github.com/RustCrypto/utils |
| crawdad v0.4.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/daac-tools/crawdad |
| crc v3.4.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/mrhooray/crc-rs.git |
| crc-catalog v2.5.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/akhilles/crc-catalog.git |
| crc32fast v1.5.6 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/srijs/rust-crc32fast |
| crypto-common v0.1.7 | MIT OR Apache-2.0 |  | ○ | https://github.com/RustCrypto/traits |
| cursor-icon v1.2.0 | MIT OR Apache-2.0 OR Zlib |  | ○ | https://github.com/rust-windowing/cursor-icon |
| data-url v0.3.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/servo/rust-url |
| deranged v0.5.9 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/jhpratt/deranged |
| digest v0.10.7 | MIT OR Apache-2.0 |  | ○ | https://github.com/RustCrypto/traits |
| displaydoc v0.2.7 | MIT OR Apache-2.0 |  | ○ | https://github.com/yaahc/displaydoc |
| document-features v0.2.12 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/slint-ui/document-features |
| dpi v0.1.2 | Apache-2.0 AND MIT |  | ○ | https://github.com/rust-windowing/winit |
| ecolor v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui |
| eframe v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui/tree/main/crates/eframe |
| egui v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui |
| egui-wgpu v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui/tree/main/crates/egui-wgpu |
| egui-winit v0.37.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/emilk/egui/tree/main/crates/egui-winit |
| egui_extras v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui |
| egui_system_font_provider v0.37.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/emilk/egui/tree/main/crates/egui_system_font_provider |
| ehttp v0.7.3 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/ehttp |
| either v1.19.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rayon-rs/either |
| emath v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui/tree/main/crates/emath |
| encoding_rs v0.8.44 | (Apache-2.0 OR MIT) AND BSD-3-Clause | ○ | ○ | https://github.com/hsivonen/encoding_rs |
| enum-map v3.1.0 | MIT OR Apache-2.0 | ○ | ○ | https://codeberg.org/sugar700/enum-map |
| enum-map-derive v1.0.1 | MIT OR Apache-2.0 | ○ | ○ | https://codeberg.org/sugar700/enum-map |
| epaint v0.37.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/emilk/egui/tree/main/crates/epaint |
| epaint_default_fonts v0.37.0 | (MIT OR Apache-2.0) AND OFL-1.1 AND Ubuntu-font-1.0 | ○ | ○ | https://github.com/emilk/egui/tree/main/crates/epaint_default_fonts |
| equivalent v1.0.3 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/indexmap-rs/equivalent |
| error-code v3.4.0 | BSL-1.0 |  | ○ | https://github.com/DoumanAsh/error-code |
| euclid v0.22.14 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/servo/euclid |
| fancy-regex v0.16.2 | MIT | ○ | ○ | https://github.com/fancy-regex/fancy-regex |
| fancy-regex v0.20.2 | MIT | ○ | ○ | https://github.com/fancy-regex/fancy-regex |
| fastrand v2.5.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/smol-rs/fastrand |
| fdeflate v0.3.7 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/fdeflate |
| fearless_simd v0.4.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/fearless_simd |
| flate2 v1.1.11 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/flate2-rs |
| float-cmp v0.9.0 | MIT | ○ | ○ | https://github.com/mikedilger/float-cmp |
| fnv v1.0.7 | Apache-2.0 / MIT | ○ | ○ | https://github.com/servo/rust-fnv |
| foldhash v0.2.0 | Zlib | ○ | ○ | https://github.com/orlp/foldhash |
| font-types v0.11.3 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| font-types v0.12.7 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| fontdb v0.23.0 | MIT | ○ | ○ | https://github.com/RazrFalcon/fontdb |
| fontique v0.11.1 | Apache-2.0 OR MIT |  | ○ | https://github.com/linebender/parley |
| form_urlencoded v1.2.3 | MIT OR Apache-2.0 |  | ○ | https://github.com/servo/rust-url |
| futures-core v0.3.34 | MIT OR Apache-2.0 | ○ |  | https://github.com/rust-lang/futures-rs |
| futures-task v0.3.34 | MIT OR Apache-2.0 | ○ |  | https://github.com/rust-lang/futures-rs |
| futures-util v0.3.34 | MIT OR Apache-2.0 | ○ |  | https://github.com/rust-lang/futures-rs |
| generic-array v0.14.7 | MIT |  | ○ | https://github.com/fizyk20/generic-array.git |
| getopts v0.2.24 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/getopts |
| getrandom v0.2.17 | MIT OR Apache-2.0 |  | ○ | https://github.com/rust-random/getrandom |
| getrandom v0.4.3 | MIT OR Apache-2.0 | ○ |  | https://github.com/rust-random/getrandom |
| gif v0.14.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/image-gif |
| glifo v0.3.0 | Apache-2.0 OR MIT |  | ○ | https://github.com/linebender/vello |
| glow v0.17.0 | MIT OR Apache-2.0 OR Zlib | ○ | ○ | https://github.com/grovesNL/glow |
| glutin_wgl_sys v0.6.1 | Apache-2.0 |  | ○ | https://github.com/rust-windowing/glutin |
| gpu-allocator v0.28.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/Traverse-Research/gpu-allocator |
| guillotiere v0.7.0 | MIT/Apache-2.0 | ○ | ○ | https://github.com/nical/guillotiere |
| half v2.7.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/VoidStarKat/half-rs |
| hanja_hangul v0.3.0 | MIT |  | ○ | https://github.com/p14jeffwest/hanja_hangul |
| harfrust v0.12.0 | MIT | ○ | ○ | https://github.com/harfbuzz/harfrust |
| hashbrown v0.16.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/rust-lang/hashbrown |
| hashbrown v0.17.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/hashbrown |
| http v1.5.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/hyperium/http |
| httparse v1.10.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/seanmonstar/httparse |
| icu_collections v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| icu_locale_core v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| icu_normalizer v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| icu_normalizer_data v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| icu_properties v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| icu_properties_data v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| icu_provider v2.4.0 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| idna v1.1.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/servo/rust-url/ |
| idna_adapter v1.2.2 | Apache-2.0 OR MIT |  | ○ | https://github.com/hsivonen/idna_adapter |
| image v0.25.10 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/image |
| image-webp v0.2.4 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/image-webp |
| imagesize v0.13.0 | MIT | ○ | ○ | https://github.com/Roughsketch/imagesize |
| imagesize v0.14.0 | MIT | ○ | ○ | https://github.com/Roughsketch/imagesize |
| indexmap v2.14.2 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/indexmap-rs/indexmap |
| itertools v0.15.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-itertools/itertools |
| itoa v1.0.19 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/itoa |
| js-sys v0.3.107 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen/tree/master/crates/js-sys |
| khronos-egl v6.0.0 | MIT/Apache-2.0 |  | ○ | https://github.com/timothee-haudebourg/khronos-egl |
| krilla v0.8.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/LaurenzV/krilla |
| kurbo v0.11.3 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/kurbo |
| kurbo v0.13.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/kurbo |
| libc v0.2.191 | MIT OR Apache-2.0 |  | ○ | https://github.com/rust-lang/libc |
| libloading v0.8.9 | ISC |  | ○ | https://github.com/nagisa/rust_libloading/ |
| libm v0.2.16 | MIT | ○ | ○ | https://github.com/rust-lang/compiler-builtins |
| linebender_resource_handle v0.1.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/raw_resource_handle |
| linked-hash-map v0.5.6 | MIT/Apache-2.0 | ○ | ○ | https://github.com/contain-rs/linked-hash-map |
| litemap v0.8.3 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| litrs v1.1.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/LukasKalbertodt/litrs |
| lock_api v0.4.14 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/Amanieu/parking_lot |
| log v0.4.35 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/log |
| lzma-rs v0.3.0 | MIT |  | ○ | https://github.com/gendx/lzma-rs |
| madi v1.0.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/p14jeffwest/madi-release |
| madi-core v1.0.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/p14jeffwest/madi-release |
| madi-lm v1.0.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/p14jeffwest/madi-release |
| madi-news v1.0.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/p14jeffwest/madi-release |
| madi-spell v0.4.1 | MIT OR Apache-2.0 |  | ○ |  |
| md-kit v0.1.0 | MIT | ○ | ○ | https://github.com/p14jeffwest/modu-converter |
| memchr v2.8.3 | Unlicense OR MIT | ○ | ○ | https://github.com/BurntSushi/memchr |
| memmap2 v0.9.12 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/RazrFalcon/memmap2-rs |
| mime v0.3.18 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/hyperium/mime |
| mime_guess2 v2.3.1 | MIT | ○ | ○ | https://github.com/ttys3/mime_guess2 |
| miniz_oxide v0.8.9 | MIT OR Zlib OR Apache-2.0 | ○ | ○ | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| miniz_oxide v0.9.1 | MIT OR Zlib OR Apache-2.0 | ○ | ○ | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| moxcms v0.8.1 | BSD-3-Clause OR Apache-2.0 | ○ | ○ | https://github.com/awxkee/moxcms.git |
| multiversion_no_op v1.0.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/hsivonen/multiversion_no_op |
| naga v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| naga-types v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| nohash-hasher v0.2.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/paritytech/nohash-hasher |
| num-conv v0.2.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/jhpratt/num-conv |
| num-traits v0.2.19 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-num/num-traits |
| once_cell v1.21.4 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/matklad/once_cell |
| ordered-float v5.5.1 | MIT |  | ○ | https://github.com/reem/rust-ordered-float |
| owned_ttf_parser v0.25.1 | Apache-2.0 | ○ | ○ | https://github.com/alexheretic/owned-ttf-parser |
| parking_lot v0.12.5 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/Amanieu/parking_lot |
| parking_lot_core v0.9.12 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/Amanieu/parking_lot |
| parlance v0.1.1 | Apache-2.0 OR MIT |  | ○ | https://github.com/linebender/parley |
| pdf-writer v0.15.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/typst/pdf-writer |
| peniko v0.6.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/peniko |
| percent-encoding v2.3.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/servo/rust-url/ |
| phf v0.13.1 | MIT | ○ | ○ | https://github.com/rust-phf/rust-phf |
| phf_generator v0.13.1 | MIT | ○ | ○ | https://github.com/rust-phf/rust-phf |
| phf_macros v0.13.1 | MIT | ○ | ○ | https://github.com/rust-phf/rust-phf |
| phf_shared v0.13.1 | MIT | ○ | ○ | https://github.com/rust-phf/rust-phf |
| pico-args v0.5.0 | MIT | ○ | ○ | https://github.com/RazrFalcon/pico-args |
| pin-project-lite v0.2.18 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/taiki-e/pin-project-lite |
| plist v1.10.5 | MIT | ○ | ○ | https://github.com/ebarnard/rust-plist/ |
| png v0.17.16 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/image-png |
| png v0.18.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/image-png |
| poll-promise v0.3.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/EmbarkStudios/poll-promise |
| pollster v1.0.3 | MIT OR Apache-2.0 |  | ○ | https://github.com/zesterer/pollster |
| polycool v0.4.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/linebender/kurbo |
| potential_utf v0.1.6 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| powerfmt v0.2.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/jhpratt/powerfmt |
| presser v0.3.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/EmbarkStudios/presser |
| proc-macro2 v1.0.107 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/proc-macro2 |
| profiling v1.0.18 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/aclysma/profiling |
| pulldown-cmark v0.13.6 | MIT | ○ | ○ | https://github.com/raphlinus/pulldown-cmark |
| pulldown-cmark-escape v0.11.0 | MIT | ○ | ○ | https://github.com/raphlinus/pulldown-cmark |
| pxfm v0.1.30 | BSD-3-Clause OR Apache-2.0 | ○ | ○ | https://github.com/awxkee/pxfm |
| quick-error v2.0.1 | MIT/Apache-2.0 | ○ | ○ | http://github.com/tailhook/quick-error |
| quick-xml v0.42.0 | MIT | ○ | ○ | https://github.com/tafia/quick-xml |
| quote v1.0.47 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/quote |
| range-alloc v0.1.5 | MIT OR Apache-2.0 |  | ○ | https://github.com/gfx-rs/range-alloc |
| ratex-font v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-font-loader v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-katex-fonts v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-layout v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-lexer v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-parser v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-render v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-types v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| ratex-unicode-font v0.1.16 | MIT | ○ | ○ | https://github.com/erweixin/RaTeX |
| raw-window-handle v0.6.2 | MIT OR Apache-2.0 OR Zlib | ○ | ○ | https://github.com/rust-windowing/raw-window-handle |
| read-fonts v0.39.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| read-fonts v0.41.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| regex v1.13.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/regex |
| regex-automata v0.4.19 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/regex |
| regex-lite v0.1.9 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/regex |
| regex-syntax v0.8.12 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/rust-lang/regex |
| renderdoc-sys v1.1.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/ebkalderon/renderdoc-rs |
| resvg v0.45.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/resvg |
| rfd v0.18.0 | MIT |  | ○ | https://github.com/PolyMeilex/rfd |
| rgb v0.8.53 | MIT | ○ | ○ | https://github.com/kornelski/rust-rgb |
| ring v0.17.14 | Apache-2.0 AND ISC |  | ○ | https://github.com/briansmith/ring |
| roxmltree v0.20.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/RazrFalcon/roxmltree |
| rustc-hash v1.1.0 | Apache-2.0/MIT | ○ | ○ | https://github.com/rust-lang-nursery/rustc-hash |
| rustc-hash v2.1.3 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/rust-lang/rustc-hash |
| rustls v0.23.46 | Apache-2.0 OR ISC OR MIT |  | ○ | https://github.com/rustls/rustls |
| rustls-pki-types v1.16.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/rustls/pki-types |
| rustls-webpki v0.103.17 | ISC |  | ○ | https://github.com/rustls/webpki |
| rustybuzz v0.20.1 | MIT | ○ | ○ | https://github.com/harfbuzz/rustybuzz |
| ryu v1.0.23 | Apache-2.0 OR BSL-1.0 | ○ | ○ | https://github.com/dtolnay/ryu |
| same-file v1.0.6 | Unlicense/MIT | ○ | ○ | https://github.com/BurntSushi/same-file |
| scopeguard v1.2.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/bluss/scopeguard |
| self_cell v1.3.0 | Apache-2.0 OR GPL-2.0-only | ○ | ○ | https://github.com/Voultapher/self_cell |
| send_wrapper v0.6.0 | MIT/Apache-2.0 | ○ |  | https://github.com/thk1/send_wrapper |
| serde v1.0.229 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/serde-rs/serde |
| serde_core v1.0.229 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/serde-rs/serde |
| serde_derive v1.0.229 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/serde-rs/serde |
| serde_json v1.0.154 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/serde-rs/json |
| sha2 v0.10.9 | MIT OR Apache-2.0 |  | ○ | https://github.com/RustCrypto/hashes |
| simd-adler32 v0.3.10 | MIT | ○ | ○ | https://github.com/mcountryman/simd-adler32 |
| simdutf8 v0.1.5 | MIT OR Apache-2.0 |  | ○ | https://github.com/rusticstuff/simdutf8 |
| simplecss v0.2.2 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/simplecss |
| siphasher v1.0.4 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/jedisct1/rust-siphash |
| skrifa v0.42.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| skrifa v0.44.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| slab v0.4.12 | MIT | ○ |  | https://github.com/tokio-rs/slab |
| slotmap v1.1.1 | Zlib | ○ | ○ | https://github.com/orlp/slotmap |
| smallvec v1.16.6 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/smallvec/smallvec |
| smol_str v0.2.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/rust-analyzer/smol_str |
| spellbook v0.4.2 | MPL-2.0 |  | ○ | https://github.com/helix-editor/spellbook |
| spirv v0.4.0+sdk-1.4.341.0 | Apache-2.0 |  | ○ | https://github.com/gfx-rs/rspirv |
| stable_deref_trait v1.2.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/storyyeller/stable_deref_trait |
| static_assertions v1.1.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/nvzqz/static-assertions-rs |
| strict-num v0.1.1 | MIT | ○ | ○ | https://github.com/RazrFalcon/strict-num |
| subsetter v0.2.6 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/typst/subsetter |
| subtle v2.6.1 | BSD-3-Clause |  | ○ | https://github.com/dalek-cryptography/subtle |
| svgtypes v0.15.3 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/svgtypes |
| syn v2.0.119 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/syn |
| syn v3.0.10 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/syn |
| synstructure v0.14.0 | MIT | ○ | ○ | https://github.com/mystor/synstructure |
| syntect v5.3.0 | MIT | ○ | ○ | https://github.com/trishume/syntect |
| sys-locale v0.3.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/1Password/sys-locale |
| system-fonts v0.1.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/yijehyung/system-fonts |
| thiserror v1.0.69 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/thiserror |
| thiserror v2.0.21 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/thiserror |
| thiserror-impl v1.0.69 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/thiserror |
| thiserror-impl v2.0.21 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/dtolnay/thiserror |
| time v0.3.55 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/time-rs/time |
| time-core v0.1.9 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/time-rs/time |
| tiny-skia v0.11.4 | BSD-3-Clause | ○ | ○ | https://github.com/RazrFalcon/tiny-skia |
| tiny-skia-path v0.11.4 | BSD-3-Clause | ○ | ○ | https://github.com/RazrFalcon/tiny-skia/tree/master/path |
| tiny-skia-path v0.12.0 | BSD-3-Clause | ○ | ○ | https://github.com/linebender/tiny-skia/tree/master/path |
| tinystr v0.8.5 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| tinyvec v1.13.3 | Zlib OR Apache-2.0 OR MIT | ○ | ○ | https://github.com/Lokathor/tinyvec |
| tracing v0.1.44 | MIT |  | ○ | https://github.com/tokio-rs/tracing |
| tracing-core v0.1.36 | MIT |  | ○ | https://github.com/tokio-rs/tracing |
| ttf-parser v0.25.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/harfbuzz/ttf-parser |
| type-map v0.5.1 | MIT/Apache-2.0 | ○ | ○ | https://github.com/kardeiz/type-map |
| typenum v1.20.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/paholg/typenum |
| unicase v2.10.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/seanmonstar/unicase |
| unicode-bidi v0.3.18 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/servo/unicode-bidi |
| unicode-bidi-mirroring v0.4.0 | MIT/Apache-2.0 | ○ | ○ | https://github.com/RazrFalcon/unicode-bidi-mirroring |
| unicode-ccc v0.4.0 | MIT/Apache-2.0 | ○ | ○ | https://github.com/RazrFalcon/unicode-ccc |
| unicode-general-category v1.1.0 | Apache-2.0 | ○ | ○ | https://github.com/yeslogic/unicode-general-category |
| unicode-ident v1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | ○ | ○ | https://github.com/dtolnay/unicode-ident |
| unicode-normalization v0.1.26 | (MIT OR Apache-2.0) AND Unicode-3.0 | ○ | ○ | https://github.com/unicode-rs/unicode-normalization |
| unicode-properties v0.1.5 | (MIT OR Apache-2.0) AND Unicode-3.0 | ○ | ○ | https://github.com/unicode-rs/unicode-properties |
| unicode-script v0.5.9 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/unicode-rs/unicode-script |
| unicode-segmentation v1.13.3 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/unicode-rs/unicode-segmentation |
| unicode-vo v0.1.0 | MIT/Apache-2.0 | ○ | ○ | https://github.com/RazrFalcon/unicode-vo |
| unicode-width v0.2.3 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/unicode-rs/unicode-width |
| untrusted v0.9.0 | ISC |  | ○ | https://github.com/briansmith/untrusted |
| ureq v3.5.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/algesten/ureq |
| ureq-proto v0.7.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/algesten/ureq-proto |
| url v2.5.9 | MIT OR Apache-2.0 |  | ○ | https://github.com/servo/rust-url |
| usvg v0.45.1 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/resvg |
| utf8-zero v0.8.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/algesten/utf8-zero |
| utf8_iter v1.1.0 | Apache-2.0 OR MIT |  | ○ | https://github.com/hsivonen/utf8_iter |
| utf_types v1.0.0 | Apache-2.0 OR MIT |  | ○ | https://github.com/hsivonen/utf_types |
| uuid v1.29.3 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/uuid-rs/uuid |
| vello_common v0.2.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/vello |
| vello_cpu v0.2.0 | Apache-2.0 OR MIT | ○ | ○ | https://github.com/linebender/vello |
| walkdir v2.5.1 | Unlicense/MIT | ○ | ○ | https://github.com/BurntSushi/walkdir |
| wasm-bindgen v0.2.130 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen |
| wasm-bindgen-futures v0.4.80 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen/tree/master/crates/futures |
| wasm-bindgen-macro v0.2.130 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen/tree/master/crates/macro |
| wasm-bindgen-macro-support v0.2.130 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen/tree/main/crates/macro-support |
| wasm-bindgen-shared v0.2.130 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen/tree/master/crates/shared |
| web-sys v0.3.107 | MIT OR Apache-2.0 | ○ |  | https://github.com/wasm-bindgen/wasm-bindgen/tree/master/crates/web-sys |
| web-time v1.1.0 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/daxpedda/web-time |
| webbrowser v1.2.8 | MIT OR Apache-2.0 |  | ○ | https://github.com/amodm/webbrowser-rs |
| webpki-roots v1.0.12 | CDLA-Permissive-2.0 |  | ○ | https://github.com/rustls/webpki-roots |
| weezl v0.1.12 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/image-rs/weezl |
| wgpu v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| wgpu-core v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| wgpu-core-deps-wasm v30.0.2 | MIT OR Apache-2.0 | ○ |  | https://github.com/gfx-rs/wgpu |
| wgpu-core-deps-windows-linux-android v30.0.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/gfx-rs/wgpu |
| wgpu-hal v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| wgpu-naga-bridge v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| wgpu-types v30.0.2 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/gfx-rs/wgpu |
| winapi-util v0.1.11 | Unlicense OR MIT |  | ○ | https://github.com/BurntSushi/winapi-util |
| windows v0.62.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-collections v0.3.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-core v0.62.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-future v0.3.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-implement v0.60.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-interface v0.59.3 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-link v0.2.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-numerics v0.3.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-result v0.4.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-strings v0.5.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-sys v0.52.0 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-sys v0.61.2 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-targets v0.52.6 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows-threading v0.2.1 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| windows_x86_64_msvc v0.52.6 | MIT OR Apache-2.0 |  | ○ | https://github.com/microsoft/windows-rs |
| winit v0.30.13 | Apache-2.0 |  | ○ | https://github.com/rust-windowing/winit |
| write-fonts v0.48.1 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/googlefonts/fontations |
| writeable v0.6.4 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| wuff v0.2.10 | MIT | ○ |  | https://github.com/nicoburns/wuff |
| xmlwriter v0.1.0 | MIT | ○ | ○ | https://github.com/RazrFalcon/xmlwriter |
| xmp-writer v0.3.3 | MIT OR Apache-2.0 | ○ | ○ | https://github.com/typst/xmp-writer |
| yaml-rust v0.4.5 | MIT/Apache-2.0 | ○ | ○ | https://github.com/chyh1990/yaml-rust |
| yoke v0.8.4 | Unicode-3.0 | ○ | ○ | https://github.com/unicode-org/icu4x |
| yoke-derive v0.8.4 | Unicode-3.0 | ○ | ○ | https://github.com/unicode-org/icu4x |
| zerocopy v0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT | ○ | ○ | https://github.com/google/zerocopy |
| zerocopy-derive v0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT | ○ | ○ | https://github.com/google/zerocopy |
| zerofrom v0.1.8 | Unicode-3.0 | ○ | ○ | https://github.com/unicode-org/icu4x |
| zerofrom-derive v0.1.8 | Unicode-3.0 | ○ | ○ | https://github.com/unicode-org/icu4x |
| zeroize v1.9.2 | Apache-2.0 OR MIT |  | ○ | https://github.com/RustCrypto/utils |
| zerotrie v0.2.5 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| zerovec v0.11.9 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| zerovec-derive v0.11.7 | Unicode-3.0 |  | ○ | https://github.com/unicode-org/icu4x |
| zip v2.6.1 | MIT |  | ○ | https://github.com/zip-rs/zip2.git |
| zmij v1.0.23 | MIT | ○ | ○ | https://github.com/dtolnay/zmij |
| zopfli v0.8.4 | Apache-2.0 |  | ○ | https://github.com/zopfli-rs/zopfli |
| zune-core v0.5.4 | MIT OR Apache-2.0 OR Zlib | ○ | ○ | https://github.com/etemesi254/zune-image |
| zune-jpeg v0.5.15 | MIT OR Apache-2.0 OR Zlib | ○ | ○ | https://github.com/etemesi254/zune-image/tree/dev/crates/zune-jpeg |
