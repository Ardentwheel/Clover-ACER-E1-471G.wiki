
> ### **Contents**
>  - [Extract] (#extract)
>        - [Clover Bootloader] (#clover-bootloader-recommended) (Recommended)
>        - [AIDA64] (#aida64-engineer-exteact-in-windows)
>  - [Disassemble] (#disassemble)
>        1. [Install Iasl] (#install-iasl-in-terminal)
>        2. [Disassemble with refs.txt] (#disassemble-with-refs.txt)
>  - [Patch] (#patch)
>        1. [Download MaciASL] (#download-maciasl)
>        2. [Add Sources] (#add-sources)
>        3. [Use Comment Patch] (#use-comment-patch)
>        4. [Patch You Own Need] (#patch-you-own-need)

# [Extract] (#extract)
 - #### **Clover Bootloader (Recommended)**

    At Clover Bootloader Screen,  
    Press F4 to extract. In some case will be Fn+F4. (There will be no feedback)  
    > ACPI file will be save to **`EFI/CLOVER/ACPI/Orign`** folder. 

 - #### **AIDA64 Engineer (Exteact In Windows)**

    1. Download [AIDA64].
    2. Use ACPI TOOL
        ![] [dida64image0]  
        ![] [dida64image1]   
<br />

# [Disassemble] (#disassemble)

 1. #### **Install Iasl In Terminal**
    ```
    cd ~/Downloads
    curl -# -L -o iasl.zip https://bitbucket.org/RehabMan/acpica/downloads/iasl.zip
    unzip iasl.zip
    sudo cp iasl /usr/bin
    iasl -v
    ```

 2. #### **Disassemble with refs.txt**  
    1. Move all Named **`DSDT.*`** **`SSDT*.*`** files to a folder,  
        Change it's name into **`DSDT.aml`**  **`SSDT*.aml`**. 
    2. Copy
        ```
        External(MDBG, MethodObj, 1)
        External(_GPE.MMTB, MethodObj, 0)
        External(_SB_.PCI0.LPCB.H_EC.ECWT, MethodObj, 2)
        External(_SB_.PCI0.LPCB.H_EC.ECRD, MethodObj, 1)
        External(_SB_.PCI0.PEG0.PEGP.SGPO, MethodObj, 2)
        External(_SB.PCI0.GFX0.DD02._BCM, MethodObj, 1)
        External(_SB.PCI0.SAT0.SDSM, MethodObj, 4)
        External(_SB.PCI0.SAT1.SDSM, MethodObj, 4)
        External(_GPE.VHOV, MethodObj, 3)
        External (_SB_.PCI0.PEG0.PEGP._OFF, MethodObj, 1) //Disable Nvidia, copy only you need.
        ```

    3. **In Terminal**  
       ```
       cd "The folder you using"
       pbpaste>refs.txt
       iasl -da -dl -fe refs.txt *.aml
       mkdir ~/desktop/Disassembled
       cp *.dsl ~/desktop/Disassembled/
       ```

    4. #### **Disassembled DSDT/SSDT In Desktop**  
        You will find all *.dsl in desktop's Disassembled folder prepare to patch. 
<br />

# [Patch] (#patch)
 1. #### **Download [MaciASL]**

 2. #### **Add Sources**

    | Name | URL |
    |:----:|:---:|
    | Laptop-DSDT-Patch | http://raw.github.com/RehabMan/Laptop-DSDT-Patch/master |
    | [OS-X-ACPI-Debug] | http://raw.github.com/RehabMan/OS-X-ACPI-Debug/master |
    | Audio_ALCInjection | https://raw.github.com/toleda/audio_ALCInjection/master |
    | Audio_hdmi_hd4000 | https://raw.github.com/toleda/audio_hdmi_hd4000/master |
    | Yuki-Judai | http://raw.github.com/Yuki-Judai/dxxs-DSDT-Patch/master |
    | PJALM General | http://pjalm.com/repos/general |
    | PJALM Graphics | http://pjalm.com/repos/graphics |
    | PJALM Intel 6 | http://pjalm.com/repos/intel6 |
    | PJALM Intel 7 | http://pjalm.com/repos/intel7 |
    | PJALM Intel 8 | http://pjalm.com/repos/intel8 |
    | PJALM Intel 9 | http://pjalm.com/repos/intel9 |
    | PJALM Gigabyte | http://pjalm.com/repos/gigabyte |

 3. #### **Use Comment patch**
    > **Warning:**  
    >   Not all patch need to used, Choose only what you need!  
    >   [Using_Patch_List] - Current used patch of this project.  

    - RTC Fix (BIOS/COMS Reset)
    - SMBUS Fix
    - IRQ Fix (Audio)
    - HPET Fix (No sound wake from sleep)
    - Fix _WAK Arg0 v2
    - OS Check Fix
    - Fix Mutex with non-zero SyncLevel
    - Fix PNOT/PPNT (use only if you're dropping CPU related SSDTs)
    - Add MCHC
    - Add IMEI (do not use if your DSDT or SSDTs already have IMEI/HECI/MEI device)
    - Backlight

 4. #### Patch You Own Need

[AIDA64]: <https://www.aida64.com/downloads>
[dida64image0]: <https://github.com/matthew728960/Clover-ACER-E1-471G/wiki/image/Patch-DSDT/Patch-DSDT-0.jpeg>
[dida64image1]: <https://github.com/matthew728960/Clover-ACER-E1-471G/wiki/image/Patch-DSDT/Patch-DSDT-1.jpeg>
[MaciASL]: <https://bitbucket.org/RehabMan/os-x-maciasl-patchmatic/downloads>
[Using_Patch_List]: <https://github.com/matthew728960/Clover-ACER-E1-471G/tree/master/Tools/DSDT-Patch/Using_Patch_List.md>
[OS-X-ACPI-Debug]: <https://github.com/RehabMan/OS-X-ACPI-Debug/>

