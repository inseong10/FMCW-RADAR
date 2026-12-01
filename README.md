# FMCW RADAR

Zynq 기반 FMCW 레이더 신호처리 시스템. ADC 모사 int16 I/Q 프레임을 Zybo Z7-10(Zynq-7010, PetaLinux)에서
받아 **Hann 창 → Range/Doppler 2D FFT → 2D CA-CFAR 검출**을 수행한다. FFT는 PS(C++/FFTW)와
PL(128-point Q15 스트리밍 FFT + DMA)에서 각각 구현해 비교했다.

보드 실험은 종료했다. 이 저장소에는 최종 구성의 알고리즘 코드만 남겼다.
실험 스크립트·보드 배포 도구·측정 원본 등 전체 기록은 태그 `archive/full-before-cleanup`
(커밋 `0be66ce`)에 그대로 있다.

## 구조

| 경로 | 내용 |
|---|---|
| [src/PS/receiver](src/PS/receiver/README.md) | 연속 프레임 수신기: int16 Hann 창, M×N 2D FFT(PS FFTW / PL / 정수 모델), CA-CFAR |
| [src/PS/fft128](src/PS/fft128/) | PL FFT와 비트 동일한 Q15 정수 FFT 모델(`native_core`), E14 DMA 커널 드라이버(`dma_frame/`) |
| [src/PL/fft128_ps](src/PL/fft128_ps/README.md) | 128-point Q15 FFT RTL, 전체 프레임 PL 전치 제어기, Vivado 빌드 스크립트 |
| [tools/detection/cfar_reference.py](tools/detection/cfar_reference.py) | CA-CFAR NumPy 기준 모델 |
| [benchmarks/fixtures](benchmarks/fixtures/) | 128×128 RadarSimPy 잡음 포함 입력 3개 (CFAR 테스트용) |
| [docs](docs/) | 실험 일지, PS–PL 인터페이스 |

## 처리 구성

- **입력:** 프레임 M chirp × N sample, int16 I/Q (고정 스케일 S=1,600,000 codes/unit)
- **창:** 정수 Hann(Q30 가중치), 수신기 내부에서 적용
- **FFT:** M ∈ {128, 256, 512} × N ∈ {128, 256}. 128×128 블록은 PL E14(전용 7단계 스트리밍 FFT, PL 내부 전치,
  프레임당 DMA 1회)로, 더 큰 크기는 128 블록 + 분할(DIT) 결합 단계로 처리
- **CFAR:** 2D CA-CFAR, guard (2,2), train (8,8), Pfa 1e-6, square-law, Doppler 원형 경계, 3×3 지역 최대

## 최종 결과 (S3a-final, 2026-11-27, 보드 실측)

최종 소스 하나로 10,000 프레임 연속 수신·처리. 판정: 조립완료→출력 P99 < 프레임 주기, queue_full 0, 독립 검산 통과.
주기는 chirp 수 × 100 µs.

| 크기 M×N (주기) | PS+PL P99 | 처리 중앙값 (prepare / FFT / CFAR) | PS-only |
|---|---:|---|---|
| 128×128 (12.8 ms) | **5.488 ms** | 5.175 ms (1.05 / 1.48 / 2.39) | 11.377 ms 충족 |
| 256×128 (25.6 ms) | **10.468 ms** | 10.127 ms (1.34 / 3.82 / 4.73) | 불합격 |
| 128×256 (12.8 ms) | **10.981 ms** | 10.603 ms (1.55 / 3.71 / 5.10) | 불합격 |
| 256×256 (25.6 ms) | **23.149 ms** | 22.664 ms (3.13 / 9.03 / 10.26) | 불합격 |

모든 런에서 4/4 검출, 오검출 0. 입력 시나리오는 하나이며 종단 간 지연은 측정하지 않았다.

### 128×128 FFT 단독 경로 (각 300회 중앙값, CPU0)

| 구성 | PS FFTW double | PS float+NEON | PL 경로 |
|---|---:|---:|---:|
| 순차 20 MHz + MMIO | 5.550 ms | — | 81.460 ms |
| E14-frame 50 MHz + PL 전치 | 5.707 ms | 3.489 ms | 1.658 ms |
| **E14-clock 100 MHz (최종)** | 5.632 ms | 3.563 ms | **1.125 ms** |

단계별 경위는 [실험 일지](docs/experiment_log.md)에 있다.

## 빌드와 테스트

호스트(macOS/Linux)에서 기준 모델과 이식 가능한 테스트를 실행한다.

```bash
python -m pip install -r requirements.txt
python -m unittest src/PS/receiver/tests/test_cfar.py src/PS/receiver/tests/test_reference_smoke.py
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

CMake는 CFAR·ADC/창·타임스탬프 테스트 드라이버를 만들고, Linux에서는 `stream-receiver`도 빌드한다.
수신기는 Linux 소켓 기능(SO_TIMESTAMPNS 등)을 써서 macOS에서는 빌드되지 않는다.
PL 비트스트림은 Vivado 2022.1에서 `src/PL/fft128_ps/build_dma_frame_clock.tcl 100`으로 만든다.
