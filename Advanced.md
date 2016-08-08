### Sprite size / sprite zoom

The SEGA Master System (and the SEGA Game Gear) VDP supports both 8x8 pixels and 8x16 pixels sprites, even if it's done through a global setting, thus making it possible to have only sprites of either size at a given time. Also, the VDP supports sprite zooming, again globally: when zoom is active, each pixel in the sprite will be doubled both in horizontal and vertical direction making the sprite twice its set dimensions, so these sprites will take 16x16 pixels or 16x32 pixels respectively.
SMSlib supports all these 4 total possibile modes, and you can select the desired one using

    void SMS_setSpriteMode (unsigned char mode);

where _mode_ can be one of the following:

    SPRITEMODE_NORMAL
    SPRITEMODE_TALL
    SPRITEMODE_ZOOMED
    SPRITEMODE_TALL_ZOOMED

which are respectively the 8x8 pixels sprites (the default mode), the 8x16 pixels mode, and then the two previous modes, this time 'zoomed'. BTW be aware that zooming isn't supported by the Genesis/MegaDrive when in SMS mode, and sadly there's also a bug in first revision SMS which affects the zooming of (some of) the sprites. In Charles MacDonald's own words:

> There is a bug in how the original SMS VDP processes zoomed sprites compared to the SMS 2 and GG VDP; it will only allow the first four sprites of the eight shown on a scanline to be zoomed horizontally and vertically, and the remaining four will be zoomed vertically. The SMS 2 and GG allow all eight sprites to be zoomed in both directions.

### Updating Sprites

SMSlib also supports reserving sprites for later use and updating of the sprites which have been already declared, using:

    signed char SMS_reserveSprite (void);
    void SMS_updateSpritePosition (signed char sprite, unsigned char x, unsigned char y);
    void SMS_updateSpriteImage (signed char sprite, unsigned char image);
    void SMS_hideSprite (signed char sprite);

(to do)

### SRAM

    SMS_enableSRAM();
    SMS_enableSRAMBank(n);
    SMS_disableSRAM();

(to do)

### Pause key

(to do)

### Line IRQ

(to do)
