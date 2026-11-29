# Veriarty



## 1. Challenge Information



| Field | Details |

|---|---|

| Platform | Blue Team Labs Online |

| Challenge | Veriarty |

| Category | Digital Forensics / Cryptography / Steganography |

| Completion Date | 21 September 2026 |



## 2. Overview



This investigation focuses on identifying and accessing an encrypted VeraCrypt container, recovering its password through password-cracking techniques, and examining the decrypted contents for hidden information.



The investigation combines file identification, hash analysis, wordlist-based password recovery, encrypted container mounting, GPG decryption, hidden-file inspection, hexadecimal and Base64 decoding, and visual analysis of a binary clock.



The final objective is to correlate the recovered evidence and determine the meeting location and time.



## 3. Tools and Utilities



| Tool | Purpose |

|---|---|

| `file` | Identify the encrypted container format |

| `hashid` | Identify possible hash formats and Hashcat modes |

| `hashcat` | Perform wordlist-based password recovery |

| `dd` | Extract the encrypted container header |

| VeraCrypt | Mount and access the encrypted container |

| GPG | Import a private key and decrypt an encrypted email |

| CyberChef | Decode hexadecimal and Base64 data |

| File manager / terminal | Inspect files, including hidden files |

| Image viewer | Examine the binary clock image |



## 4. Investigation Objectives



\- Inspect the initial evidence and identify the encrypted container.

\- Determine the relevant Hashcat mode.

\- Recover the container password using the supplied wordlist.

\- Mount the VeraCrypt container and inspect its contents.

\- Import the supplied GPG key and decrypt the email.

\- Identify the meeting location from the recovered evidence.

\- Decode hidden information and determine the meeting time.

\- Correlate the findings to establish the final answers.



## 5. Investigation Methodology



### 5.1 Initial Evidence Inspection



The investigation began by navigating to the evidence directory and inspecting the initial instructions:



```bash

cd \~/Downloads/evidence

cat "README First.txt"

```



The encrypted container was identified as:



```text

container.vc

```



Its file type was examined:



```bash

file container.vc

```



The available wordlist directory was also inspected:



```bash

ls -la wordlist

file wordlist

```



### 5.2 Hashcat Mode Identification



The encrypted container was analyzed to identify possible hash formats and corresponding Hashcat modes:



```bash

hashid -m container.vc

hashid -m -e container.vc

```



The investigation identified Hashcat mode `13752` as the recorded answer for the challenge.



The analysis notes also included mode `13751` as an alternative candidate during the identification process. The applicable mode depends on the encrypted container parameters, so the identified format should be validated against the extracted header and actual cracking output.



### 5.3 Header Extraction and Password Recovery



The first 512 bytes of the encrypted container were extracted into a separate file:



```bash

dd if=container.vc of=header.vc bs=512 count=1

```



The extracted header was then used as input for a dictionary-based password recovery attempt.



The candidate modes documented during the investigation were:



```bash

hashcat -m 13751 -a 0 header.vc wordlist

hashcat -m 13752 -a 0 header.vc wordlist

```



The recovered container password recorded for the challenge was:



```text

jamie

```



### 5.4 VeraCrypt Container Access



A mount point was prepared for the encrypted container:



```bash

sudo mkdir -p /mnt/veracrypt

```



The container was mounted using VeraCrypt:



```bash

veracrypt -t container.vc /mnt/veracrypt --password jamie

```



VeraCrypt may request additional parameters, including PIM. These should be supplied according to the container configuration; an unspecified value should not be guessed.



After successful mounting, the decrypted filesystem could be inspected:



```bash

ls -la /mnt/veracrypt

```



The investigation identified the following relevant files:



```text

email.eml.gpg

secret.key

```



### 5.5 GPG Key Import and Email Decryption



The supplied secret key was imported into GPG:



```bash

gpg --import /mnt/veracrypt/secret.key

```



The encrypted email was decrypted into a readable file:



```bash

gpg -d -o /mnt/veracrypt/email.eml /mnt/veracrypt/email.eml.gpg

```



The recovered email was inspected:



```bash

cat /mnt/veracrypt/email.eml

```



The message contained a clue referring to the meeting location and the identity associated with the investigation.



The answer to the question about Moriarty's general was:



```text

Sherlock

```



### 5.6 Hidden File Inspection and Location Recovery



The decrypted container was inspected for hidden files:



```bash

ls -la /mnt/veracrypt

```



Hidden files can also be displayed in the graphical file manager using `Ctrl+H`.



The relevant file was:



```text

POA.txt

```



Its contents were inspected:



```bash

cat /mnt/veracrypt/POA.txt

```



The recovered data was encoded. CyberChef was used to apply the following operations in sequence:



1\. From Hex

2\. From Base64



The decoded information identified the meeting location as:



```text

Central Perk, Piccadilly Circus

```



### 5.7 Meeting Time Analysis



An additional image in the decrypted container contained a binary clock:



```text

Decode Me.jpg

```



The image was opened for visual inspection:



```bash

eog "/mnt/veracrypt/Decode Me.jpg"

```



The binary clock representation was interpreted to recover the meeting time:



```text

5th November, 16:35

```



## 6. Questions and Answers



| # | Question | Answer |

|---|---|---|

| 1 | What is the Hashcat mode? | `13752` |

| 2 | What is the password? | `jamie` |

| 3 | Who is Moriarty's general? | Sherlock |

| 4 | Where is the meeting? | Central Perk, Piccadilly Circus |

| 5 | When is the meeting? | 5th November, 16:35 |



## 7. Technical Findings



The investigation established the following evidence chain:



1\. The initial instructions identified `container.vc` as the primary encrypted evidence.

2\. Hash identification and header extraction provided the basis for selecting a Hashcat mode.

3\. The recovered password `jamie` enabled access to the VeraCrypt container.

4\. The container contained an encrypted email and a GPG secret key.

5\. GPG decryption exposed additional investigation information.

6\. Hidden-file inspection identified `POA.txt`.

7\. Hexadecimal and Base64 decoding revealed the meeting location.

8\. Visual analysis of `Decode Me.jpg` revealed the meeting time.



The final findings were \*\*Central Perk, Piccadilly Circus\*\*, with the meeting scheduled for \*\*5th November at 16:35\*\*.



## 8. Investigation Flow



```mermaid

flowchart TD

&#x20;   A\["Initial Evidence"] --> B\["container.vc"]

&#x20;   B --> C\["Identify Hash Format"]

&#x20;   C --> D\["Extract 512-byte Header"]

&#x20;   D --> E\["Hashcat Dictionary Attack"]

&#x20;   E --> F\["Password: jamie"]

&#x20;   F --> G\["Mount VeraCrypt Container"]

&#x20;   G --> H\["email.eml.gpg"]

&#x20;   G --> I\["secret.key"]

&#x20;   I --> J\["Import GPG Key"]

&#x20;   H --> K\["Decrypt Email"]

&#x20;   J --> K

&#x20;   K --> L\["Additional Investigation Clues"]

&#x20;   G --> M\["Inspect Hidden Files"]

&#x20;   M --> N\["POA.txt"]

&#x20;   N --> O\["Hexadecimal and Base64 Decoding"]

&#x20;   O --> P\["Central Perk, Piccadilly Circus"]

&#x20;   G --> Q\["Decode Me.jpg"]

&#x20;   Q --> R\["Binary Clock Analysis"]

&#x20;   R --> S\["5th November, 16:35"]

```



## 9. Key Lessons Learned



\- \*\*Encrypted container analysis:\*\* VeraCrypt containers can be investigated by identifying their format and examining the encrypted header.

\- \*\*Password recovery:\*\* Hashcat can perform dictionary-based password recovery when the correct hash format and input data are supplied.

\- \*\*Evidence validation:\*\* Candidate hash modes should be validated against the actual container parameters and cracking results.

\- \*\*Encrypted email analysis:\*\* GPG can be used to import supplied keys and decrypt protected email evidence.

\- \*\*Hidden-file discovery:\*\* Files that are not immediately visible during normal directory listing may contain important investigation clues.

\- \*\*Data decoding:\*\* Hexadecimal and Base64 transformations can reveal information concealed in encoded text.

\- \*\*Visual steganographic clues:\*\* Images can contain information that requires visual interpretation rather than conventional text extraction.



## 10. Neutral Analysis Approach



| Analysis Stage | Method | Objective |

|---|---|---|

| Initial inspection | `file`, `ls`, `cat` | Identify evidence and instructions |

| Hash identification | `hashid` | Determine possible Hashcat modes |

| Header extraction | `dd` | Prepare encrypted header data |

| Password recovery | Hashcat | Recover the container password |

| Container analysis | VeraCrypt | Access encrypted files |

| Email investigation | GPG | Decrypt and inspect email evidence |

| Hidden data analysis | `ls -la`, CyberChef | Locate and decode additional clues |

| Visual analysis | Image viewer | Interpret the binary clock |



The investigation followed a progressive evidence-based approach. Each stage used information recovered from the previous stage to guide the next analysis step.



## 11. Conclusion



The Veriarty investigation demonstrated a multi-stage digital forensics workflow involving encrypted containers, password recovery, GPG decryption, hidden files, encoded text, and visual data interpretation.



The encrypted VeraCrypt container was accessed using the recovered password `jamie`. Examination of its contents revealed an encrypted email, a GPG key, and additional evidence files. Further decoding and image analysis established the meeting location as \*\*Central Perk, Piccadilly Circus\*\*, and the meeting time as \*\*5th November, 16:35\*\*.



The challenge highlights the importance of combining cryptographic analysis, filesystem inspection, data decoding, and visual investigation when examining complex digital evidence.



After completing the investigation, the VeraCrypt container should be unmounted:



```bash

veracrypt -d /mnt/veracrypt

```


