# The Planet's Prestige



## 1. Challenge Information



| Field | Details |

|---|---|

| Challenge | The Planet's Prestige |

| Category | Email Analysis / Phishing Investigation |

| Platform | Blue Team Labs Online |

| Completion Date | 18 September 2026 |

| Environment | Linux |



## 2. Overview



The Planet's Prestige is an email-based investigation involving a suspicious message containing a disguised attachment and multiple embedded clues.



The investigation focuses on examining email headers, extracting and identifying an attachment, inspecting document metadata, and recovering hidden information from an Excel workbook.



The objective is to reconstruct the investigation trail and identify the malicious actor's email infrastructure, the actual attachment format, the actor's name, the referenced location, and a probable command-and-control (C\&C) domain.



## 3. Tools Used



| Tool | Purpose |

|---|---|

| grep | Searching email headers and extracting domains |

| sed | Extracting Base64-encoded attachment content |

| base64 | Decoding Base64 data |

| file | Identifying the actual file format |

| exiftool | Inspecting file metadata, including PDF author information |

| unzip | Extracting ZIP archives and Excel workbook contents |

| pdftotext | Extracting readable text from PDF documents |

| strings | Searching files for readable strings |

| CyberChef | Alternative method for Base64 decoding |



## 4. Investigation Objectives



The investigation was structured around the following objectives:



1\. Identify the email service used by the malicious actor.

2\. Extract the Reply-To email address.

3\. Determine the actual file type of the received attachment.

4\. Identify the malicious actor using document metadata.

5\. Recover the location referenced in the investigation artifacts.

6\. Identify a probable C\&C domain by examining the email domains and their context.



## 5. Investigation Methodology



### 5.1. Evidence Preparation



The investigation began by locating the suspicious email message.



```bash

cd \~/Downloads

ls -la "A Hope to CoCanDa.eml"

```



The email file was approximately 50 KB and was initially provided inside a password-protected archive.



The archive password was:



```text

btlo

```



The extracted email message was used as the primary source of evidence.



### 5.2. Email Header Analysis



The first stage focused on identifying the email service and the Reply-To address.



\*\*Question 1: What is the email service used by the malicious actor?\*\*



The Received headers were examined:



```bash

grep -i "Received" "A Hope to CoCanDa.eml" | head -5

```



Relevant output:



```text

Received: from localhost (emkei.cz. \[93.99.104.210])

Received-SPF: fail (google.com: domain of billjobs@microapple.com does not designate 93.99.104.210 as permitted sender) client-ip=93.99.104.210;

```



The Received header references `emkei.cz` as the sending service.



\*\*Answer: `emkei.cz`\*\*



The SPF failure indicates that the connecting IP address was not authorized by the sender domain's SPF policy. This is an important authentication finding when assessing the message's legitimacy.



\*\*Question 2: What is the Reply-To email address?\*\*



The Reply-To header was extracted:



```bash

grep -i "Reply-To" "A Hope to CoCanDa.eml"

```



Relevant output:



```text

Reply-To: negeja3921@pashter.com

```



\*\*Answer: `negeja3921@pashter.com`\*\*



The Reply-To field specifies the address to which replies are directed. It differs from the displayed sender identity and is therefore relevant when investigating potentially deceptive email communication.



### 5.3. Attachment Extraction and Identification



\*\*Question 3: What is the filetype of the received attachment which helped to continue the investigation?\*\*



The email structure was inspected to identify the attachment and its encoding:



```bash

grep -n "Content-Transfer-Encoding\\|Content-Disposition\\|filename" "A Hope to CoCanDa.eml"

```



Relevant output:



```text

68: Content-Transfer-Encoding: base64

69: Content-Disposition: attachment; filename="PuzzleToCoCanDa.pdf"

```



Although the attachment was named `PuzzleToCoCanDa.pdf`, its content was Base64-encoded.



The attachment content was extracted into a generic binary file:



```bash

sed -n '70,/^--/p' "A Hope to CoCanDa.eml" | grep -v "^--" | tr -d '\\r\\n' | base64 -d > attachment.bin

```



The actual file format was then identified:



```bash

file attachment.bin

```



Result:



```text

attachment.bin: Zip archive data

```



\*\*Answer: `.zip`\*\*



The file extension suggested a PDF document, but file signature analysis identified the content as a ZIP archive.



This demonstrates why file identification should rely on the actual file content rather than its filename or extension.



### 5.4. Archive Inspection and Actor Identification



\*\*Question 4: What is the name of the malicious actor?\*\*



The extracted attachment was opened as a ZIP archive:



```bash

unzip attachment.bin

cd PuzzleToCoCanDa

ls -la

```



The archive contained three files:



| File | Identified Type |

|---|---|

| DaughtersCrown | JPEG image |

| GoodJobMajor | PDF document |

| Money.xlsx | Excel workbook |



Metadata was inspected across the extracted files:



```bash

exiftool \*

```



Relevant metadata from `GoodJobMajor`:



```text

File Type: PDF

Author: Pestero Negeja

Producer: Skia/PDF m90

```



\*\*Answer: `Pestero Negeja`\*\*



The PDF Author metadata field contained the name `Pestero Negeja`.



This metadata provided an investigative lead linking the document to the identified actor. Metadata should be treated as an attribution clue rather than independently conclusive proof of authorship.



### 5.5. Location Discovery



\*\*Question 5: What is the location of the attacker in this Universe?\*\*



The PDF document was examined to identify references to other evidence files:



```bash

pdftotext GoodJobMajor - | head -20

```



Relevant output:



```text

CoCanDians are Safe.

The proof is in the file named DaughtersCrown

Location to send 1 Billion CoCanDs is in Money.xlsx

```



The PDF explicitly directed the investigation toward `Money.xlsx`.



An Excel workbook is a ZIP-based file format. Its internal XML files can therefore be inspected after extraction.



The workbook was extracted:



```bash

cd \~/Downloads/PuzzleToCoCanDa

unzip -o Money.xlsx -d money\_extracted

ls -la money\_extracted/xl/

```



The `sharedStrings.xml` file was searched for Base64-encoded content:



```bash

cat money\_extracted/xl/sharedStrings.xml | grep -oE "\[A-Za-z0-9+/=]{20,}"

```



Identified Base64 string:



```text

VGhlIE1hcnRpYW4gQ29sb255LCBCZXNpZGUgSW50ZXJwbGFuZXRhcnkgU3BhY2Vwb3J0Lg==

```



The string was decoded:



```bash

echo "VGhlIE1hcnRpYW4gQ29sb255LCBCZXNpZGUgSW50ZXJwbGFuZXRhcnkgU3BhY2Vwb3J0Lg==" | base64 -d

```



Decoded result:



```text

The Martian Colony, Beside Interplanetary Spaceport.

```



\*\*Answer: `The Martian Colony, Beside Interplanetary Spaceport`\*\*



The location was recovered from the workbook's shared string table by decoding the embedded Base64 value.



The investigation followed the reference in the PDF rather than assuming in advance where the location was stored.



### 5.6. Probable C\&C Domain Identification



\*\*Question 6: What could be the probable C\&C domain to control the attacker's autonomous bots?\*\*



The email message was searched for all referenced email domains:



```bash

grep -oE "@\[a-zA-Z0-9.-]+\\.\[a-zA-Z]{2,}" "A Hope to CoCanDa.eml" | sort -u

```



Identified domains:



```text

@emkei.cz

@pashter.com

@microapple.com

```



Each domain was then examined in its surrounding email-header context:



```bash

grep -n "emkei.cz" "A Hope to CoCanDa.eml"

grep -n "pashter.com" "A Hope to CoCanDa.eml"

grep -n "microapple.com" "A Hope to CoCanDa.eml"

```



The findings were interpreted as follows:



| Domain | Context | Interpretation |

|---|---|---|

| emkei.cz | Received header | Sending service referenced in the email path |

| pashter.com | Reply-To header | Domain associated with the reply address |

| microapple.com | From header | Displayed sender domain |



The `pashter.com` domain was selected as the probable C\&C domain because it was associated with the Reply-To address:



```text

negeja3921@pashter.com

```



\*\*Answer: `pashter.com`\*\*



The domain is a plausible candidate based on its relationship with the reply address and the investigation context.



However, the presence of a domain in a Reply-To header does not independently establish that it hosts or operates command-and-control infrastructure. Additional evidence, such as DNS records, network traffic, infrastructure analysis, or observed bot communications, would be required to confirm that role.



## 6. Questions and Answers



| # | Question | Answer |

|---|---|---|

| 1 | What is the email service used by the malicious actor? | `emkei.cz` |

| 2 | What is the Reply-To email address? | `negeja3921@pashter.com` |

| 3 | What is the actual filetype of the received attachment? | `.zip` |

| 4 | What is the name of the malicious actor? | `Pestero Negeja` |

| 5 | What is the location of the attacker in this Universe? | `The Martian Colony, Beside Interplanetary Spaceport` |

| 6 | What could be the probable C\&C domain? | `pashter.com` |



## 7. Technical Findings



### 7.1. Email Infrastructure



The email headers contained several relevant indicators:



\- The Received header referenced `emkei.cz`.

\- The connecting IP address was `93.99.104.210`.

\- The SPF check failed for the displayed sender domain.

\- The Reply-To address was `negeja3921@pashter.com`.

\- The displayed sender domain was `microapple.com`.



These findings demonstrate the importance of examining multiple email headers instead of relying exclusively on the visible sender address.



### 7.2. Attachment Format Discrepancy



The attachment was presented with a `.pdf` extension:



```text

PuzzleToCoCanDa.pdf

```



However, its actual content was identified as a ZIP archive.



This discrepancy is a useful indicator of potentially deceptive attachment handling.



The `file` utility allowed the investigator to identify the actual format without relying on the supplied filename.



### 7.3. Document Metadata



The PDF document contained the following Author value:



```text

Pestero Negeja

```



This value provided an attribution lead and helped answer the challenge question concerning the malicious actor.



### 7.4. Embedded Information in the Excel Workbook



The PDF directed the investigation toward `Money.xlsx`.



Inspection of the workbook's internal XML revealed a Base64-encoded string in `sharedStrings.xml`.



Decoding the value exposed the following location:



```text

The Martian Colony, Beside Interplanetary Spaceport.

```



This demonstrates how information can be concealed within ordinary office document structures.



### 7.5. Probable C\&C Domain



The domain `pashter.com` was identified through the Reply-To address.



It was selected as the probable C\&C domain for the challenge answer. Nevertheless, the available email-header evidence does not establish actual command-and-control communication.



The finding should therefore remain classified as a probable association rather than a confirmed infrastructure attribution.



## 8. Investigation Flow



The following diagram summarizes the investigation and the relationships between the analyzed artifacts.



```mermaid

flowchart TD

&#x20;   A\["Suspicious Email: A Hope to CoCanDa.eml"] --> B\["Email Header Analysis"]

&#x20;   B --> C\["Received: emkei.cz"]

&#x20;   B --> D\["Reply-To: negeja3921@pashter.com"]

&#x20;   B --> E\["From: microapple.com"]

&#x20;   D --> F\["Probable C\&C Domain: pashter.com"]

&#x20;   A --> G\["Base64 Attachment Extraction"]

&#x20;   G --> H\["attachment.bin"]

&#x20;   H --> I\["ZIP Archive Identified"]

&#x20;   I --> J\["Archive Extraction"]

&#x20;   J --> K\["GoodJobMajor PDF"]

&#x20;   J --> L\["Money.xlsx"]

&#x20;   K --> M\["PDF Metadata Analysis"]

&#x20;   M --> N\["Author: Pestero Negeja"]

&#x20;   K --> O\["PDF Text Analysis"]

&#x20;   O --> L

&#x20;   L --> P\["sharedStrings.xml"]

&#x20;   P --> Q\["Base64 Decoding"]

&#x20;   Q --> R\["The Martian Colony"]

&#x20;   C --> S\["Investigation Findings"]

&#x20;   F --> S

&#x20;   N --> S

&#x20;   R --> S

```



## 9. Key Lessons Learned



\- Email headers provide important information about message routing, sender identity, and reply destinations.

\- The Received header can help identify the sending service and connecting infrastructure.

\- SPF failures are relevant authentication findings and should be considered during email investigations.

\- Reply-To addresses may differ from the displayed sender address and should be examined separately.

\- File extensions are not reliable indicators of actual file content.

\- The `file` utility can identify file formats based on their content.

\- ZIP archives can contain multiple artifacts that provide additional investigative clues.

\- PDF metadata can reveal useful attribution information, but metadata alone does not prove authorship.

\- Excel workbooks contain internal XML structures that can be inspected for embedded information.

\- Base64 decoding can reveal hidden text embedded in otherwise ordinary document files.

\- Domain analysis should consider the context in which each domain appears.

\- A probable C\&C domain must not be treated as confirmed without supporting network or infrastructure evidence.



## 10. Neutral Analysis Approach



The investigation followed an evidence-driven methodology.



The analysis began with the available email message and its headers. The attachment was extracted without assuming its actual format, and the `file` utility was used to identify its content.



The extracted archive was then inspected for additional artifacts. Metadata and document contents provided further investigative leads, which were followed to the Excel workbook.



The location was recovered by identifying and decoding the Base64 value stored in the workbook's XML structure.



Finally, all email domains were examined in context to distinguish the sending service, displayed sender domain, and Reply-To domain.



The probable C\&C domain was selected based on the available evidence while retaining the distinction between an investigative hypothesis and a technically confirmed finding.



## 11. Conclusion



The Planet's Prestige investigation demonstrated how a suspicious email can contain multiple layers of information distributed across headers, attachments, document metadata, and embedded office-document content.



The analysis identified `emkei.cz` as the referenced email service, recovered the Reply-To address `negeja3921@pashter.com`, and established that the attachment was actually a ZIP archive despite being presented with a PDF extension.



The extracted PDF metadata contained the name `Pestero Negeja`, while the Excel workbook revealed the location `The Martian Colony, Beside Interplanetary Spaceport` through Base64 decoding.



The domain `pashter.com` was identified as the probable C\&C domain based on the Reply-To relationship, although confirmation would require additional infrastructure or network evidence.



The challenge reinforced the importance of structured email analysis, file-format verification, metadata inspection, and following evidence-based investigative leads.


