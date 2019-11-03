
**[Ultra-fast build of Tensorflow with Bazel Remote Caching [Docker version] - ３−１．Running Docker for Bazel Remote Caching](https://qiita.com/PINTO/items/49ce77a6ee03b404c156#%EF%BC%93%EF%BC%91running-docker-for-bazel-remote-caching)**

**v2 - armhf**
```bash
sudo bazel --host_jvm_args=-Xmx512m build \
--config=noaws \
--config=nohdfs \
--config=noignite \
--config=nokafka \
--config=nonccl \
--config=v2 \
--local_resources=4096.0,3.0,1.0 \
--copt=-mfpu=neon-vfpv4 \
--copt=-ftree-vectorize \
--copt=-funsafe-math-optimizations \
--copt=-ftree-loop-vectorize \
--copt=-fomit-frame-pointer \
--copt=-DRASPBERRY_PI \
--host_copt=-DRASPBERRY_PI \
--cxxopt=--std=c++11 \
--remote_http_cache=http://192.168.0.16:9090 \
//tensorflow/tools/lib_package:libtensorflow
```

```
ERROR: /home/pi/tensorflow/tensorflow/cc/BUILD:506:1: Executing genrule //tensorflow/cc:state_ops_genrule failed (Exit 127)
bazel-out/host/bin/tensorflow/cc/ops/state_ops_gen_cc: symbol lookup error: /root/.cache/bazel/_bazel_root/c9b23b7b8edb3dba430c02139630698d/execroot/org_tensorflow/bazel-out/host/bin/tensorflow/cc/ops/../../../_solib_arm/_U_S_Stensorflow_Scc_Cops_Sstate_Uops_Ugen_Ucc___Utensorflow/libtensorflow_framework.so.2: undefined symbol: __atomic_fetch_add_8
```

**v1 - armhf**
```bash
sudo bazel --host_jvm_args=-Xmx512m build \
--config=noaws \
--config=nogcp \
--config=nohdfs \
--config=noignite \
--config=nokafka \
--config=nonccl \
--local_resources=4096.0,3.0,1.0 \
--copt=-mfpu=neon-vfpv4 \
--copt=-ftree-vectorize \
--copt=-funsafe-math-optimizations \
--copt=-ftree-loop-vectorize \
--copt=-fomit-frame-pointer \
--copt=-DRASPBERRY_PI \
--host_copt=-DRASPBERRY_PI \
--cxxopt=--std=c++11 \
--remote_http_cache=http://192.168.0.16:9090 \
//tensorflow/tools/lib_package:libtensorflow
```

**v2 - aarch64**
```bash
sudo bazel --host_jvm_args=-Xmx512m build \
--config=noaws \
--config=nohdfs \
--config=noignite \
--config=nokafka \
--config=nonccl \
--config=v2 \
--remote_http_cache=http://192.168.0.16:9090 \
//tensorflow/tools/lib_package:libtensorflow
```

**v1 - aarch64**
```bash
sudo bazel --host_jvm_args=-Xmx512m build \
--config=noaws \
--config=nogcp \
--config=nohdfs \
--config=noignite \
--config=nokafka \
--config=nonccl \
--remote_http_cache=http://192.168.0.16:9090 \
//tensorflow/tools/lib_package:libtensorflow
```