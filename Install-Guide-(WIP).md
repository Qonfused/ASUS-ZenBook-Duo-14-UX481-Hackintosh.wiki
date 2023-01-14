> TODO: Specify changes made that stray from the [Dortania Guide](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/coffee-lake-plus.html#intel-bios-settings) for Coffee/Comet-Lake laptops.

BIOS Configuration:

<table>
  <thead>
    <tr>
      <th>Section</th>
      <th>Category</th>
      <th colspan=2>Setting</th>
    </tr>
  </thead>
  <tbody>
  <!-- Advanced -->
    <tr>
      <td rowspan=5>Advanced</td>
      <td></td>
      <td>Hyper-Threading</td>
      <td style="text-align: center;"><code>[Enabled]</code></td>
    </tr>
    <tr>
      <td>Network Stack Configuration</td>
      <td>Network Stack</td>
      <td style="text-align: center;"><code>[Disabled]</code></td>
    </tr>
    <tr>
      <td>USB Configuration</td>
      <td>USB Mass Storage Driver Support</td>
      <td style="text-align: center;"><code>[Enabled]</code></td>
    </tr>
    <tr>
      <td>Graphics Configuration</td>
      <td>DVMT Pre-Allocated</td>
      <td style="text-align: center;"><code>[64M]</code></td>
    </tr>
    <tr>
      <td>SATA Configuration</td>
      <td>SATA Mode Selection</td>
      <td style="text-align: center;"><code>[AHCI]</code></td>
    </tr>
  </tbody>
  <!-- Boot -->
    <tr>
      <td colspan=1>Boot</td>
      <td></td>
      <td>Fast Boot</td>
      <td style="text-align: center;"><code>[Disabled]</code></td>
    </tr>
  </tbody>
  <!-- Security -->
    <tr>
      <td colspan=1>Security</td>
      <td></td>
      <td>Secure Boot</td>
      <td style="text-align: center;"><code>[Disabled]</code></td>
    </tr>
  </tbody>
</table>

Some notable BIOS options are missing or are left enabled, requiring the following quirks (under `Kernel > Quirks` in the config.plist):
- **VT-d**: instead enable **DisableIoMapper** (Under `Kernel > Quirks`).
- **CFG Lock**: instead enable **AppleXcpmCfgLock** (Under `Kernel > Quirks`).

You can check the current BIOS version by booting into BIOS and navigating to `Advanced > ASUS EZ Flash 3 Utility`:
![image](https://user-images.githubusercontent.com/32466081/212449614-d15a3b05-54b3-4725-a7a2-78c1319c35b6.png)
