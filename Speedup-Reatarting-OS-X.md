> ### **Contents**
> - [Run DarwinDumper] (#run-darwindumper)
> - [DarwinDumper] (#find-value)
> - [Add To Clover] (#add-to-clover)

    This Page only apply to Clover Bootloader,  
        Cause I only tested it on Clover Bootloader.

<br />

### Run DarwinDumper  

![][darwindumperimage]

### Find Value  

Ones DarwinDumper finish it's process, It will automatically the open a report in browser.
   - Press Commend+F. 
   - Enter "Value to cause reset" to find Reset Value. 
   - The line before that is the Reset Address.  

![][find]

### Add To Clover

   - Open config.plist, edit the ACPI key into something like this:

   ```
   <key>ACPI</key>
   <dict>
         <key>ResetAddress</key>
         <string>0000000000000CF9</string>
         <key>ResetValue</key>
         <string>06</string>
   </dict>
   ```
    
   - Or you can use Clover Configurator edit it.  

![][clover]

[DarwinDumper]: <https://bitbucket.org/blackosx/darwindumper/downloads>
[darwindumperimage]: <https://github.com/matthew728960/Clover-ACER-E1-471G/wiki/image/Speedup-Reatarting/Speedup-Reatarting-0.png>
[find]: <https://github.com/matthew728960/Clover-ACER-E1-471G/wiki/image/Speedup-Reatarting/Speedup-Reatarting-1.png>
[clover]: <https://github.com/matthew728960/Clover-ACER-E1-471G/wiki/image/Speedup-Reatarting/Speedup-Reatarting-2.png>


