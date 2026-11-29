# Melissa — VBA Macro Malware Analysis

## 1. Overview

**Challenge:** Melissa

**Category:** Malware Analysis / Document Analysis

**Completion Date:** 18 September 2026

**Primary Tool:** `oledump.py`

### Objective

Analyze the Microsoft Word document `LIST.DOC` and identify the VBA macro associated with the Melissa malware.

The investigation focuses on static analysis of the embedded macro code, identification of relevant Office registry references, Outlook automation, email-related variables, and text strings used by the macro.

The analysis was performed by extracting and examining the macro source code. No execution of the malware was required.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| `oledump.py` | Analyze OLE streams in Office documents |
| `grep` | Search extracted code for relevant keywords and data types |
| `cat` | Display the complete extracted code |
| `olevba` | Automatically extract VBA macros |
| `strings` | Extract readable strings from the document |

## 3. Preparation and Sample Extraction

The `oledump.py` utility was downloaded from the official Didier Stevens website.

```bash
cd ~/Downloads
wget https://didierstevens.com/files/software/oledump_V0_0_85.zip
unzip oledump_V0_0_85.zip
```

The sample archive was extracted using the supplied password:

```bash
unzip Sample.zip
ls -la Sample/
```

The extracted document was:

```text
Sample/LIST.DOC
```

## 4. Static Analysis Methodology

The investigation followed a neutral approach: commands searched for relevant code structures and data types rather than directly searching for expected answers.

### 4.1 Identify the VBA Macro Stream

```bash
python3 oledump.py Sample/LIST.DOC
```

Relevant output:

```text
7: M 6544 'Macros/VBA/Melissa'
```

The `M` indicator identifies a macro-containing stream. Stream number `7` was selected for further examination.

### 4.2 Extract the Macro Code

```bash
python3 oledump.py -s 7 -v Sample/LIST.DOC > melissa_code.txt
```

Verify the extracted file:

```bash
ls -la melissa_code.txt
wc -l melissa_code.txt
head -20 melissa_code.txt
```

### 4.3 Search the Extracted Code

The following searches were used to identify relevant code structures:

```bash
# Word / Office registry references
grep -i "Office" melissa_code.txt

# Outlook object creation
grep -i "CreateObject" melissa_code.txt

# Numeric values
grep -E "[0-9]{2,}" melissa_code.txt

# Registry access and infection marker
grep -i "PrivateProfileString" melissa_code.txt

# Email subject and username reference
grep -i "Subject\|From" melissa_code.txt

# Email body
grep -i "Body" melissa_code.txt

# Text inserted into an open Word document
grep -i "TypeText\|Selection" melissa_code.txt
```

## 5. Technical Findings

### 5.1 Macro Identification

The macro was located in the following OLE stream:

```text
7: M 6544 'Macros/VBA/Melissa'
```

**Finding:** The Melissa VBA macro is contained in stream `7`.

### 5.2 Microsoft Word Registry Reference

The extracted code contained:

```vb
If System.PrivateProfileString("", "HKEY_CURRENT_USER\Software\Microsoft\Office\9.0\Word\Security", "Level") <> "" Then
```

**Finding:** The registry path references Microsoft Office Word version `9.0`.

### 5.3 Outlook Automation

The macro contained the following object creation statement:

```vb
Set UngaDasOutlook = CreateObject("Outlook.Application")
```

**Finding:** The macro uses the Outlook application object, identifying Microsoft Outlook as its targeted email service.

### 5.4 Email Address Collection Logic

The following condition was identified:

```vb
If x > 50 Then oo = AddyBook.AddressEntries.Count
```

**Finding:** The macro code contains the numeric threshold `50` in its address-book-related logic.

### 5.5 Infection Identification Marker

The following registry-related expression was identified:

```vb
If System.PrivateProfileString("", "HKEY_CURRENT_USER\Software\Microsoft\Office\", "Melissa?") <> "... by Kwyjibo" Then
```

**Finding:** The string `... by Kwyjibo` is used as the marker checked by the macro to determine whether the relevant infection marker is already present.

### 5.6 Email Username Reference

The extracted code contained:

```vb
BreakUmOffASlice.Subject = "Important Message From " & Application.UserName
```

**Finding:** `Application.UserName` is used to obtain the username displayed in the email subject.

### 5.7 Email Body

The following email body assignment was identified:

```vb
BreakUmOffASlice.Body = "Here is that document you asked for ... don't show anyone else ;-)"
```

**Finding:** The macro contains a message designed to accompany the document in its email-related functionality.

### 5.8 Text Inserted into an Open Word Document

The extracted code contained:

```vb
If Day(Now) = Minute(Now) Then Selection.TypeText " Twenty-two points, plus triple-word-score, plus fifty points for using all my letters. Game's over. I'm outta here."
```

**Finding:** The macro contains a conditional instruction to insert the identified text into the active Word document.

## 6. Investigation Flow

```mermaid
flowchart TD
    A["LIST.DOC"] --> B["OLE Stream Inspection"]
    B --> C["Identify VBA Macro Stream 7"]
    C --> D["Extract Melissa VBA Code"]
    D --> E["Static Code Analysis"]
    E --> F["Registry Reference"]
    E --> G["Outlook Automation"]
    E --> H["Address Book Logic"]
    E --> I["Email Subject and Body"]
    E --> J["Word Document Text"]
    F --> K["Correlate Technical Findings"]
    G --> K
    H --> K
    I --> K
    J --> K
    K --> L["Document Findings and Answers"]
```

## 7. Challenge Questions and Answers

| ID | Question | Answer |
|---|---|---|
| Q1 | Submit the stream number that contains the Melissa macro in the LIST.DOC file | `7` |
| Q2 | After identifying which version of Word, Melissa will enable all macros from registry | `9.0` |
| Q3 | What is the email service targeted by Melissa? | `Outlook` |
| Q4 | How many email addresses were collected? | `50` |
| Q5 | What is the string used by Melissa to identify whether a PC is infected or not? | `... by Kwyjibo` |
| Q6 | What is the variable responsible for identifying the email username of the infected PC? | `Application.UserName` |
| Q7 | What is the text in the email body used for spreading Melissa? | `Here is that document you asked for ... don't show anyone else ;-)` |
| Q8 | What is the text inserted by Melissa in an open Word document? | `Twenty-two points, plus triple-word-score, plus fifty points for using all my letters. Game's over. I'm outta here.` |

## 8. Complete Command Reference

```bash
cd ~/Downloads

# Extract the tools and sample
unzip oledump_V0_0_85.zip
unzip Sample.zip

# Inspect OLE streams
python3 oledump.py Sample/LIST.DOC

# Extract the Melissa VBA macro
python3 oledump.py -s 7 -v Sample/LIST.DOC > melissa_code.txt

# Verify extracted code
ls -la melissa_code.txt
wc -l melissa_code.txt
head -20 melissa_code.txt

# Search for relevant code structures
grep -i "Office" melissa_code.txt
grep -i "CreateObject" melissa_code.txt
grep -E "[0-9]{2,}" melissa_code.txt
grep -i "PrivateProfileString" melissa_code.txt
grep -i "Subject\|From" melissa_code.txt
grep -i "Body" melissa_code.txt
grep -i "TypeText\|Selection" melissa_code.txt
```

## 9. Conclusion

Static analysis of `LIST.DOC` identified the Melissa VBA macro in OLE stream `7`.

The extracted code revealed references to Microsoft Office Word `9.0`, Outlook automation, address-book-related logic, a registry-based infection marker, and specific email and document text strings.

The findings demonstrate how embedded VBA code can be examined through OLE stream inspection and targeted keyword searches without executing the suspicious document.

**Result:** All eight challenge questions were answered using evidence extracted from the original document.