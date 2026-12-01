# 연속 프레임 수신기 (stream-receiver)

UDP로 들어오는 chirp 패킷을 프레임으로 조립하고 **int16 Hann 창 → 2D FFT → CA-CFAR**를 연속 처리한다.
최종 S3a-final 구성의 수신기다. Linux 전용(C++17, pthread, FFTW3 런타임 동적 로드).

## 파일

| 파일 | 내용 |
|---|---|
| `stream_receiver.cpp` | 소켓 수신, 프레임 조립, 큐, 처리 스레드, 계측 CSV 출력 |
| `stream_pipeline.hpp` | 창 적용(prepare), Range/Doppler FFT(백엔드 `ps`=FFTW, `pl`=E14 DMA, `model`=정수 모델), M×N 분할 결합, 전력 맵 |
| `cfar_ca.hpp` | 2D CA-CFAR (부동소수 / 정수 전력 경로, 결과 비트 동일) |
| `stream_adc16.hpp` | int16 ADC 입력과 Q30 Hann 가중치 반올림 규약 |
| `stream_protocol.hpp` | UDP 패킷 형식(v2 헤더, float32 / adc16 payload) |
| `stream_timestamp.hpp` | 커널 수신 타임스탬프 해석 |
| `reference/receiver_numpy.py` | NumPy 기준 처리(창·FFT·피크) |
| `tests/` | 이식 가능한 테스트 드라이버와 Python 테스트 |

FFT 정수 모델과 PL 드라이버 인터페이스는 `../fft128/native_core.*`, `../fft128/dma_frame/`에 있다.

## 빌드 (Linux)

저장소 루트에서:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

ARM 보드용은 `arm-linux-gnueabihf-gcc/g++`로 같은 소스를 빌드한다
(`native_core.c`는 `-std=c11`, 수신기는 `-std=c++17 -pthread ... -ldl -lm`).

## 실행

```text
stream-receiver --backend ps|pl|model --run-id ID --frames N --out NEW_DIR
  [--input-format float32|adc16 --pulses 128|256|512 --samples 128|256
   --bind IP --port N --window hann|none --queue 4 --partial 4 --warmup 10
   --idle-ms 2000 --start-ms 300000 --fftw-lib PATH --cpu0
   --diagnose-first-packet --diagnostic-spectrum --measure-plan --require-neon]
```

`--backend pl`은 보드에 E14 비트스트림과 `fft128_dma_frame` 커널 모듈이 올라가 있어야 한다.

## 테스트

```bash
python -m unittest src/PS/receiver/tests/test_cfar.py src/PS/receiver/tests/test_reference_smoke.py
./build/cfar_integer_equiv        # CFAR 정수 경로 = 부동소수 경로
./build/adc_window_exhaustive     # 무분기 창 = 기준 반올림 (전 int16 × 사용 가중치)
./build/adc16_driver
./build/timestamp_driver
```

`window_s3a3b_neon_equiv`는 ARM에서만 검사하고, 그 밖에서는 SKIPPED를 출력한다.
`stream_driver`는 기록된 wire 파일을 파이프라인에 넣는 도구다
(`stream_driver wire backend window fftw output-prefix`).
