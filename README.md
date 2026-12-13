# lcf::metal_components

面向现代 C++（C++23+）的现代 Metal（Metal 4+）薄封装组件层，提供基于 **Timeline + Queue** 的核心执行与同步模型。

> 占位文档 · 尚未确定最终 C++ API。

## 核心方向

- **Timeline + Queue 核心模型**：基于 Metal 4 的 `MTL4::CommandQueue` 队列级事件同步与 `MTL::SharedEvent`（64 位单调时间线）构建核心执行模型，并配合 `MTL4::CommandAllocator` / `MTL4::CommandBuffer` 组织命令录制。
- **基于 `metal-cpp` 的原生 C++ 薄封装**：直接对接 Apple 官方 header-only C++ 接口 `metal-cpp`（含 `MTL4::` 命名空间），保持低开销与原生能力直通。
- **与同系列组件模型对齐**：与 `vulkan_components`、`directx_components` 保持一致的 Timeline + Queue 核心概念，不做跨后端的厚重抽象层。
- **不向前兼容**：仅维护 Metal 4 及后续现代特性，不维护 Metal 3 及更早版本的旧式命令队列/编码模型。
