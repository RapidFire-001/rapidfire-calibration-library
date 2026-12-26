# RapidFire Calibration Library

**Windows 10 and 11 · Public edition 1.0.0 · .NET Framework 4.8 or later**

> [!WARNING]
> **Microsoft Edge download notice**
>
> **If Edge or your antivirus reports a virus or names a threat, do not run the file.** Leave protection enabled. [Report the warning](https://github.com/RapidFire-001/rapidfire-calibration-library/issues) with the exact message, file name and release version. Omit personal details and vehicle data.
>
> RapidFire Calibration Library 1.0.0 is unsigned. A message such as “isn’t commonly downloaded” refers to download reputation. A matching SHA-256 confirms the file matches this release but cannot establish that it is safe. [Microsoft’s SmartScreen guidance](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation)

Find a BIN by operating system, see which XDFs could go with it and open the original folder in Explorer. RapidFire starts empty and indexes the files you choose on your own computer.

[**Windows ZIP with licence**](https://github.com/RapidFire-001/rapidfire-calibration-library/releases/download/v1.0.0/RapidFire-Calibration-Library-with-licence.zip) · [**Read the illustrated handbook**](RapidFire-Calibration-Library-Guide.pdf) · [Release and checksums](https://github.com/RapidFire-001/rapidfire-calibration-library/releases/tag/v1.0.0)

[Application licence](LICENSE.txt) · Free for **personal, private, non-commercial use only**. Business use requires separate written permission from Rapid Fire. Third-party licences and your rights in your own files remain unchanged.

![RapidFire with three example BINs sharing one OS and two available definitions](main.png)

*The screenshots use fictional examples. The ZIP contains the app, the handbook and the licence. No calibration or definition files are supplied.*

## Start with your own files

1. Download the Windows ZIP and compare its SHA-256 with [the published checksums](SHA256SUMS.txt). Extract it to a permanent folder and open **RapidFire-Calibration-Library.exe**. The executable is unsigned. The [standalone EXE](https://github.com/RapidFire-001/rapidfire-calibration-library/releases/download/v1.0.0/RapidFire-Calibration-Library.exe) is also available.
2. Choose **+ Link folder** to index a collection, or **+ Add files** for individual files. Use **Refresh** after adding files to a linked folder.
3. Search for an OS, calibration ID, vehicle, controller, VIN or filename. A green OS comes from a BIN. A grey reference comes from the filename.
4. Click a green OS number to compare the files that share it. Double-click a vehicle or file name to locate the original.

## Find a definition for an OS

Select **XDFs** in the top bar and use **Open folder** to add your own definitions, then **Refresh list**. The **XDF** column beside **Format** shows how many available definitions are linked or suggested for that BIN's embedded OS. Click the count to see them. A dash means there is no available match or no embedded OS.

![XDF browser with one linked definition and one suggestion for an example OS](definitions.png)

**Suggested** means the OS number appeared in the definition's name or title. Check the definition and layout in TunerPro before using **Link to OS**. An OS number alone cannot establish compatibility. **Show file** locates the XDF in Explorer. **Remove link** keeps the file.

## Understand the factory check

On a supported full 2 MiB GM E38 BIN, choose **Check file**, then **Compare SPS**. Look up each part number yourself in SPS. Enter the corresponding reference CVNs and save them. The app compares each saved value with the stored and locally calculated value for that segment.

| Result | Meaning |
| --- | --- |
| Factory calibration match | All six segment values agree with the confirmed references you supplied. |
| Candidate | Partial or provisional evidence. The file remains unverified. |
| CVN differs | A calculated value disagrees with the stored or confirmed value. Review the segment before drawing conclusions. |
| Unverified | Evidence is missing or the layout is unsupported. This does not establish that the file has been modified. |

**Save verified** rechecks a complete match before saving a separate copy. A match depends on the accuracy of the references. It cannot establish a file's history, a vehicle's original combination of segments or suitability for a vehicle.

Other supported GM layouts include P01, P59, P12 family, T42 and T43, with identification only. The library also indexes HPT, HTT, CTZ, CTD, COZ and TUN files by file information. See the handbook for coverage, recovery steps and troubleshooting.

## Privacy and credits

The public edition stores its index, favourites and links locally. Keep your index and backups private because file paths may contain VINs. Opening SPS launches a browser for manual lookup. RapidFire makes no automated SPS requests and does not program a controller. No vehicle files, XDFs, private database, saved factory references or external checking tools are supplied.

Thanks to the PCMhacking community and Universal Patcher contributors for published format information. The E38 reader uses an independent implementation based on documented [E38 layout information](https://github.com/joukoy/UniversalPatcher/blob/f49d4dd11992027fb7fe99522efcda05e9b0a7e5/XML/Platforms/E38/e38.xml) and [CRC-16/ARC](https://reveng.sourceforge.io/crc-catalogue/16.htm#crc.cat.crc-16-arc). Rapid Fire is independent of the vehicle manufacturers and tool vendors named here.

© 2026 Rapid Fire. All rights reserved.
