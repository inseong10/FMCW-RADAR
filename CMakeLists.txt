cmake_minimum_required(VERSION 3.16)
project(FMCW_RADAR LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_C_STANDARD 11)

# PL-equivalent Q15 integer FFT model, shared by the receiver and tests.
add_library(native_core STATIC src/PS/fft128/native_core.c)
target_compile_options(native_core PRIVATE -Wall -Wextra)
target_link_libraries(native_core PUBLIC m)

find_package(Threads REQUIRED)

# Portable test drivers (host).
foreach(test cfar_driver cfar_integer_equiv adc16_driver adc_window_exhaustive
             timestamp_driver stream_driver window_s3a3b_neon_equiv)
    add_executable(${test} src/PS/receiver/tests/${test}.cpp)
    target_compile_options(${test} PRIVATE -Wall -Wextra)
    target_link_libraries(${test} PRIVATE native_core Threads::Threads ${CMAKE_DL_LIBS})
endforeach()

# Continuous-frame receiver: Linux only (SO_TIMESTAMPNS, SO_RXQ_OVFL, sched_setaffinity).
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    add_executable(stream-receiver src/PS/receiver/stream_receiver.cpp)
    target_compile_options(stream-receiver PRIVATE -Wall -Wextra)
    target_link_libraries(stream-receiver PRIVATE native_core Threads::Threads ${CMAKE_DL_LIBS})
endif()
