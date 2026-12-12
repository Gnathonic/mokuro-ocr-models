# Third-Party Notices & Model Attribution

The model weights mirrored in this repository are redistributed **unmodified** from their upstream authors.

## PP-OCR Manga v0.3 (`ppocr-manga-v0.3/`)

- **Upstream repository:** [Kellenok/PP-OCRv6_manga](https://huggingface.co/Kellenok/PP-OCRv6_manga)
- **Pinned revision:** `d65838996a00ef6b1c73ca3a700d7a8c5fbbef8a` (v0.3)
- **Base models:** `PaddlePaddle/PP-OCRv6_tiny_det`, `PaddlePaddle/PP-OCRv6_small_rec` (PaddleOCR, Apache-2.0)
- **Model license:** [Apache License 2.0](./LICENSE-APACHE-2.0.txt)
- **Training datasets noted upstream:** `hal-utokyo/Manga109-s` (academic/non-commercial research dataset) and anime/manga text datasets (including AnimeText, CC BY-NC-SA 4.0). Commercial use of model outputs may be restricted by training-data terms; Mokuro Reader and Mokuro Bunko are free, open-source, non-commercial projects.

### Checksums (SHA-256)

| File | Upstream path | Size (bytes) | SHA-256 |
|---|---|---:|---|
| `ppocr-manga-v0.3/ppocr-manga_det_v0.3.onnx` | `det/manga_det.onnx` | 1,816,958 | `97c434ae8deaad83513fb132b605d5085a3af8ffac2cb15e2aa096815c206172` |
| `ppocr-manga-v0.3/ppocr-manga_rec_v0.3.onnx` | `rec/manga_rec.onnx` | 21,334,702 | `5288bd221a9a047c6b7d1ff56bb98de8c875fb613df98ebe8754946448bda540` |
| `ppocr-manga-v0.3/ppocr-manga_dict_v0.3.txt` | `ppocrv6_dict.txt` | 76,327 | `4f0f8971ecb95e3a4d278985d6eaac154413e81fda0b4c941db17389580e9e9b` |
