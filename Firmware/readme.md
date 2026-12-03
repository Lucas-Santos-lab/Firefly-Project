# Firmware and software — DJI Naza-M Lite

The Naza-M Lite uses DJI's closed firmware. It is configured and updated only through the Naza-M Lite Assistant, which runs on Windows.

## Downloads

| Item | Link |
|---|---|
| Naza-M Lite Assistant (configuration and firmware upgrade) | https://www.dji.com/br/downloads/products/naza-m-lite#tuning_params |
| DJI WIN Driver (USB driver) | https://www.dji.com/br/downloads/softwares/other-dji-win |

## Versions used

| Item | Version |
|---|---|
| Naza-M Lite Assistant | V1.0 |
| DJI WIN Driver | 2.02 (`dji_vcom_driver11.inf`) |

## Installation notes

1. The DJI driver is not digitally signed. Disable driver signature enforcement before installing it: Settings → System → Recovery → Advanced startup → Troubleshoot → Advanced options → Startup Settings → Restart → **F7**.
2. Run the installer as administrator (PowerShell):

   ```powershell
   Start-Process -FilePath "<installer folder>\DJI_WIN_Driver_Installer.exe" -Verb RunAs
   ```

3. Power the main controller with the flight battery (propellers removed). **The USB cable does not power the controller.**
4. In Device Manager → Ports (COM & LPT), update the driver of the controller port manually: Browse my computer for drivers → Let me pick from a list → Have Disk → `C:\Program Files (x86)\DJI Product\DJI driver2.02\source64\dji_vcom_driver11.inf`.
5. Open the Assistant → **Upgrade** to update the firmware. Do not disconnect the battery or the USB cable during the upgrade, and configure the controller again afterwards.

Full step-by-step procedure with screenshots: [`Docs/Repair instructions.docx`](../Docs/Repair%20instructions.docx)
