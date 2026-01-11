# 技术实现规范 - PoseCamera

**版本：** V1.0
**配套文档：** TECH-ARCHITECTURE.md

---

## 1. 目录结构设计

```
pose-camera/
├── docs/                    # 文档目录
│   ├── PRD.md
│   ├── UX-DESIGN.md
│   ├── TECH-ARCHITECTURE.md
│   └── TECH-IMPLEMENTATION.md
│
├── src/
│   ├── __tests__/           # 测试文件
│   │
│   ├── core/                # 核心基础设施
│   │   ├── api/
│   │   │   ├── client.ts            # API客户端配置
│   │   │   ├── poseApi.ts           # 姿势包API
│   │   │   ├── subscriptionApi.ts   # 订阅API
│   │   │   └── types.ts             # API类型定义
│   │   │
│   │   ├── storage/
│   │   │   ├── mmkv.ts              # MMKV封装
│   │   │   ├── realm.ts             # Realm数据库
│   │   │   └── secureStorage.ts     # 安全存储
│   │   │
│   │   ├── analytics/
│   │   │   ├── index.ts             # 统一入口
│   │   │   └── events.ts            # 事件定义
│   │   │
│   │   └── config/
│   │       ├── env.ts               # 环境配置
│   │       └── constants.ts         # 常量定义
│   │
│   ├── features/            # 功能模块
│   │   ├── camera/
│   │   │   ├── components/
│   │   │   │   ├── CameraView.tsx           # 主相机组件
│   │   │   │   ├── ShutterButton.tsx        # 快门按钮
│   │   │   │   ├── AlignmentOverlay.tsx     # 对齐指示器
│   │   │   │   └── ToolBar.tsx              # 底部工具栏
│   │   │   ├── hooks/
│   │   │   │   ├── useCamera.ts             # 相机控制Hook
│   │   │   │   ├── usePoseDetection.ts      # 姿态检测Hook
│   │   │   │   └── useAlignment.ts          # 对齐计算Hook
│   │   │   ├── services/
│   │   │   │   └── CameraService.ts         # 相机服务
│   │   │   └── types.ts
│   │   │
│   │   ├── pose-guide/
│   │   │   ├── components/
│   │   │   │   ├── PoseWireframe.tsx        # 骨骼线框组件
│   │   │   │   ├── JointIndicator.tsx       # 关节点指示器
│   │   │   │   └── AlignmentScore.tsx       # 对齐分数显示
│   │   │   ├── hooks/
│   │   │   │   └── usePoseGuide.ts          # 姿态引导Hook
│   │   │   ├── services/
│   │   │   │   └── AlignmentCalculator.ts   # 对齐计算服务
│   │   │   └── types.ts
│   │   │
│   │   ├── scene-detect/
│   │   │   ├── services/
│   │   │   │   └── SceneClassifier.ts       # 场景分类服务
│   │   │   └── types.ts
│   │   │
│   │   ├── pose-gallery/
│   │   │   ├── components/
│   │   │   │   ├── PosePicker.tsx           # 姿势选择面板
│   │   │   │   ├── PoseCard.tsx             # 姿势卡片
│   │   │   │   └── CategoryTabs.tsx         # 分类标签
│   │   │   ├── screens/
│   │   │   │   └── PoseStore.tsx            # 姿势商店页面
│   │   │   └── hooks/
│   │   │       └── usePoseGallery.ts
│   │   │
│   │   ├── chat-bubble/
│   │   │   ├── components/
│   │   │   │   ├── ChatBubble.tsx           # 指令气泡
│   │   │   │   └── SpeechButton.tsx         # 语音播放按钮
│   │   │   ├── services/
│   │   │   │   └── DialogueEngine.ts        # 对话引擎
│   │   │   └── data/
│   │   │       └── prompts.ts               # 话术库
│   │   │
│   │   ├── filters/
│   │   │   ├── components/
│   │   │   │   └── FilterSelector.tsx
│   │   │   ├── services/
│   │   │   │   └── FilterProcessor.ts
│   │   │   └── data/
│   │   │       └── presets.ts               # 滤镜预设
│   │   │
│   │   └── subscription/
│   │       ├── components/
│   │       │   ├── PaywallModal.tsx         # 付费墙弹窗
│   │       │   ├── PlanCard.tsx             # 套餐卡片
│   │       │   └── ProBadge.tsx             # Pro徽章
│   │       ├── hooks/
│   │       │   └── useSubscription.ts
│   │       └── services/
│   │           └── SubscriptionService.ts
│   │
│   ├── shared/             # 共享模块
│   │   ├── ui/
│   │   │   ├── components/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Modal.tsx
│   │   │   │   ├── Toast.tsx
│   │   │   │   └── SafeArea.tsx
│   │   │   ├── themes/
│   │   │   │   ├── colors.ts
│   │   │   │   ├── typography.ts
│   │   │   │   └── spacing.ts
│   │   │   └── index.ts
│   │   │
│   │   ├── hooks/
│   │   │   ├── useDebounce.ts
│   │   │   ├── useThrottle.ts
│   │   │   └── useAppState.ts
│   │   │
│   │   ├── utils/
│   │   │   ├── math.ts
│   │   │   ├── geometry.ts
│   │   │   └── image.ts
│   │   │
│   │   └── types/
│   │       └── index.ts
│   │
│   ├── navigation/         # 导航配置
│   │   ├── RootNavigator.tsx
│   │   ├── linking.ts
│   │   └── types.ts
│   │
│   ├── native-modules/     # 原生模块
│   │   ├── pose-detection/
│   │   │   ├── ios/
│   │   │   ├── android/
│   │   │   └── index.ts
│   │   │
│   │   ├── ar-engine/
│   │   │   ├── ios/
│   │   │   ├── android/
│   │   │   └── index.ts
│   │   │
│   │   └── image-processor/
│   │       ├── ios/
│   │       ├── android/
│   │       └── index.ts
│   │
│   └── App.tsx
│
├── android/                # Android原生项目
├── ios/                    # iOS原生项目
├── __tests__/              # E2E测试
├── app.json                # Expo配置
├── package.json
├── tsconfig.json
└── README.md
```

---

## 2. 核心数据模型

### 2.1 姿态检测相关

```typescript
// shared/types/pose.ts

/**
 * 关节点索引 (MediaPipe Pose标准)
 */
export enum JointIndex {
  NOSE = 0,
  LEFT_EYE = 1,
  RIGHT_EYE = 2,
  LEFT_SHOULDER = 11,
  RIGHT_SHOULDER = 12,
  LEFT_ELBOW = 13,
  RIGHT_ELBOW = 14,
  LEFT_WRIST = 15,
  RIGHT_WRIST = 16,
  LEFT_HIP = 23,
  RIGHT_HIP = 24,
  LEFT_KNEE = 25,
  RIGHT_KNEE = 26,
  LEFT_ANKLE = 27,
  RIGHT_ANKLE = 28,
}

/**
 * 关键点坐标 (归一化坐标 0-1)
 */
export interface Keypoint {
  x: number;           // 0-1, 从左到右
  y: number;           // 0-1, 从上到下
  z?: number;          // 深度 (相对于臀部)
  confidence: number;  // 0-1, 检测置信度
}

/**
 * 单人姿态数据
 */
export interface Pose {
  keypoints: Map<JointIndex, Keypoint>;
  boundingBox: BoundingBox;
  confidence: number;
  timestamp: number;
}

/**
 * 边界框
 */
export interface BoundingBox {
  x: number;
  y: number;
  width: number;
  height: number;
}

/**
 * 姿态检测结果
 */
export interface PoseDetectionResult {
  poses: Pose[];
  processingTime: number;  // ms
  frameTimestamp: number;
}
```

### 2.2 姿势模板相关

```typescript
// shared/types/poseTemplate.ts

/**
 * 姿势模板
 */
export interface PoseTemplate {
  id: string;
  name: string;
  nameEn: string;

  // 分类
  category: PoseCategory;
  tags: string[];

  // 参考图
  referenceImage: string;      // URL
  thumbnailImage: string;

  // 姿态数据
  templatePose: Pose;          // 标准姿态骨架
  tolerance: JointTolerance;   // 各关节容忍度

  // 引导信息
  description: string;         // 文字描述
  tips: string[];              // 拍摄技巧
  difficulty: 1 | 2 | 3;       // 难度等级

  // 场景适配
  suitableScenes: SceneType[];
  suitableFilters: string[];   // 推荐滤镜ID

  // 商业信息
  isPremium: boolean;
  price?: number;

  // 创作者
  creator?: {
    id: string;
    name: string;
    avatar: string;
  };
}

/**
 * 姿势分类
 */
export enum PoseCategory {
  FULL_BODY = 'full_body',      // 全身
  UPPER_BODY = 'upper_body',    // 半身
  SITTING = 'sitting',          // 坐姿
  CLOSE_UP = 'close_up',        // 特写
  INTERACTIVE = 'interactive',  // 互动
  DYNAMIC = 'dynamic',          // 动态
}

/**
 * 关节容忍度配置
 */
export interface JointTolerance {
  [key: number]: {              // JointIndex
    position: number;           // 位置偏差容忍度 (0-1)
    angle?: number;             // 角度偏差容忍度 (度)
  };
}

/**
 * 场景类型
 */
export enum SceneType {
  INDOOR = 'indoor',
  OUTDOOR = 'outdoor',
  CAFE = 'cafe',
  STREET = 'street',
  NATURE = 'nature',
  URBAN = 'urban',
  NIGHT = 'night',
}
```

### 2.3 对齐评估相关

```typescript
// shared/types/alignment.ts

import { Pose } from './pose';

/**
 * 对齐结果
 */
export interface AlignmentResult {
  // 总体评分
  score: number;              // 0-100
  level: AlignmentLevel;

  // 各关节评分
  jointScores: JointScore[];

  // 建议
  suggestions: string[];
  criticalIssues: string[];   // 需要立即修正的问题

  // 视觉反馈
  highlightJoints: number[];  // 需要高亮的关节
  colorScheme: FeedbackColor;
}

/**
 * 对齐等级
 */
export enum AlignmentLevel {
  POOR = 'poor',              // 0-49
  FAIR = 'fair',              // 50-74
  GOOD = 'good',              // 75-89
  EXCELLENT = 'excellent',    // 90-100
}

/**
 * 单个关节评分
 */
export interface JointScore {
  jointIndex: number;
  score: number;              // 0-100
  offset: {                   // 偏移量
    x: number;
    y: number;
  };
  isAligned: boolean;
}

/**
 * 反馈颜色方案
 */
export enum FeedbackColor {
  RED = 'red',                // 差
  YELLOW = 'yellow',          // 中
  GREEN = 'green',            // 好
  GOLD = 'gold',              // 完美
}

/**
 * 构图建议
 */
export interface CompositionSuggestion {
  type: 'camera_height' | 'camera_angle' | 'position' | 'background';
  message: string;
  priority: 'high' | 'medium' | 'low';
  action?: {
    type: 'move_up' | 'move_down' | 'move_left' | 'move_right' | 'rotate';
    amount: number;
  };
}
```

### 2.4 订阅相关

```typescript
// shared/types/subscription.ts

/**
 * 订阅套餐
 */
export interface SubscriptionPlan {
  id: string;
  type: SubscriptionType;
  duration: DurationType;

  // 价格
  price: number;
  currency: string;
  originalPrice?: number;     // 划线价

  // 权益
  features: string[];

  // 营销
  badge?: string;             // "推荐"、"超值"
  highlight?: string;         // "¥0.5/天"
}

export enum SubscriptionType {
  FREE = 'free',
  PREMIUM_MONTHLY = 'premium_monthly',
  PREMIUM_QUARTERLY = 'premium_quarterly',
  PREMIUM_YEARLY = 'premium_yearly',
}

export enum DurationType {
  MONTHLY = 'monthly',
  QUARTERLY = 'quarterly',
  YEARLY = 'yearly',
}

/**
 * 用户订阅状态
 */
export interface UserSubscription {
  type: SubscriptionType;
  isActive: boolean;
  expiresAt?: number;
  trialUsed: boolean;
  trialDaysRemaining?: number;
  autoRenew: boolean;
}
```

---

## 3. 核心服务接口设计

### 3.1 姿态检测服务

```typescript
// features/pose-guide/services/PoseDetectionService.ts

export interface IPoseDetectionService {
  /**
   * 初始化检测器
   */
  initialize(): Promise<void>;

  /**
   * 开始检测
   */
  start(): void;

  /**
   * 停止检测
   */
  stop(): void;

  /**
   * 处理视频帧
   */
  processFrame(frame: ImageData): Promise<PoseDetectionResult>;

  /**
   * 设置检测模式（性能等级）
   */
  setPerformanceMode(mode: PerformanceMode): void;

  /**
   * 释放资源
   */
  dispose(): void;
}

export enum PerformanceMode {
  HIGH = 'high',              // 高精度，全检测
  BALANCED = 'balanced',      // 平衡模式
  POWER_SAVE = 'power_save',  // 省电模式
  LEGACY = 'legacy',          // 兼容旧设备
}
```

### 3.2 对齐计算服务

```typescript
// features/pose-guide/services/AlignmentCalculator.ts

export interface IAlignmentCalculator {
  /**
   * 计算当前姿态与模板的对齐度
   */
  calculateAlignment(
    detectedPose: Pose,
    templatePose: PoseTemplate
  ): AlignmentResult;

  /**
   * 获取调整建议
   */
  getSuggestions(
    detectedPose: Pose,
    templatePose: PoseTemplate
  ): CompositionSuggestion[];

  /**
   * 标准化姿态（处理身材差异）
   */
  normalizePose(pose: Pose, reference: BoundingBox): Pose;

  /**
   * 计算关节角度
   */
  calculateJointAngle(
    pose: Pose,
    joint1: JointIndex,
    center: JointIndex,
    joint2: JointIndex
  ): number;
}
```

### 3.3 对话引擎服务

```typescript
// features/chat-bubble/services/DialogueEngine.ts

export interface IDialogueEngine {
  /**
   * 根据当前状态获取建议话术
   */
  getSuggestion(context: DialogueContext): ChatMessage;

  /**
   * 获取鼓励话术（对齐度提升时）
   */
  getEncouragement(previousScore: number, currentScore: number): ChatMessage;

  /**
   * 获取纠正话术（姿势问题时）
   */
  getCorrection(issue: string): ChatMessage;
}

export interface DialogueContext {
  alignmentLevel: AlignmentLevel;
  expression: 'smile' | 'neutral' | 'serious' | 'eyes_closed';
  sceneType: SceneType;
  isMoving: boolean;
  timeSinceLastShot: number;
}

export interface ChatMessage {
  text: string;
  type: 'praise' | 'instruction' | 'reminder' | 'encouragement';
  priority: 'high' | 'normal';
  speak?: boolean;    // 是否语音播报
}
```

---

## 4. 原生模块接口规范

### 4.1 姿态检测模块

```typescript
// native-modules/pose-detection/index.ts

import { NativeModules, NativeEventEmitter } from 'react-native';

interface PoseDetectionNativeInterface {
  // 方法调用
  initialize(config: InitializationConfig): Promise<boolean>;
  startDetection(): Promise<void>;
  stopDetection(): Promise<void>;
  setDetectionMode(mode: string): Promise<void>;

  // 事件
  addListener(eventType: string, callback: (data: any) => void): void;
  removeListeners(count: number): void;
}

interface InitializationConfig {
  modelPrecision: 'full' | 'lite';
  enableSegmentation: boolean;
  enableFaceDetection: boolean;
  maxPoses: number;
}

interface PoseDetectionEvent {
  type: 'pose_detected' | 'error';
  poses?: Pose[];
  error?: string;
  timestamp: number;
}

export const PoseDetectionModule =
  NativeModules.PoseDetection as PoseDetectionNativeInterface;

export const PoseDetectionEvents =
  new NativeEventEmitter(PoseDetectionModule);
```

### 4.2 AR引擎模块

```typescript
// native-modules/ar-engine/index.ts

interface AREngineNativeInterface {
  // AR会话
  startARSession(): Promise<void>;
  pauseARSession(): Promise<void>;
  resumeARSession(): Promise<void>;

  // 锚点管理
  addAnchor(anchorId: string, position: Position3D): Promise<void>;
  updateAnchor(anchorId: string, position: Position3D): Promise<void>;
  removeAnchor(anchorId: string): Promise<void>;
  clearAllAnchors(): Promise<void>;

  // 渲染控制
  setWireframeVisible(visible: boolean): void;
  updateWireframe(anchorId: string, joints: Joint3D[]): void;
  setWireframeColor(color: string): void;

  // 光线估计
  getLightEstimate(): Promise<LightEstimate>;
}

interface Position3D {
  x: number;
  y: number;
  z: number;
}

interface Joint3D extends Position3D {
  id: number;
}

interface LightEstimate {
  intensity: number;
  colorTemperature: number;
  direction: { x: number; y: number; z: number };
}

export const AREngineModule =
  NativeModules.AREngine as AREngineNativeInterface;
```

### 4.3 图像处理模块

```typescript
// native-modules/image-processor/index.ts

interface ImageProcessorNativeInterface {
  // 滤镜应用
  applyFilter(
    imagePath: string,
    filterPreset: FilterPreset
  ): Promise<string>;

  // 水印
  addWatermark(
    imagePath: string,
    watermark: WatermarkConfig
  ): Promise<string>;

  // 批量处理
  processImage(
    imagePath: string,
    operations: ImageOperation[]
  ): Promise<string>;

  // 元数据
  getImageMetadata(imagePath: string): Promise<ImageMetadata>;
}

interface FilterPreset {
  id: string;
  intensity: number;  // 0-1
  lutData?: string;   // Base64 LUT
}

interface WatermarkConfig {
  text?: string;
  logo?: string;
  position: 'bottom_right' | 'bottom_center' | 'bottom_left';
  opacity: number;
}

interface ImageOperation {
  type: 'filter' | 'watermark' | 'crop' | 'rotate' | 'adjustment';
  params: any;
}

interface ImageMetadata {
  width: number;
  height: number;
  orientation: number;
  exif?: any;
}

export const ImageProcessorModule =
  NativeModules.ImageProcessor as ImageProcessorNativeInterface;
```

---

## 5. 性能指标与监控

### 5.1 性能指标

| 指标 | 目标值 | 监控方式 |
|------|--------|----------|
| 姿态检测延迟 | < 100ms | performance.mark() |
| 渲染帧率 | ≥ 30 FPS | React Native Performance |
| 应用启动时间 | < 2s | 预加载策略 |
| 姿势切换响应 | < 300ms | 交互反馈 |
| 内存占用 | < 200MB | Profiler |

### 5.2 监控埋点

```typescript
// core/analytics/events.ts

export enum AnalyticsEvent {
  // 应用生命周期
  APP_OPENED = 'app_opened',
  APP_INSTALLED = 'app_installed',

  // 相机相关
  CAMERA_OPENED = 'camera_opened',
  PHOTO_TAKEN = 'photo_taken',
  PHOTO_DELETED = 'photo_deleted',

  // 姿态引导
  POSE_TEMPLATE_SELECTED = 'pose_template_selected',
  ALIGNMENT_ACHIEVED = 'alignment_achieved',
  ALIGNMENT_SCORE = 'alignment_score',

  // 商业化
  PAYWALL_SHOWN = 'paywall_shown',
  SUBSCRIPTION_STARTED = 'subscription_started',
  PURCHASE_COMPLETED = 'purchase_completed',
  STORE_ITEM_VIEWED = 'store_item_viewed',

  // 功能使用
  FILTER_APPLIED = 'filter_applied',
  CHAT_BUBBLE_TAPPED = 'chat_bubble_tapped',
  VOICE_PLAYED = 'voice_played',
}
```

---

## 6. 测试策略

### 6.1 单元测试

```typescript
// 示例：对齐计算器测试
describe('AlignmentCalculator', () => {
  it('should calculate perfect alignment when poses match', () => {
    const template = createMockPose();
    const detected = clonePose(template);

    const result = calculator.calculateAlignment(detected, template);

    expect(result.score).toBeGreaterThan(95);
    expect(result.level).toBe(AlignmentLevel.EXCELLENT);
  });

  it('should provide suggestions when alignment is poor', () => {
    const template = createMockPose();
    const detected = shiftPose(template, { x: 0.1, y: 0.1 });

    const result = calculator.calculateAlignment(detected, template);

    expect(result.suggestions.length).toBeGreaterThan(0);
  });
});
```

### 6.2 集成测试

```typescript
// 示例：姿态检测流程测试
describe('Pose Detection Flow', () => {
  it('should detect pose and update alignment score', async () => {
    const { getByTestId } = render(<CameraView />);

    // 模拟检测事件
    const mockPose = createMockPose();
    fireEvent.emit('pose_detected', { poses: [mockPose] });

    // 验证UI更新
    await waitFor(() => {
      expect(getByTestId('alignment-score')).toHaveTextContent(/\d+/);
    });
  });
});
```

---

## 7. 部署与发布

### 7.1 环境配置

```typescript
// core/config/env.ts

export const ENV = {
  development: {
    apiBaseUrl: 'https://dev-api.posecamera.com',
    cdnBaseUrl: 'https://dev-cdn.posecamera.com',
    enableDebugTools: true,
    analyticsEnabled: false,
  },
  staging: {
    apiBaseUrl: 'https://staging-api.posecamera.com',
    cdnBaseUrl: 'https://staging-cdn.posecamera.com',
    enableDebugTools: true,
    analyticsEnabled: true,
  },
  production: {
    apiBaseUrl: 'https://api.posecamera.com',
    cdnBaseUrl: 'https://cdn.posecamera.com',
    enableDebugTools: false,
    analyticsEnabled: true,
  },
}[process.env.APP_ENV || 'development'];
```

### 7.2 版本管理

```json
{
  "version": "1.0.0",
  "buildNumber": "100",
  "versionCode": {
    "ios": 100,
    "android": 100
  }
}
```

### 7.3 灰度发布策略

1. **内部测试** (TestFlight / 内部APK) - 20人
2. **Beta测试** - 500人
3. **灰度1%** - 监控崩溃率
4. **灰度10%** - 监控性能指标
5. **全量发布**
