/*
  TechnoMCU OLED Drawing Display
  Web-based drawing interface for OLED display
  Features: Manual I2C, No external libraries, 5-button control
  By Raktim Hazra
*/

#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <DNSServer.h>

// OLED Display Pins (Manual I2C)
#define SDA_PIN D2  // GPIO4
#define SCL_PIN D1  // GPIO5
#define OLED_ADDR 0x3C

// Button Pins (5-Button Navigation)
#define BTN_UP_PIN    D5  // GPIO14
#define BTN_DOWN_PIN  D6  // GPIO12
#define BTN_LEFT_PIN  D7  // GPIO13
#define BTN_RIGHT_PIN D8  // GPIO15
#define BTN_SELECT_PIN D3 // GPIO0

// LED Indicator
#define LED_PIN D4  // GPIO2 (Built-in LED)

// WiFi AP Configuration
const char* apSsid = "TechnoMCU-Draw";
const char* apPass = "12345678";
IPAddress apIP(192, 168, 4, 1);
IPAddress subnet(255, 255, 255, 0);

// Web Server
ESP8266WebServer server(80);
DNSServer dnsServer;

// Display Buffer
uint8_t displayBuffer[1024];  // 128x64 OLED (1024 bytes)

// Drawing Variables
bool drawingMode = true;
bool isDrawing = false;  // Track if actively drawing
int cursorX = 64;
int cursorY = 32;
int brushSize = 1;
bool invertDisplay = false;
bool clearRequest = false;

// Color Mode
bool drawColor = true;  // true = white, false = black (erase)

// Drawing History
uint8_t previousBuffer[1024];
bool hasPrevious = false;

// Button States
bool btnUpPressed = false;
bool btnDownPressed = false;
bool btnLeftPressed = false;
bool btnRightPressed = false;
bool btnSelectPressed = false;

// Animation Variables
unsigned long lastBlink = 0;
bool cursorVisible = true;
unsigned long lastMove = 0;

// Text Mode Variables
bool textMode = false;
String textInput = "";
int textCursorX = 0;
int textCursorY = 0;
bool textCursorVisible = true;
unsigned long lastTextBlink = 0;

// =============== MANUAL I2C FUNCTIONS ===============
void i2c_beginPins() {
  pinMode(SDA_PIN, OUTPUT);
  pinMode(SCL_PIN, OUTPUT);
  digitalWrite(SDA_PIN, HIGH);
  digitalWrite(SCL_PIN, HIGH);
}

void i2c_start() {
  digitalWrite(SDA_PIN, HIGH);
  digitalWrite(SCL_PIN, HIGH);
  digitalWrite(SDA_PIN, LOW);
  digitalWrite(SCL_PIN, LOW);
}

void i2c_stop() {
  digitalWrite(SDA_PIN, LOW);
  digitalWrite(SCL_PIN, HIGH);
  digitalWrite(SDA_PIN, HIGH);
}

void i2c_writeByte(uint8_t data) {
  for(uint8_t i = 0; i < 8; i++) {
    digitalWrite(SDA_PIN, (data & 0x80) ? HIGH : LOW);
    digitalWrite(SCL_PIN, HIGH);
    delayMicroseconds(2);
    digitalWrite(SCL_PIN, LOW);
    data <<= 1;
  }
  pinMode(SDA_PIN, INPUT);
  digitalWrite(SCL_PIN, HIGH);
  delayMicroseconds(2);
  digitalWrite(SCL_PIN, LOW);
  pinMode(SDA_PIN, OUTPUT);
}

// =============== OLED DISPLAY FUNCTIONS ===============
void oled_cmd(uint8_t command) {
  i2c_start();
  i2c_writeByte((OLED_ADDR << 1) | 0);
  i2c_writeByte(0x00);
  i2c_writeByte(command);
  i2c_stop();
}

void oled_data(uint8_t data) {
  i2c_start();
  i2c_writeByte((OLED_ADDR << 1) | 0);
  i2c_writeByte(0x40);
  i2c_writeByte(data);
  i2c_stop();
}

void oled_init() {
  i2c_beginPins();
  delay(100);
  
  // Initialize SSD1306
  oled_cmd(0xAE); // Display OFF
  oled_cmd(0xD5); oled_cmd(0x80); // Set display clock
  oled_cmd(0xA8); oled_cmd(0x3F); // Multiplex ratio
  oled_cmd(0xD3); oled_cmd(0x00); // Display offset
  oled_cmd(0x40); // Start line
  oled_cmd(0x8D); oled_cmd(0x14); // Charge pump
  oled_cmd(0x20); oled_cmd(0x00); // Memory mode
  oled_cmd(0xA1); // Segment remap
  oled_cmd(0xC8); // COM scan direction
  oled_cmd(0xDA); oled_cmd(0x12); // COM pins
  oled_cmd(0x81); oled_cmd(0xCF); // Contrast
  oled_cmd(0xD9); oled_cmd(0xF1); // Precharge
  oled_cmd(0xDB); oled_cmd(0x40); // VCOM detect
  oled_cmd(0xA4); // Display on resume
  oled_cmd(0xA6); // Normal display
  oled_cmd(0xAF); // Display ON
  
  // Clear display buffer
  memset(displayBuffer, 0, sizeof(displayBuffer));
}

void oled_updateDisplay() {
  for(uint8_t page = 0; page < 8; page++) {
    oled_cmd(0xB0 | page); // Set page address
    oled_cmd(0x00);        // Set lower column address
    oled_cmd(0x10);        // Set higher column address
    
    i2c_start();
    i2c_writeByte((OLED_ADDR << 1) | 0);
    i2c_writeByte(0x40); // Data mode
    
    for(int col = 0; col < 128; col++) {
      oled_data(displayBuffer[page * 128 + col]);
    }
    i2c_stop();
  }
}

void oled_clearDisplay() {
  memset(displayBuffer, 0, sizeof(displayBuffer));
}

void oled_invertDisplay() {
  for(int i = 0; i < 1024; i++) {
    displayBuffer[i] = ~displayBuffer[i];
  }
}

void oled_drawPixel(int x, int y, bool color) {
  if(x >= 0 && x < 128 && y >= 0 && y < 64) {
    int page = y / 8;
    int bit = y % 8;
    if(color) {
      displayBuffer[page * 128 + x] |= (1 << bit);
    } else {
      displayBuffer[page * 128 + x] &= ~(1 << bit);
    }
  }
}

bool oled_getPixel(int x, int y) {
  if(x >= 0 && x < 128 && y >= 0 && y < 64) {
    int page = y / 8;
    int bit = y % 8;
    return (displayBuffer[page * 128 + x] >> bit) & 1;
  }
  return false;
}

void oled_drawLine(int x1, int y1, int x2, int y2, bool color) {
  int dx = abs(x2 - x1);
  int dy = abs(y2 - y1);
  int sx = (x1 < x2) ? 1 : -1;
  int sy = (y1 < y2) ? 1 : -1;
  int err = dx - dy;

  while(true) {
    oled_drawPixel(x1, y1, color);
    if(x1 == x2 && y1 == y2) break;
    int e2 = 2 * err;
    if(e2 > -dy) {
      err -= dy;
      x1 += sx;
    }
    if(e2 < dx) {
      err += dx;
      y1 += sy;
    }
  }
}

void oled_drawRectangle(int x1, int y1, int x2, int y2, bool color) {
  oled_drawLine(x1, y1, x2, y1, color);
  oled_drawLine(x2, y1, x2, y2, color);
  oled_drawLine(x2, y2, x1, y2, color);
  oled_drawLine(x1, y2, x1, y1, color);
}

void oled_fillRectangle(int x1, int y1, int x2, int y2, bool color) {
  for(int y = min(y1, y2); y <= max(y1, y2); y++) {
    for(int x = min(x1, x2); x <= max(x1, x2); x++) {
      oled_drawPixel(x, y, color);
    }
  }
}

void oled_drawCircle(int x0, int y0, int radius, bool color) {
  int x = radius;
  int y = 0;
  int err = 0;

  while (x >= y) {
    oled_drawPixel(x0 + x, y0 + y, color);
    oled_drawPixel(x0 + y, y0 + x, color);
    oled_drawPixel(x0 - y, y0 + x, color);
    oled_drawPixel(x0 - x, y0 + y, color);
    oled_drawPixel(x0 - x, y0 - y, color);
    oled_drawPixel(x0 - y, y0 - x, color);
    oled_drawPixel(x0 + y, y0 - x, color);
    oled_drawPixel(x0 + x, y0 - y, color);

    if (err <= 0) {
      y += 1;
      err += 2*y + 1;
    }
    if (err > 0) {
      x -= 1;
      err -= 2*x + 1;
    }
  }
}

// Improved font drawing with variable position
void oled_drawText(int x, int y, const char* text, bool color = true) {
  // Simple 5x7 font implementation
  const uint8_t font5x7[] = {
    0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x5F,0x00,0x00,0x00,0x07,0x00,0x07,0x00,
    0x14,0x7F,0x14,0x7F,0x14,0x24,0x2A,0x7F,0x2A,0x12,0x23,0x13,0x08,0x64,0x62,
    0x36,0x49,0x55,0x22,0x50,0x00,0x05,0x03,0x00,0x00,0x00,0x1C,0x22,0x41,0x00,
    0x00,0x41,0x22,0x1C,0x00,0x14,0x08,0x3E,0x08,0x14,0x08,0x08,0x3E,0x08,0x08,
    0x00,0x50,0x30,0x00,0x00,0x08,0x08,0x08,0x08,0x08,0x00,0x60,0x60,0x00,0x00,
    0x20,0x10,0x08,0x04,0x02,0x3E,0x51,0x49,0x45,0x3E,0x00,0x42,0x7F,0x40,0x00,
    0x42,0x61,0x51,0x49,0x46,0x21,0x41,0x45,0x4B,0x31,0x18,0x14,0x12,0x7F,0x10,
    0x27,0x45,0x45,0x45,0x39,0x3C,0x4A,0x49,0x49,0x30,0x01,0x71,0x09,0x05,0x03,
    0x36,0x49,0x49,0x49,0x36,0x06,0x49,0x49,0x29,0x1E,0x00,0x36,0x36,0x00,0x00,
    0x00,0x56,0x36,0x00,0x00,0x08,0x14,0x22,0x41,0x00,0x14,0x14,0x14,0x14,0x14,
    0x00,0x41,0x22,0x14,0x08,0x02,0x01,0x51,0x09,0x06,0x32,0x49,0x79,0x41,0x3E,
    0x7E,0x11,0x11,0x11,0x7E,0x7F,0x49,0x49,0x49,0x36,0x3E,0x41,0x41,0x41,0x22,
    0x7F,0x41,0x41,0x22,0x1C,0x7F,0x49,0x49,0x49,0x41,0x7F,0x09,0x09,0x09,0x01,
    0x3E,0x41,0x49,0x49,0x7A,0x7F,0x08,0x08,0x08,0x7F,0x00,0x41,0x7F,0x41,0x00,
    0x20,0x40,0x41,0x3F,0x01,0x7F,0x08,0x14,0x22,0x41,0x7F,0x40,0x40,0x40,0x40,
    0x7F,0x02,0x0C,0x02,0x7F,0x7F,0x04,0x08,0x10,0x7F,0x3E,0x41,0x41,0x41,0x3E,
    0x7F,0x09,0x09,0x09,0x06,0x3E,0x41,0x51,0x21,0x5E,0x7F,0x09,0x19,0x29,0x46,
    0x46,0x49,0x49,0x49,0x31,0x01,0x01,0x7F,0x01,0x01,0x3F,0x40,0x40,0x40,0x3F,
    0x1F,0x20,0x40,0x20,0x1F,0x3F,0x40,0x30,0x40,0x3F,0x63,0x14,0x08,0x14,0x63,
    0x07,0x08,0x70,0x08,0x07,0x61,0x51,0x49,0x45,0x43,0x00,0x7F,0x41,0x41,0x00,
    0x02,0x04,0x08,0x10,0x20,0x00,0x41,0x41,0x7F,0x00,0x04,0x02,0x01,0x02,0x04,
    0x40,0x40,0x40,0x40,0x40,0x00,0x01,0x02,0x04,0x00,0x20,0x54,0x54,0x54,0x78,
    0x7F,0x48,0x44,0x44,0x38,0x38,0x44,0x44,0x44,0x20,0x38,0x44,0x44,0x48,0x7F,
    0x38,0x54,0x54,0x54,0x18,0x08,0x7E,0x09,0x01,0x02,0x0C,0x52,0x52,0x52,0x3E,
    0x7F,0x08,0x04,0x04,0x78,0x00,0x44,0x7D,0x40,0x00,0x20,0x40,0x44,0x3D,0x00,
    0x7F,0x10,0x28,0x44,0x00,0x00,0x41,0x7F,0x40,0x00,0x7C,0x04,0x18,0x04,0x78,
    0x7C,0x08,0x04,0x04,0x78,0x38,0x44,0x44,0x44,0x38,0x7C,0x14,0x14,0x14,0x08,
    0x08,0x14,0x14,0x18,0x7C,0x7C,0x08,0x04,0x04,0x08,0x48,0x54,0x54,0x54,0x20,
    0x04,0x3F,0x44,0x40,0x20,0x3C,0x40,0x40,0x20,0x7C,0x1C,0x20,0x40,0x20,0x1C,
    0x3C,0x40,0x30,0x40,0x3C,0x44,0x28,0x10,0x28,0x44,0x0C,0x50,0x50,0x50,0x3C,
    0x44,0x64,0x54,0x4C,0x44,0x00,0x08,0x36,0x41,0x00,0x00,0x00,0x7F,0x00,0x00,
    0x00,0x41,0x36,0x08,0x00,0x10,0x08,0x08,0x10,0x08,0x78,0x46,0x41,0x46,0x78
  };
  
  int currentX = x;
  while(*text) {
    char c = *text;
    if(c >= 32 && c <= 127) {
      int index = (c - 32) * 5;
      for(int i = 0; i < 5; i++) {
        uint8_t column = font5x7[index + i];
        for(int j = 0; j < 7; j++) {
          if(column & (1 << j)) {
            oled_drawPixel(currentX + i, y + j, color);
          }
        }
      }
    }
    currentX += 6;
    text++;
  }
}

void oled_showStartupScreen() {
  oled_clearDisplay();
  oled_drawText(15, 10, "TechnoMCU");
  oled_drawText(25, 25, "Drawing");
  oled_drawText(10, 40, "By Raktim Hazra");
  oled_updateDisplay();
  delay(2000);
}

// =============== DRAWING FUNCTIONS ===============
void drawAtCursor() {
  if(brushSize == 1) {
    oled_drawPixel(cursorX, cursorY, drawColor);
  } else {
    // Draw filled circle for brush
    for(int y = cursorY - brushSize; y <= cursorY + brushSize; y++) {
      for(int x = cursorX - brushSize; x <= cursorX + brushSize; x++) {
        if((x - cursorX)*(x - cursorX) + (y - cursorY)*(y - cursorY) <= brushSize*brushSize) {
          oled_drawPixel(x, y, drawColor);
        }
      }
    }
  }
}

void drawCursor() {
  if(cursorVisible && !textMode) {
    // Draw crosshair cursor
    oled_drawLine(cursorX - 5, cursorY, cursorX + 5, cursorY, !drawColor);
    oled_drawLine(cursorX, cursorY - 5, cursorX, cursorY + 5, !drawColor);
    
    // Draw brush size indicator
    if(brushSize > 1) {
      oled_drawCircle(cursorX, cursorY, brushSize, !drawColor);
    }
  }
}

void drawTextCursor() {
  if(textMode && textCursorVisible) {
    // Draw text cursor (vertical line)
    int x = textCursorX * 6;
    int y = textCursorY * 8;
    oled_drawLine(x, y, x, y + 6, true);
  }
}

void saveToHistory() {
  memcpy(previousBuffer, displayBuffer, sizeof(displayBuffer));
  hasPrevious = true;
}

void undoDrawing() {
  if(hasPrevious) {
    memcpy(displayBuffer, previousBuffer, sizeof(displayBuffer));
    hasPrevious = false;
  }
}

// =============== TEXT MODE FUNCTIONS ===============
void enterTextMode() {
  textMode = true;
  textInput = "";
  textCursorX = 0;
  textCursorY = 0;
  textCursorVisible = true;
}

void exitTextMode() {
  textMode = false;
}

void addCharToText(char c) {
  if(textInput.length() < 50) { // Limit text length
    textInput += c;
    // Draw the character
    char temp[2] = {c, '\0'};
    oled_drawText(textCursorX * 6, textCursorY * 8, temp);
    textCursorX++;
    
    // Wrap text if needed
    if(textCursorX > 20) { // 128/6 ≈ 21 characters per line
      textCursorX = 0;
      textCursorY++;
      if(textCursorY > 7) { // 64/8 = 8 lines
        textCursorY = 7;
      }
    }
  }
}

void removeLastChar() {
  if(textInput.length() > 0) {
    textInput.remove(textInput.length() - 1);
    textCursorX--;
    if(textCursorX < 0) {
      textCursorX = 20;
      textCursorY--;
      if(textCursorY < 0) {
        textCursorY = 0;
      }
    }
    // Clear the character position
    oled_fillRectangle(textCursorX * 6, textCursorY * 8, textCursorX * 6 + 5, textCursorY * 8 + 7, false);
  }
}

// =============== BUTTON FUNCTIONS ===============
void initButtons() {
  pinMode(BTN_UP_PIN, INPUT_PULLUP);
  pinMode(BTN_DOWN_PIN, INPUT_PULLUP);
  pinMode(BTN_LEFT_PIN, INPUT_PULLUP);
  pinMode(BTN_RIGHT_PIN, INPUT_PULLUP);
  pinMode(BTN_SELECT_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW); // LED ON initially
}

void handleButtons() {
  static unsigned long lastButtonTime = 0;
  unsigned long now = millis();
  
  if(now - lastButtonTime < 50) return; // Debounce delay
  
  // Continuous drawing when button is held
  static bool wasDrawing = false;
  static int lastCursorX = cursorX;
  static int lastCursorY = cursorY;
  
  // Button UP - Move cursor up
  if(digitalRead(BTN_UP_PIN) == LOW && !btnUpPressed) {
    btnUpPressed = true;
    cursorY = constrain(cursorY - 1, 0, 63);
    lastMove = now;
    
    // Draw continuously if button was just pressed or we're moving
    if(isDrawing) {
      saveToHistory();
      oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
    }
    lastCursorX = cursorX;
    lastCursorY = cursorY;
  } else if(digitalRead(BTN_UP_PIN) == LOW && btnUpPressed) {
    // Button held - continuous movement
    if(now - lastMove > 100) { // 100ms repeat rate
      int newY = constrain(cursorY - 1, 0, 63);
      if(newY != cursorY) {
        cursorY = newY;
        lastMove = now;
        if(isDrawing) {
          oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
        }
        lastCursorX = cursorX;
        lastCursorY = cursorY;
      }
    }
  } else if(digitalRead(BTN_UP_PIN) == HIGH && btnUpPressed) {
    btnUpPressed = false;
  }
  
  // Button DOWN - Move cursor down
  if(digitalRead(BTN_DOWN_PIN) == LOW && !btnDownPressed) {
    btnDownPressed = true;
    cursorY = constrain(cursorY + 1, 0, 63);
    lastMove = now;
    
    if(isDrawing) {
      saveToHistory();
      oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
    }
    lastCursorX = cursorX;
    lastCursorY = cursorY;
  } else if(digitalRead(BTN_DOWN_PIN) == LOW && btnDownPressed) {
    if(now - lastMove > 100) {
      int newY = constrain(cursorY + 1, 0, 63);
      if(newY != cursorY) {
        cursorY = newY;
        lastMove = now;
        if(isDrawing) {
          oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
        }
        lastCursorX = cursorX;
        lastCursorY = cursorY;
      }
    }
  } else if(digitalRead(BTN_DOWN_PIN) == HIGH && btnDownPressed) {
    btnDownPressed = false;
  }
  
  // Button LEFT - Move cursor left
  if(digitalRead(BTN_LEFT_PIN) == LOW && !btnLeftPressed) {
    btnLeftPressed = true;
    cursorX = constrain(cursorX - 1, 0, 127);
    lastMove = now;
    
    if(isDrawing) {
      saveToHistory();
      oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
    }
    lastCursorX = cursorX;
    lastCursorY = cursorY;
  } else if(digitalRead(BTN_LEFT_PIN) == LOW && btnLeftPressed) {
    if(now - lastMove > 100) {
      int newX = constrain(cursorX - 1, 0, 127);
      if(newX != cursorX) {
        cursorX = newX;
        lastMove = now;
        if(isDrawing) {
          oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
        }
        lastCursorX = cursorX;
        lastCursorY = cursorY;
      }
    }
  } else if(digitalRead(BTN_LEFT_PIN) == HIGH && btnLeftPressed) {
    btnLeftPressed = false;
  }
  
  // Button RIGHT - Move cursor right
  if(digitalRead(BTN_RIGHT_PIN) == LOW && !btnRightPressed) {
    btnRightPressed = true;
    cursorX = constrain(cursorX + 1, 0, 127);
    lastMove = now;
    
    if(isDrawing) {
      saveToHistory();
      oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
    }
    lastCursorX = cursorX;
    lastCursorY = cursorY;
  } else if(digitalRead(BTN_RIGHT_PIN) == LOW && btnRightPressed) {
    if(now - lastMove > 100) {
      int newX = constrain(cursorX + 1, 0, 127);
      if(newX != cursorX) {
        cursorX = newX;
        lastMove = now;
        if(isDrawing) {
          oled_drawLine(lastCursorX, lastCursorY, cursorX, cursorY, drawColor);
        }
        lastCursorX = cursorX;
        lastCursorY = cursorY;
      }
    }
  } else if(digitalRead(BTN_RIGHT_PIN) == HIGH && btnRightPressed) {
    btnRightPressed = false;
  }
  
  // Button SELECT - Draw/Erase/Toggle
  if(digitalRead(BTN_SELECT_PIN) == LOW && !btnSelectPressed) {
    btnSelectPressed = true;
    
    static unsigned long selectPressTime = 0;
    static int pressCount = 0;
    
    if(now - selectPressTime > 500) {
      pressCount = 0;
    }
    
    pressCount++;
    selectPressTime = now;
    
    if(pressCount == 1) {
      // Single press - Toggle drawing mode
      isDrawing = !isDrawing;
      if(isDrawing) {
        saveToHistory();
        drawAtCursor();
      }
    } else if(pressCount == 2) {
      // Double press - Toggle draw/erase mode
      drawColor = !drawColor;
      digitalWrite(LED_PIN, drawColor ? LOW : HIGH);
    } else if(pressCount == 3) {
      // Triple press - Change brush size
      brushSize = (brushSize % 3) + 1;
    } else if(pressCount == 4) {
      // Quad press - Toggle text mode
      if(!textMode) {
        enterTextMode();
      } else {
        exitTextMode();
      }
      pressCount = 0;
    }
  } else if(digitalRead(BTN_SELECT_PIN) == HIGH && btnSelectPressed) {
    btnSelectPressed = false;
  }
  
  lastButtonTime = now;
}

// =============== WEB SERVER FUNCTIONS ===============
void setupWebServer() {
  // Start WiFi AP
  WiFi.mode(WIFI_AP);
  WiFi.softAPConfig(apIP, apIP, subnet);
  WiFi.softAP(apSsid, apPass);
  
  // Start DNS server
  dnsServer.start(53, "*", apIP);
  
  // Setup routes
  server.on("/", HTTP_GET, handleRoot);
  server.on("/draw", HTTP_POST, handleDraw);
  server.on("/clear", HTTP_GET, handleClear);
  server.on("/invert", HTTP_GET, handleInvert);
  server.on("/getbuffer", HTTP_GET, handleGetBuffer);
  server.on("/status", HTTP_GET, handleStatus);
  server.on("/undo", HTTP_GET, handleUndo);
  server.on("/brush", HTTP_POST, handleBrush);
  server.on("/text", HTTP_POST, handleText); // New text route
  server.on("/droid", HTTP_GET, handleDroid); // Arduino Droid compatible interface
  
  server.begin();
}

void handleRoot() {
  String html = "<!DOCTYPE html><html><head>";
  html += "<meta charset='UTF-8'>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1.0'>";
  html += "<title>TechnoMCU Drawing Board</title>";
  html += "<style>";
  html += "body { margin: 0; padding: 20px; background: #1a1a2e; font-family: Arial, sans-serif; color: white; }";
  html += ".container { max-width: 800px; margin: 0 auto; background: #162447; border-radius: 10px; padding: 20px; box-shadow: 0 5px 15px rgba(0,0,0,0.3); }";
  html += "h1 { text-align: center; margin-bottom: 10px; color: #00ff88; font-size: 28px; }";
  html += ".subtitle { text-align: center; margin-bottom: 20px; color: #cccccc; }";
  html += ".drawing-area { display: flex; flex-wrap: wrap; gap: 20px; justify-content: center; }";
  html += ".canvas-container { background: #0f3460; border-radius: 5px; padding: 10px; }";
  html += "#drawingCanvas { display: block; background: white; border-radius: 3px; cursor: crosshair; }";
  html += ".controls { flex: 1; min-width: 250px; }";
  html += ".control-group { background: #0f3460; padding: 15px; border-radius: 5px; margin-bottom: 15px; }";
  html += "h3 { margin-top: 0; color: #00ff88; }";
  html += ".color-btn { width: 35px; height: 35px; border: none; border-radius: 50%; margin: 5px; cursor: pointer; }";
  html += ".color-btn:hover { opacity: 0.8; }";
  html += ".tool-btn { padding: 10px 15px; margin: 5px; border: none; border-radius: 3px; background: #1e6f5c; color: white; cursor: pointer; font-weight: bold; }";
  html += ".tool-btn:hover { background: #289672; }";
  html += ".slider-container { margin: 10px 0; }";
  html += "input[type='range'] { width: 100%; }";
  html += ".status { margin-top: 20px; padding: 10px; background: #0f3460; border-radius: 5px; font-family: monospace; }";
  html += ".mode-indicator { display: inline-block; width: 12px; height: 12px; border-radius: 50%; margin-right: 8px; }";
  html += ".draw-mode { background: white; }";
  html += ".erase-mode { background: black; border: 1px solid white; }";
  html += ".text-input { width: 100%; padding: 10px; margin-bottom: 10px; border-radius: 3px; border: 1px solid #ccc; }";
  html += ".text-btn { width: 100%; padding: 10px; margin: 5px 0; background: #4a4a8a; color: white; border: none; border-radius: 3px; cursor: pointer; }";
  html += ".text-btn:hover { background: #5a5a9a; }";
  html += "</style>";
  html += "</head><body>";
  html += "<div class='container'>";
  html += "<h1>TechnoMCU Drawing Board</h1>";
  html += "<div class='subtitle'>Draw below and watch it appear on the OLED display | Created by Raktim Hazra</div>";
  
  html += "<div class='drawing-area'>";
  html += "<div class='canvas-container'>";
  html += "<canvas id='drawingCanvas' width='128' height='64' style='width: 384px; height: 192px;'></canvas>";
  html += "</div>";
  
  html += "<div class='controls'>";
  
  html += "<div class='control-group'>";
  html += "<h3>Drawing Tools</h3>";
  html += "<button class='tool-btn' onclick='setTool(\"draw\")'>Draw</button>";
  html += "<button class='tool-btn' onclick='setTool(\"erase\")'>Erase</button>";
  html += "<button class='tool-btn' onclick='clearCanvas()'>Clear</button>";
  html += "<button class='tool-btn' onclick='undo()'>Undo</button>";
  html += "</div>";
  
  html += "<div class='control-group'>";
  html += "<h3>Colors</h3>";
  html += "<button class='color-btn' style='background: #000000;' onclick='setColor(\"black\")'></button>";
  html += "<button class='color-btn' style='background: #ffffff; border: 1px solid #ccc;' onclick='setColor(\"white\")'></button>";
  html += "<button class='color-btn' style='background: #ff0000;' onclick='setColor(\"red\")'></button>";
  html += "<button class='color-btn' style='background: #00ff00;' onclick='setColor(\"green\")'></button>";
  html += "<button class='color-btn' style='background: #0000ff;' onclick='setColor(\"blue\")'></button>";
  html += "</div>";
  
  html += "<div class='control-group'>";
  html += "<h3>Brush Size</h3>";
  html += "<div class='slider-container'>";
  html += "<input type='range' min='1' max='5' value='1' class='slider' id='brushSize'>";
  html += "<div>Size: <span id='brushSizeValue'>1</span>px</div>";
  html += "</div>";
  html += "</div>";
  
  html += "<div class='control-group'>";
  html += "<h3>Text Writing Mode</h3>";
  html += "<input type='text' class='text-input' id='textInput' placeholder='Enter text here'>";
  html += "<button class='text-btn' onclick='writeTextToDisplay()'>Write Text to Display</button>";
  html += "<button class='text-btn' onclick='clearText()'>Clear Text Area</button>";
  html += "<div style='margin-top: 10px;'>";
  html += "<label>X Position: <input type='number' id='textX' min='0' max='127' value='0' style='width: 60px;'></label> ";
  html += "<label>Y Position: <input type='number' id='textY' min='0' max='63' value='0' style='width: 60px;'></label>";
  html += "</div>";
  html += "</div>";
  
  html += "<div class='control-group'>";
  html += "<h3>Display Controls</h3>";
  html += "<button class='tool-btn' onclick='sendToDisplay()'>Send to Display</button>";
  html += "<button class='tool-btn' onclick='invertDisplay()'>Invert Display</button>";
  html += "<button class='tool-btn' onclick='updateFromDisplay()'>Load from Display</button>";
  html += "</div>";
  
  html += "<div class='status'>";
  html += "<div><span class='mode-indicator draw-mode'></span> Mode: <span id='modeText'>Drawing</span></div>";
  html += "<div>Brush: <span id='brushText'>1px</span></div>";
  html += "<div>Color: <span id='colorText'>Black</span></div>";
  html += "<div>Status: <span id='statusText'>Ready</span></div>";
  html += "<div>IP: 192.168.4.1</div>";
  html += "<div><a href='/droid' style='color: #00ff88;'>Arduino Droid Interface</a></div>";
  html += "</div>";
  
  html += "</div></div></div>";
  
  html += "<script>";
  html += "let canvas = document.getElementById('drawingCanvas');";
  html += "let ctx = canvas.getContext('2d');";
  html += "let drawing = false;";
  html += "let currentTool = 'draw';";
  html += "let currentColor = '#000000';";
  html += "let brushSize = 1;";
  html += "let lastX = 0;";
  html += "let lastY = 0;";
  html += "let undoStack = [];";
  
  html += "ctx.fillStyle = 'white';";
  html += "ctx.fillRect(0, 0, 128, 64);";
  html += "ctx.fillStyle = currentColor;";
  
  html += "function saveState() {";
  html += "  undoStack.push(ctx.getImageData(0, 0, 128, 64));";
  html += "  if(undoStack.length > 5) undoStack.shift();";
  html += "}";
  
  html += "canvas.addEventListener('mousedown', (e) => {";
  html += "  drawing = true;";
  html += "  saveState();";
  html += "  const pos = getMousePos(e);";
  html += "  lastX = pos.x;";
  html += "  lastY = pos.y;";
  html += "  drawAt(pos.x, pos.y);";
  html += "});";
  
  html += "canvas.addEventListener('mousemove', (e) => {";
  html += "  if(!drawing) return;";
  html += "  const pos = getMousePos(e);";
  html += "  drawLine(lastX, lastY, pos.x, pos.y);";
  html += "  lastX = pos.x;";
  html += "  lastY = pos.y;";
  html += "});";
  
  html += "canvas.addEventListener('mouseup', () => drawing = false);";
  html += "canvas.addEventListener('mouseout', () => drawing = false);";
  
  html += "function getMousePos(e) {";
  html += "  const rect = canvas.getBoundingClientRect();";
  html += "  const scaleX = 128 / rect.width;";
  html += "  const scaleY = 64 / rect.height;";
  html += "  return {";
  html += "    x: Math.floor((e.clientX - rect.left) * scaleX),";
  html += "    y: Math.floor((e.clientY - rect.top) * scaleY)";
  html += "  };";
  html += "}";
  
  html += "function drawAt(x, y) {";
  html += "  ctx.beginPath();";
  html += "  if(currentTool === 'draw') {";
  html += "    ctx.fillStyle = currentColor;";
  html += "    ctx.fillRect(x - Math.floor(brushSize/2), y - Math.floor(brushSize/2), brushSize, brushSize);";
  html += "  } else {";
  html += "    ctx.fillStyle = 'white';";
  html += "    ctx.fillRect(x - Math.floor(brushSize/2), y - Math.floor(brushSize/2), brushSize, brushSize);";
  html += "  }";
  html += "}";
  
  html += "function drawLine(x1, y1, x2, y2) {";
  html += "  ctx.beginPath();";
  html += "  ctx.lineWidth = brushSize;";
  html += "  ctx.lineCap = 'round';";
  html += "  if(currentTool === 'draw') {";
  html += "    ctx.strokeStyle = currentColor;";
  html += "  } else {";
  html += "    ctx.strokeStyle = 'white';";
  html += "  }";
  html += "  ctx.moveTo(x1, y1);";
  html += "  ctx.lineTo(x2, y2);";
  html += "  ctx.stroke();";
  html += "}";
  
  html += "function setTool(tool) {";
  html += "  currentTool = tool;";
  html += "  document.getElementById('modeText').textContent = tool === 'draw' ? 'Drawing' : 'Erasing';";
  html += "}";
  
  html += "function setColor(color) {";
  html += "  currentColor = color;";
  html += "  document.getElementById('colorText').textContent = color;";
  html += "}";
  
  html += "function clearCanvas() {";
  html += "  saveState();";
  html += "  ctx.fillStyle = 'white';";
  html += "  ctx.fillRect(0, 0, 128, 64);";
  html += "  fetch('/clear');";
  html += "}";
  
  html += "function undo() {";
  html += "  if(undoStack.length > 0) {";
  html += "    ctx.putImageData(undoStack.pop(), 0, 0);";
  html += "    fetch('/undo');";
  html += "  }";
  html += "}";
  
  html += "function writeTextToDisplay() {";
  html += "  let text = document.getElementById('textInput').value;";
  html += "  let x = parseInt(document.getElementById('textX').value);";
  html += "  let y = parseInt(document.getElementById('textY').value);";
  html += "  if(text) {";
  html += "    fetch('/text', {";
  html += "      method: 'POST',";
  html += "      body: JSON.stringify({text: text, x: x, y: y}),";
  html += "      headers: {'Content-Type': 'application/json'}";
  html += "    }).then(response => {";
  html += "      document.getElementById('statusText').textContent = 'Text sent to display';";
  html += "    });";
  html += "  }";
  html += "}";
  
  html += "function clearText() {";
  html += "  document.getElementById('textInput').value = '';";
  html += "}";
  
  html += "function sendToDisplay() {";
  html += "  const imageData = ctx.getImageData(0, 0, 128, 64);";
  html += "  const data = imageData.data;";
  html += "  const buffer = [];";
  html += "  for(let i = 0; i < 1024; i++) buffer.push(0);";
  html += "  for(let y = 0; y < 64; y++) {";
  html += "    for(let x = 0; x < 128; x++) {";
  html += "      const idx = (y * 128 + x) * 4;";
  html += "      const brightness = (data[idx] + data[idx+1] + data[idx+2]) / 3;";
  html += "      if(brightness < 128) {";
  html += "        const page = Math.floor(y / 8);";
  html += "        const bit = y % 8;";
  html += "        buffer[page * 128 + x] |= (1 << bit);";
  html += "      }";
  html += "    }";
  html += "  }";
  html += "  fetch('/draw', {";
  html += "    method: 'POST',";
  html += "    body: JSON.stringify({buffer: buffer}),";
  html += "    headers: {'Content-Type': 'application/json'}";
  html += "  }).then(() => {";
  html += "    document.getElementById('statusText').textContent = 'Drawing sent to display';";
  html += "  });";
  html += "}";
  
  html += "function invertDisplay() {";
  html += "  fetch('/invert').then(() => {";
  html += "    document.getElementById('statusText').textContent = 'Display inverted';";
  html += "  });";
  html += "}";
  
  html += "function updateFromDisplay() {";
  html += "  fetch('/getbuffer')";
  html += "    .then(response => response.json())";
  html += "    .then(data => {";
  html += "      const buffer = data.buffer;";
  html += "      const imageData = ctx.getImageData(0, 0, 128, 64);";
  html += "      const dataArray = imageData.data;";
  html += "      for(let y = 0; y < 64; y++) {";
  html += "        for(let x = 0; x < 128; x++) {";
  html += "          const page = Math.floor(y / 8);";
  html += "          const bit = y % 8;";
  html += "          const isSet = (buffer[page * 128 + x] >> bit) & 1;";
  html += "          const idx = (y * 128 + x) * 4;";
  html += "          if(isSet) {";
  html += "            dataArray[idx] = 0;";
  html += "            dataArray[idx+1] = 0;";
  html += "            dataArray[idx+2] = 0;";
  html += "          } else {";
  html += "            dataArray[idx] = 255;";
  html += "            dataArray[idx+1] = 255;";
  html += "            dataArray[idx+2] = 255;";
  html += "          }";
  html += "          dataArray[idx+3] = 255;";
  html += "        }";
  html += "      }";
  html += "      ctx.putImageData(imageData, 0, 0);";
  html += "      document.getElementById('statusText').textContent = 'Loaded from display';";
  html += "    });";
  html += "}";
  
  html += "document.getElementById('brushSize').oninput = function() {";
  html += "  brushSize = this.value;";
  html += "  document.getElementById('brushSizeValue').textContent = brushSize;";
  html += "  document.getElementById('brushText').textContent = brushSize + 'px';";
  html += "}";
  
  html += "</script>";
  html += "</body></html>";
  
  server.send(200, "text/html", html);
}

void handleDraw() {
  String body = server.arg("plain");
  
  // Simple buffer parsing
  int start = body.indexOf("[");
  int end = body.indexOf("]");
  if(start != -1 && end != -1) {
    String bufferStr = body.substring(start + 1, end);
    int index = 0;
    int bufferIndex = 0;
    
    while(bufferIndex < 1024 && index < bufferStr.length()) {
      int comma = bufferStr.indexOf(',', index);
      if(comma == -1) comma = bufferStr.length();
      
      String numStr = bufferStr.substring(index, comma);
      displayBuffer[bufferIndex] = numStr.toInt();
      
      bufferIndex++;
      index = comma + 1;
    }
    
    // Clear cursor before updating display
    cursorVisible = false;
    oled_updateDisplay();
    cursorVisible = true;
  }
  
  server.send(200, "text/plain", "OK");
}

void handleClear() {
  saveToHistory();
  oled_clearDisplay();
  oled_updateDisplay();
  server.send(200, "text/plain", "Cleared");
}

void handleInvert() {
  oled_invertDisplay();
  oled_updateDisplay();
  server.send(200, "text/plain", "Inverted");
}

void handleGetBuffer() {
  String json = "[";
  for(int i = 0; i < 1024; i++) {
    json += String(displayBuffer[i]);
    if(i < 1023) json += ",";
  }
  json += "]";
  server.send(200, "application/json", json);
}

void handleStatus() {
  String status = "Drawing Mode | Cursor: " + String(cursorX) + "," + String(cursorY);
  server.send(200, "text/plain", status);
}

void handleUndo() {
  undoDrawing();
  oled_updateDisplay();
  server.send(200, "text/plain", "Undone");
}

void handleBrush() {
  if(server.hasArg("size")) {
    brushSize = server.arg("size").toInt();
    brushSize = constrain(brushSize, 1, 5);
  }
  server.send(200, "text/plain", "Brush size: " + String(brushSize));
}

void handleText() {
  if(server.hasArg("plain")) {
    String body = server.arg("plain");
    int textStart = body.indexOf("\"text\":\"");
    int textEnd = body.indexOf("\"", textStart + 8);
    int xStart = body.indexOf("\"x\":");
    int yStart = body.indexOf("\"y\":");
    
    if(textStart != -1 && textEnd != -1) {
      String text = body.substring(textStart + 8, textEnd);
      int x = 0;
      int y = 0;
      
      if(xStart != -1) {
        int xEnd = body.indexOf(",", xStart);
        if(xEnd == -1) xEnd = body.indexOf("}");
        x = body.substring(xStart + 4, xEnd).toInt();
      }
      
      if(yStart != -1) {
        int yEnd = body.indexOf(",", yStart);
        if(yEnd == -1) yEnd = body.indexOf("}");
        y = body.substring(yStart + 4, yEnd).toInt();
      }
      
      saveToHistory();
      oled_drawText(x, y, text.c_str(), true);
      oled_updateDisplay();
      server.send(200, "text/plain", "Text written: " + text);
    }
  }
}

void handleDroid() {
  // Simple interface for Arduino Droid app
  String html = "<!DOCTYPE html><html><head>";
  html += "<meta name='viewport' content='width=device-width, initial-scale=1.0'>";
  html += "<title>TechnoMCU Droid Interface</title>";
  html += "<style>body{font-family:Arial;margin:20px;background:#f0f0f0;}";
  html += ".container{max-width:400px;margin:auto;background:white;padding:20px;border-radius:10px;}";
  html += "h1{color:#0066cc;text-align:center;}";
  html += ".btn{display:block;width:100%;padding:15px;margin:10px 0;background:#0066cc;color:white;border:none;border-radius:5px;font-size:16px;}";
  html += ".btn:hover{background:#0088ff;}";
  html += ".status{padding:10px;background:#e0e0e0;border-radius:5px;margin:10px 0;}</style>";
  html += "</head><body>";
  html += "<div class='container'>";
  html += "<h1>TechnoMCU Droid</h1>";
  html += "<div class='status'>IP: 192.168.4.1</div>";
  html += "<button class='btn' onclick=\"location.href='http://192.168.4.1'\">Open Full Interface</button>";
  html += "<button class='btn' onclick=\"fetch('/clear')\">Clear Display</button>";
  html += "<button class='btn' onclick=\"fetch('/invert')\">Invert Display</button>";
  html += "<div style='margin:20px 0;'>";
  html += "<input type='text' id='droidText' placeholder='Enter text' style='width:100%;padding:10px;margin:5px 0;'>";
  html += "<button class='btn' onclick=\"writeDroidText()\">Write Text</button>";
  html += "</div>";
  html += "</div>";
  html += "<script>";
  html += "function writeDroidText() {";
  html += "  let text = document.getElementById('droidText').value;";
  html += "  if(text) {";
  html += "    fetch('/text', {";
  html += "      method: 'POST',";
  html += "      body: JSON.stringify({text: text, x: 0, y: 0}),";
  html += "      headers: {'Content-Type': 'application/json'}";
  html += "    });";
  html += "  }";
  html += "}";
  html += "</script>";
  html += "</body></html>";
  
  server.send(200, "text/html", html);
}

// =============== MAIN FUNCTIONS ===============
void setup() {
  Serial.begin(115200);
  Serial.println("\nTechnoMCU Drawing Display");
  Serial.println("=========================");
  
  // Initialize OLED with manual I2C
  oled_init();
  oled_showStartupScreen();
  
  // Initialize buttons
  initButtons();
  
  // Setup web server
  setupWebServer();
  
  Serial.println("System ready!");
  Serial.print("Connect to: ");
  Serial.println(apSsid);
  Serial.print("IP: ");
  Serial.println(apIP);
  Serial.println("For Arduino Droid: http://192.168.4.1/droid");
  
  // Draw initial pattern
  oled_drawRectangle(10, 10, 118, 54, true);
  oled_drawText(20, 20, "Draw on Web!");
  oled_updateDisplay();
}

void loop() {
  // Handle web requests
  dnsServer.processNextRequest();
  server.handleClient();
  
  // Handle button inputs
  handleButtons();
  
  // Update cursor blink
  if(millis() - lastBlink > 500) {
    cursorVisible = !cursorVisible;
    lastBlink = millis();
  }
  
  // Update text cursor blink
  if(textMode && millis() - lastTextBlink > 300) {
    textCursorVisible = !textCursorVisible;
    lastTextBlink = millis();
  }
  
  // Handle clear request
  if(clearRequest) {
    saveToHistory();
    oled_clearDisplay();
    oled_updateDisplay();
    clearRequest = false;
  }
  
  // Update display
  static unsigned long lastDisplayUpdate = 0;
  if(millis() - lastDisplayUpdate > 100) {
    oled_updateDisplay();
    if(!textMode) {
      drawCursor();
    } else {
      drawTextCursor();
    }
    lastDisplayUpdate = millis();
  }
}
