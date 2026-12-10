# U20CAM-IMX662-BW-S1

SKU: U20CAM-IMX662-BW-S1

**Product Status: Active (No EOL plan)**

USB 2.0 monochrome UVC camera module based on the STARVIS 2 IMX662 low-light sensor, up to 1920x1080 @60fps in MJPG, 135° wide-angle field of view, manual focus. Plug and play on Windows, Linux, macOS and Android.

![U20CAM-IMX662-BW-S1](https://github.com/INNO-MAKER/U20CAM-IMX662-BW-S1/blob/main/pictures/1.png)

---

## Technical Specification

<table>
  <thead>
    <tr>
      <th align="left">Category</th>
      <th align="left">Item</th>
      <th align="left">Parameter</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="6">Sensor</td>
      <td>Name</td>
      <td>IMX662-AAQR-C</td>
    </tr>
    <tr>
      <td>Size</td>
      <td>1/2.8 Inch</td>
    </tr>
    <tr>
      <td>Resolution</td>
      <td>1920x1080</td>
    </tr>
    <tr>
      <td>Image Color</td>
      <td>Monochrome (Color sensor + ISP processing)</td>
    </tr>
    <tr>
      <td>Shutter type</td>
      <td>Rolling Shutter</td>
    </tr>
    <tr>
      <td>WDR/HDR</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="11">Lens</td>
      <td>Focus Mode</td>
      <td>Manual-Focus</td>
    </tr>
    <tr>
      <td>F(N) /Aperture</td>
      <td>2.0±10%</td>
    </tr>
    <tr>
      <td>Lens Filter</td>
      <td>Without a filter</td>
    </tr>
    <tr>
      <td>Focal Length</td>
      <td>3±5%</td>
    </tr>
    <tr>
      <td>TV DISTORTION</td>
      <td>&lt;20%</td>
    </tr>
    <tr>
      <td>CRA</td>
      <td>15.3°</td>
    </tr>
    <tr>
      <td>Lens Diameter</td>
      <td>M12</td>
    </tr>
    <tr>
      <td>Lens Seat Spacing</td>
      <td>20 mm</td>
    </tr>
    <tr>
      <td>FOV-D</td>
      <td>135°</td>
    </tr>
    <tr>
      <td>FOV-H</td>
      <td>111°</td>
    </tr>
    <tr>
      <td>FOV-V</td>
      <td>57.8°</td>
    </tr>
    <tr>
      <td rowspan="8">PCB</td>
      <td>Size</td>
      <td>32x32 mm</td>
    </tr>
    <tr>
      <td>Layers</td>
      <td>2 layers</td>
    </tr>
    <tr>
      <td>Mounting Holes</td>
      <td>4 counts, Diameter 2.2 mm</td>
    </tr>
    <tr>
      <td>Trigger</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Strobe Flash</td>
      <td>None</td>
    </tr>
    <tr>
      <td>Night vision</td>
      <td>Reserved</td>
    </tr>
    <tr>
      <td>Microphone</td>
      <td>None</td>
    </tr>
    <tr>
      <td>ESD/EMI</td>
      <td>Yes</td>
    </tr>
    <tr>
      <td rowspan="2">Interfaces</td>
      <td>Communication Interface</td>
      <td>USB 2.0 High-Speed</td>
    </tr>
    <tr>
      <td>Cable Length</td>
      <td>1 m</td>
    </tr>
    <tr>
      <td rowspan="8">Software</td>
      <td>Device Name</td>
      <td>U20CAM-IMX662-BW-S1</td>
    </tr>
    <tr>
      <td>VID/PID</td>
      <td>0x0BDA/0x636C</td>
    </tr>
    <tr>
      <td>Communication Standard</td>
      <td>UVC 1.0.0</td>
    </tr>
    <tr>
      <td>Supported format</td>
      <td>YUY2, MJPG</td>
    </tr>
    <tr>
      <td>Supported Resolution/Max Frame rate</td>
      <td>MJPG:<br>1920x1080 @60fps<br>1280x960 @60fps<br>1280x720 @60fps<br>1024x768 @60fps<br>960x540 @60fps<br>800x600 @60fps<br>640x480 @60fps<br>640x360 @60fps<br>352x288 @60fps<br>320x240 @60fps<br>YUYV:<br>1920x1080 @5fps<br>1280x960 @8fps<br>1280x720 @10fps<br>960x540 @20fps<br>800x600 @20fps<br>640x480 @30fps</td>
    </tr>
    <tr>
      <td>Auto Parameters</td>
      <td>White Balance (Manual Option)<br>Exposure (Manual Option)</td>
    </tr>
    <tr>
      <td>Controllable Parameters</td>
      <td>Brightness, Contrast, Hue, Saturation, Sharpness, Gamma, White Balance, Backlight Comp, Gain, Exposure, PowerLine Frequency, Low Light Compensation</td>
    </tr>
    <tr>
      <td>Support System</td>
      <td>Windows, Linux, macOS, Android</td>
    </tr>
  </tbody>
</table>

---

## Supplementary Notes and Open Issues

- Known limits: None
- Known Issues: None
- Note: The sensor is the color version of IMX662 (IMX662-AAQR-C, "-C" = Color). Monochrome output is achieved via on-board ISP processing — it is not a native monochrome sensor. This eliminates color noise and suits low-light surveillance and machine-vision applications.

---

## Related Repositories

| Resource | Link |
| :--- | :--- |
| Software | [UVC-Camera-Software](https://github.com/INNO-MAKER/UVC-Camera-Software) — how to use UVC cameras on different platforms |
| Troubleshooting | [UVC-Camera-Trouble-Shoot](https://github.com/INNO-MAKER/UVC-Camera-Trouble-Shoot) — common UVC camera issues and troubleshooting |
| Accessories | [UVC-Camera-Accessories](https://github.com/INNO-MAKER/UVC-Camera-Accessories) — cables, connectors and other accessories |
| Case | [U20CAM-CASE](https://github.com/INNO-MAKER/U20CAM-CASE) / [U20-CASE-3232-AAF](https://github.com/INNO-MAKER/U20-CASE-3232-AAF) — aluminum cases for 32x32mm cameras, M12 lens compatible |
| Selection Guide | [UVC-Camera-Models](https://github.com/INNO-MAKER/UVC-Camera-Models) — choose by interface, resolution, frame rate, focus type, WDR/HDR and low-light performance |

---

## Contact Us

| Channel | Contact |
| :--- | :--- |
| Web | [www.inno-maker.com](https://www.inno-maker.com) |
| Sales | `sales@inno-maker.com` |
| Support | `support@inno-maker.com` |

<br>

<p align="center">
  <a href="https://github.com/INNO-MAKER/Buy-From-Amazon"><img src="https://img.shields.io/badge/Shop%20on-Amazon-FF9900?style=for-the-badge" alt="Shop on Amazon"></a>
  &nbsp;&nbsp;
  <a href="https://www.inno-maker.com"><img src="https://img.shields.io/badge/Shop%20on-INNOMAKER-FF9900?style=for-the-badge" alt="Shop on INNOMAKER"></a>
</p>
