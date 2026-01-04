# **Non-Blocking DMA Transfers**

## **Example Sketch**

```cpp
void displayComplete() {
  Serial.println("Frame update complete!");
}

void setup() {
  display.setDisplayCompleteCallback(displayComplete);
  // ...
}

void loop() {
  // Draw stuff...
  display.display(); // Starts async transfer
  // Do other work here – no blocking!
  if (display.isTransferComplete()) {
    // Ready for next frame
  }
}