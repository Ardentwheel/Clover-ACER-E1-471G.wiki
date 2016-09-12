
> ### **Contents**
>    - [Use OEM SSDT] (#use-oem-ssdt)
>    - [SSDTPRGen] (#ssdtprgen)
>    - [Patch Clover Bootloader] (#patch-clover-bootloader)

    This Page only apply to Clover Bootloader,  
        Cause I only tested it on Clover Bootloader.


### Use OEM SSDT
   - Remove ALL SSDT files in **`EFI/CLOVER/ACPI/patched`**  
   - Set SSDT Value in config.plist to Default. Like this  

    ```
    <key>SSDT</key>
    <dict>
          <key>DropOem</key>
          <false/>
          <key>Generate</key>
          <dict>
                <key>CStates</key>
                <false/>
                <key>PStates</key>
                <false/>
          </dict>
    </dict>
    ```

    If you were using Clover Configurator, It look like this:

    ![] (default_ssdt)

   - Restart System

### SSDTPRGen
   - In Terminal

    ```
curl -o ~/ssdtPRGen.sh https://raw.githubusercontent.com/Piker-Alpha/ssdtPRGen.sh/Beta/ssdtPRGen.sh
chmod +x ~/ssdtPRGen.sh
sudo ~/ssdtPRGen.sh
open ~/Library/ssdtPRGen
    ```

    "**`sudo ~/ssdtPRGen.sh -x 1`**" use, If you CPU is Ivy Bridge or later then Ivy Bridge.  
    Also need to enable in config.plist Key Boot/Arguments.   

### Patch Clover Bootloader

From Opened folder ssdtPRGen，copy into in **`EFI/CLOVER/ACPI/patched`**  


[default_ssdt]: <https://github.com/matthew728960/Clover-ACER-E1-471G/wiki/image/CPU-Speedstep-SSDT/CPU-Speedstep-SSDT-0.png>

