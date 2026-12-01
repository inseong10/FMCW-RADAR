# FMCW RADAR — Zynq PS/PL 레이더 신호처리

FMCW 레이더의 원시 신호(I/Q)를 받아 **표적의 거리와 속도를 실시간으로 찾아내는** 신호처리 시스템을
Zynq SoC 보드(Zybo Z7-10)에 구현한 프로젝트. 같은 처리를 ARM CPU(PS)만으로 하는 경로와
FPGA(PL) 가속기를 쓰는 경로를 구현하고, 어느 쪽이 얼마나 빠른지 비교함.

## 1. 프로젝트 개요

FMCW 레이더는 주파수가 시간에 따라 선형으로 올라가는 신호(chirp)를 반복해서 송신하고, 표적에서 돌아온 신호와
섞어 얻은 **비트 신호**를 샘플링함. 비트 신호의 주파수는 표적의 거리에, chirp마다 바뀌는 위상은
표적의 속도에 비례함. 그래서 한 프레임(chirp M개 × chirp당 샘플 N개)을 두 번 FFT하면
**거리–속도 지도(Range-Doppler map)**가 나오고, 여기서 잡음을 걸러 표적을 검출

매 프레임을 다음 순서로 처리한다.

```text
int16 I/Q 프레임 (M chirp × N sample)
  → Hann 창          : 스펙트럼 누설 억제
  → Range FFT        : 각 chirp의 N 샘플 → 거리 bin
  → Doppler FFT      : 각 거리 bin의 M chirp → 속도 bin
  → 전력 |X|²        : Range-Doppler 지도
  → 2D CA-CFAR       : 주변 잡음 평균 대비 임계값으로 표적 검출
  → 검출 목록 (거리 m, 속도 m/s)
```

**실시간 조건:** 레이더는 프레임 주기(chirp 수 × 100 µs, 128 chirp면 12.8 ms)마다 새 프레임을 만듦.
따라서 한 프레임의 처리가 다음 프레임이 다 모이기 전에 끝나야 함. 

## 2. 시스템 구성

![시스템 구성도: 개발 PC에서 UDP로 보낸 I/Q 프레임을 Zybo 보드 PS가 처리하고, FFT는 AXI DMA로 PL 가속기에서 계산](docs/images/system_architecture.svg)

- 실제 안테나 대신 **RadarSimPy 시뮬레이터**로 만든 신호를 ADC처럼 int16으로 양자화해 UDP로 송신
- 보드의 **PS(CPU)**가 패킷을 받아 프레임을 조립하고 창·CFAR를 처리
- FFT는 두 방식 중 하나로 처리
  - **PS-only:** CPU에서 FFTW 라이브러리로 계산
  - **PS+PL:** FPGA에 구현한 FFT 회로로 DMA 전송해 계산

### 레이더 파라미터 (시뮬레이션)

| 항목 | 값 |
|---|---|
| 주파수 | 24.0 → 24.1 GHz (대역폭 100 MHz) |
| chirp 길이 / 반복 간격(PRP) | 80 µs / 100 µs |
| 거리 분해능 | 1.5 m |
| 속도 분해능 (128 chirp) | 약 0.49 m/s |
| 프레임 크기 | M ∈ {128, 256, 512} chirp × N ∈ {128, 256} sample |
| 시험 시나리오 | 표적 4개: 15 m/+5 m/s, 30 m/−10 m/s, 55 m/+2 m/s, 80 m/−20 m/s, 잡음 포함 |

## 3. 핵심 설계

**PL FFT 가속기 (E14).** 128-point FFT 7단계를 단마다 전용 버터플라이로 펼친 스트리밍 회로.
128×128 프레임 전체를 한 번의 DMA로 PL에 넣음. Range FFT 결과는 PL 내부 64 KiB RAM에 보관하고,
그 자리에서 전치해 바로 Doppler FFT를 수행하여 CPU의 중간 전치와 DDR 왕복을 없앰.
수치는 Q1.15 고정소수점이며 단마다 1/2 스케일링과 포화를 적용
CPU 쪽 정수 모델(`native_core.c`)과 **비트 단위로 같은 결과**를 냄.

**큰 프레임 처리.** PL 회로는 128×128 고정. 256·512 크기는 프레임을 128 블록으로 나눠 PL에서 처리
남은 FFT 단계(블록 결합)는 CPU에서 정수 버터플라이와 NEON SIMD로 계산(DIT 분할).

**CA-CFAR.** guard (2,2), train (8,8), 오경보율 1e-6, square-law 사용.
Doppler 축은 원형 경계, Range 축은 가용 셀 평균으로 처리하고, 3×3 지역 최대만 검출
속도를 높이려고 정수 전력 경로를 따로 구현했으며, 부동소수 경로와 결과가 비트 단위로 같음.

## 4. 결과 (보드 실측)

### 연속 실시간 처리

| 프레임 M×N (주기) | PS+PL 지연 P99 | PS-only |
|---|---:|---|
| 128×128 (12.8 ms) | **5.49 ms** | 11.38 ms, 충족 |
| 256×128 (25.6 ms) | **10.47 ms** | 주기 초과로 불합격 |
| 128×256 (12.8 ms) | **10.98 ms** | 주기 초과로 불합격 |
| 256×256 (25.6 ms) | **23.15 ms** | 주기 초과로 불합격 |

- PS+PL은 네 크기 모두 실시간 조건 충족. PS-only는 128×128에서만 충족
- 모든 런에서 표적 4개를 모두 검출, 오검출 0
- PL 결과가 소프트웨어 정수 모델과 모든 bin에서 일치

### FFT만 비교 (128×128, 각 300회 중앙값)

| 구성 | PS FFTW (double) | PS float + NEON | PL |
|---|---:|---:|---:|
| 첫 PL 구현 (순차 회로, 20 MHz, 레지스터 접근) | 5.55 ms | — | 81.46 ms |
| **최종 E14 (스트리밍 FFT + PL 전치, 100 MHz)** | 5.63 ms | 3.56 ms | **1.13 ms** |

처음에는 PL이 CPU보다 약 15배 느렸음. 회로 파이프라인화, DMA, 전용 스트리밍 단, PL 내부 전치를 거쳐
최종적으로 NEON보다 약 3.2배 빨라짐. 단계별 실험 경위는 [실험 일지](docs/experiment_log.md)에 기록함.

## 5. 저장소 구성

| 경로 | 내용 |
|---|---|
| [src/PS/receiver](src/PS/receiver/README.md) | 보드에서 도는 연속 수신기: 창, FFT(PS/PL/모델), CA-CFAR |
| [src/PS/fft128](src/PS/fft128/) | PL과 비트 동일한 정수 FFT 모델, PL DMA 커널 드라이버 |
| [src/PL/fft128_ps](src/PL/fft128_ps/README.md) | FFT 가속기 Verilog RTL, Vivado 빌드 스크립트 |
| [tools/detection/cfar_reference.py](tools/detection/cfar_reference.py) | CA-CFAR NumPy 기준 모델 |
| [benchmarks/fixtures](benchmarks/fixtures/) | 시뮬레이션 입력 프레임 3개 (테스트용) |
| [docs](docs/) | 실험 일지, PS–PL 인터페이스 명세 |

## 6. 빌드와 테스트

보드 없이 PC(macOS/Linux)에서 기준 모델과 테스트 실행 가능.

```bash
python -m pip install -r requirements.txt
python -m unittest src/PS/receiver/tests/test_cfar.py src/PS/receiver/tests/test_reference_smoke.py
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/cfar_integer_equiv
```

- CMake로 CFAR·창·ADC 테스트 드라이버를 빌드. Linux에서는 수신기 `stream-receiver`도 빌드
- 수신기는 Linux 전용 소켓 기능을 써서 macOS에서는 빌드되지 않음
- PL 비트스트림은 Vivado 2022.1에서 생성

```bash
vivado -mode batch -source src/PL/fft128_ps/build_dma_frame_clock.tcl -tclargs 100
```

## 7. 범위와 한계

- 입력은 시뮬레이션 신호이며 실제 RF 프런트엔드로는 시험하지 않음. 표적 시나리오도 하나뿐임
- 지연은 보드에서 프레임 조립 완료부터 결과 출력까지를 측정함. 신호 획득부터 출력까지의 종단 간 지연은 측정하지 않음
- 보드 실험은 종료함. 이 저장소에는 최종 코드만 남겼고, 실험 스크립트·보드 배포 도구·측정 원본·
  보고서는 태그 [`archive/full-before-cleanup`](../../tree/archive/full-before-cleanup)에 보존함
