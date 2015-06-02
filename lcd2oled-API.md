**`    lcd2oled(uint8_t ResetPin = 0xFF);
`**

Constructor


**Parameters**

>**ResetPin** Pin connected to OLED reset. Default not use reset pin


***
**`    void Reset();
`**

Reset OLED modules


If reset pin not configured then this does nothing


**TODO**

Perform software reset if hardware reset not configured

***
**`    void ShowTest();
`**

Draws test pattern


***
**`    void AllOn(bool bEnable = true);
`**

Turns all pixels on


**Parameters**

>**bEnable** True to turn all pixels on. False to use graphics memory


***
**`    void SetBrightness(uint8_t nBrightness);
`**

Set display brightness


**Parameters**

>**nBrightness** Value of brightness (0 - 255)


Minimum brightness (0) does dims display but does not extinguish it


***
**`    void Rotate(uint8_t nRotate = OLED_ROTATE_180);
`**

Rotates display through 180 degrees


**Parameters**

>**nRotate** Rotation degree (OLED_ROTATE_0 | OLED_ROTATE_90 | OLED_ROTATE_180 | OLED_ROTATE_270)


Only OLED_ROTATE_0 and OLED_ROTATE_180 are currently implemented


***
**`    void ConfigureScrolling(uint8_t nSpeed = OLED_SCROLLRATE_5, bool bRight = false, uint8_t nTopRow = 0, uint8_t nBottomRow = 7);
`**

Configures continuous scroll


**Parameters**

>**nSpeed** Rate of scrolling [OLED_SCROLLRATE_2 | OLED_SCROLLRATE_3 | OLED_SCROLLRATE_4 | OLED_SCROLLRATE_5 (default) | OLED_SCROLLRATE_25 | OLED_SCROLLRATE_64 | OLED_SCROLLRATE_128 | OLED_SCROLLRATE_256]

>**bRight** True to scroll right. False to scroll left. Default is false (scroll left)

>**nTopRow** Index of the first row to scroll. Default is top row

>**nBottomRow** Index of last row to scroll. Default is bottom row


Scrolling is continuous, wrapping to other side of screen


***
**`    void StartScrolling();
`**

Start continuous scroll


***
**`    void StopScrolling();
`**

Stop continuous scroll


***
**`    void begin(uint8_t nColumns = 21, uint8_t nRows = 8, uint8_t nCharSize = 0,
`**

Initialises display


**Parameters**

>**nColumns** Quantity of columns in display (default is 21)

>**nColumns** Quantity of rows in display (default is 8)

>**nCharSize** Not used - for compatibility with LiquidCrystal API

>**bChargePump** False to disable OLED charge pump. Default enabled


Charge pump is used to create voltage required to run OLED if supply is insufficient. Probably needs to be enabled for 5V or lower supplies


***
**`    void display();
`**

Turns display on


***
**`    void noDisplay();
`**

Turns display off


This mode reduces power consumption


***
**`    void clear();
`**

Clears the display


***
**`    void home();
`**

Sets cursor to home position (0,0)


***
**`    void noCursor();
`**

Hide cursor


***
**`    void cursor();
`**

Show cursor


***
**`    void setCursor(uint8_t x, uint8_t y);
`**

Set the position of the print cursor, i.e. where next character will be printed


**Parameters**

>**x** Index of column (0 - MaxColumn)

>**y** Index of row (0 - MaxRow)


***
**`    void noBlink();
`**

Stops cursor blinking


Does nothing - blink is not implemented (see documentation)


***
**`    void blink();
`**

Start cursor blinking - not implemented


Blink is not implemented (see documentation)


***
**`    void Refresh();
`**

Refreshes display with any time dependent data


Call regularly if blink() is used, otherwise no need to use this function


***
**`    void scrollDisplayLeft();
`**

Scroll whole display one character to left


***
**`    void scrollDisplayRight();
`**

Scroll whole display one character to right


***
**`    void leftToRight();
`**

Set direction of text to left-to-right


Does not update display. Each character written will be to the right of previously written character


***
**`    void rightToLeft();
`**

Set direction of text to right-to-left


Does not update display. Each character written will be to the left of previously written character


***
**`    void autoscroll();
`**

Enable autoscroll mode


Whole display scrolls before each character is written.

Scroll direction depends on print direction (left-to-right / right-to-left)


***
**`    void noAutoscroll();
`**

Disables autoscroll mode


***
**`    void createChar(uint8_t nChar, uint8_t[]); //!@todo Why can't I add a name for the second parameter?
`**

Create a custom character


**Parameters**

>**nChar** The character index (0 - OLED_CUSTOM_CHARS)

>**pBitmap** Array of 5 bytes representing rows of character bitmap


***
**`    virtual size_t write(uint8_t Char);
`**

Writes a character to the display at current location


**Parameters**

>**nChar** Character to write


**Returns**

><i>size_t</i> Quantity of characters written (always 1)


***
