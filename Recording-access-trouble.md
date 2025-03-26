# 마이크 사용 권한 관련 트러블 슈팅

### 문제
우선 앱에서 마이크, 카메라, 블루투스 등등 기기를 사용하려면 사용 권한에 동의를 해야한다. 그렇게 때문에 Info.plist 에다가 Privacy - Microphone Usage Description을 추가해 어떤 용도에서 사용권한을 요청하는지 팝업 알람이 뜨고 그것을 사용자가 동의할지 동의하지 않을지를 결정하는 구조인데 팝업 알람이 뜨지 않아서 그 원인을 찾기위해 많이 헤맸다.

### 해결 방법
우선 코드의 로직을 살펴보았다.
```swift
    /// 녹음 시작
    func startRecording(_ loop: Bool) {
        if let audioProcessor = whisperKit?.audioProcessor {
            Task(priority: .userInitiated) {
                guard await AudioProcessor.requestRecordPermission() else {
                    print("Microphone access was not granted.")
                    return
                }
                var deviceId: DeviceID?
                #if os(macOS)
                    if settings.selectedAudioInput != "No Audio Input",
                       let devices = audioState.audioDevices,
                       let device = devices
                       .first(where: { $0.name == settings.selectedAudioInput }) {
                        deviceId = device.id
                    }
                    if deviceId == nil {
                        throw WhisperError.microphoneUnavailable()
                    }
                #endif
                try? audioProcessor.startRecordingLive(inputDeviceID: deviceId) { _ in
                    DispatchQueue.main.async {
                        // 전사 상태 업데이트
                        self.transcriptionState.bufferEnergy = self.whisperKit?.audioProcessor
                            .relativeEnergy ?? []
                        self.transcriptionState
                            .bufferSeconds = Double(self.whisperKit?.audioProcessor.audioSamples
                                .count ?? 0) / Double(WhisperKit.sampleRate)
                    }
                }
                audioState.isRecording = true
                audioState.isTranscribing = true
                if loop { realtimeLoop() }
            }
        }
    }
```
위와같은 로직인데 WhisperKit의 AudioProcessor를 통해서 requestRecordPermission()권한을 확인하고 녹음을 시작하는 구조인데 사실 구조의 문제는 없었지만 단계별 디버깅을 수행하기 위해 ContentView의 .onAppear 메소드에 다음과 같은 코드를 넣은 후 실행해 보았다.
```swift
           if #available(macOS 14, *) {
                Task {
                    let granted = await AVAudioApplication.requestRecordPermission()
                    print("마이크 권한 \(granted ? "허용됨" : "거부됨")")
                }
            } else {
                let microphoneStatus = AVCaptureDevice.authorizationStatus(for: .audio)
                switch microphoneStatus {
                case .notDetermined:
                    AVCaptureDevice.requestAccess(for: .audio) { granted in
                        DispatchQueue.main.async {
                            print("마이크 권한 \(granted ? "허용됨" : "거부됨")")
                        }
                    }
                case .authorized:
                    print("마이크 권한 이미 허용됨")
                default:
                    print("마이크 권한이 거부되었거나 제한됨")
                }
            }
```
하지만 여전히 팝업창은 뜨지 않고 권한이 거부된다는 메세지만 print되어서 한참을 고생하던중 이유를 발견하였다.

Targets -> Signing&Capabilities 에 Audio Input 설정을 체크하지 않은 사실을 발견...
![image](https://github.com/user-attachments/assets/39a4d504-a49d-4e97-af7c-e4f516ca5f60)

그래서 다음과 같이 체크한 후 실행하니 정상적으로 작동 되었다.