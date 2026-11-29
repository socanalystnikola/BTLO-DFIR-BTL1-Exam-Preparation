# Employee of the Year

**BTLO Challenge:** Employee of the Year

**Completion Date:** 21 September 2026

**Category:** Digital Forensics / Disk Forensics / File Carving

## Overview

This challenge focuses on recovering deleted or hidden files from a disk image. The investigation combines filesystem identification, partition analysis, file carving, metadata inspection, and extraction of embedded information.

The exercise demonstrates how forensic tools can recover files from unallocated or otherwise overlooked areas of a disk image.

## Evidence

| Evidence | Description |
|---|---|
| `recoverfiles.dd` | Disk image used during the investigation |
| Recovered GIF | Image containing the first challenge flag |
| Recovered PDF | Document containing metadata with an encoded value |
| Recovered DOCX | Office document recovered from the image |
| Recovered MP4 | Video file recovered during the investigation |

## Investigation Workflow

```mermaid
flowchart TD
    A["Disk image: recoverfiles.dd"] --> B["Identify partitions and filesystem"]
    B --> C["Locate filesystem at sector offset 2048"]
    C --> D["Inspect filesystem contents"]
    D --> E["Identify embedded file signatures"]
    E --> F["Carve GIF, PDF, DOCX and PNG"]
    F --> G["Extract and inspect recovered files"]
    G --> H["Review text and document metadata"]
    H --> I["Decode Base64 and URL-encoded values"]
    I --> J["Correlate recovered evidence and answers"]
```

## Tools Used

- `file` – identify file types
- `fdisk` and `mmls` – inspect partition layout
- `binwalk` – identify embedded file signatures
- `dd` – extract data from specific offsets
- `fls` – inspect filesystem entries
- `strings` and `grep` – search recovered data for readable text
- `7z` / `unzip` – inspect and extract archive contents
- `base64` – decode Base64-encoded data
- `printf` – decode URL-encoded values using shell utilities
- LibreOffice – inspect recovered Office documents and metadata

## Investigation Procedure

### 1. Initial disk image inspection

The original disk image was examined to identify its format and partition structure.

```bash
file recoverfiles.dd
fdisk -l recoverfiles.dd
mmls recoverfiles.dd
```

The filesystem was identified as EXT4. The partition begins at sector 2048, corresponding to a byte offset of 1,048,576.

### 2. Filesystem inspection

The filesystem contents were examined using Sleuth Kit utilities.

```bash
fls -o 2048 recoverfiles.dd
```

The offset is supplied in sectors, not bytes, when using the `-o` option in this command.

### 3. File signature identification

The disk image was scanned for embedded file signatures.

```bash
binwalk recoverfiles.dd
```

The following relevant file signatures and offsets were identified:

| File type | Offset |
|---|---:|
| GIF | 5,578,752 |
| PDF | 5,677,056 |
| DOCX / ZIP | 5,693,440 |
| PNG | 10,186,752 |

### 4. File carving

The identified files were extracted using `dd` and the corresponding offsets and sizes.

Example:

```bash
dd if=recoverfiles.dd of=recovered.gif bs=1 skip=5578752 count=<SIZE>
```

The exact extraction size must be determined from the file structure and surrounding data. The same approach was used for the other identified file types.

### 5. Recovered file analysis

Recovered files were inspected to identify embedded text, metadata, and encoded information.

The GIF contained readable text. The PDF metadata contained a URL-encoded value. The recovered Office document and other files were examined for relevant challenge evidence.

## Questions and Answers

### Q1 – What text is present in the recovered GIF?

**Answer:** `GoodJobDefender`

### Q2 – What is the first flag?

**Answer:** `FLAG1:WELOVEBTLO`

### Q3 – What is the second flag?

The Base64-encoded value was decoded to reveal the flag.

**Answer:** `FLAG2:ASOLIDDEFENDER`

### Q4 – What is the third flag?

The value recovered from the PDF metadata was URL-encoded and required decoding.

**Answer:** `FLAG3:@BLU3T3AM$0LDI3R`

### Q5 – What filesystem is used?

**Answer:** `ext4`

### Q6 – What is the original filename of the recovered MP4?

**Answer:** `SBTCertifications.mp4`

## Answer Summary

| Question | Finding |
|---|---|
| Q1 | `GoodJobDefender` |
| Q2 | `FLAG1:WELOVEBTLO` |
| Q3 | `FLAG2:ASOLIDDEFENDER` |
| Q4 | `FLAG3:@BLU3T3AM$0LDI3R` |
| Q5 | `ext4` |
| Q6 | `SBTCertifications.mp4` |

## Key Learning Points

- Disk images should be examined before attempting file recovery.
- Partition offsets must be calculated correctly before filesystem analysis.
- File signatures can reveal embedded files that are not immediately visible through normal filesystem browsing.
- File carving can recover content from disk image regions using known offsets and file structures.
- Recovered documents may contain useful metadata.
- Base64 and URL encoding are different mechanisms and must be decoded appropriately.
- A recovered file should be inspected and validated rather than identified solely by its extension.

## Conclusion

The challenge demonstrates a practical disk-forensics workflow involving partition analysis, EXT4 filesystem inspection, file signature identification, file carving, and metadata analysis.

The recovered artifacts provided the information needed to answer the challenge questions and demonstrate the value of combining filesystem-level investigation with file-carving techniques.