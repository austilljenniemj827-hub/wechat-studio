# Contributing / 参与贡献

- Bug reports: include browser/version, input format and dimensions, settings, expected behavior and actual behavior. Use synthetic or non-confidential sample images.
- Feature requests: explain the actual workflow and why the change helps.
- Pull requests: keep changes focused, avoid unnecessary dependencies and network requests, and describe how you tested them.

## Manual checks

1. Open index.html locally with a modern browser; verify that no network connection is needed.
2. Split a 100 × 301 PNG into 100 px slices: expect heights 100, 100, 100, 1. Split it into 3 slices: expect heights 100, 100, 101.
3. Resize with ratio locked and unlocked; check exported dimensions.
4. Compress a JPEG/WebP and compare the displayed and actual file sizes. PNG should hide the quality slider.
5. Download a single output and a ZIP; open the ZIP and check filenames, dimensions and order.
6. Check unsupported files, invalid parameters, replacing the input and clearing results.

Please preserve local-first behavior and avoid collecting personal data.
