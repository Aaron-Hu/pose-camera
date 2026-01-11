# 技术架构文档 - PoseCamera (iOS)

**版本：** V1.0 (iOS Only)
**状态：** 技术选型方案

---

## 1. 技术选型概览

### 1.1 核心框架选择

经过分析，本项目核心需求是：
- **实时姿态检测**（Pose Estimation）- 需要高帧率处理
- **AR渲染**（骨骼线框叠加）- 需要低延迟图形渲染
- **本地AI推理**（场景识别、表情检测）- 需要端侧AI能力
- **相机控制**（实时取景、拍摄）- 需要底层相机API

| 方案 | 优势 | 劣势 | 评估 |
|------|------|------|------|
| **SwiftUI + UIKit混合** | • 原生性能最优<br>• 完整iOS API访问<br>• 声明式UI开发快 | • iOS 13+<br>• 无热更新 | **推荐** |
| 纯UIKit | • 兼容性最好<br>• 成熟稳定 | • 开发效率低<br>• 代码量大 | 备选 |
| Swift-only全栈 | • 类型安全<br>• 性能优秀 | • 部分SDK需ObjC桥接 | 推荐 |

**最终选择：SwiftUI + UIKit混合架构**
- SwiftUI处理现代化UI页面（设置、商店、个人中心）
- UIKit处理高性能场景（相机取景、AR渲染）

---

## 2. 技术栈详细设计

### 2.1 开发语言与框架

```yaml
Language: Swift 5.9+
UI Framework:
  - SwiftUI (主要UI)
  - UIKit (相机/AR复杂视图)
  - Combine (响应式编程)
  - Async/Await (异步处理)

Minimum iOS: 15.0 (支持ARKit 6 + Vision强化)
Target iOS: 17.0+ (最佳性能)
```

**理由：**
- Swift 5.9+ 提供稳定的并发模型和宏系统
- iOS 15.0 覆盖90%+活跃设备
- ARKit 6 提供更精确的场景理解

### 2.2 架构模式

```yaml
架构模式: MVVM + Coordinator
状态管理: @StateObject + @EnvironmentObject
异步处理: Async/Await + Actor
路由: NavigationStack + Coordinator
依赖注入: 基于Protocol的DI
```

**项目结构：**
```
PoseCamera/
├── App/
│   ├── PoseCameraApp.swift          # App入口
│   └── AppDelegate.swift            # 生命周期
├── Core/
│   ├── DI/                          # 依赖注入容器
│   ├── Network/                     # 网络层
│   ├── Storage/                     # 存储层
│   ├── Analytics/                   # 统计分析
│   └── Config/                      # 配置
├── Features/
│   ├── Camera/                      # 相机模块
│   ├── PoseGuide/                   # 姿态引导
│   ├── SceneDetection/              # 场景识别
│   ├── PoseGallery/                 # 姿势商店
│   ├── ChatBubble/                  # 指令助手
│   ├── Filter/                      # 滤镜
│   └── Subscription/                # 订阅管理
├── Shared/
│   ├── UI/Components/               # 通用组件
│   ├── Extensions/                  # 扩展
│   └── Utils/                       # 工具类
├── Resources/                       # 资源文件
└── Native/
    ├── Vision+                      # Vision框架扩展
    ├── ARKit+                       # ARKit封装
    └── AVFoundation+                # 相机封装
```

### 2.3 AI/核心能力模块

#### 2.3.1 姿态检测 (Pose Estimation)

```yaml
主框架: Vision Framework (Apple原生)
    - VNDetectHumanBodyPoseRequest
    - VNDetectHumanHandPoseRequest
备选: CoreML + MediaPipe Pose模型
加速: Metal + ANE (Apple Neural Engine)
```

**技术实现：**
```
┌─────────────────────────────────────────────────────┐
│                  Swift Layer                        │
│              PoseDetectionService.swift            │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│              Vision Framework                       │
│  ┌──────────────────────────────────────────────┐  │
│  │   VNDetectHumanBodyPoseRequest               │  │
│  │   - 33个骨骼点检测                           │  │
│  │   - Metal加速推理                            │  │
│  │   - 支持多线程处理                           │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

**Vision框架骨骼点：**
```swift
enum JointIndex: Int {
    case nose = 0
    case leftEye = 1
    case rightEye = 2
    case leftEar = 3
    case rightEar = 4
    case leftShoulder = 5
    case rightShoulder = 6
    case leftElbow = 7
    case rightElbow = 8
    case leftWrist = 9
    case rightWrist = 10
    case leftHip = 11
    case rightHip = 12
    case leftKnee = 13
    case rightKnee = 14
    case leftAnkle = 15
    case rightAnkle = 16
    // ... 更多骨骼点
}
```

**性能目标：**
- 检测帧率：≥ 30 FPS (iPhone 12及以上)
- 端到端延迟：< 50ms (Vision原生优化)
- 支持多人检测（最多4人）

#### 2.3.2 AR渲染引擎

```yaml
主框架: ARKit 6.0 + RealityKit
渲染: Metal + SceneKit
光线追踪: ARKit Light Estimation
平面检测: ARPlaneAnchor
```

**渲染层级架构：**
```
┌─────────────────────────────────────────────────┐
│         SwiftUI Overlay Layer                   │  ← UI组件
│  • 指令气泡 (ChatBubbleView)                    │
│  • 快门按钮 (ShutterButton)                     │
│  • 对齐分数 (AlignmentScoreView)                │
├─────────────────────────────────────────────────┤
│         AR Guide Layer (RealityKit)             │  ← AR内容
│  • 骨骼线框 (WireframeAnchorEntity)            │
│  • 关节点指示器 (JointIndicatorEntity)          │
│  • 对齐提示 (GuideArrowEntity)                 │
├─────────────────────────────────────────────────┤
│         Camera Preview Layer (ARView)           │  ← 相机画面
│  • ARSession (世界追踪)                         │
│  • ARCamera (背景画面)                          │
└─────────────────────────────────────────────────┘
```

**RealityKit组件设计：**
```swift
class PoseGuideEntity: Entity {
    // 骨骼线框
    var wireframe: WireframeComponent

    // 关节点高亮
    var jointIndicators: [JointIndicatorEntity]

    // 连线
    var boneLines: [BoneLineEntity]

    func update(with pose: VNHumanBodyPoseObservation, alignment: AlignmentScore)
}
```

#### 2.3.3 场景与表情识别

```yaml
场景分类: Vision VNClassifyImageRequest
    - CoreML模型 (ResNet50 / MobileNet)
表情检测: Vision VNRecognizeAnimalsRequest
    - 或自训练CoreML表情模型
光线分析: AVCapturePhotoSettings + Exposure
人脸检测: Vision VNDetectFaceRectanglesRequest
```

**Vision分类器：**
```swift
class SceneClassifier {
    private let classificationRequest: VNClassifyImageRequest

    func classify(image: CVPixelBuffer) async -> SceneClassification
}

enum SceneType: String {
    case indoor, outdoor, cafe, street, nature, urban, night
    var lightingGuidance: String { ... }
}
```

### 2.4 相机与图像处理

```yaml
相机框架: AVFoundation
    - AVCaptureSession
    - AVCaptureVideoDataOutput
    - AVCapturePhotoOutput
实时滤镜: Core Image (CIFilter) + Metal
图像导出: PHPhotoPicker
高性能处理: vImage (Accelerate框架)
```

**相机架构：**
```swift
class CameraSessionManager: NSObject {
    // 会话配置
    private let captureSession: AVCaptureSession

    // 视频输出 (用于实时检测)
    private let videoOutput: AVCaptureVideoDataOutput

    // 照片输出
    private let photoOutput: AVCapturePhotoOutput

    // Metal纹理 (Metal渲染)
    private let metalDevice: MTLDevice
    private let textureCache: CVMetalTextureCache

    func startSession()
    func capturePhoto() async -> UIImage
}
```

**相机功能需求：**
| 功能 | 实现方式 |
|------|----------|
| 实时预览 | AVCaptureVideoPreviewLayer / ARView |
| HDR拍摄 | AVCapturePhotoOutput + maxPhotoQualityPrioritization |
| 实时滤镜 | Metal Shader + Core Image Pipeline |
| 水印添加 | Core Graphics / Metal |
| 智能调色 | CIFilter + 自定义LUT |

### 2.5 数据存储与同步

```yaml
UserDefaults: 基础配置、开关状态
Keychain: 订阅凭证、用户Token
Core Data: 姿势包缓存、历史照片、用户数据
FileManager: AI模型文件、LUT滤镜文件
iCloud: 自动同步 (可选)
```

**Core Data模型：**
```swift
// PoseModel.swift
@Model
final class PoseTemplate {
    var id: UUID
    var name: String
    var category: String
    var isPremium: Bool
    var localFilePath: String?
    var remoteURL: URL?
    var downloadedAt: Date?
    var poseData: Data?  // JSON编码的骨骼点数据
}

// PhotoHistory.swift
@Model
final class PhotoHistory {
    var id: UUID
    var assetIdentifier: String  // PHAsset.localIdentifier
    var poseTemplateID: UUID?
    var filterID: String?
    var alignmentScore: Double
    var capturedAt: Date
}
```

**数据分层：**
```
┌────────────────────────────────────────┐
│           CloudKit (可选)              │  ← 跨设备同步
├────────────────────────────────────────┤
│           Core Data                    │  ← 姿势包、历史
├────────────────────────────────────────┤
│           Keychain                     │  ← 敏感数据
├────────────────────────────────────────┤
│           UserDefaults                │  ← 配置项
└────────────────────────────────────────┘
```

### 2.6 商业化相关

```yaml
订阅管理: StoreKit 2 (原生内购框架)
    - Product.Subscription
    - Transaction.updates
    - Entitlement Verification
统计分析: Firebase Analytics
崩溃监控: Firebase Crashlytics
性能监控: Firebase Performance Monitoring
```

**StoreKit 2集成：**
```swift
@MainActor
class SubscriptionManager: ObservableObject {
    @Published var subscription: SubscriptionStatus

    private var updateListenerTask: Task<Void, Never>?

    func purchase(_ product: Product) async throws
    func checkSubscriptionStatus() async
    func restorePurchases() async
}

enum SubscriptionStatus {
    case free
    case premium(Product.SubscriptionInfo)
}
```

---

## 3. 关键技术难点与解决方案

### 3.1 实时性能优化

**挑战：** AI推理 + AR渲染 + UI同时运行，容易卡顿

**解决方案：**

1. **独立线程处理**
   ```swift
   // 主线程: UI渲染
   // Vision线程: 姿态检测
   // Metal渲染线程: AR线框绘制

   actor PoseDetectionActor {
       func detect(image: CVPixelBuffer) async throws -> VNHumanBodyPoseObservation
   }
   ```

2. **性能分级策略**
   ```swift
   enum PerformanceMode {
       case high      // iPhone 13+ 全功能
       case balanced  // iPhone 11-12 降低检测频率
       case powerSave // iPhone X/XR 仅核心功能
   }

   class PerformanceManager {
       static let current = PerformanceMode.current
       var detectionFPS: Int { ... }
       var arQuality: ARFrame.WorldAlignmentStatus { ... }
   }
   ```

3. **检测频率自适应**
   - 对齐度 < 50%: 15 FPS (粗定位)
   - 对齐度 50-80%: 30 FPS
   - 对齐度 > 80%: 60 FPS (精确定位，iPhone 13+)

4. **Metal性能优化**
   ```swift
   // 使用Metal Performance Shaders
   let pipeline = MPSImageGaussianBlur(device: metalDevice)
   // 加速Core Image处理
   let context = CIContext(mtlDevice: metalDevice, options: [
       .workingColorSpace: NSNull(),
       .useSoftwareRenderer: false
   ])
   ```

### 3.2 姿势对齐算法

**挑战：** 如何判断用户姿势与模板"对齐"？

**算法设计：**
```swift
struct AlignmentResult {
    var score: Double              // 0-100
    var level: AlignmentLevel
    var jointScores: [JointIndex: Double]
    var suggestions: [Suggestion]
    var criticalIssues: [String]
}

class AlignmentCalculator {
    func calculateAlignment(
        detected: VNHumanBodyPoseObservation,
        template: PoseTemplate
    ) -> AlignmentResult {

        // 1. 提取关键点
        let detectedPoints = extractJoints(detected)

        // 2. 归一化坐标 (处理身高差异)
        let normalized = normalize(detectedPoints, reference: template)

        // 3. 计算各关节点欧氏距离
        var distances: [JointIndex: Double] = [:]
        for joint in JointIndex.allCases {
            distances[joint] = distance(
                normalized[joint],
                template[joint]
            )
        }

        // 4. 加权求和 (头部权重最高)
        let weights: [JointIndex: Double] = [
            .nose: 0.3, .leftEye: 0.1, .rightEye: 0.1,
            .leftShoulder: 0.15, .rightShoulder: 0.15,
            // ...
        ]

        // 5. 生成文字建议
        let suggestions = generateSuggestions(distances)

        return AlignmentResult(...)
    }
}
```

### 3.3 AR线框动态调整

**挑战：** 不同身材/身高如何匹配同一模板？

**解决方案：**

1. **初始标定阶段**
   ```swift
   struct BodyCalibration {
       var height: Float      // 身高估计
       var shoulderWidth: Float
       var torsoLength: Float
       var legLength: Float
   }

   class CalibrationSession {
       func calibrate(from observation: VNHumanBodyPoseObservation) -> BodyCalibration
   }
   ```

2. **动态缩放模板**
   ```swift
   func scaleTemplate(
       _ template: PoseTemplate,
       for calibration: BodyCalibration
   ) -> PoseTemplate {
       let scaleFactor = calibration.height / template.referenceHeight
       // 应用缩放到所有关节点
       return template.scaled(by: scaleFactor)
   }
   ```

3. **多点拟合算法**
   ```swift
   func fitToUser(
       detected: VNHumanBodyPoseObservation,
       template: PoseTemplate
   ) -> (transform: simd_float4x4, confidence: Double) {
       // 使用关键点拟合计算最优变换矩阵
       // 允许部分关节点偏差，优先关键点（头、肩）
   }
   ```

### 3.4 Metal实时滤镜

**实现方案：**
```swift
class MetalFilterPipeline {
    private let device: MTLDevice
    private let commandQueue: MTLCommandQueue
    private var pipelineState: MTLRenderPipelineState

    // Metal Shader
    let shaderSource = """
    #include <metal_stdlib>
    using namespace metal;

    struct VertexOut {
        float4 position [[position]];
        float2 uv;
    };

    fragment float4 colorFilter(
        VertexOut in [[stage_in]],
        texture2d<float> texture [[texture(0)]],
        constant float &intensity [[buffer(0)]]
    ) {
        constexpr sampler texSampler(mag_filter::linear, min_filter::linear);
        float4 color = texture.sample(texSampler, in.uv);

        // LUT应用逻辑
        // ...

        return color;
    }
    """
}
```

---

## 4. 系统架构设计

### 4.1 模块依赖图

```
┌─────────────────────────────────────────────────────────┐
│                      App Layer                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐  │
│  │  MainView   │  │  StoreView  │  │ SettingsView    │  │
│  └──────┬──────┘  └──────┬──────┘  └─────────────────┘  │
├─────────┼────────────────┼──────────────────────────────┤
│         ▼                 ▼                              │
│  ┌─────────────────────────────────────────────────────┐ │
│  │              Feature Layer (MVVM)                   │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐  │ │
│  │  │ CameraVM │  │ PoseVM   │  │ SubscriptionVM   │  │ │
│  │  └────┬─────┘  └────┬─────┘  └──────────────────┘  │ │
│  └───────┼─────────────┼──────────────────────────────┘ │
├──────────┼─────────────┼────────────────────────────────┤
│          ▼             ▼                                 │
│  ┌─────────────────────────────────────────────────────┐ │
│  │                  Service Layer                      │ │
│  │  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │ │
│  │  │ PoseDetect   │  │ Alignment    │  │ Filter    │ │ │
│  │  │ Service      │  │ Calculator   │  │ Service   │ │ │
│  │  └──────────────┘  └──────────────┘  └───────────┘ │ │
│  └─────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────┤
│                    Core Layer                           │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────────┐  │
│  │ Network │  │ Storage │  │ DI      │  │ Analytics │  │
│  └─────────┘  └─────────┘  └─────────┘  └───────────┘  │
├─────────────────────────────────────────────────────────┤
│                  Native/Framework Layer                 │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌───────────┐  │
│  │ Vision  │  │ ARKit   │  │ Metal   │  │ AVFoundation│ │
│  └─────────┘  └─────────┘  └─────────┘  └───────────┘  │
└─────────────────────────────────────────────────────────┘
```

### 4.2 状态管理

```swift
// App状态
@Observable
class AppState {
    var subscriptionStatus: SubscriptionStatus = .free
    var userProfile: UserProfile?
    var performanceMode: PerformanceMode = .auto
}

// 相机会话状态
@Observable
class CameraState {
    var isSessionRunning: Bool = false
    var currentTemplate: PoseTemplate?
    var alignmentScore: Double = 0
    var isCapturing: Bool = false
}

// 姿态引导状态
@Observable
class PoseGuideState {
    var currentAlignment: AlignmentResult?
    var showWireframe: Bool = true
    var guideOpacity: Double = 0.7
}
```

---

## 5. 技术风险与应对

| 风险 | 影响 | 应对措施 |
|------|------|----------|
| Vision框架性能限制 | 检测帧率不足 | 使用Metal加速+降低分辨率 |
| ARKit不支持设备 | 功能不可用 | 降级为2D CALayer绘制线框 |
| 内存占用过高 | App崩溃 | 分帧处理+及时释放资源 |
| StoreKit审核问题 | 收入受影响 | 遵循Apple审核指南，提供价值 |
| 相机权限被拒 | 核心功能不可用 | 先体验后授权策略 |

---

## 6. 开发里程碑

### Phase 1: MVP核心能力 (6周)
- [ ] AVFoundation相机基础
- [ ] Vision姿态检测集成
- [ ] 单一姿势模板
- [ ] 简单对齐评分
- [ ] SwiftUI基础UI

### Phase 2: AR引导完善 (4周)
- [ ] ARKit + RealityKit集成
- [ ] 姿势模板切换
- [ ] AR线框动态缩放
- [ ] 实时纠偏提示
- [ ] Core Image基础滤镜

### Phase 3: AI能力增强 (4周)
- [ ] Vision场景分类
- [ ] 表情检测
- [ ] 智能构图建议
- [ ] 指令助手话术引擎

### Phase 4: 商业化功能 (4周)
- [ ] StoreKit 2集成
- [ ] 姿势商店
- [ ] 订阅管理
- [ ] 水印逻辑
- [ ] Firebase统计

### Phase 5: 优化与打磨 (3周)
- [ ] 性能优化
- [ ] UI/UX细节
- [ ] 崩溃修复
- [ ] App Store准备

---

## 7. 技术债务与未来规划

### 短期优化
- [ ] Vision模型量化（使用Core ML Tools）
- [ ] Metal计算着色器优化
- [ ] 增量更新姿势包

### 中期规划
- [ ] 自训练姿态估计模型 (Core ML)
- [ ] 用户自定义姿势训练
- [ ] Apple Watch联动（取景控制）

### 长期愿景
- [ ] visionOS版本 (Apple Vision Pro)
- [ ] ARKit场景理解深度集成
- [ ] 眼球追踪确认注视方向
- [ ] Live Photo动态引导

---

## 8. 性能基准

| 设备 | 检测FPS | AR帧率 | 启动时间 | 内存占用 |
|------|---------|--------|----------|----------|
| iPhone 15 Pro | 60 | 120 | <1s | <150MB |
| iPhone 14 | 45 | 60 | <1.5s | <180MB |
| iPhone 13 | 30 | 60 | <1.5s | <200MB |
| iPhone 12 | 30 | 60 | <2s | <220MB |
| iPhone 11 | 20 | 30 | <2s | <250MB |
| iPhone X/XR | 15 | 30 | <2.5s | <280MB |
