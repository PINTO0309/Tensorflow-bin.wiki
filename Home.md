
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
****