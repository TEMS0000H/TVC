TVC DEAD TEST AVK V1.0 – használati útmutató

EPROM / XGecu T48
Az EPROM_T48 mappában lévő BIN a közvetlenül égethető 8192 bájtos kép. A HEX ugyanazt a tartalmat hordozza Intel HEX formátumban. Csak az egyiket töltsd be.
1. Xgpro: válaszd a tényleges EPROM pontos típusát (pl. ST M2764A DIP28).
2. Blank Check, majd Load File (BIN, kezdőcím 0000, 8192 bájt).
3. Program, Verify. Az algoritmust és VPP-t a típusválasztás határozza meg.
4. Kikapcsolt TVC-ben az eredeti, 0000h címen induló 8K rendszer-ROM helyére tedd, helyes tájolással. Az eredetit előbb mentsd le. Nem cartridge-ROM.

EMULÁTOR
Ajánlott: önálló ep128emu, TVC üzemmód. Letöltés: https://github.com/istvan-v/ep128emu/releases/
Kézikönyv: https://ep128emu.sourceforge.net/manual.html
Indítás: ep128emu -tvc (Windows: ep128emu.exe -tvc).
A TVC konfigurációjában a SYS ROM-ot cseréld a csomagban lévő TVC_AVK_SYS_16K.rom fájlra, nullás ROM-offsettel, ha a konfiguráció 16 KB-os SYS képet vár. A kép alsó 8 KB-ja a program, a felső 8 KB FF kitöltés, nem eredeti BASIC. Ha az emulátor külön 8 KB-os induló ROM-ot vár, a TVC_AVK_8K.rom fájlt válaszd. Mentés előtt őrizd meg az eredeti konfigurációt. Machine / Reset / Reset machine configuration (Shift+F11). Nem kazettaként kell betölteni.
Az emulátor nincs mellékelve, és a konfigurációt tényleges emulátorfuttatással nem ellenőriztem. Az eredeti rendszer-ROM-ok nincsenek mellékelve.

MŰKÖDÉS
16 színkód, TVC felirat, geometriai minták, három induló hang és élő billentyűzetmátrix. Lenyomáskor zöld jelző és hang, felengedéskor némítás. A normál RAM-ot és a vermet a program nem használja; a képhez működő VRAM szükséges. A képernyő PNG csak tervezett előnézet, nem emulátoros képernyőmentés.

