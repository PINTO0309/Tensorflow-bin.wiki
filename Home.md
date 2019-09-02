
```bash
bazel build \
--explain=verbose_explanations.txt \
--verbose_explanations \
--verbose_failures \
--subcommands=pretty_print \
--config=opt \
--config=v2 \
//tensorflow/tools/pip_package:build_pip_package
```

**rc0 for stretch**  
**tensorflow/tensorflow/lite/experimental/ruy/BUILD**  
```
cc_library(
    name = "pack",
    srcs = [
        "pack_arm.cc",
        "pack_avx512.cc",
    ],
    hdrs = [
        "pack.h",
    ],
    deps = [
        ":common",
        ":internal_matrix",
        ":opt_set",
        ":path",
        ":platform",
        ":spec",
        ":tune",
        "@gemmlowp//:profiler",
    ],
)
```
```
cc_library(
    name = "pack",
    srcs = [
        "pack_arm.cc",
    ],
    hdrs = [
        "pack.h",
    ],
    deps = [
        ":common",
        ":internal_matrix",
        ":opt_set",
        ":path",
        ":platform",
        ":spec",
        ":tune",
        "@gemmlowp//:profiler",
    ],
)
```