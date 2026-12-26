# TinyKW_JA for Arduino

Wake word detection and keyword spotting for ESP32-S3.

## Requirements

- An **ESP32-S3** board (e.g. Arduino Nano ESP32)
- The **esp32 by Espressif Systems** core, version 3.x or later (Boards Manager)
- An I2S microphone (e.g. INMP441)

This library includes the Japanese model.

## Installation

In the Arduino IDE, open the Library Manager, search for **TinyKW_JA** and click Install.
To use a different language, select the matching library `TinyKW_<lang>`.

## Usage

```cpp
#include <tinykw.h>

static tkw_context ctx;

void onDetection(uint8_t id, void* userCtx) {
  // called when a keyword is detected
}

void setup() {
  uint8_t id;
  tkw_init(&ctx);
  // keyword encodings (48 bytes each) can be obtained from https://tinykw.com/encoder
  tkw_add_keyword(keywordBytes, 128, &id, &ctx);
  tkw_set_callback(onDetection, NULL, &ctx);
}

void loop() {
  // samples: 480 samples of 16-bit audio at 16 kHz (30 ms)
  tkw_process_frame(samples, TKW_AUDIO_FRAME_SIZE, &ctx);  // calls onDetection() when a keyword is detected
}
```

## Example

**File → Examples → TinyKW_JA → MicrophoneKeyword** detects "ハローワールド" from an I2S microphone and toggles the LED.

Wiring for the example on an Arduino Nano ESP32:

![Wiring](extras/arduino_nano_esp32_tinykw.jpeg)


## License

TinyKW is licensed under the Apache License 2.0.
Please see [LICENSE](LICENSE) for details.
