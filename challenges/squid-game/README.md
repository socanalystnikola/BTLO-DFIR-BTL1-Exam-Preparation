# Squid Game - Multi-Layer Steganography

## 1. Challenge Information

| Field | Details |
|---|---|
| Platform | Blue Team Labs Online (BTLO) |
| Category | Digital Forensics / Steganography |
| Environment | Linux |
| Completion Date | 21 September 2026 |
| Training Context | BTL1 preparation |

## 2. Overview

This investigation focuses on recovering hidden information from an invitation image through a multi-stage steganography analysis.

The challenge combines file identification, metadata inspection, online research, hidden-file extraction, image-layer analysis, RGB pixel inspection, and ASCII decoding.

The investigation begins with an invitation card image and continues through several complementary techniques to recover the final flag.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| `file` | Identify file type and format |
| ExifTool | Inspect image metadata |
| Steghide | Extract hidden files from supported image formats |
| Stegsolve | Analyze image layers, colour channels, and Gray Bits |
| PixSpy | Inspect RGB values of individual pixels |
| dCode | Decode numeric ASCII values into readable text |

## 4. Investigation Objectives

The investigation aimed to:

- Identify the phone number displayed on the invitation card.
- Extract the hidden file embedded in the invitation image.
- Discover the hint concealed in the extracted image.
- Analyze red-channel pixel values.
- Decode the extracted numeric values into ASCII characters.
- Recover the final challenge flag.

## 5. Investigation Methodology

### 5.1 File Identification and Metadata Inspection

The initial analysis focused on identifying the invitation image and examining its metadata.

```bash
cd ~/Downloads
file "Invitation Card.jpg"
exiftool "Invitation Card.jpg"
```

The `file` command identifies the file format, while ExifTool provides information about the image and its metadata.

### 5.2 Invitation Phone Number Identification

The phone number was not recovered through conventional image metadata analysis.

Online research related to the Squid Game invitation card was required to identify the number.

**Identified phone number:**

`86504006`

This value was subsequently used as the Steghide passphrase.

### 5.3 Hidden File Extraction

Steghide was used to extract the hidden content from the invitation image.

```bash
steghide extract -sf "Invitation Card.jpg"
```

When prompted for a passphrase, the identified phone number was entered:

`86504006`

**Extracted file:** `Dalgona.png`

The extracted PNG file was used as the input for the next stages of the investigation.

### 5.4 Image-Layer Analysis with Stegsolve

Stegsolve was used to inspect the extracted image and examine its different visual layers.

Download Stegsolve:

```bash
wget http://www.caesum.com/handbook/Stegsolve.jar
```

Alternative download location:

```bash
wget https://github.com/zardus/ctf-tools/raw/master/stegsolve/stegsolve.jar -O Stegsolve.jar
```

Launch the application:

```bash
java -jar Stegsolve.jar
```

Open `Dalgona.png` through the application interface:

1. Select File -> Open.
2. Open `Dalgona.png`.
3. Navigate through the available image layers.
4. Inspect the Gray Bits layers.

The analysis revealed the hidden hint:

`Red Pixel`

This hint indicated that the next stage should focus on the red channel of individual image pixels.

### 5.5 RGB Pixel Analysis

PixSpy was used to inspect individual pixels in `Dalgona.png`.

The analysis focused on the red-channel values (R).

Procedure:

1. Open PixSpy.
2. Upload `Dalgona.png`.
3. Inspect the relevant red pixels.
4. Record their R-channel values.
5. Use the collected numeric values for ASCII decoding.

The red-channel values represented numeric ASCII character codes.

### 5.6 ASCII Decoding

The collected values were entered into the dCode ASCII decoder.

Tool:

https://www.dcode.fr/ascii-code

The numeric values were converted into readable characters, revealing the final flag:

`SBT{S4v3_My4nm4r_Guy5}`

## 6. Questions and Answers

| Question | Answer |
|---|---|
| Q1 - What is the phone number on the invitation card in Squid Game? | `86504006` |
| Q2 - Can you extract something from the invitation card file? What is the name of the file? | `Dalgona.png` |
| Q3 - What hint text can be discovered in the final file? | `Red Pixel` |
| Q4 - What is the final flag? | `SBT{S4v3_My4nm4r_Guy5}` |

## 7. Technical Findings

| Stage | Technique | Result |
|---|---|---|
| Initial inspection | `file` and ExifTool | Invitation image identified and metadata inspected |
| Online research | Invitation phone number lookup | `86504006` |
| Steganography extraction | Steghide | `Dalgona.png` |
| Image-layer analysis | Stegsolve - Gray Bits | `Red Pixel` |
| Pixel analysis | PixSpy - Red channel | Numeric RGB values collected |
| Data decoding | dCode ASCII decoder | Final flag recovered |

### 7.1 Key Indicators and Patterns

| Indicator | Description | Result |
|---|---|---|
| Extraction command | `steghide extract -sf` | Hidden-file extraction |
| Input image | `Invitation Card.jpg` | Original invitation image |
| Extracted file | `Dalgona.png` | Hidden PNG file |
| Stegsolve layer | Gray Bits | Revealed hidden hint |
| Hidden hint | `Red Pixel` | Directed further pixel analysis |
| RGB channel | Red (R) | Numeric values used for decoding |
| ASCII example | `83, 66, 84` | `SBT` |
| Flag format | Blue Team Labs Online | `SBT{...}` |

## 8. Investigation Flow

The following diagram illustrates the complete analysis process, from initial image inspection to final flag recovery.

```mermaid
flowchart TD
    A["Invitation Card.jpg"] --> B["File Identification"]
    B --> C["ExifTool Metadata Inspection"]
    C --> D["Online Research"]
    D --> E["Phone Number: 86504006"]
    E --> F["Steghide Extraction"]
    F --> G["Dalgona.png"]
    G --> H["Stegsolve Image-Layer Analysis"]
    H --> I["Gray Bits Layer"]
    I --> J["Hidden Hint: Red Pixel"]
    J --> K["PixSpy Pixel Inspection"]
    K --> L["Extract Red-Channel Values"]
    L --> M["dCode ASCII Decoding"]
    M --> N["Recover Final Flag"]
    N --> O["SBT{S4v3_My4nm4r_Guy5}"]
```

## 9. Key Lessons Learned

### 9.1 Steganography and Passphrases

Steghide can extract hidden data from supported image formats when the correct passphrase is supplied.

The passphrase may be discovered through contextual research rather than direct technical inspection.

### 9.2 Image-Layer Analysis

Stegsolve provides visual access to different image layers and colour-channel representations.

The Gray Bits inspection revealed information that was not apparent in the original image.

### 9.3 RGB Pixel Analysis

An image contains separate Red, Green, and Blue channel values.

Individual channel values can encode numeric information that may represent ASCII characters.

### 9.4 Multi-Stage Steganography

The challenge demonstrated how multiple techniques can be combined:

- Hidden-file extraction.
- Image-layer inspection.
- RGB pixel analysis.
- ASCII decoding.

Each stage provided information required to continue the investigation.

### 9.5 Open-Source Intelligence

Not every investigation result can be obtained directly from the supplied evidence.

Online research was necessary to identify the invitation phone number, which then enabled the extraction stage.

## 10. Neutral Analysis Approach

| Technique | Example | Purpose |
|---|---|---|
| File identification | `file "Invitation Card.jpg"` | Identify the image format |
| Metadata inspection | `exiftool "Invitation Card.jpg"` | Examine available metadata |
| Hidden-data extraction | `steghide extract -sf "Invitation Card.jpg"` | Test for embedded content |
| Image-layer analysis | `java -jar Stegsolve.jar` | Inspect image layers without assuming where data is hidden |
| Pixel inspection | PixSpy | Examine individual RGB values |
| ASCII decoding | dCode ASCII decoder | Convert numeric values into readable characters |

## 11. Conclusion

The investigation successfully recovered the hidden information embedded in the Squid Game invitation image.

Online research identified the phone number `86504006`, which was used as the Steghide passphrase to extract `Dalgona.png`.

Further analysis in Stegsolve revealed the hint `Red Pixel` in the Gray Bits layer. This directed the investigation toward red-channel pixel values, which were collected using PixSpy and decoded using an ASCII decoder.

The final recovered flag was:

`SBT{S4v3_My4nm4r_Guy5}`

This challenge demonstrates the value of combining contextual research, steganography extraction, image-layer analysis, pixel inspection, and data decoding during a digital forensics investigation.