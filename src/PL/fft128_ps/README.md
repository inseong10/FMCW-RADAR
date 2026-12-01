# PL 128-point FFT (Zybo Z7-10)

Q1.15 고정소수점 128-point 복소 FFT와, 128×128 프레임 전체를 PL에서 처리하는 E14 구성의 RTL이다.
PS의 `src/PS/fft128/native_core.c`와 비트 동일하다(단마다 /2, 포화).

## 최종 구성 (E14-clock, 100 MHz)

```text
DDR → AXI DMA(MM2S) → Range FFT 128회 → 64KiB 프레임 RAM(PL 내부 전치) → Doppler FFT 128회 → 최종 배열 복원 → S2MM → DDR
```

| 파일 | 역할 |
|---|---|
| `fft128_streaming.v` | 전용 7단계 DIT 스트리밍 FFT (단마다 프레임 버퍼, ready/valid) |
| `fft128_stream_stage.v` | 한 단: 버터플라이 1개/클록, 입력·연산·출력 겹침 |
| `butterfly_pipeline.v` | 3단 레지스터 버터플라이 |
| `fft128_twiddle.v` | W128^k Q1.15 ROM |
| `fft128_frame_ram.v` | 64KiB 단순 이중 포트 블록 RAM |
| `fft128_dma_frame_ctrl.v` | 프레임 제어: 두 축 FFT, in-place 전치, AXI4-Lite 레지스터 |
| `fft_working_ram.v`, `address_generator.v` | 공용 작업 RAM, 주소 생성 |
| `fft128_axi.v`, `fft128_stream.v`, `fft128_pipeline.v`, `butterfly_engine.v` | 초기 MMIO 경로 RTL. `build.tcl`이 기본 프로젝트에 넣으므로 빌드에 필요 |
| `dma_frame_ctrl_tb.v`, `streaming_core_tb.v`, `reset_dma_frame_tb.v` | 테스트벤치 |
| `provenance.json` | 가져온 원본 RTL 해시와 보드 파일 출처 |

## 빌드

Vivado 2022.1 Tcl 콘솔 또는 배치 모드. 하드웨어를 프로그래밍하지 않는다.

```bash
vivado -mode batch -source src/PL/fft128_ps/build_dma_frame_clock.tcl -tclargs 100
```

`build_dma_frame.tcl`만 실행하면 기본 50 MHz로 빌드한다. 보드 정의는 `board_files/`(Digilent)를 쓴다.
