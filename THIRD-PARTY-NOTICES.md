# Third-party notices

Elite Intel Bridge is released under the **MIT License with the Commons Clause License Condition v1.0** (see [LICENSE](LICENSE)). It is built from open-source Rust crates. Each crate stays under its own license; the full license text of a crate is in its source package at https://crates.io/crates/NAME.

Where a crate offers several licenses (`A OR B`), Elite Intel Bridge uses it under a permissive one (MIT or Apache-2.0). No crate is used under a copyleft license. A few crates that the window library brings in offer neither MIT nor Apache-2.0; they are listed below with their licenses, all of them permissive.

## Crates used directly

| Crate | License | Use |
|---|---|---|
| serde | MIT OR Apache-2.0 | reading and writing settings and request data |
| serde_json | MIT OR Apache-2.0 | JSON |
| eframe (with egui) | MIT OR Apache-2.0 | the window |
| windows-sys | MIT OR Apache-2.0 | Windows only: ends the AI tool with the app, shows a message box, prints to the console the app was started from |
| embed-resource | MIT | build time only: puts the icon and version information into the Windows exe |

The `egui` crates bundle some fonts (in `epaint_default_fonts`). Those fonts are under the SIL Open Font License 1.1 and the Ubuntu Font License 1.0, in addition to MIT or Apache-2.0 for the crate's own code; their texts are in that crate's source package.

## Transitive crates

The crates these depend on are in the full list at the end of this document. Their license texts are in their own source packages. All of them offer MIT or Apache-2.0, except these. They come in through `eframe` (the window), except foldhash, which comes in through `serde_json`. All are part of the Windows, Linux and macOS builds unless the table says otherwise:

| Crate | License | What it is |
|---|---|---|
| icu_collections, icu_locale_core, icu_normalizer, icu_normalizer_data, icu_properties, icu_properties_data, icu_provider | Unicode-3.0 | international characters in web addresses, when the app opens a link in the browser |
| litemap, potential_utf, tinystr, writeable, yoke, yoke-derive, zerofrom, zerofrom-derive, zerotrie, zerovec, zerovec-derive | Unicode-3.0 | helpers of the Unicode crates |
| clipboard-win, error-code | BSL-1.0 (Boost Software License) | copy and paste, in the Windows build only |
| foldhash | Zlib | fast lookup of names inside JSON |
| libloading | ISC | loading the system's graphics library |

These belong to the libraries above but are not built into the app:

| Crate | License | Why it is not in the app |
|---|---|---|
| hexf-parse | CC0-1.0 | belongs to a renderer of the window library that this build leaves off |
| zlib-rs | Zlib | another way to unpack compressed data, which this build leaves off |
| slotmap | Zlib | used by the window library only when it runs in a web browser |
| unicode-ident | (MIT OR Apache-2.0) AND Unicode-3.0 | used only while the program is compiled |

## In the Windows installer

The `.msi` is built with the WiX Toolset (https://wixtoolset.org). The setup dialogs (WixToolset.UI.wixext) and the helper that closes and starts the app during setup (WixToolset.Util.wixext) are part of the WiX Toolset and are inside the `.msi`. The WiX Toolset is under the Microsoft Reciprocal License (MS-RL); its source is at https://github.com/wixtoolset/wix.

## All crates

Every crate used to make the Windows, Linux and macOS builds of Elite Intel Bridge 0.1.17-beta (208 entries). Some are used only while the program is compiled.

| Crate | Version | License | Used for | Repository |
|---|---|---|---|---|
| ab_glyph | 0.2.33 | Apache-2.0 | all | https://github.com/alexheretic/ab-glyph |
| ab_glyph_rasterizer | 0.1.10 | Apache-2.0 | all | https://github.com/alexheretic/ab-glyph |
| adler2 | 2.0.1 | 0BSD OR MIT OR Apache-2.0 | all | https://github.com/oyvindln/adler2 |
| ahash | 0.8.17 | MIT OR Apache-2.0 | all | https://github.com/tkaitchuck/ahash |
| arboard | 3.7.0 | MIT OR Apache-2.0 | all | https://github.com/1Password/arboard |
| as-raw-xcb-connection | 1.0.1 | MIT OR Apache-2.0 | Linux | https://github.com/psychon/as-raw-xcb-connection |
| autocfg | 1.5.2 | Apache-2.0 OR MIT | all | https://github.com/cuviper/autocfg |
| bitflags | 1.3.2 | MIT/Apache-2.0 | macOS | https://github.com/bitflags/bitflags |
| bitflags | 2.13.2 | MIT OR Apache-2.0 | all | https://github.com/bitflags/bitflags |
| block2 | 0.5.1 | MIT | macOS | https://github.com/madsmtm/objc2 |
| bytemuck | 1.25.2 | Zlib OR Apache-2.0 OR MIT | all | https://github.com/Lokathor/bytemuck |
| bytemuck_derive | 1.12.1 | Zlib OR Apache-2.0 OR MIT | all | https://github.com/Lokathor/bytemuck |
| byteorder-lite | 0.1.0 | Unlicense OR MIT | all | https://github.com/image-rs/byteorder-lite |
| calloop | 0.13.0 | MIT | Linux | https://github.com/Smithay/calloop |
| calloop | 0.14.5 | MIT | Linux | https://github.com/Smithay/calloop |
| calloop-wayland-source | 0.3.0 | MIT | Linux | https://github.com/smithay/calloop-wayland-source |
| calloop-wayland-source | 0.4.2 | MIT | Linux | https://github.com/smithay/calloop-wayland-source |
| cc | 1.15.0 | MIT OR Apache-2.0 | all | https://github.com/rust-lang/cc-rs |
| cfg-if | 1.0.5 | MIT OR Apache-2.0 | all | https://github.com/rust-lang/cfg-if |
| cfg_aliases | 0.2.2 | MIT | all | https://github.com/katharostech/cfg_aliases |
| cgl | 0.3.2 | MIT / Apache-2.0 | macOS | https://github.com/servo/cgl-rs |
| clipboard-win | 5.5.0 | BSL-1.0 | Windows | https://github.com/DoumanAsh/clipboard-win |
| core-foundation | 0.9.4 | MIT OR Apache-2.0 | macOS | https://github.com/servo/core-foundation-rs |
| core-foundation-sys | 0.8.7 | MIT OR Apache-2.0 | macOS | https://github.com/servo/core-foundation-rs |
| core-graphics | 0.23.2 | MIT OR Apache-2.0 | macOS | https://github.com/servo/core-foundation-rs |
| core-graphics-types | 0.1.3 | MIT OR Apache-2.0 | macOS | https://github.com/servo/core-foundation-rs |
| crc32fast | 1.5.6 | MIT OR Apache-2.0 | all | https://github.com/srijs/rust-crc32fast |
| cursor-icon | 1.2.0 | MIT OR Apache-2.0 OR Zlib | all | https://github.com/rust-windowing/cursor-icon |
| dispatch | 0.2.0 | MIT | macOS | http://github.com/SSheldon/rust-dispatch |
| dispatch2 | 0.3.1 | Zlib OR Apache-2.0 OR MIT | macOS | https://github.com/madsmtm/objc2 |
| displaydoc | 0.2.7 | MIT OR Apache-2.0 | all | https://github.com/yaahc/displaydoc |
| dlib | 0.5.3 | MIT | Linux | https://github.com/elinorbgr/dlib |
| document-features | 0.2.12 | MIT OR Apache-2.0 | all | https://github.com/slint-ui/document-features |
| downcast-rs | 1.2.1 | MIT/Apache-2.0 | Linux | https://github.com/marcianx/downcast-rs |
| dpi | 0.1.2 | Apache-2.0 AND MIT | all | https://github.com/rust-windowing/winit |
| ecolor | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui |
| eframe | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui/tree/master/crates/eframe |
| egui | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui |
| egui-winit | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui/tree/master/crates/egui-winit |
| egui_glow | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui/tree/master/crates/egui_glow |
| emath | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui/tree/master/crates/emath |
| embed-resource | 3.0.12 | MIT | all | https://github.com/nabijaczleweli/rust-embed-resource |
| epaint | 0.31.1 | MIT OR Apache-2.0 | all | https://github.com/emilk/egui/tree/master/crates/epaint |
| epaint_default_fonts | 0.31.1 | (MIT OR Apache-2.0) AND OFL-1.1 AND Ubuntu-font-1.0 | all | https://github.com/emilk/egui/tree/master/crates/epaint_default_fonts |
| equivalent | 1.0.3 | Apache-2.0 OR MIT | all | https://github.com/indexmap-rs/equivalent |
| error-code | 3.4.0 | BSL-1.0 | Windows | https://github.com/DoumanAsh/error-code |
| fax | 0.2.7 | MIT | macOS | https://github.com/pdf-rs/fax |
| fdeflate | 0.3.7 | MIT OR Apache-2.0 | all | https://github.com/image-rs/fdeflate |
| find-msvc-tools | 0.1.18 | MIT OR Apache-2.0 | all | https://github.com/rust-lang/cc-rs |
| flate2 | 1.1.11 | MIT OR Apache-2.0 | all | https://github.com/rust-lang/flate2-rs |
| foldhash | 0.2.0 | Zlib | all | https://github.com/orlp/foldhash |
| foreign-types | 0.5.0 | MIT/Apache-2.0 | macOS | https://github.com/sfackler/foreign-types |
| foreign-types-macros | 0.2.4 | MIT/Apache-2.0 | macOS | https://github.com/sfackler/foreign-types |
| foreign-types-shared | 0.3.1 | MIT/Apache-2.0 | macOS | https://github.com/sfackler/foreign-types |
| form_urlencoded | 1.2.3 | MIT OR Apache-2.0 | all | https://github.com/servo/rust-url |
| gethostname | 1.1.0 | Apache-2.0 | Linux | https://codeberg.org/swsnr/gethostname.rs.git |
| getrandom | 0.4.4 | MIT OR Apache-2.0 | Linux | https://github.com/rust-random/getrandom |
| gl_generator | 0.14.0 | Apache-2.0 | Windows, Linux | https://github.com/brendanzab/gl-rs/ |
| glow | 0.16.0 | MIT OR Apache-2.0 OR Zlib | all | https://github.com/grovesNL/glow |
| glutin | 0.32.3 | Apache-2.0 | all | https://github.com/rust-windowing/glutin |
| glutin-winit | 0.5.0 | MIT | all | https://github.com/rust-windowing/glutin |
| glutin_egl_sys | 0.7.1 | Apache-2.0 | Windows, Linux | https://github.com/rust-windowing/glutin |
| glutin_glx_sys | 0.6.1 | Apache-2.0 | Linux | https://github.com/rust-windowing/glutin |
| glutin_wgl_sys | 0.6.1 | Apache-2.0 | Windows | https://github.com/rust-windowing/glutin |
| half | 2.7.1 | MIT OR Apache-2.0 | macOS | https://github.com/VoidStarKat/half-rs |
| hashbrown | 0.17.2 | MIT OR Apache-2.0 | all | https://github.com/rust-lang/hashbrown |
| icu_collections | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| icu_locale_core | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| icu_normalizer | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| icu_normalizer_data | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| icu_properties | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| icu_properties_data | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| icu_provider | 2.4.0 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| idna | 1.1.0 | MIT OR Apache-2.0 | all | https://github.com/servo/rust-url/ |
| idna_adapter | 1.2.2 | Apache-2.0 OR MIT | all | https://github.com/hsivonen/idna_adapter |
| image | 0.25.10 | MIT OR Apache-2.0 | all | https://github.com/image-rs/image |
| indexmap | 2.15.0 | Apache-2.0 OR MIT | all | https://github.com/indexmap-rs/indexmap |
| itoa | 1.0.19 | MIT OR Apache-2.0 | all | https://github.com/dtolnay/itoa |
| khronos_api | 3.1.0 | Apache-2.0 | Windows, Linux | https://github.com/brendanzab/gl-rs/ |
| libc | 0.2.192 | MIT OR Apache-2.0 | Linux, macOS | https://github.com/rust-lang/libc |
| libloading | 0.8.9 | ISC | all | https://github.com/nagisa/rust_libloading/ |
| linux-raw-sys | 0.12.1 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | Linux | https://github.com/sunfishcode/linux-raw-sys |
| linux-raw-sys | 0.4.15 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | Linux | https://github.com/sunfishcode/linux-raw-sys |
| litemap | 0.8.3 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| litrs | 1.1.0 | MIT OR Apache-2.0 | all | https://github.com/LukasKalbertodt/litrs |
| lock_api | 0.4.14 | MIT OR Apache-2.0 | all | https://github.com/Amanieu/parking_lot |
| log | 0.4.35 | MIT OR Apache-2.0 | all | https://github.com/rust-lang/log |
| memchr | 2.8.4 | Unlicense OR MIT | all | https://github.com/BurntSushi/memchr |
| memmap2 | 0.9.12 | MIT OR Apache-2.0 | Linux | https://github.com/RazrFalcon/memmap2-rs |
| memoffset | 0.9.1 | MIT | all | https://github.com/Gilnaa/memoffset |
| miniz_oxide | 0.8.9 | MIT OR Zlib OR Apache-2.0 | all | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| miniz_oxide | 0.9.1 | MIT OR Zlib OR Apache-2.0 | all | https://github.com/Frommi/miniz_oxide/tree/master/miniz_oxide |
| moxcms | 0.8.2 | BSD-3-Clause OR Apache-2.0 | all | https://github.com/awxkee/moxcms.git |
| nohash-hasher | 0.2.0 | Apache-2.0 OR MIT | all | https://github.com/paritytech/nohash-hasher |
| num-traits | 0.2.19 | MIT OR Apache-2.0 | all | https://github.com/rust-num/num-traits |
| objc-sys | 0.3.5 | MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2 | 0.5.3 | MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2 | 0.6.5 | MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-app-kit | 0.2.2 | MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-app-kit | 0.3.2 | Zlib OR Apache-2.0 OR MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-core-foundation | 0.3.2 | Zlib OR Apache-2.0 OR MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-core-graphics | 0.3.2 | Zlib OR Apache-2.0 OR MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-encode | 4.1.0 | MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-foundation | 0.2.2 | MIT | macOS | https://github.com/madsmtm/objc2 |
| objc2-foundation | 0.3.2 | MIT | macOS | https://github.com/madsmtm/objc2 |
| once_cell | 1.21.4 | MIT OR Apache-2.0 | all | https://github.com/matklad/once_cell |
| owned_ttf_parser | 0.25.3 | Apache-2.0 | all | https://github.com/alexheretic/owned-ttf-parser |
| parking_lot | 0.12.5 | MIT OR Apache-2.0 | all | https://github.com/Amanieu/parking_lot |
| parking_lot_core | 0.9.12 | MIT OR Apache-2.0 | all | https://github.com/Amanieu/parking_lot |
| percent-encoding | 2.3.2 | MIT OR Apache-2.0 | all | https://github.com/servo/rust-url/ |
| pin-project-lite | 0.2.19 | Apache-2.0 OR MIT | all | https://github.com/taiki-e/pin-project-lite |
| pkg-config | 0.3.34 | MIT OR Apache-2.0 | Linux | https://github.com/rust-lang/pkg-config-rs |
| png | 0.18.1 | MIT OR Apache-2.0 | all | https://github.com/image-rs/image-png |
| polling | 3.12.0 | Apache-2.0 OR MIT | Linux | https://github.com/smol-rs/polling |
| potential_utf | 0.1.6 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| proc-macro2 | 1.0.107 | MIT OR Apache-2.0 | all | https://github.com/dtolnay/proc-macro2 |
| profiling | 1.0.18 | MIT OR Apache-2.0 | all | https://github.com/aclysma/profiling |
| pxfm | 0.2.2 | BSD-3-Clause OR Apache-2.0 | all | https://github.com/awxkee/pxfm |
| quick-error | 2.0.1 | MIT/Apache-2.0 | macOS | http://github.com/tailhook/quick-error |
| quick-xml | 0.41.0 | MIT | Linux | https://github.com/tafia/quick-xml |
| quote | 1.0.47 | MIT OR Apache-2.0 | all | https://github.com/dtolnay/quote |
| raw-window-handle | 0.6.2 | MIT OR Apache-2.0 OR Zlib | all | https://github.com/rust-windowing/raw-window-handle |
| rustc_version | 0.4.1 | MIT OR Apache-2.0 | all | https://github.com/djc/rustc-version-rs |
| rustix | 0.38.44 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | Linux | https://github.com/bytecodealliance/rustix |
| rustix | 1.1.6 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT | Linux | https://github.com/bytecodealliance/rustix |
| scoped-tls | 1.0.1 | MIT/Apache-2.0 | Linux | https://github.com/alexcrichton/scoped-tls |
| scopeguard | 1.2.0 | MIT OR Apache-2.0 | all | https://github.com/bluss/scopeguard |
| semver | 1.0.28 | MIT OR Apache-2.0 | all | https://github.com/dtolnay/semver |
| serde | 1.0.230 | MIT OR Apache-2.0 | all | https://github.com/serde-rs/serde |
| serde_core | 1.0.230 | MIT OR Apache-2.0 | all | https://github.com/serde-rs/serde |
| serde_derive | 1.0.230 | MIT OR Apache-2.0 | all | https://github.com/serde-rs/serde |
| serde_json | 1.0.157 | MIT OR Apache-2.0 | all | https://github.com/serde-rs/json |
| serde_spanned | 1.1.3 | MIT OR Apache-2.0 | all | https://github.com/toml-rs/toml |
| shlex | 2.0.1 | MIT OR Apache-2.0 | all | https://github.com/comex/rust-shlex |
| simd-adler32 | 0.3.10 | MIT | all | https://github.com/mcountryman/simd-adler32 |
| slab | 0.4.12 | MIT | Linux | https://github.com/tokio-rs/slab |
| smallvec | 1.16.7 | MIT OR Apache-2.0 | all | https://github.com/smallvec/smallvec |
| smithay-client-toolkit | 0.19.2 | MIT | Linux | https://github.com/smithay/client-toolkit |
| smithay-client-toolkit | 0.20.0 | MIT | Linux | https://github.com/smithay/client-toolkit |
| smithay-clipboard | 0.7.3 | MIT | Linux | https://github.com/smithay/smithay-clipboard |
| smol_str | 0.2.2 | MIT OR Apache-2.0 | all | https://github.com/rust-analyzer/smol_str |
| stable_deref_trait | 1.2.1 | MIT OR Apache-2.0 | all | https://github.com/storyyeller/stable_deref_trait |
| static_assertions | 1.1.0 | MIT OR Apache-2.0 | all | https://github.com/nvzqz/static-assertions-rs |
| syn | 2.0.119 | MIT OR Apache-2.0 | Linux, macOS | https://github.com/dtolnay/syn |
| syn | 3.0.10 | MIT OR Apache-2.0 | all | https://github.com/dtolnay/syn |
| synstructure | 0.14.0 | MIT | all | https://github.com/mystor/synstructure |
| thiserror | 1.0.69 | MIT OR Apache-2.0 | Linux | https://github.com/dtolnay/thiserror |
| thiserror | 2.0.21 | MIT OR Apache-2.0 | Linux | https://github.com/dtolnay/thiserror |
| thiserror-impl | 1.0.69 | MIT OR Apache-2.0 | Linux | https://github.com/dtolnay/thiserror |
| thiserror-impl | 2.0.21 | MIT OR Apache-2.0 | Linux | https://github.com/dtolnay/thiserror |
| tiff | 0.11.3 | MIT | macOS | https://github.com/image-rs/image-tiff |
| tinystr | 0.8.5 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| toml | 1.2.3+spec-1.1.0 | MIT OR Apache-2.0 | all | https://github.com/toml-rs/toml |
| toml_datetime | 1.1.3+spec-1.1.0 | MIT OR Apache-2.0 | all | https://github.com/toml-rs/toml |
| toml_parser | 1.1.7+spec-1.1.0 | MIT OR Apache-2.0 | all | https://github.com/toml-rs/toml |
| toml_writer | 1.2.0+spec-1.1.0 | MIT OR Apache-2.0 | all | https://github.com/toml-rs/toml |
| tracing | 0.1.45 | MIT | all | https://github.com/tokio-rs/tracing |
| tracing-core | 0.1.37 | MIT | all | https://github.com/tokio-rs/tracing |
| ttf-parser | 0.25.1 | MIT OR Apache-2.0 | all | https://github.com/harfbuzz/ttf-parser |
| unicode-ident | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | all | https://github.com/dtolnay/unicode-ident |
| unicode-segmentation | 1.14.0 | MIT OR Apache-2.0 | Windows | https://github.com/unicode-rs/unicode-segmentation |
| url | 2.5.9 | MIT OR Apache-2.0 | all | https://github.com/servo/rust-url |
| utf8_iter | 1.1.0 | Apache-2.0 OR MIT | all | https://github.com/hsivonen/utf8_iter |
| utf_types | 1.0.0 | Apache-2.0 OR MIT | all | https://github.com/hsivonen/utf_types |
| version_check | 0.9.5 | MIT/Apache-2.0 | all | https://github.com/SergioBenitez/version_check |
| wayland-backend | 0.3.17 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-client | 0.31.15 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-csd-frame | 0.3.0 | MIT | Linux | https://github.com/rust-windowing/wayland-csd-frame |
| wayland-cursor | 0.31.14 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-protocols | 0.32.13 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-protocols-experimental | 20250721.0.1 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-protocols-misc | 0.3.12 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-protocols-plasma | 0.3.12 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-protocols-wlr | 0.3.12 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-scanner | 0.31.11 | MIT | Linux | https://github.com/smithay/wayland-rs |
| wayland-sys | 0.31.11 | MIT | Linux | https://github.com/smithay/wayland-rs |
| web-time | 1.1.0 | MIT OR Apache-2.0 | all | https://github.com/daxpedda/web-time |
| webbrowser | 1.2.8 | MIT OR Apache-2.0 | all | https://github.com/amodm/webbrowser-rs |
| weezl | 0.1.12 | MIT OR Apache-2.0 | macOS | https://github.com/image-rs/weezl |
| winapi | 0.3.9 | MIT/Apache-2.0 | Windows | https://github.com/retep998/winapi-rs |
| windows-link | 0.2.1 | MIT OR Apache-2.0 | Windows | https://github.com/microsoft/windows-rs |
| windows-sys | 0.52.0 | MIT OR Apache-2.0 | Windows | https://github.com/microsoft/windows-rs |
| windows-sys | 0.59.0 | MIT OR Apache-2.0 | Windows | https://github.com/microsoft/windows-rs |
| windows-sys | 0.61.2 | MIT OR Apache-2.0 | Windows | https://github.com/microsoft/windows-rs |
| windows-targets | 0.52.6 | MIT OR Apache-2.0 | Windows | https://github.com/microsoft/windows-rs |
| windows_x86_64_msvc | 0.52.6 | MIT OR Apache-2.0 | Windows | https://github.com/microsoft/windows-rs |
| winit | 0.30.13 | Apache-2.0 | all | https://github.com/rust-windowing/winit |
| winnow | 1.0.5 | MIT | all | https://github.com/winnow-rs/winnow |
| writeable | 0.6.4 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| x11-dl | 2.21.0 | MIT | Linux | https://github.com/AltF02/x11-rs.git |
| x11rb | 0.13.2 | MIT OR Apache-2.0 | Linux | https://github.com/psychon/x11rb |
| x11rb-protocol | 0.13.2 | MIT OR Apache-2.0 | Linux | https://github.com/psychon/x11rb |
| xcursor | 0.3.12 | MIT | Linux | https://github.com/esposm03/xcursor-rs |
| xkbcommon-dl | 0.4.2 | MIT | Linux | https://github.com/rust-windowing/xkbcommon-dl |
| xkeysym | 0.2.1 | MIT OR Apache-2.0 OR Zlib | Linux | https://github.com/notgull/xkeysym |
| xml-rs | 0.8.29 | MIT | Windows, Linux | https://github.com/kornelski/xml-rs |
| yoke | 0.8.4 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| yoke-derive | 0.8.4 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| zerocopy | 0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT | all | https://github.com/google/zerocopy |
| zerocopy-derive | 0.8.66 | BSD-2-Clause OR Apache-2.0 OR MIT | macOS | https://github.com/google/zerocopy |
| zerofrom | 0.1.8 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| zerofrom-derive | 0.1.8 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| zerotrie | 0.2.5 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| zerovec | 0.11.9 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| zerovec-derive | 0.11.7 | Unicode-3.0 | all | https://github.com/unicode-org/icu4x |
| zmij | 1.0.23 | MIT | all | https://github.com/dtolnay/zmij |
| zune-core | 0.5.5 | MIT OR Apache-2.0 OR Zlib | macOS | https://github.com/etemesi254/zune-image |
| zune-jpeg | 0.5.17 | MIT OR Apache-2.0 OR Zlib | macOS | https://github.com/etemesi254/zune-image/tree/dev/crates/zune-jpeg |
