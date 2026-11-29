# Shiba Insider



## 1. Challenge Information



| Field | Details |

|---|---|

| Platform | Blue Team Labs Online |

| Challenge | Shiba Insider |

| Category | Network Analysis / Digital Forensics / OSINT |

| Difficulty | As specified by the platform |

| Completion Date | 16 September 2026 |



## 2. Overview



This investigation follows a sequence of evidence hidden across network traffic, an encrypted archive, image metadata, and steganographic content.



The objective was to analyze a PCAP file, recover an archive password, inspect extracted files, identify a steganographic technique, extract hidden data, and use the recovered identifier to locate a user profile.



## 3. Tools and Utilities



| Tool | Purpose |

|---|---|

| Wireshark | Network traffic inspection and TCP stream analysis |

| Base64 decoder | Decode HTTP Authorization data |

| Archive utility | Extract the password-protected ZIP archive |

| ExifTool | Inspect image metadata |

| Steghide | Extract hidden data from an image |

| Web browser | Review the identified user profile |



## 4. Investigation Objectives



\- Inspect network traffic for clues related to the archive password.

\- Decode authentication information found in an HTTP stream.

\- Extract and inspect the supplied archive.

\- Examine image metadata for steganography-related information.

\- Extract hidden content from the image.

\- Use the recovered identifier to identify the associated user profile.



## 5. Investigation Methodology



### 5.1 Network Traffic Analysis



The supplied PCAP file, `insider.pcap`, was opened in Wireshark.



The Follow TCP Stream feature was used to reconstruct the relevant communication. The server response contained the message:



```text

use your own password

```



This indicated that the archive password could be recovered from another piece of network evidence rather than directly from the response.



### 5.2 HTTP Authorization Analysis



The HTTP Authorization header contained a Base64-encoded value:



```text

ZmFrZWJsdWU6cmVkZm9yZXZlcg==

```



After Base64 decoding, the value was:



```text

fakeblue:redforever

```



The recovered password was used to access the protected archive.



### 5.3 Archive Extraction



The archive `file.zip` was extracted using the recovered password:



```text

redforever

```



The extracted archive contained:



```text

README.txt

```



The file indicated that no additional passwords were required.



\*\*Finding:\*\* No further archive password was necessary.



### 5.4 Image Metadata Analysis



ExifTool was used to inspect the metadata of the supplied image files.



The metadata of `ssdog1.jpeg` contained the following information:



```text

Technique: Steganography

```



This provided an indication that hidden data could be embedded in the image.



The metadata also identified the password required for the subsequent steganographic extraction:



```text

cheese on toast

```



### 5.5 Steganographic Extraction



Steghide was used to extract hidden content from `ssdog1.jpeg`:



```bash

steghide extract -sf ssdog1.jpeg

```



When prompted for a passphrase, the password field was left empty.



The extraction completed and produced:



```text

idInsider.txt

```



The extracted file contained the following identifier:



```text

0726ba878ea47de571777a

```



### 5.6 User Profile Identification



The recovered identifier was used to access the corresponding Blue Team Labs Online user profile.



Profile URL:



```text

https://blueteamlabs.online/home/user/0726ba878ea47de571777a

```



The identified profile name was:



```text

bluetiger

```



## 6. Questions and Answers



| # | Question | Answer |

|---|---|---|

| 1 | What message was found in the TCP stream? | `use your own password` |

| 2 | What password unlocks the archive? | `redforever` |

| 3 | Was another password required after extracting the archive? | No |

| 4 | Which tool was used to inspect file metadata? | `exiftool` |

| 5 | What technique was identified in the image metadata? | Steganography |

| 6 | Which tool was used to extract the hidden data? | `steghide` |

| 7 | What identifier was recovered from the image? | `0726ba878ea47de571777a` |

| 8 | What was the identified user profile name? | `bluetiger` |



## 7. Technical Findings



The investigation established the following sequence of findings:



1\. Network traffic contained a response instructing the investigator to use the appropriate password.

2\. An HTTP Authorization header contained Base64-encoded credentials.

3\. The decoded value revealed the archive password `redforever`.

4\. The extracted archive did not require an additional password.

5\. Image metadata identified steganography as the relevant technique and revealed the passphrase `cheese on toast`.

6\. Steghide extracted `idInsider.txt` from `ssdog1.jpeg` without requiring a passphrase.

7\. The extracted identifier led to the user profile `bluetiger`.



## 8. Investigation Flow



```mermaid

flowchart TD

&#x20;   A\["insider.pcap"] --> B\["Wireshark: Follow TCP Stream"]

&#x20;   B --> C\["HTTP Authorization Header"]

&#x20;   C --> D\["Base64 Decoding"]

&#x20;   D --> E\["Archive Password: redforever"]

&#x20;   E --> F\["Extract file.zip"]

&#x20;   F --> G\["Inspect README.txt"]

&#x20;   G --> H\["ExifTool: Analyze Image Metadata"]

&#x20;   H --> I\["Steganography Identified"]

&#x20;   I --> J\["Passphrase: cheese on toast"]

&#x20;   J --> K\["Steghide Extraction"]

&#x20;   K --> L\["idInsider.txt"]

&#x20;   L --> M\["Recovered User Identifier"]

&#x20;   M --> N\["BTLO User Profile"]

&#x20;   N --> O\["Profile: bluetiger"]

```



## 9. Key Lessons Learned



\- \*\*Network traffic analysis:\*\* Reconstructing TCP streams can reveal information that is not immediately visible in individual packets.

\- \*\*Base64 decoding:\*\* Encoded HTTP header values can contain useful authentication information.

\- \*\*Archive analysis:\*\* Password-protected archives may contain additional clues that guide the next investigation step.

\- \*\*Metadata inspection:\*\* ExifTool can reveal metadata fields that identify the presence of hidden content or provide extraction clues.

\- \*\*Steganography:\*\* Steghide can extract embedded data from supported file formats when the correct extraction parameters are used.

\- \*\*OSINT correlation:\*\* A recovered identifier can be used to locate and correlate a publicly accessible user profile.



## 10. Neutral Analysis Approach



The investigation followed an evidence-driven workflow:



| Analysis Stage | Method | Objective |

|---|---|---|

| Network analysis | Wireshark TCP stream inspection | Identify relevant communication |

| Header analysis | Base64 decoding | Recover embedded credentials |

| Archive analysis | ZIP extraction | Inspect extracted content |

| Metadata analysis | ExifTool | Identify steganographic clues |

| Data extraction | Steghide | Recover hidden information |

| OSINT correlation | Profile lookup | Identify the associated user |



Each step was based on evidence recovered during the preceding stage rather than assuming the final answer in advance.



## 11. Conclusion



The Shiba Insider investigation demonstrated how network traffic analysis, encoded authentication data, archive inspection, metadata analysis, steganography, and OSINT can be combined to reconstruct an investigation.



The key evidence chain began with the PCAP file, revealed the archive password through Base64 decoding, identified steganography through image metadata, and concluded with the extraction of a user identifier that led to the `bluetiger` profile.


