## MicroPython on an ESP32

Im Folgenden wird die Installation on MicroPython auf dem ESP32 beschrieben. Alle Tests wurden mit einem [HUZZAH32 "feather"](https://www.adafruit.com/product/3405)-Modul von Adafruit und [MicroPython](https://micropython.org/) durchgeführt. 

Derzeit ist [CircuitPython](https://learn.adafruit.com/welcome-to-circuitpython/what-is-circuitpython) - Adafruit's "fork" von [MicroPython](https://micropython.org/) noch nicht für das HUZZAH32-Modul verfügbar, weshalb die ESP32-Portierung von MicroPython verwendet wurde. Alternativ gibt es noch von [Boris Lovosevic](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki) einen expliziten MicroPython-"fork" für den ESP32; dieser kann alternativ eingesetzt werden; ggf. sind kleinere Änderungen am Code notwendig.

### Installation unter Windows 10

1. Zunächst muss der [USB-Serial-Treibers für den ESP32](https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers) installiert und der PC neu gestartet werden.  
    
2. Mit dem aktuellen `pip` müssen folgende Werkzeuge installiert werden:
   ```
   python -m pip install --upgrade pip
   pip install msgpack
   pip install esptool
   pip install adafruit-ampy
   ```
   
3. Die aktuelle Version von Micropython für den ESP32 findet man [hier](https://micropython.org/download/#esp32).
  
4. Nun muss der ESP32 über ein USB-Kabel an den PC angeschlossen und die ID der Schnittstelle (e.g. COM5) 
   bestimmt werden (Windows-Gerätemanager).

5. In einer Powershell, wird der ESP32 mit den folgenden Befehlen zunächst komplett gelöscht und dann die 
   MicroPython-Software übertragen. Dafür müssen `<xx>` durch dem Namen der unter 4) bestimmten Schnittstelle und 
   `<yyy>` durch den Namen (inkl. Pfad, wenn nötig) der Micropython-Software ersetzt werden. 
   ```
   python -m esptool --port COM<xx> erase_flash
   python -m esptool --port COM<xx> --baud 460800 write_flash --flash_mode dio --flash_size=detect 0x1000 <yyy>.bin

   python esptool.py --chip esp32 --port COM<xx> write_flash -z 0x1000 <yyy>.bin
   ```
   
6. Der ESP32 sollte nun bereit sein. Das testet man am besten gleich mit einem Terminal-Programm (e.g. PuTTY), das
   man mit der oben bestimmten Schnittstelle (z.B. COM6, mit 115200 BAUD) verbindet. Das Erscheinen der MicroPython-
   Eingabeaufforderung (`>>>`) zeigt an, dass der ESP32 bereit ist. Mit Hilfe dieses sogenannten "REPL prompts" 
   (["Read Evaluate Print Loop"](https://docs.micropython.org/en/latest/wipy/tutorial/repl.html) kann man mit Python 
   auf dem ESP32 interagieren. 
   
7. In a powershell (or bash), use the tool `ampy` (in a powershell or bash)
   to manipulate files on the ESP32. See https://github.com/adafruit/ampy for details.
   For example, copy a python file to the flash of the ESP32 using:
   ```
   ampy --port COM<xx> put <pythonfilename>.py
   ```
   List the files in the ESP32's flash memory:
   ```
   ampy --port COM<xx> ls
   ```
   View a file in the flash:
   ```
   ampy --port COM<xx> get <filename>
   ```
   Remove a file from the flash:
   ```
   ampy --port COM<xx> rm <filename>
   ```
   Set default COM port to use shorter commands:
   ```
   $env:AMPY_PORT = 'COM<xx>'
   ampy ls
   ```

   _Note:_ In principle, similar commands ae also available from a jupyter 
   notebook connected to a python kernel running on the device (see below, 
   and see `%lsmagic` for commands), but I could not get them to work reliably.


### Using Atom to interact with MicroPython on an ESP32

The `pymakr` plugin for [Atom](https://atom.io/) allows to interact with a 
ESP32 via the REPL. In addition, one can also use it to upload all files of 
a project (in a specified folder) or run individual `.py` files directly.


### Using Jupyter to interact with a ESP32 over its serial REPL

For instructions see [this](https://github.com/teuler/micropython_ESP32/blob/master/MicroPython_Huzzah32_FirstSteps.ipynb)
exemplary notebook.

### Recompiling the firmware

For the "official way", see [MicroPython](https://micropython.org/) website.

In addition, there is a fork by [Boris Lovosevic](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo) that is useful in several ways. For example:

- It supports different ESP32 boards, also ones with more RAM (psRAM)
- The [wiki](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki)
  describes the hardware-related API specifically with respect to the ESP32.
- There are different [pre-compiled versions](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/firmwares)
  readily available. For example, the version that includes all libraries, also supports [displays](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/display), such as the TFT feather from Adafruit out of the box. Also, it is possible
  to compile to firmware to use both ESP32 cores, 
- ...
  
The instructions for [building the firmware under Windows](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/winsetup)
worked (for me) using the MINGW32 toolchain; in principle, it should also work with the Linux subsystem under Windows 10. Some comments concerning the instructions:

- Installing the esptools with `pip install esptool` for me worked only after `./BUILD.sh menuconfig` was excecuted once and
  the PC was rebooted. 
- Like windows, the COM port connected to the ESP is defined just as `COMx`, that is without any path.
- The same environment can also be used to install prebuild firmware following the instructions [there](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/firmwares).


## Quellen und Resourcen

Um mit Micropython auf einem ESP32 zu beginnen, sind die Installationsanleitung und Tipps von [Mauro Riva](https://lemariva.com/blog/2017/10/micropython-getting-started) und [Philip van Allen](https://github.com/pvanallen/esp32-getstarted) sehr hilfreich. 

[Jupyter notebooks](http://jupyter.org/) für MicroPython werden von auf den Seiten von [Julian Todd](https://github.com/goatchurchprime/jupyter_micropython_kernel/) und [Marcelo Rovai](https://medium.com/@rovai/micropython-on-esp-using-jupyter-6f366ff5ed9) ausgiebig beschrieben.

Andere nützliche Quellen sind:

- https://github.com/espressif/esptool
- https://learn.adafruit.com/micropython-hardware-ili9341-tft-and-featherwing/micropython
- https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki
 

