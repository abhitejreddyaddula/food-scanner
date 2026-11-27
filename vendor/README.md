# Vendored barcode reader

Served from this site so scanning works without third-party CDNs.

- `barcode-detector-3.2.3.js`: the IIFE ponyfill build of [barcode-detector](https://github.com/Sec-ant/barcode-detector) 3.2.3 (MIT, `LICENSE-barcode-detector`).
- `zxing_reader-3.1.6.wasm`: the reader build of [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.6 (MIT, `LICENSE-zxing-wasm`), which compiles [ZXing-C++](https://github.com/zxing-cpp/zxing-cpp) (Apache-2.0). SHA-256 `5003fb4b88c4fbd1fd518a2fd8c8ad365c519e183a08c03a322dddfea3cea84e`, matching `ZXING_WASM_SHA256` in the ponyfill.

Only loaded on browsers without a built-in `BarcodeDetector` (Safari, Firefox).
