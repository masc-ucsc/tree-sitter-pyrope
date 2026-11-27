load("@build_bazel_apple_support//xcode:xcode_config.bzl", "xcode_config")

# Package marker so `load("//tools:copt_default.bzl", "COPTS")` resolves.
exports_files(["copt_default.bzl"])

# Command Line Tools toolchain selection for machines whose Xcode install
# is unusable (an empty version list selects apple_support's CLT toolchain):
#   make test-prpparse BAZEL_FLAGS=--xcode_version_config=//tools:command_line_tools
xcode_config(
    name = "command_line_tools",
    visibility = ["//visibility:public"],
)
