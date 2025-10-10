# Technical Documentation

## 📐 Architecture Overview

### MVVM Pattern

WhisperCaptionPro follows the Model-View-ViewModel (MVVM) architecture pattern for clean separation of concerns and maintainability.

```
┌─────────────────────────────────────────────────┐
│                    View Layer                    │
│  (SwiftUI Views - ContentView, SettingsView)   │
└────────────────┬────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────┐
│                 ViewModel Layer                  │
│         (ContentViewModel - @Published)         │
└────────────────┬────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────┐
│                  Model Layer                     │
│    (StateModels, Services, WhisperKit API)     │
└─────────────────────────────────────────────────┘
```

---

## 🗂️ Project Structure

```
WhisperCaptionPro/
├── App/
│   └── WhisperCaptionProApp.swift          # App entry point
├── Configuration/
│   ├── Constants/
│   │   └── Constants.swift                 # App constants
│   └── Extensions/
│       ├── Ex+Animation.swift              # Animation helpers
│       ├── Ex+Color.swift                  # Color extensions
│       ├── Ex+NSSavePanel.swift            # File save dialog
│       ├── Ex+Theme.swift                  # Theme management
│       ├── Ex+TimeFormatter.swift          # Time formatting
│       └── Ex+UTType.swift                 # File type utilities
├── Source/
│   ├── Data/
│   │   ├── Models/
│   │   │   ├── StateModels.swift           # State management models
│   │   │   └── DownloadError.swift         # Error handling
│   │   ├── Services/
│   │   │   ├── WhisperService.swift        # Whisper integration
│   │   │   ├── ExportService.swift         # Subtitle export
│   │   │   └── FileTypeService.swift       # File type handling
│   │   └── Storage/
│   │       └── Item.swift                  # Data persistence
│   └── Presentation/
│       ├── ViewModels/
│       │   └── ContentViewModel.swift      # Main ViewModel
│       └── Views/
│           ├── ContentView.swift           # Main view
│           ├── AudioViews/                 # Audio player UI
│           │   ├── AudioControlView.swift
│           │   ├── AudioPlaceholderView.swift
│           │   └── WaveFormView.swift
│           ├── ModelManagementViews/       # Model management UI
│           │   ├── ModelManagerView.swift
│           │   ├── ModelSelectorView.swift
│           │   └── ComputeUnitsView.swift
│           └── TranscriptionViews/         # Transcription UI
│               ├── TranscriptionView.swift
│               ├── SettingsView.swift
│               ├── ControlsView.swift
│               └── InfoButton.swift
└── Tests/
    ├── WhisperCaptionProTests/             # Unit tests
    └── WhisperCaptionProUITests/           # UI tests
```

---

## 🧩 Core Components

### 1. ContentViewModel

**Purpose**: Central ViewModel managing all app state and business logic

**Key Responsibilities**:
- Model loading and management
- Audio file processing
- Transcription orchestration
- Export coordination
- User settings management

**Published Properties**:
```swift
@Published var whisperKit: WhisperKit?
@Published var transcriptionState: TranscriptionState
@Published var modelManagementState: ModelManagementState
@Published var audioState: AudioState
@Published var uiState: UIState
@Published var transcriptionResult: TranscriptionResult?
@Published var audioPlayer: AVAudioPlayer?
@Published var normalizedVolumeFactor: Float
@Published var currentPlayerTime: Double
```

**AppStorage Properties** (User Settings):
```swift
// Model Settings
@AppStorage("selectedModel") var selectedModel: String
@AppStorage("selectedTask") var selectedTask: String
@AppStorage("selectedLanguage") var selectedLanguage: String

// Transcription Settings (Applied to DecodingOptions)
@AppStorage("enableTimestamps") var enableTimestamps: Bool
@AppStorage("enablePromptPrefill") var enablePromptPrefill: Bool
@AppStorage("enableCachePrefill") var enableCachePrefill: Bool
@AppStorage("enableSpecialCharacters") var enableSpecialCharacters: Bool
@AppStorage("enableWordTimestamp") var enableWordTimestamp: Bool
@AppStorage("temperatureStart") var temperatureStart: Double
@AppStorage("fallbackCount") var fallbackCount: Double
@AppStorage("compressionCheckWindow") var compressionCheckWindow: Double
@AppStorage("sampleLength") var sampleLength: Int
@AppStorage("concurrentWorkerCount") var concurrentWorkerCount: Double
@AppStorage("chunkingStrategy") var chunkingStrategy: ChunkingStrategy

// UI-Only Settings
@AppStorage("enableDecoderPreview") var enableDecoderPreview: Bool

// Export Settings
@AppStorage("frameRate") var frameRate: Double

// App Settings
@AppStorage("appLanguage") var appLanguage: String
@AppStorage("appTheme") private var appThemeRaw: String
```

**Key Methods**:

#### Model Management
```swift
func loadModel(_ model: String, redownload: Bool = false)
func releaseModel() async
func downloadModel(_ model: String)
func cancelDownload(_ model: String)
func deleteModel(_ model: String)
func fetchModels()
```

#### Transcription
```swift
func transcribeFile(path: String)
func transcribeCurrentFile(path: String) async throws
func transcribeAudioSamples(_ samples: [Float]) async throws -> TranscriptionResult?
```

#### Audio Playback
```swift
func playImportedAudio()
func pauseImportedAudio()
func stopImportedAudio()
func seekToPosition(_ position: Double)
func setVolume(_ volume: Double)
func toggleMute()
func changePlaybackRate(faster: Bool)
```

#### Export
```swift
func exportTranscription() async
```

#### Language & Theme
```swift
func changeAppLanguage(to language: String)
var appTheme: AppTheme { get set }
```

---

### 2. State Models

#### TranscriptionState
Manages transcription progress and results:
```swift
struct TranscriptionState {
    var currentText: String = ""
    var currentChunks: [Int: (chunkText: [String], fallbacks: Int)] = [:]
    
    // Transcription metrics
    var tokensPerSecond: TimeInterval = 0
    var firstTokenTime: TimeInterval = 0
    var modelLoadingTime: TimeInterval = 0
    var pipelineStart: TimeInterval = 0
    var currentLag: TimeInterval = 0
    var currentFallbacks: Int = 0
    var currentEncodingLoops: Int = 0
    var currentDecodingLoops: Int = 0
    var lastConfirmedSegmentEndSeconds: Float = 0
    var confirmedSegments: [TranscriptionSegment] = []
    
    // Performance metrics
    var effectiveRealTimeFactor: TimeInterval = 0
    var effectiveSpeedFactor: TimeInterval = 0
    var totalInferenceTime: TimeInterval = 0
}
```

#### ModelManagementState
Handles AI model lifecycle:
```swift
struct ModelManagementState {
    var modelState: ModelState = .unloaded
    var loadingProgressValue: Float = 0.0
    var availableModels: [String] = []
    var localModels: [String] = []
    var disabledModels: [String] = []
    var availableLanguages: [String] = []
    var localModelPath: String = ""
    
    // Download management
    var downloadProgress: [String: Float] = [:]
    var currentDownloadingModels: Set<String> = []
    var cancellingModels: Set<String> = []
    var downloadTasks: [String: Task<Void, Never>] = [:]
    var downloadErrors: [String: String] = [:]
    var downloadProgressObjects: [String: Progress] = [:]
    var lastProgressCallbackTime: [String: Date] = [:]
    var modelSizes: [String: Int64] = [:]
    var isDownloading: Bool = false
    
    // Error handling
    var hasModelLoadError: Bool = false
    var modelLoadError: String? = nil
    
    let modelStorage: String = "huggingface/models"
}
```

#### AudioState
Tracks audio playback state:
```swift
struct AudioState {
    var importedAudioURL: URL?
    var audioFileName: String = ""
    var isPlaying: Bool = false
    var isTranscribing: Bool = false
    var totalDuration: Double = 0.0
    var waveformSamples: [Float] = []
    var playbackTimer: Timer?
    var temporaryAudioURL: URL?
}
```

#### UIState
Manages UI presentation state:
```swift
struct UIState {
    var isFilePickerPresented: Bool = false
    var columnVisibility: NavigationSplitViewVisibility = .all
    var showComputeUnits: Bool = true
    var showAdvancedOptions: Bool = false
    var transcriptionTask: Task<Void, Never>? = nil
    var transcribeTask: Task<Void, Never>? = nil
    var isTranscribingView: Bool = false
    var isModelmanagerViewPresented: Bool = false
    var isTargeted: Bool = false
    var isLanguageChanged: Bool = false
    var showDownloadErrorAlert: Bool = false
    var downloadError: DownloadError? = nil
}
```

---

## 🎯 Key Features Implementation

### Speech-to-Text Pipeline

```
┌──────────────┐
│  Audio File  │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│ AudioProcessor   │ ← Load as Float Array
│ loadAudioAsFloat │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│   WhisperKit     │ ← Model Inference
│   transcribe()   │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ DecodingOptions  │ ← Apply Settings
│ + Callback       │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Transcription    │ ← Segmented Results
│    Result        │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Export Service   │ ← Convert to Format
│ (SRT/VTT/JSON)   │
└──────────────────┘
```

**Process Flow**:

1. **Audio Loading**
   ```swift
   let samples = try AudioProcessor.loadAudioAsFloatArray(fromPath: path)
   ```
   - Converts audio file to Float array
   - Handles various audio formats (MP3, M4A, WAV, etc.)

2. **Model Inference**
   ```swift
   let results = try await whisperKit.transcribe(
       audioArray: samples,
       decodeOptions: options,
       callback: decodingCallback
   )
   ```
   - Processes audio through Whisper model
   - Real-time progress updates via callback

3. **Decoding Options**
   ```swift
   DecodingOptions(
       verbose: true,
       task: .transcribe,
       language: languageCode,
       temperature: Float(temperatureStart),
       temperatureFallbackCount: Int(fallbackCount),
       sampleLength: sampleLength,
       usePrefillPrompt: enablePromptPrefill,
       usePrefillCache: enableCachePrefill,
       detectLanguage: isAutoLanguageEnable,
       skipSpecialTokens: !enableSpecialCharacters,
       withoutTimestamps: !enableTimestamps,
       wordTimestamps: enableWordTimestamp,
       clipTimestamps: seekClip,
       concurrentWorkerCount: Int(concurrentWorkerCount),
       chunkingStrategy: chunkingStrategy
   )
   ```

4. **Segmentation**
   - Splits transcription into timestamped segments
   - Removes overlaps and empty segments
   - Sorts by start time

5. **Export**
   - Converts to selected format
   - Applies frame rate (for FCPXML)
   - Saves to user-selected location

---

### Model Management System

**Model Lifecycle**:

```
Unloaded → Downloading → Downloaded → Prewarming → Loading → Loaded
    ↑                                                            │
    └────────────────── Unloading ←──────────────────────────────┘
```

**Supported Models**:

| Model | Size | Speed | Accuracy | Use Case |
|-------|------|-------|----------|----------|
| Tiny | ~150MB | ~10x RT | Good | Quick drafts, testing |
| Base | ~250MB | ~8x RT | Better | General use |
| Small | ~500MB | ~5x RT | Great | Balanced performance |
| Medium | ~1.5GB | ~3x RT | Excellent | High quality |
| Large-v3 | ~3GB | ~2x RT | Best | Maximum accuracy |

*RT = Real-time (1x = same duration as audio)*

**Download Features**:
- **Concurrent Downloads**: Up to 3 simultaneous downloads
- **Progress Tracking**: Weighted average by model size
- **Automatic Retry**: On network errors
- **Disk Space Verification**: Pre-download check
- **Partial Download Cleanup**: Automatic cleanup on cancellation
- **Download Cancellation**: Immediate stop with progress monitoring

**Model States**:
```swift
enum ModelState: String {
    case unloaded      // No model loaded
    case downloading   // Downloading from Hugging Face
    case downloaded    // Downloaded but not loaded
    case prewarming    // Optimizing for device
    case loading       // Loading into memory
    case loaded        // Ready for transcription
    case unloading     // Releasing from memory
}
```

**Download Error Handling**:
```swift
enum DownloadError: Equatable {
    case networkOffline          // No internet connection
    case networkLost             // Connection lost during download
    case cannotConnectToServer   // Server unreachable
    case timeout                 // Download timeout
    case diskSpaceFull           // Insufficient storage
    case permissionDenied        // File access denied
    case fileNotFound            // File not on server
    case unknown(String)         // Other errors
}
```

**Download Process**:
1. Check disk space
2. Start download task
3. Monitor progress with callbacks
4. Handle cancellation gracefully
5. Cleanup partial downloads on error
6. Update UI with localized error messages

---

### Export Service

**Supported Formats**:

#### 1. SRT (SubRip)
```
1
00:00:00,000 --> 00:00:05,000
Hello, this is a subtitle.

2
00:00:05,000 --> 00:00:10,000
This is the second subtitle.
```

**Implementation**:
```swift
func toSRTTimestamp() -> String {
    let hours = Int(self) / 3600
    let minutes = (Int(self) % 3600) / 60
    let seconds = Int(self) % 60
    let milliseconds = Int((self - Double(Int(self))) * 1000)
    return String(format: "%02d:%02d:%02d,%03d", hours, minutes, seconds, milliseconds)
}
```

#### 2. WebVTT
```
WEBVTT

00:00:00.000 --> 00:00:05.000
Hello, this is a subtitle.

00:00:05.000 --> 00:00:10.000
This is the second subtitle.
```

#### 3. JSON
```json
{
  "segments": [
    {
      "id": 0,
      "start": 0.0,
      "end": 5.0,
      "text": "Hello, this is a subtitle.",
      "tokens": [50364, 2425, ...],
      "temperature": 0.0,
      "avgLogprob": -0.5,
      "compressionRatio": 1.2,
      "noSpeechProb": 0.01
    }
  ],
  "text": "Hello, this is a subtitle. This is the second subtitle.",
  "language": "en"
}
```

#### 4. Final Cut Pro XML (FCPXML 1.11)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE fcpxml>
<fcpxml version="1.11">
  <resources>
    <format id="r1" name="FFVideoFormat1080p30" frameDuration="100/3000s" width="1920" height="1080"/>
  </resources>
  <library>
    <event name="Subtitles">
      <project name="Subtitle Project">
        <sequence format="r1">
          <spine>
            <title name="Subtitle 1" offset="0/30s" duration="150/30s">
              <text>Hello, this is a subtitle.</text>
            </title>
          </spine>
        </sequence>
      </project>
    </event>
  </library>
</fcpxml>
```

**Export Process**:
1. Clean segments (trim whitespace, remove empty)
2. Sort by start time
3. Adjust overlapping timestamps
4. Convert to selected format
5. Present save dialog
6. Write to file

---

## 🔧 Configuration & Settings

### User Preferences (@AppStorage)

#### Transcription Settings (Applied to DecodingOptions)

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enableTimestamps` | Bool | true | Show timestamps in transcription |
| `enablePromptPrefill` | Bool | true | Use prompt prefilling |
| `enableCachePrefill` | Bool | true | Use cache prefilling |
| `enableSpecialCharacters` | Bool | false | Include special characters |
| `enableWordTimestamp` | Bool | false | Word-level timestamps |
| `temperatureStart` | Double | 0.0 | Sampling temperature (0.0-1.0) |
| `fallbackCount` | Double | 5.0 | Temperature fallback attempts |
| `compressionCheckWindow` | Double | 60.0 | Compression ratio check window |
| `sampleLength` | Int | 224 | Audio sample length |
| `concurrentWorkerCount` | Double | 4.0 | Parallel workers (1-8) |
| `chunkingStrategy` | ChunkingStrategy | .vad | Audio chunking method |

#### UI Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `enableDecoderPreview` | Bool | true | Show decoder preview |
| `appLanguage` | String | "en" | Interface language |
| `appTheme` | AppTheme | .auto | Theme (Light/Dark/Auto) |

#### Export Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `frameRate` | Double | 30.0 | Export frame rate |

#### Compute Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `encoderComputeUnits` | MLComputeUnits | .cpuAndNeuralEngine | Encoder device |
| `decoderComputeUnits` | MLComputeUnits | .cpuAndNeuralEngine | Decoder device |

---

### Theme System

**AppTheme Enum**:
```swift
enum AppTheme: String, CaseIterable, Identifiable {
    case light = "Light"
    case dark = "Dark"
    case auto = "Auto"
    
    var colorScheme: ColorScheme? {
        switch self {
        case .light: return .light
        case .dark: return .dark
        case .auto:
            // Detect system theme
            let appearance = NSApp.effectiveAppearance
            return appearance.bestMatch(from: [.darkAqua, .aqua]) == .darkAqua ? .dark : .light
        }
    }
}
```

**Custom Colors**:
- `transcriptionBackground`: Transcription view background
- `audioControlBackground`: Audio control panel background
- `audioControlSectionBackground`: Section backgrounds
- `audioControlContainerBackground`: Container backgrounds
- `audioControlDivider`: Divider colors
- `audioPlaceholderBackground`: Placeholder background
- `waveformBackground`: Waveform background
- `controlButtonForeground`: Button text color
- `modelSelectorText`: Model selector text color

All colors automatically adapt to the selected theme using `NSColor.dynamicProvider`.

---

## 🧪 Testing

### Unit Tests

**ContentViewModelTests**:
```swift
@Test("ViewModel 초기화 테스트") @MainActor
func testViewModelInitialization()

@Test("언어 변경 테스트") @MainActor
func testLanguageChange()

@Test("테마 변경 테스트") @MainActor
func testThemeChange()
```

**FileTypeServiceTests**:
```swift
@Test("SubtitleFileType 변환 테스트")
func testSubtitleFileTypeConversion()

@Test("SubtitleFileType UTType 변환 테스트")
func testSubtitleFileTypeUTType()
```

**TimeIntervalExtensionTests**:
```swift
@Test("SRT 타임스탬프 변환 테스트")
func testToSRTTimestamp()

@Test("시간 범위 포맷팅 테스트")
func testFormatTimeRange()
```

**StateModelsTests**:
```swift
@Test("TranscriptionState 초기화 테스트")
func testTranscriptionStateInitialization()

@Test("ModelManagementState 초기화 테스트")
func testModelManagementStateInitialization()
```

### UI Tests

**BasicUITests**:
```swift
func test01_AppLaunch()
func test02_WindowMinimumSize()
func test03_MainUIElementsExist()
func test04_MenuBarExists()
func test05_ModelSelectorExists()
func test06_DragDropAreaExists()
```

**InteractionTests**:
```swift
func testLanguageMenuInteraction()
func testThemeMenuInteraction()
func testSettingsViewOpensAndCloses()
func testModelManagerViewOpens()
```

**PerformanceTests**:
```swift
func testLaunchPerformance()
```

**Test Strategy**:
- BasicUITests: Single app launch for speed
- InteractionTests: Fresh launch per test for isolation
- PerformanceTests: Measure launch metrics

---

## 📊 Performance Characteristics

### Transcription Speed (Apple M1)

| Model | Speed | 1 Hour Audio | Memory Usage |
|-------|-------|--------------|--------------|
| Tiny | ~10x RT | ~6 minutes | ~500MB |
| Base | ~8x RT | ~7.5 minutes | ~800MB |
| Small | ~5x RT | ~12 minutes | ~1.5GB |
| Medium | ~3x RT | ~20 minutes | ~3GB |
| Large | ~2x RT | ~30 minutes | ~6GB |

*RT = Real-time factor*

### Accuracy Characteristics

**Factors Affecting Accuracy**:
- Audio quality (sample rate, bitrate)
- Background noise level
- Speaker accent and clarity
- Language and domain
- Model size

**Optimization Tips**:
- Use larger models for better accuracy
- Clean audio with minimal background noise
- Adjust temperature for different content types
- Enable word timestamps for precise timing
- Use compression check for quality control

---

## 🔐 Security & Privacy

### App Sandbox
**Enabled Capabilities**:
- ✅ User-selected file access (read/write)
- ✅ Network client (model downloads only)
- ✅ Downloads folder access (read/write)
- ❌ Microphone access (removed)
- ❌ Camera access
- ❌ Location services

### Hardened Runtime
**Enabled Protections**:
- Memory protections
- Code injection prevention
- Library validation
- Disable JIT compilation
- Disable executable memory

### Entitlements
```xml
<key>com.apple.security.app-sandbox</key>
<true/>
<key>com.apple.security.network.client</key>
<true/>
<key>com.apple.security.files.user-selected.read-write</key>
<true/>
<key>com.apple.security.files.downloads.read-write</key>
<true/>
```

### Privacy Manifest (PrivacyInfo.xcprivacy)

**Declared API Usage**:

1. **NSPrivacyAccessedAPICategoryFileTimestamp**
   - Reason: DDA9.1 (Display file timestamps)
   - Purpose: Show file modification dates

2. **NSPrivacyAccessedAPICategoryUserDefaults**
   - Reason: CA92.1 (App functionality)
   - Purpose: Store user preferences

3. **NSPrivacyAccessedAPICategoryDiskSpace**
   - Reason: E174.1 (Display disk space)
   - Purpose: Verify space before downloads

### Encryption Compliance
```xml
<key>ITSAppUsesNonExemptEncryption</key>
<false/>
```
- Only uses standard HTTPS for downloads
- No proprietary encryption algorithms
- Exempt from export compliance documentation

---

## 🛠️ Development

### Build Requirements
- **Xcode**: 15.0 or later
- **macOS SDK**: 15.0 or later
- **Swift**: 5.0 or later
- **Development Team**: Required for code signing

### Dependencies

**Swift Package Manager**:
```swift
dependencies: [
    .package(url: "https://github.com/argmaxinc/WhisperKit", from: "0.9.0")
]
```

**Transitive Dependencies**:
- Jinja (via WhisperKit)
- Hub (via WhisperKit)
- CoreML framework
- AVFoundation framework
- AppKit framework

### Build Configuration

**Debug**:
- Code optimization: None
- Debug symbols: Yes
- Assertions: Enabled
- Dead code stripping: Yes

**Release**:
- Code optimization: Aggressive
- Debug symbols: No
- Assertions: Disabled
- Dead code stripping: Yes
- Bitcode: No (deprecated)

### Code Quality Tools

**SwiftFormat**:
```bash
mint run swiftformat .
```

**Validation Scripts**:
```bash
scripts/check_whitespace.sh      # Trailing whitespace
scripts/check_filename_spaces.sh # Filename validation
scripts/check_copyright.sh       # Copyright headers
scripts/style.sh                 # Code style
```

---

## 🔄 CI/CD Pipeline

### GitHub Actions Workflows

#### 1. Build & Test (`whisper-caption-pro.yml`)
```yaml
on: [push, pull_request]
jobs:
  - Build macOS app
  - Run unit tests
  - Run UI tests
  - Upload test results
```

#### 2. Code Quality (`check.yml`)
```yaml
on: [push, pull_request]
jobs:
  - Check trailing whitespace
  - Validate filenames
  - Verify copyright headers
  - Run SwiftFormat
```

#### 3. Auto Labeler (`labeler.yml`)
```yaml
on: [pull_request]
jobs:
  - Auto-label PRs based on changed files
  - Add status labels
  - Add component labels
```

---

## 📱 User Interface

### Main Views

#### ContentView
- **Purpose**: Main application window
- **Components**:
  - Model selector sidebar
  - Audio control panel
  - Transcription display
  - Control buttons

#### ModelManagerView
- **Purpose**: Model download and management
- **Features**:
  - Search and filter models
  - Download progress tracking
  - Model deletion
  - Disk space monitoring

#### SettingsView
- **Purpose**: Transcription settings configuration
- **Sections**:
  - Format & Preview
  - Decoding Quality
  - Performance

#### AudioControlView
- **Purpose**: Audio playback controls
- **Features**:
  - Play/pause/stop
  - Seek controls
  - Volume control
  - Playback speed adjustment
  - Waveform visualization

#### TranscriptionView
- **Purpose**: Display transcription results
- **Features**:
  - Real-time preview
  - Timestamped segments
  - Text selection
  - Auto-scroll to bottom

---

## 🌐 Localization

### Supported Languages
- English (en)
- Korean (ko)

### Localization System
- **String Catalog**: `Localizable.xcstrings`
- **InfoPlist Strings**: Localized file type descriptions
- **Dynamic Language Switching**: No app restart required

### Adding New Languages

1. Add language to `Localizable.xcstrings`
2. Add `InfoPlist.strings` for the language
3. Update `ContentViewModel.detectSystemLanguage()`
4. Add language button to Settings menu

---

## 🔍 Error Handling

### Error Categories

#### 1. Model Errors
- Model download failures
- Model loading errors
- Insufficient disk space
- Corrupted model files

#### 2. Transcription Errors
- Audio file format not supported
- Audio loading failures
- Transcription interruption
- Memory limitations

#### 3. Export Errors
- File write permission denied
- Invalid file path
- Disk space insufficient

#### 4. Network Errors
- No internet connection
- Connection lost
- Server unreachable
- Download timeout

### Error Recovery

**Automatic Recovery**:
- Retry model loading on MPSGraph errors
- Clear CoreML cache on space issues
- Cleanup partial downloads on cancellation

**User-Initiated Recovery**:
- Retry download button on failures
- Clear cache option in model manager
- Reset state button

---

## 📈 Performance Optimization

### Memory Management
- **Autoreleasepool**: Used for large audio processing
- **Lazy Loading**: Models loaded on-demand
- **Resource Cleanup**: Automatic cleanup on model release
- **Cache Management**: CoreML cache clearing

### UI Performance
- **LazyVStack**: For long model lists
- **Combine Timers**: Efficient playback updates (30fps)
- **Debouncing**: Progress updates (0.5s interval)
- **Background Tasks**: Heavy operations off main thread

### Audio Processing
- **Chunking**: Process audio in manageable chunks
- **Parallel Workers**: Multiple concurrent workers
- **VAD (Voice Activity Detection)**: Skip silent portions
- **Normalization**: Automatic volume normalization

---

## 🔗 API Integration

### WhisperKit API

**Initialization**:
```swift
let config = WhisperKitConfig(
    computeOptions: getComputeOptions(),
    verbose: true,
    logLevel: .debug,
    prewarm: false,
    load: false,
    download: false
)
let whisperKit = try await WhisperKit(config)
```

**Model Loading**:
```swift
try await whisperKit.prewarmModels()  // Optimize for device
try await whisperKit.loadModels()     // Load into memory
```

**Transcription**:
```swift
let results = try await whisperKit.transcribe(
    audioArray: samples,
    decodeOptions: options,
    callback: progressCallback
)
```

**Model Download**:
```swift
let folder = try await WhisperKit.download(
    variant: model,
    from: repoName,
    progressCallback: { progress in
        // Update UI
    }
)
```

---

## 🎨 UI/UX Design Principles

### Apple Human Interface Guidelines Compliance

1. **Clarity**: Clear visual hierarchy and readable text
2. **Deference**: Content takes priority over chrome
3. **Depth**: Layered interface with realistic motion

### Design Patterns

- **Drag and Drop**: Intuitive file import
- **Inline Editing**: Direct manipulation
- **Progressive Disclosure**: Advanced settings hidden by default
- **Feedback**: Visual feedback for all actions
- **Consistency**: Standard macOS controls and behaviors

### Accessibility

- **VoiceOver**: Accessibility labels on all interactive elements
- **Keyboard Navigation**: Full keyboard support
- **High Contrast**: Supports system high contrast mode
- **Dynamic Type**: Respects system font size preferences

---

## 🚀 Deployment

### Build Process

1. **Clean Build Folder**
2. **Update Version Number**
3. **Archive for Distribution**
4. **Code Signing**: Automatic with Apple Developer account
5. **Notarization**: Submit to Apple for notarization
6. **Distribution**: Upload to App Store Connect

### App Store Submission Checklist

- ✅ App icon (1024x1024)
- ✅ Screenshots (multiple sizes)
- ✅ App description and keywords
- ✅ Privacy Policy URL
- ✅ Support URL
- ✅ App category (Video)
- ✅ Copyright information
- ✅ Export compliance (encryption)
- ✅ Privacy manifest
- ✅ Entitlements configured
- ✅ Code signing
- ✅ Notarization

---

## 📞 Support & Maintenance

### Reporting Issues

**Bug Report Template**:
```
**Environment**
- macOS Version: 
- App Version: 
- Model Used: 

**Description**
Clear description of the issue

**Steps to Reproduce**
1. Step one
2. Step two
3. ...

**Expected Behavior**
What should happen

**Actual Behavior**
What actually happened

**Logs**
Console output (if applicable)
```

### Security Vulnerabilities

Report security issues to: **parfume407@gmail.com**

**Response Time**:
- Initial response: Within 24 hours
- Full response: Within 1 week
- Severity-dependent timeline

---

## 🔮 Future Roadmap

### Planned Features
- Additional language support (Spanish, French, German, Japanese, Chinese)
- Batch processing for multiple files
- Custom model support
- Speaker diarization
- Subtitle editing within app
- Cloud sync for settings (optional)

### Performance Improvements
- Further optimization for Apple Silicon
- Reduced memory footprint
- Faster model loading
- Improved caching strategies

---

## 📚 Additional Resources

- [Privacy Policy](Privacy-Policy)
- [Terms of Service](Terms-of-Service)
- [Third-Party Notices](Third-Party-Notices)
- [Release Notes](Release-Notes)
- [GitHub Repository](https://github.com/yourusername/WhisperCaptionPro)
- [Whisper by OpenAI](https://github.com/openai/whisper)
- [WhisperKit by Argmax](https://github.com/argmaxinc/WhisperKit)

---

## 🤝 Contributing

While WhisperCaptionPro is not currently open-source, we welcome:
- Bug reports
- Feature suggestions
- Documentation improvements
- Translation contributions

Contact: **parfume407@gmail.com**

---

**Copyright © 2025 Harrison Cho. All rights reserved.**

**Licensed under the Apache License 2.0**
```

---

## 3. Terms of Service (이용약관)

```markdown
# Terms of Service

**Effective Date:** January 1, 2025  
**Last Updated:** January 1, 2025

---

## 1. Acceptance of Terms

By downloading, installing, or using WhisperCaptionPro ("the App"), you agree to be bound by these Terms of Service ("Terms"). If you do not agree to these Terms, do not use the App.

These Terms constitute a legally binding agreement between you ("User") and Harrison Cho ("Developer") regarding your use of the App.

---

## 2. License Grant

### 2.1 License Scope

Subject to your compliance with these Terms, the Developer grants you a limited, non-exclusive, non-transferable, revocable license to:
- Download and install the App on devices you own or control
- Use the App for personal or commercial purposes
- Generate subtitles and transcriptions using the App

### 2.2 License Restrictions

You may NOT:
- ❌ Modify, reverse engineer, decompile, or disassemble the App
- ❌ Remove, alter, or obscure any copyright, trademark, or proprietary notices
- ❌ Use the App for any illegal or unauthorized purpose
- ❌ Distribute, sublicense, rent, lease, or transfer the App to third parties
- ❌ Use the App to infringe upon intellectual property rights of others
- ❌ Attempt to extract or derive the source code
- ❌ Create derivative works based on the App
- ❌ Use the App to develop competing products

### 2.3 Updates and Modifications

The Developer may:
- Release updates, upgrades, or modifications to the App
- Require you to accept updated Terms to continue using the App
- Discontinue support for older versions

---

## 3. User Responsibilities

### 3.1 Content Ownership and Rights

You are solely responsible for:
- **Ownership**: Ensuring you own or have rights to the audio/video files you process
- **Copyright Compliance**: Not transcribing copyrighted content without permission
- **Legal Use**: Using generated subtitles in accordance with applicable laws
- **Third-Party Rights**: Respecting privacy and publicity rights of individuals in recordings

### 3.2 Acceptable Use

You agree to use the App only for **lawful purposes** and in accordance with:
- All applicable local, state, national, and international laws
- Regulations regarding data privacy and intellectual property
- Copyright and trademark laws
- Terms of service of any third-party content platforms
- These Terms of Service

### 3.3 Prohibited Uses

You may NOT use the App to:
- Transcribe content you do not have rights to
- Generate subtitles for pirated or illegally obtained media
- Violate any person's privacy or publicity rights
- Create content that is defamatory, obscene, or illegal
- Circumvent any content protection or DRM systems
- Engage in any activity that could harm the App or its users

---

## 4. Privacy and Data

### 4.1 Local Processing

- ✅ All transcription is performed **locally on your device**
- ✅ No personal data is collected, stored, or transmitted by the App
- ✅ No analytics or tracking tools are used
- ✅ No user accounts or registration required

See our [Privacy Policy](Privacy-Policy) for detailed information.

### 4.2 Model Downloads

- AI models are downloaded from **Hugging Face** (argmaxinc/whisperkit-coreml)
- Downloads occur **only when you explicitly choose** to download a model
- No personal information is transmitted during downloads
- Downloaded models are stored locally on your device

### 4.3 Your Data

You retain all rights to:
- Audio/video files you import
- Generated transcriptions and subtitles
- Any modifications or derivatives you create

The Developer has no access to, and claims no rights over, your content.

---

## 5. Intellectual Property

### 5.1 App Ownership

The App and all related intellectual property rights are owned by Harrison Cho.

**Protected Elements**:
- App name and branding
- User interface design
- Source code and algorithms
- Documentation and materials
- Trademarks and logos

These Terms do NOT grant you any rights to use:
- Trademarks, service marks, or logos
- Patents or patent applications
- Copyrights or copyrightable materials
- Trade secrets or proprietary information

### 5.2 Third-Party Components

The App incorporates open-source components:

**Whisper** (OpenAI)
- License: MIT License
- Copyright: © 2022 OpenAI
- Repository: https://github.com/openai/whisper

**WhisperKit** (Argmax, Inc.)
- License: MIT License
- Copyright: © 2024 Argmax, Inc.
- Repository: https://github.com/argmaxinc/WhisperKit

See [Third-Party Notices](Third-Party-Notices) for complete license information.

### 5.3 User-Generated Content

You retain all rights to content you create using the App, including:
- Generated transcriptions
- Exported subtitle files
- Modified or edited subtitles

---

## 6. Disclaimer of Warranties

### 6.1 "AS IS" Basis

THE APP IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"** WITHOUT WARRANTIES OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO:

- ❌ Warranties of **merchantability**
- ❌ Fitness for a **particular purpose**
- ❌ **Non-infringement**
- ❌ **Accuracy** or **reliability** of transcriptions
- ❌ **Uninterrupted** or **error-free** operation
- ❌ **Security** of data or files

### 6.2 Transcription Accuracy

While we strive for high-quality transcriptions:

- ⚠️ Accuracy depends on audio quality, speaker clarity, accents, and background noise
- ⚠️ The App may not perfectly transcribe all content
- ⚠️ Technical terms, proper nouns, or specialized vocabulary may be incorrect
- ⚠️ Multiple speakers or overlapping speech may reduce accuracy
- ⚠️ **You should review and verify all generated transcriptions**

### 6.3 No Guarantee of Availability

The Developer does not guarantee that:
- The App will be available at all times
- Model downloads will always succeed
- The App will be compatible with future macOS versions
- Features will remain unchanged

---

## 7. Limitation of Liability

### 7.1 Exclusion of Damages

TO THE MAXIMUM EXTENT PERMITTED BY LAW, HARRISON CHO SHALL NOT BE LIABLE FOR:

- Any **indirect, incidental, special, consequential, or punitive** damages
- Loss of **profits, revenue, data, use, or goodwill**
- **Service interruptions** or **data loss**
- **Business interruption** or **lost opportunities**
- Any damages arising from your **use or inability to use** the App
- Damages caused by **third-party content** or **services**
- **Inaccurate transcriptions** or **subtitle errors**

### 7.2 Maximum Liability

In no event shall the Developer's total liability exceed the amount you paid for the App (if any).

### 7.3 Jurisdictional Limitations

Some jurisdictions do not allow the exclusion or limitation of certain warranties or liabilities. In such cases, the Developer's liability shall be limited to the maximum extent permitted by law.

---

## 8. Updates and Modifications

### 8.1 App Updates

The Developer may:
- Release updates to improve functionality, fix bugs, or add features
- Require updates for continued use
- Change or remove features in updates
- Discontinue support for older versions

You are encouraged to keep the App updated to the latest version for:
- Security patches
- Bug fixes
- Performance improvements
- New features

### 8.2 Terms Updates

The Developer reserves the right to modify these Terms at any time.

**Notification**:
- Updated Terms will be posted in the App
- Continued use after changes constitutes acceptance
- Material changes will be highlighted

**Your Options**:
- Accept updated Terms and continue using the App
- Reject updated Terms and discontinue use

---

## 9. Termination

### 9.1 Termination by You

You may stop using the App at any time by:
- Deleting the App from your device
- Removing all downloaded models
- Clearing app data

### 9.2 Termination by Developer

The Developer may terminate or suspend your access to the App immediately, without prior notice or liability, if:
- You breach these Terms
- You engage in prohibited activities
- Required by law or legal process
- The App is discontinued

### 9.3 Effect of Termination

Upon termination:
- Your license to use the App immediately ceases
- You must delete the App and all copies
- Downloaded models may be retained for personal use
- Provisions that should survive termination will remain in effect

---

## 10. Governing Law and Dispute Resolution

### 10.1 Governing Law

These Terms shall be governed by and construed in accordance with the laws of the **Republic of Korea**, without regard to its conflict of law provisions.

### 10.2 Jurisdiction

Any disputes arising from these Terms or the App shall be subject to the exclusive jurisdiction of the courts of the Republic of Korea.

### 10.3 Dispute Resolution

Before filing any legal action, you agree to:
1. Contact the Developer at parfume407@gmail.com
2. Attempt to resolve the dispute informally
3. Provide at least 30 days for resolution attempts

---

## 11. Miscellaneous

### 11.1 Entire Agreement

These Terms constitute the entire agreement between you and the Developer regarding the App and supersede all prior agreements.

### 11.2 Severability

If any provision of these Terms is found to be unenforceable, the remaining provisions will remain in full effect.

### 11.3 Waiver

Failure to enforce any provision does not constitute a waiver of that provision.

### 11.4 Assignment

You may not assign or transfer these Terms without written consent. The Developer may assign these Terms without restriction.

### 11.5 Force Majeure

The Developer is not liable for any failure to perform due to circumstances beyond reasonable control.

---

## 12. Contact Information

For questions about these Terms, please contact:

**Developer**: Harrison Cho  
**Email**: parfume407@gmail.com  
**Response Time**: Within 3-5 business days

---

## 13. Acknowledgments

WhisperCaptionPro is built upon exceptional open-source projects:

- **Whisper** by OpenAI (MIT License)
  - Revolutionary speech recognition model
  - https://github.com/openai/whisper

- **WhisperKit** by Argmax, Inc. (MIT License)
  - Optimized implementation for Apple devices
  - https://github.com/argmaxinc/WhisperKit

We are grateful to these projects and their contributors for making this App possible.

---

## 14. Special Provisions

### 14.1 Educational and Non-Profit Use

Educational institutions and non-profit organizations may use the App under these same Terms without additional restrictions.

### 14.2 Commercial Use

Commercial use is permitted under these Terms. However:
- You must ensure you have rights to all content you process
- You are responsible for compliance with broadcasting regulations
- Generated subtitles must comply with accessibility standards where applicable

### 14.3 Beta Features

The App may include beta or experimental features:
- Marked as "Beta" or "Experimental"
- Provided without additional warranties
- May be changed or removed without notice
- Feedback is appreciated but not required

---

## 15. Changes to Terms

**Version History**:
- v1.0 (January 1, 2025): Initial Terms of Service

**Last Updated:** January 1, 2025  
**Version:** 1.0

---

**Copyright © 2025 Harrison Cho. All rights reserved.**

**Licensed under the Apache License 2.0**

By using WhisperCaptionPro, you acknowledge that you have read, understood, and agree to be bound by these Terms of Service.
```

---

## 4. Release Notes (v1.0)

```markdown
# Release Notes

## Version 1.0.0 - Initial Release 🎉

**Release Date:** January 2025  
**Build Number:** 1

---

## ✨ What's New

### 🎙️ Core Features

#### Automatic Speech Recognition
- High-quality transcription using OpenAI's Whisper model
- On-device processing for maximum privacy
- Support for multiple languages
- Adjustable quality settings for different use cases

#### Multiple Export Formats
- **SRT (SubRip)**: Universal subtitle format compatible with most video players
- **WebVTT**: Modern web-based subtitle format
- **JSON**: Structured data format with detailed metadata
- **Final Cut Pro XML**: Professional video editing integration

---

### 🎨 User Interface

#### Modern macOS Design
- Native SwiftUI interface following Apple Human Interface Guidelines
- Intuitive drag-and-drop file import
- Clean, professional layout optimized for productivity

#### Theme Support
- **Light Mode**: Clean, bright interface
- **Dark Mode**: Easy on the eyes for extended use
- **Auto Mode**: Automatically follows system appearance

#### Audio Player
- Built-in audio preview with waveform visualization
- Playback speed control (0.25x - 2.0x)
- Precise seek controls (±5 seconds)
- Automatic volume normalization
- Visual waveform with clickable timeline

---

### 📦 Model Management

#### Flexible Model Selection
Choose from multiple Whisper model sizes:
- **Tiny** (~150MB): Fast, good for drafts
- **Base** (~250MB): Balanced speed and quality
- **Small** (~500MB): High quality, reasonable speed
- **Medium** (~1.5GB): Excellent quality
- **Large-v3** (~3GB): Maximum accuracy

#### Smart Download System
- Download and manage models locally
- Concurrent downloads (up to 3 simultaneous)
- Real-time progress tracking with weighted average
- Automatic disk space verification
- Graceful cancellation with cleanup
- Network error handling with user-friendly messages

---

### ⚙️ Advanced Settings

#### Transcription Quality Control
- **Temperature Settings**: Fine-tune randomness (0.0 - 1.0)
- **Fallback Count**: Automatic quality recovery
- **Compression Check**: Detect and prevent repetitive output
- **Prompt Prefilling**: Improve context understanding
- **Cache Prefilling**: Speed up repeated transcriptions

#### Format Options
- Show/hide timestamps
- Word-level timestamps
- Special character handling
- Decoder preview for debugging

#### Performance Optimization
- **Chunking Strategy**: VAD (Voice Activity Detection) or time-based
- **Concurrent Workers**: Parallel processing (1-8 workers)
- **Compute Units**: Choose CPU, GPU, or Neural Engine
- **Sample Length**: Adjust processing window

---

### 🌐 Localization

#### Multi-Language Interface
- **English**: Full interface support
- **Korean (한국어)**: Complete localization

#### Dynamic Language Switching
- Change language from menu bar
- Instant UI update without restart
- Localized error messages
- Localized file type descriptions

---

### 🔒 Privacy & Security

#### Privacy-First Design
- ✅ All processing done **on-device**
- ✅ **No data collection** or tracking
- ✅ **No internet connection** required (except model downloads)
- ✅ **No user accounts** or registration
- ✅ **No analytics** or telemetry

#### Security Features
- App Sandbox enabled
- Hardened Runtime protections
- Code signing and notarization
- Minimal permissions (only user-selected files)
- Secure model downloads (HTTPS only)

---

## 🛠️ Technical Improvements

### Architecture
- Clean **MVVM architecture** for maintainability
- Comprehensive **state management** with published properties
- **Reactive UI** with SwiftUI and Combine
- **Modular design** for easy testing and updates

### Performance
- Optimized for **Apple Silicon** (M1/M2/M3/M4)
- Efficient **memory management** with autoreleasepool
- **Background processing** for heavy operations
- **Lazy loading** for UI performance
- **CoreML optimization** with automatic caching

### Stability
- Comprehensive **error handling** and recovery
- **Automatic retry** on transient failures
- **Graceful degradation** on resource constraints
- **Cache management** for disk space issues
- **Progress monitoring** for long operations

### Code Quality
- **Unit tests** for core functionality
- **UI tests** for user interactions
- **SwiftFormat** for consistent code style
- **Inline documentation** for maintainability
- **CI/CD pipeline** for automated quality checks

---

## 📋 System Requirements

### Minimum Requirements
- **macOS**: 15.0 (Sequoia) or later
- **Processor**: Apple Silicon (M1 or later) or Intel with Neural Engine
- **Memory**: 8GB RAM
- **Storage**: 500MB for app + model size

### Recommended Specifications
- **macOS**: 15.0 or later
- **Processor**: Apple M1 Pro or later
- **Memory**: 16GB RAM or more
- **Storage**: 5GB free space (for multiple models)
- **Network**: Broadband for model downloads

### Supported Audio Formats
- MP3
- M4A (AAC)
- WAV
- FLAC
- AIFF
- CAF

---

## 🐛 Known Issues

### Current Version (1.0.0)

**None at this time.**

If you encounter any issues, please report them to: parfume407@gmail.com

---

## 🔜 Coming Soon

### Planned Features

#### v1.1 (Q1 2025)
- Additional language support (Spanish, French, German)
- Batch processing for multiple files
- Improved error recovery

#### v1.2 (Q2 2025)
- Real-time transcription improvements
- Speaker diarization (identify different speakers)
- In-app subtitle editing

#### Future Versions
- Custom model support
- Cloud sync for settings (optional)
- Advanced audio preprocessing
- Subtitle translation
- Integration with more video editing tools

---

## 📝 Changelog

### Version 1.0.0 (January 2025)

#### Added
- ✨ Initial release
- ✨ Speech-to-text transcription
- ✨ Multiple export formats (SRT, WebVTT, JSON, FCPXML)
- ✨ Audio player with waveform visualization
- ✨ Model management system
- ✨ Advanced transcription settings
- ✨ Multi-language interface (English, Korean)
- ✨ Theme support (Light, Dark, Auto)
- ✨ Drag-and-drop file import
- ✨ Network error handling
- ✨ Comprehensive testing suite

#### Technical
- 🔧 MVVM architecture
- 🔧 SwiftUI-based interface
- 🔧 Core ML integration
- 🔧 WhisperKit framework
- 🔧 App Sandbox and Hardened Runtime
- 🔧 Privacy Manifest
- 🔧 Localization support
- 🔧 CI/CD pipeline

---

## 🎯 Migration Guide

### From Beta to v1.0

Not applicable (initial release).

### Future Updates

Update instructions will be provided with each new version.

---

## 📞 Support

### Getting Help

**Documentation**:
- [Technical Documentation](Technical-Documentation)
- [Privacy Policy](Privacy-Policy)
- [Terms of Service](Terms-of-Service)

**Contact**:
- Email: parfume407@gmail.com
- Response time: 3-5 business days

**Bug Reports**:
Please include:
- macOS version
- App version
- Model used
- Steps to reproduce
- Expected vs actual behavior
- Console logs (if available)

---

## 🙏 Acknowledgments

Special thanks to:
- **OpenAI** for the Whisper model
- **Argmax, Inc.** for WhisperKit
- **Apple** for excellent development tools
- **Beta testers** for valuable feedback

---

## 📄 License

WhisperCaptionPro is licensed under the **Apache License 2.0**.

```
Copyright 2025 Harrison Cho

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

**Thank you for using WhisperCaptionPro!** 🎬

We're committed to providing the best subtitle generation experience on macOS.

**Copyright © 2025 Harrison Cho. All rights reserved.**
