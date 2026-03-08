# Introduction to Metal Programming

Metal is Apple's low-level GPU programming framework. It provides near-direct access to the GPU for graphics rendering and general-purpose compute tasks.

## Key Concepts

### 1. Device (`MTLDevice`)

The entry point to Metal. Represents the GPU.

```swift
import Metal

guard let device = MTLCreateSystemDefaultDevice() else {
    fatalError("GPU not supported")
}
```

### 2. Command Queue (`MTLCommandQueue`)

A queue that organizes command buffers for the GPU to execute.

```swift
guard let commandQueue = device.makeCommandQueue() else {
    fatalError("Could not create command queue")
}
```

### 3. Command Buffers and Encoders

Command buffers hold encoded GPU commands. Encoders write commands into buffers.

```swift
guard let commandBuffer = commandQueue.makeCommandBuffer(),
      let encoder = commandBuffer.makeComputeCommandEncoder() else {
    fatalError("Could not create command buffer or encoder")
}

// Encode GPU work here...
encoder.endEncoding()
commandBuffer.commit()
commandBuffer.waitUntilCompleted()
```

### 4. Shaders (Metal Shading Language)

Metal shaders are written in **Metal Shading Language (MSL)**, which is based on C++14. Shader files use the `.metal` extension.

```metal
// shader.metal
#include <metal_stdlib>
using namespace metal;

kernel void add_arrays(
    device const float* arrayA [[buffer(0)]],
    device const float* arrayB [[buffer(1)]],
    device float* result       [[buffer(2)]],
    uint index [[thread_position_in_grid]]
) {
    result[index] = arrayA[index] + arrayB[index];
}
```

### 5. Pipeline State (`MTLComputePipelineState`)

Compiled shader functions are wrapped in a pipeline state object.

```swift
let library = device.makeDefaultLibrary()!
let function = library.makeFunction(name: "add_arrays")!
let pipelineState = try! device.makeComputePipelineState(function: function)
```

### 6. Buffers (`MTLBuffer`)

GPU-accessible memory for passing data between CPU and GPU.

```swift
let count = 1024
let bufferSize = count * MemoryLayout<Float>.size

let bufferA = device.makeBuffer(length: bufferSize, options: .storageModeShared)!
let bufferB = device.makeBuffer(length: bufferSize, options: .storageModeShared)!
let bufferResult = device.makeBuffer(length: bufferSize, options: .storageModeShared)!
```

## Full Example: Adding Two Arrays on the GPU

### Swift Host Code

```swift
import Metal

// 1. Setup
let device = MTLCreateSystemDefaultDevice()!
let commandQueue = device.makeCommandQueue()!
let library = device.makeDefaultLibrary()!
let addFunction = library.makeFunction(name: "add_arrays")!
let pipelineState = try! device.makeComputePipelineState(function: addFunction)

// 2. Create buffers
let count = 1024
let bufferSize = count * MemoryLayout<Float>.size

let bufferA = device.makeBuffer(length: bufferSize, options: .storageModeShared)!
let bufferB = device.makeBuffer(length: bufferSize, options: .storageModeShared)!
let bufferResult = device.makeBuffer(length: bufferSize, options: .storageModeShared)!

// 3. Fill input buffers
let pointerA = bufferA.contents().bindMemory(to: Float.self, capacity: count)
let pointerB = bufferB.contents().bindMemory(to: Float.self, capacity: count)
for i in 0..<count {
    pointerA[i] = Float(i)
    pointerB[i] = Float(i * 2)
}

// 4. Encode and dispatch
let commandBuffer = commandQueue.makeCommandBuffer()!
let encoder = commandBuffer.makeComputeCommandEncoder()!

encoder.setComputePipelineState(pipelineState)
encoder.setBuffer(bufferA, offset: 0, index: 0)
encoder.setBuffer(bufferB, offset: 0, index: 1)
encoder.setBuffer(bufferResult, offset: 0, index: 2)

let gridSize = MTLSize(width: count, height: 1, depth: 1)
let threadGroupSize = MTLSize(
    width: min(pipelineState.maxTotalThreadsPerThreadgroup, count),
    height: 1,
    depth: 1
)
encoder.dispatchThreads(gridSize, threadsPerThreadgroup: threadGroupSize)
encoder.endEncoding()

// 5. Run and read results
commandBuffer.commit()
commandBuffer.waitUntilCompleted()

let resultPointer = bufferResult.contents().bindMemory(to: Float.self, capacity: count)
for i in 0..<3 {
    print("\(pointerA[i]) + \(pointerB[i]) = \(resultPointer[i])")
}
// Output:
// 0.0 + 0.0 = 0.0
// 1.0 + 2.0 = 3.0
// 2.0 + 4.0 = 6.0
```

### Metal Shader

```metal
// Shaders.metal
#include <metal_stdlib>
using namespace metal;

kernel void add_arrays(
    device const float* arrayA [[buffer(0)]],
    device const float* arrayB [[buffer(1)]],
    device float* result       [[buffer(2)]],
    uint index [[thread_position_in_grid]]
) {
    result[index] = arrayA[index] + arrayB[index];
}
```

## Metal for Graphics Rendering

For rendering graphics, you use a **render pipeline** instead of a compute pipeline:

### Vertex and Fragment Shaders

```metal
#include <metal_stdlib>
using namespace metal;

struct VertexOut {
    float4 position [[position]];
    float4 color;
};

vertex VertexOut vertex_main(
    uint vertexID [[vertex_id]],
    device const float3* positions [[buffer(0)]]
) {
    VertexOut out;
    out.position = float4(positions[vertexID], 1.0);
    out.color = float4(0.0, 0.7, 1.0, 1.0); // blue
    return out;
}

fragment float4 fragment_main(VertexOut in [[stage_in]]) {
    return in.color;
}
```

### Render Pipeline Setup

```swift
let vertexFunction = library.makeFunction(name: "vertex_main")
let fragmentFunction = library.makeFunction(name: "fragment_main")

let descriptor = MTLRenderPipelineDescriptor()
descriptor.vertexFunction = vertexFunction
descriptor.fragmentFunction = fragmentFunction
descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm

let renderPipeline = try! device.makeRenderPipelineState(descriptor: descriptor)
```

## Common Use Cases

| Use Case | Pipeline Type | Key Classes |
|---|---|---|
| 3D graphics / games | Render | `MTLRenderPipelineState`, `MTLRenderCommandEncoder` |
| Image processing | Compute | `MTLComputePipelineState`, `MTLTexture` |
| Machine learning | Compute | `MTLComputePipelineState`, `MTLBuffer` |
| Ray tracing | Render + Compute | `MTLAccelerationStructure` |

## Tips for Getting Started

1. **Start with compute** - it's simpler than graphics rendering
2. **Use `storageModeShared`** buffers during development for easy CPU/GPU data sharing
3. **Profile with Instruments** and the Metal debugger in Xcode
4. **Read errors** - Metal validation layer gives clear error messages when enabled
5. **Think parallel** - Metal shaders run across thousands of GPU threads simultaneously

## Resources

- [Metal Programming Guide](https://developer.apple.com/metal/)
- [Metal Shading Language Specification](https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf)
- [Metal Best Practices Guide](https://developer.apple.com/library/archive/documentation/3DDrawing/Conceptual/MTLBestPracticesGuide/)
- WWDC sessions on Metal (available on Apple Developer app)
