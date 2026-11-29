# Spectrum



## 1. Challenge Information



| Field | Details |

|---|---|

| Platform | Blue Team Labs Online |

| Challenge | Spectrum |

| Category | Digital Forensics / Steganography |

| Completion Date | 16 September 2026 |



## 2. Overview



This investigation focuses on recovering information from a disk image containing a password-protected archive, audio files, image metadata, and concealed information.



The analysis combines filesystem examination, password recovery, metadata inspection, audio steganography, Base58 decoding, and spectrogram analysis to identify a meeting time and geographic location.



## 3. Tools and Utilities



| Tool | Purpose |

|---|---|

| `mount` | Mount the disk image in read-only mode |

| `fcrackzip` | Recover the ZIP archive password |

| `unzip` | Extract archive contents |

| `ExifTool` | Inspect image metadata |

| `Stegseek` | Extract hidden data from supported files |

| CyberChef | Decode Base58 and transform extracted text |

| Audacity | Analyze audio spectrograms |

| Google Maps | Identify a location from geographic coordinates |



## 4. Investigation Objectives



\- Mount and inspect the supplied disk image.

\- Identify and recover the password for the protected ZIP archive.

\- Extract and inspect the audio files.

\- Analyze image metadata for additional extraction clues.

\- Recover concealed information from an audio file.

\- Decode the recovered string to identify the meeting time.

\- Analyze the audio spectrogram to recover geographic coordinates.

\- Correlate the coordinates with a real-world location.



## 5. Investigation Methodology



### 5.1 Disk Image Preparation



The supplied disk image, `image.dd`, was mounted in read-only mode:



```bash

sudo mkdir /mnt/spectrum

sudo mount -o loop,ro image.dd /mnt/spectrum

cd /mnt/spectrum

ls -la

```



The filesystem contained:



```text

noise\_samples.zip

photos/

```



The read-only mount preserved the original evidence during examination.



### 5.2 ZIP Archive Password Recovery



The archive was copied to the Downloads directory:



```bash

cp /mnt/spectrum/noise\_samples.zip \~/Downloads/

cd \~/Downloads

```



The `fcrackzip` utility was used to perform a brute-force password search:



```bash

fcrackzip -b -c aA1 -l 1-8 -u noise\_samples.zip

```



The recovered archive password was:



```text

garfield

```



The archive was extracted:



```bash

unzip noise\_samples.zip

```



The extracted audio files were:



```text

brown.wav

location.wav

wahwah.wav

white.wav

```



### 5.3 Image Metadata Analysis



ExifTool was used to inspect metadata across the available JPEG images:



```bash

exiftool \*.jpg \*.jpeg | grep -i -E "artist|comment|password"

```



The metadata of `london\_bridge.jpeg` contained the following clue:



```text

Artist : steghide password: cheese on toast

```



This revealed the passphrase required for the subsequent steganographic extraction.



### 5.4 Audio Steganography Extraction



Stegseek was used to extract hidden content from `white.wav` with the recovered passphrase:



```bash

stegseek --extract -sf white.wav -p "cheese on toast"

```



The extraction produced:



```text

stardate.txt

```



The contents were inspected:



```bash

cat stardate.txt

```



Recovered value:



```text

56inrkS7AcAXatqrFM

```



### 5.5 Base58 Decoding and Meeting Time Recovery



The recovered string was submitted to CyberChef.



The following transformations were applied:



1\. From Base58.

2\. Remove non-alphabet characters.



The resulting text was:



```text

15:01:00 emit

```



The components required reversal:



\- `emit` reversed becomes `time`.

\- `15:01:00` reversed becomes `00:10:51`.



The recovered meeting time was:



```text

00:10:51

```



### 5.6 Spectrogram Analysis



The `white.wav` audio file was opened in Audacity.



The track display was changed to Spectrogram. The spectrogram preferences were configured as follows:



| Setting | Value |

|---|---|

| Window Size | 2048 |

| Scale | Logarithmic |



The spectrogram revealed the following text:



```text

MEET : 51.505278 0.055278

```



These values represented the geographic coordinates used in the next investigation stage.



### 5.7 Geolocation Analysis



The recovered coordinates were entered into Google Maps:



```text

51.505278, 0.055278

```



The location was identified as:



```text

London City Airport

```



## 6. Questions and Answers



| # | Question | Answer |

|---|---|---|

| 1 | What is the meeting time? | `00:10:51` |

| 2 | What coordinates are displayed in the spectrogram? | `51.505278, 0.055278` |

| 3 | What location corresponds to the coordinates? | London City Airport |



## 7. Technical Findings



The investigation established the following evidence chain:



1\. The disk image contained a password-protected ZIP archive and a photos directory.

2\. Brute-force analysis recovered the ZIP password `garfield`.

3\. The archive contained four WAV audio files.

4\. Image metadata revealed the Steghide passphrase `cheese on toast`.

5\. Stegseek extracted `stardate.txt` from `white.wav`.

6\. Base58 decoding and text reversal revealed the meeting time `00:10:51`.

7\. Spectrogram analysis revealed coordinates `51.505278, 0.055278`.

8\. Geolocation analysis identified London City Airport.



## 8. Investigation Flow



```mermaid

flowchart TD

&#x20;   A\["image.dd"] --> B\["Read-only Mount"]

&#x20;   B --> C\["noise\_samples.zip"]

&#x20;   C --> D\["fcrackzip"]

&#x20;   D --> E\["Password: garfield"]

&#x20;   E --> F\["Extract WAV Files"]

&#x20;   F --> G\["Image Metadata Analysis"]

&#x20;   G --> H\["Passphrase: cheese on toast"]

&#x20;   H --> I\["Stegseek: white.wav"]

&#x20;   I --> J\["stardate.txt"]

&#x20;   J --> K\["Base58 Decoding"]

&#x20;   K --> L\["Reverse Extracted Components"]

&#x20;   L --> M\["Meeting Time: 00:10:51"]

&#x20;   F --> N\["Audacity Spectrogram"]

&#x20;   N --> O\["Coordinates: 51.505278, 0.055278"]

&#x20;   O --> P\["Google Maps"]

&#x20;   P --> Q\["London City Airport"]

```



## 9. Key Lessons Learned



\- \*\*Disk image examination:\*\* Mounting evidence in read-only mode helps preserve its original state.

\- \*\*Password recovery:\*\* `fcrackzip` can test candidate passwords against protected ZIP archives.

\- \*\*Metadata analysis:\*\* Image metadata can contain useful clues, including passwords and references to other tools.

\- \*\*Audio steganography:\*\* Hidden information can be embedded in audio files and extracted with specialized utilities.

\- \*\*Data decoding:\*\* Base58 decoding and subsequent string transformations can reveal meaningful information.

\- \*\*Spectrogram analysis:\*\* Audio spectrograms can expose text and other patterns that are not apparent during normal playback.

\- \*\*Geolocation:\*\* Geographic coordinates can be correlated with real-world locations using mapping services.



## 10. Neutral Analysis Approach



| Analysis Stage | Method | Objective |

|---|---|---|

| Disk examination | Read-only mounting | Inspect evidence safely |

| Archive analysis | `fcrackzip` | Recover the archive password |

| Metadata inspection | ExifTool | Identify additional clues |

| Steganography | Stegseek | Extract concealed information |

| Data decoding | CyberChef | Transform encoded content |

| Audio analysis | Audacity | Reveal spectrogram information |

| Geolocation | Google Maps | Identify the meeting location |



The investigation followed the available evidence progressively. Each recovered artifact provided information needed for the next analytical step.



## 11. Conclusion



The Spectrum challenge demonstrated how disk image examination, password recovery, metadata inspection, audio steganography, data decoding, and spectrogram analysis can be combined in a digital forensics investigation.



The recovered artifacts revealed the meeting time as `00:10:51` and the geographic coordinates `51.505278, 0.055278`, which correspond to London City Airport.


