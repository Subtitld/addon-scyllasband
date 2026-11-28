# ONNX Runtime (Haiku archive only)

On Haiku, libscyllasband runs on ONNX Runtime instead of LiteRT, which Google
does not build for Haiku. `libonnxruntime.so.1` in the Haiku archive is ONNX
Runtime 1.31.1 (MIT, `LICENSE`), built on Haiku from the v1.31.1 tag of
https://github.com/microsoft/onnxruntime with one Haiku patch,
https://hpkg.subtitld.org/sources/onnxruntime-1.31.1-haiku.patch. The same
build is Subtitld's `onnxruntime_python3.14` Haiku package.

`ThirdPartyNotices.txt` is ONNX Runtime's own notice file from that source:
the licences of the projects compiled into the library.

The Linux, macOS and Windows archives carry LiteRT (`../litert/`) and not this
folder.
