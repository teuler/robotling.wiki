The following instructions were tested under Ubuntu 20.04 (64 bit), using these sources of information:

- [MicroPython port to the ESP32](https://github.com/micropython/micropython/tree/master/ports/esp32)
- [Native machine code in .mpy files](https://docs.micropython.org/en/latest/develop/natmod.html)
- [MicroPython external C modules](https://docs.micropython.org/en/latest/develop/cmodules.html)
- [Building `ulab` for ESP32](https://github.com/v923z/micropython-ulab#esp32-based-boards)

> Note: _The details of the build process may change relatively quickly. The following recipies are also subject to change._

- [Building MicroPython with `ulab` included](#AddULab)
- [Adding own C code modules to the MicroPython firmware](#AddCCodeModules)
- [Generating a .mpy MicroPython library from C code ...](#NativeMpy)

## <a name="AddULab"></a> Building MicroPython with [`ulab`](https://micropython-ulab.readthedocs.io/en/latest/index.html) included

> Note: _With version 1.14, micropython switched to `cmake` on the ESP32 port, thus breaking compatibility with "standard" user modules. `ulab` can, however, still be compiled with release 1.14. The following describes how to do this._

   1. First update and upgrade your system   
      
       ```
       sudo apt-get update
       sudo apt-get upgrade
       ```

   2. Currently, the easiest way to install the build chain for MicroPython and to include `ulab` is the script 
      [`esp32.sh`](https://github.com/v923z/micropython-ulab/blob/master/build/esp32.sh) available from the `ulab` repository. 
      Copy the script from the repository in to a file called `esp32.sh` and execute it:

      ```
      cd ~
      bash ./esp32.sh
      ```
      This should successfully build the MicroPython firmware with `ulab` included.

   The following steps modify the installation from 2., including `umqtt` and making it easier to re-build the firmware 
   without always re-running the whole script. We assume here that `/micropython/` is located in the home folder (`~`).

   3. Include the `umqtt` related modules:

      ```
      cd ~
      git clone https://github.com/micropython/micropython-lib
      mkdir ~/micropython/ports/esp32/modules/umqtt
      cp ~/micropython-lib/umqtt.robust/umqtt/robust.py ~/micropython/ports/esp32/modules/umqtt/robust.py
      cp ~/micropython-lib/umqtt.simple/umqtt/simple.py ~/micropython/ports/esp32/modules/umqtt/simple.py
      ```

   4. Add the following path to the end of the ~/.profile file (e.g. using `nano ~/.profile`)
      ```
      export PATH="$HOME/micropython/esp32/esp-idf/xtensa-esp32-elf/bin:$PATH"
      ```
      > Important: Restarting the shell to activate the change._






Clone `ulab`:

      ```
      mkdir ~/modules
      cd ~/modules
      git clone https://github.com/v923z/micropython-ulab.git ulab   
      ```

   2. OPTIONAL: To use double precision, change in file `mpconfigport.h` in folder `micropython/ports/esp32` the following line:
      
      ```
      #define MICROPY_FLOAT_IMPL    (MICROPY_FLOAT_IMPL_FLOAT)
      ```
      to:
      ```
      #define MICROPY_FLOAT_IMPL    (MICROPY_FLOAT_IMPL_DOUBLE)
      ```

   3. Assuming that `ulab` is in `~/modules/`, compile using:
      
      ```
      make -j 16 USER_C_MODULES=../../../modules/ulab CFLAGS_EXTRA=-DMODULE_ULAB_ENABLED=1 all








## <a name="CompilingFirmware"></a> Compiling the MicroPython firmware

> Note: _The details of the build process may change relatively quickly. The following recipies are also subject to change._

### Set up the [ESP-IDF toolchain](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/linux-setup.html). 

The following procedure was tested with a freshly installed Ubuntu 18.04 LTS running within the Windows 10 Linux subsystem. 

   1. First update and upgrade your system   
      
       ```
       sudo apt-get update
       sudo apt-get upgrade
       ```

   2. Install the dependencies

        ```
       sudo apt-get install gcc git wget make libncurses-dev flex bison gperf python python-pip python-setuptools python-serial python-cryptography python-future python-pyparsing
       sudo apt-get install gawk gperf grep gettext python python-dev automake bison flex texinfo help2man libtool libtool-bin make   
       ```

   3. It may be necessary to explicitly install a specific version of `pyparsing` also for Python 3:
      
       ```  
       sudo apt install python3-pip
       pip3 install 'pyparsing>=2.0.3,<2.4.0'
       ```

   3. Download the toolchain
      ```
      mkdir ~/Downloads
      cd ~/Downloads
      wget https://dl.espressif.com/dl/xtensa-esp32-elf-linux64-1.22.0-80-g6c4433a-5.2.0.tar.gz
      mkdir -p ~/esp
      cd ~/esp
      tar -xzf ~/Downloads/xtensa-esp32-elf-linux64-1.22.0-80-g6c4433a-5.2.0.tar.gz
      ```
   
   3. Add the following paths to the end of the `~/.profile` file (e.g. using `nano ~/.profile`).
      
      ```
      export PATH="$HOME/esp/xtensa-esp32-elf/bin:$PATH"
      export PATH="$PATH:$HOME/esp/crosstool-NG/builds/xtensa-esp32-elf/bin"
      ```

      > Important: _Log out and back in - restarting the shell does not activate the change._

### Get ESP32 specific API / libraries 

Get this version first; later the version required for the used MicroPython version will be checked out. Also, install some Python requirements.
```
cd ~/esp
git clone -b v3.3.2 --recursive https://github.com/espressif/esp-idf.git
cd esp-idf
git submodule update --init --recursive
python -m pip install --user -r requirements.txt
```

### Prepare to build MicroPython ...

... largely following the [ESP32 port instructions](https://docs.micropython.org/en/latest/develop/natmod.html).

   1. Clone MicroPython:
      ```
      cd ~
      git clone https://github.com/micropython/micropython
      git clone https://github.com/micropython/micropython-lib
      ```

   2. Determine ESP-IDF version required for MicroPython:
      ```
      cd ~/micropython/ports/esp32
      make
      ```
      Note down the hash (e.g. `9e70825d1e1cbf7988cf36981774300066580ea7`) of the version 
      required. Here, we stick with ESP-IDF 3.x for now. Now check out the respective version:
      ```
      cd ~/esp/esp-idf/
      git checkout 9e70825d1e1cbf7988cf36981774300066580ea7
      git submodule update --init --recursive
      ```

   3. Build the MicroPython cross-compiler:
      ```
      cd ~/micropython
      make -C mpy-cross
      git submodule init lib/berkeley-db-1.xx
      git submodule update
      ```
  
   4. Add the following folders and .py files to `micropython/ports/eps32/modules`:
      - `micropython-lib/umqtt.robust/umqtt/robust.py` -> `umqtt/robust.py` 
      - `micropython-lib/umqtt.simple/umqtt/robust.py` -> `umqtt/simple.py` 

   5. Generate the following file as `makefile` in `micropython/ports/esp32` 
      (this configuration is for the HUZZAH32, assuming the device is connected under Windows to `COM3`):
      ```
      ESPIDF = $(HOME)/esp/esp-idf
      BOARD = GENERIC
      PORT = /dev/ttyS3
      BAUD = 460800
      FLASH_MODE = dio
      FLASH_SIZE = 4MB
      #CROSS_COMPILE = xtensa-esp32-elf-

      include Makefile
      ```
      If the transmission fails, one can try a lower baud rate, such as `230400`.

   6. Allow user to access the HUZZAH32 via USB (replace `<username>`):
      ```
      sudo adduser <username> dialout
      ```

### Build and deploy MicroPython
```
cd ~/micropython/ports/esp32
make submodules
make   
```
The resulting firmware (`firmware.bin`) then resides in `micropython/ports/esp32/build-GENERIC/`. 
To deploy it, run the following commands from the `esp32` folder:
```
make erase
make deploy
```

## <a name="AddCCodeModules"></a> Adding own C code modules to the MicroPython firmware

Follow the instructions in the official [documentation](https://docs.micropython.org/en/latest/develop/cmodules.html#). The prerequisite is, of course, that you were able to successfully build the firmware 
without any additional modules first (see above). A couple of hints:

- If the build process does not throw any errors but the new module cannot be imported, delete the module's
  folder from `micropython/ports/esp32/build-GENERIC/` and start a clean built (`make clean`, and then the 
  make line below).
- An example for a module with a more complex function is [`blob`](...). 

When everything is in place, build the firmware by running from the `micropython/ports/esp32` folder:
```
make -j 16 USER_C_MODULES=../../../modules CFLAGS_EXTRA=-DMODULE_BLOB_ENABLED=1 all
make erase
make deploy
```

## <a name="AddULab"></a> Adding [ulab](https://micropython-ulab.readthedocs.io/en/latest/index.html) to the MicroPython firmware

   1. Clone `ulab`:

      ```
      mkdir ~/modules
      cd ~/modules
      git clone https://github.com/v923z/micropython-ulab.git ulab   
      ```

   2. OPTIONAL: To use double precision, change in file `mpconfigport.h` in folder `micropython/ports/esp32` the following line:
      
      ```
      #define MICROPY_FLOAT_IMPL    (MICROPY_FLOAT_IMPL_FLOAT)
      ```
      to:
      ```
      #define MICROPY_FLOAT_IMPL    (MICROPY_FLOAT_IMPL_DOUBLE)
      ```

   3. Assuming that `ulab` is in `~/modules/`, compile using:
      
      ```
      make -j 16 USER_C_MODULES=../../../modules/ulab CFLAGS_EXTRA=-DMODULE_ULAB_ENABLED=1 all
      ```

## <a name="NativeMpy"></a> Generating a .mpy MicroPython library from C code

While this is a very elegant method for adding fast (e.g. C code), custom modules to MicroPython without having to compile an own firmware version, there are currently a number of [limitations](http://docs.micropython.org/en/latest/develop/natmod.html), in particular with respect to memory access. These need to be considered before deciding whether to add a module to the firmware (see above) or to generate a native .mpy file. For the latter, MicroPython contains a number of [examples](https://github.com/micropython/micropython/tree/master/examples/natmod) with increasing complexity that may serve as templates. 

In the following, the example from the [documentation](https://docs.micropython.org/en/latest/develop/natmod.html) is used.

   1. Make a new folder `factorial` in `micropython/examples/natmod` and add the following files:

      (a) `factorial.c`
      ```
      // Include the header file to get access to the MicroPython API
      #include "py/dynruntime.h"

      // Helper function to compute factorial
      STATIC mp_int_t factorial_helper(mp_int_t x) {
        if (x == 0) {
          return 1;
        }
        return x * factorial_helper(x - 1);
      }

      // This is the function which will be called from Python, as factorial(x)
      STATIC mp_obj_t factorial(mp_obj_t x_obj) {
        // Extract the integer from the MicroPython input object
        mp_int_t x = mp_obj_get_int(x_obj);
        // Calculate the factorial
        mp_int_t result = factorial_helper(x);
        // Convert the result to a MicroPython integer object and return it
        return mp_obj_new_int(result);
      }
      // Define a Python reference to the function above
      STATIC MP_DEFINE_CONST_FUN_OBJ_1(factorial_obj, factorial);

      // This is the entry point and is called when the module is imported
      mp_obj_t mpy_init(mp_obj_fun_bc_t *self, size_t n_args, size_t n_kw, mp_obj_t *args) {
        // This must be first, it sets up the globals dict and other things
        MP_DYNRUNTIME_INIT_ENTRY

        // Make the function available in the module's namespace
        mp_store_global(MP_QSTR_factorial, MP_OBJ_FROM_PTR(&factorial_obj));

        // This must be last, it restores the globals dict
        MP_DYNRUNTIME_INIT_EXIT
      }
      ```

      (b) `Makefile`
      ```
      MPY_DIR = ../../..

      # Name of module
      MOD = factorial

      # Source files (.c or .py)
      SRC = factorial.c

      # Architecture to build for (x86, x64, armv7m, xtensa, xtensawin)
      ARCH = xtensawin

      # Include to get the rules for compiling and linking the module
      include $(MPY_DIR)/py/dynruntime.mk
      ```

   2. Build the module:
      ```
      cd ~/micropython/examples/natmod/factorial
      make
      ```

   3. Copy `factorial.mpy` onto the HUZZAH32 as usual. The test it using the REPL. Run on the HUZZAH32:
      ```
      import factorial
      factorial.factorial(6)
      ```
