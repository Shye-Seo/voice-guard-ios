# VoiceGuard (iOS)

주변 대화의 **감정 격양(성량 급등 · 피치 상승 · 에너지 급변)**을 100% 온디바이스로 감지해, 격양 직전 **프리롤(기본 5초)**부터 자동으로 녹음을 시작·저장하고, 온디바이스 STT로 전사해 **핵심 쟁점까지 요약**하는 iOS 앱입니다.

- **스택** Swift 6 · SwiftUI · AVFoundation · Speech(`SFSpeechRecognizer`) · Swift Package(`VoiceGuardCore`) · XcodeGen
- **원칙** 서버 전송 없음 — 기기가 온디바이스 인식을 지원하지 않으면 서버 인식으로 폴백하지 않고 기능을 끕니다
- **검증** 코어 단위 테스트 45 · DSP 시나리오 11 (Linux Swift 컴파일 환경에서 실행)

## 한눈에

| 항목 | 내용 |
| --- | --- |
| 감지 | 2단계 VAD — 저전력 에너지 게이트 → 스펙트럴·피치 분석, 적응형 베이스라인 + 히스테리시스 |
| 기록 | 프리롤 링 버퍼, 격양 구간 병합 타임라인, 피크 dB·최대 F0 저장 |
| 전사 | `SFSpeechRecognizer` 온디바이스 강제, 45초 초과 녹음은 최대 8구간 분할 인식 |
| 요약 | 전사 세그먼트 ↔ 격양 타임라인 매핑, 핵심 쟁점·키워드·타임라인 마커 리포트 |
| 보안 | 녹음 파일 `completeUnlessOpen` 암호화, Face ID/Touch ID 잠금, 백그라운드 자동 잠금 |
| 절약 | 야간 1시간 시뮬레이션에서 2단계 분석 비율 5.1% (절약 추정 93.3%) |

## 구조

| 경로 | 역할 |
| --- | --- |
| `Packages/VoiceGuardCore/TwoStageVAD` | 1단계 에너지 게이트 + 2단계 스펙트럴/피치 분석, 배터리 절약 통계 |
| `…/AudioFeatures` | RMS dB · ZCR · Spectral Flux · 자기상관 F0 |
| `…/AgitationDetector` | 적응형 베이스라인 · 히스테리시스 상태 머신 |
| `…/AgitationTimeline` | 격양 구간 누적·병합, 세션 피크/엔벨로프 |
| `…/SpeechTranscribing` · `AppleSpeechTranscriber` | 온디바이스 STT 추상화와 `SFSpeechRecognizer` 어댑터 |
| `…/EpisodeSummarizer` | 전사 ↔ 격양 매핑, 핵심 쟁점·키워드·마커 요약 |
| `…/PreRollRingBuffer` · `RecordingSessionModels` | 프리롤 버퍼, 분석 메타데이터·전사 리포트, 하위 호환 디코딩 |
| `App/Services/AudioMonitorService` | VAD 파이프라인, 인터럽션·경로 변경·미디어 서비스 리셋 자동 복구 |
| `App/Services/AppLockService` | Face ID / Touch ID / 기기 암호 잠금 |
| `App/Services/RecordingStore` | 파일 암호화, 목록·재생·공유 |
| `App/Views/*` | 모니터 · 목록 · 상세 · 리포트 · 타임라인 · 설정/프라이버시 · 잠금 게이트 |
| `docs/ARCHITECTURE.md` | 2-Stage VAD · 복구 매트릭스 · 보안 계층 설계 |
| `scripts/verify_dsp.py` | DSP·요약 시나리오 11종 검증 |

## 버전별로 더한 것

| 버전 | 내용 |
| --- | --- |
| v1.1 | 2단계 VAD, 세션 복구(인터럽션·에어팟·미디어 리셋, 디바운스 + 3회 재시도), 녹음 암호화·앱 잠금, 격양 타임라인·리포트 |
| v1.2 | 온디바이스 STT, 전사 ↔ 격양 타임라인 매핑, 핵심 쟁점 요약, 리포트 UI(재전사 없이 다시 열림) |

## 검증 상태

| 대상 | 방법 | 결과 |
| --- | --- | --- |
| `VoiceGuardCore` | Linux Swift 6.0.3 컴파일 + `swift test` | 45/45 통과 |
| DSP · 요약 시나리오 | `python3 scripts/verify_dsp.py` | 11/11 통과 |
| 온디바이스 STT | 실기기 `SFSpeechRecognizer` + 한국어 모델 필요 | **실기기 미검증** |
| 앱 타깃(SwiftUI·AVFoundation) | Linux에서는 `swiftc -parse` 구문 검증만 | **Xcode 빌드 미검증** |

```bash
python3 scripts/verify_dsp.py
swift test --package-path Packages/VoiceGuardCore
```

## 실행

```bash
brew install xcodegen
xcodegen generate
open VoiceGuard.xcodeproj
```

Xcode의 **Signing & Capabilities**에서 Apple Developer 팀을 고르고 실제 iPhone에서 실행합니다(마이크 테스트는 실기기 권장). Face ID 잠금은 기기 암호와 Face ID 등록이 필요합니다.

## 라이선스

© 2026 서승혜. All rights reserved. 코드·문서·설계의 무단 복제·배포·상업적 이용을 허용하지 않습니다.
