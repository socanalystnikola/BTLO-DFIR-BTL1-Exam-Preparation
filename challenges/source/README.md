# Source



## 1. Challenge Information



| Field | Details |

|---|---|

| Challenge | Source |

| Category | Source Code Analysis |

| Difficulty | Not specified |

| Completion Date | 23 September 2026 |

| Environment | Linux |

| Primary Focus | PHP Backdoor Analysis |



## 2. Overview



This challenge focuses on identifying a malicious backdoor hidden inside the source code of a PHP extension.



The investigation examines the `zlib.c` source file, identifies suspicious PHP functions and HTTP header checks, determines the vulnerability category, and correlates the malicious code with the official PHP repository history.



The analysis demonstrates how a seemingly legitimate source file can contain intentionally introduced malicious functionality.



## 3. Tools Used



| Tool | Purpose |

|---|---|

| `head` | Inspect source code headers and identify the technology |

| `grep` | Search for suspicious functions, strings, and HTTP header references |

| `file` | Identify file type |

| `exiftool` | Inspect available file metadata |

| GitHub | Compare source code and investigate commit history |

| Google | Research the identified backdoor and its context |



## 4. Investigation Objectives



The investigation aimed to:



- Identify the technology affected by the suspicious source code.

- Locate and examine the potentially malicious code.

- Determine the vulnerability category.

- Identify the commit that introduced the backdoor.

- Establish the number of lines added in the relevant commit.

- Determine the HTTP header associated with the backdoor activation mechanism.



## 5. Investigation Methodology



### 5.1. Source File Identification



The investigation began by navigating to the extracted source directory and examining the available files.



```bash

cd ~/Downloads/source/ext/zlib

ls -la

file zlib.c

head -30 zlib.c

```



The initial inspection revealed that the file was not simply an independent zlib implementation.



The source code contained PHP-specific identifiers and includes, including:



- `Copyright (c) The PHP Group`

- `#include "php.h"`

- `#include "SAPI.h"`

- `#include "php_ini.h"`

- `#include "ext/standard/info.h"`

- `#include "ext/standard/php_string.h"`

- `#include "php_zlib.h"`



These references indicate that the affected technology is PHP and that the file belongs to its zlib extension.



### 5.2. Identification of Suspicious Code



The next step was to search for functions and strings associated with potentially malicious execution logic.



```bash

grep -n "zend_eval_string" zlib.c

grep -n "HTTP_USER_AGENTT" zlib.c

grep -n "zerodium" zlib.c

```



The search identified several important indicators:



| Indicator | Technical significance |

|---|---|

| `zend_eval_string()` | Executes PHP code dynamically |

| `HTTP_USER_AGENTT` | References a non-standard HTTP header variable |

| `zerodium` | String used as part of the backdoor activation condition |

| `strstr()` | Checks whether a specific string occurs within another string |



The combination of these elements indicates a concealed execution mechanism rather than ordinary extension functionality.



### 5.3. Backdoor Execution Logic



The suspicious code checks the HTTP header value associated with `HTTP_USER_AGENTT` and searches for the string `zerodium`.



When the required conditions are satisfied, the code reaches `zend_eval_string()`, which allows supplied PHP code to be executed.



This creates a concealed remote code execution mechanism.



The presence of a specific activation string also acts as a conditional trigger, allowing the malicious functionality to remain inactive during ordinary requests.



### 5.4. Vulnerability Category



The use of `zend_eval_string()` is the key technical indicator.



Because the function can evaluate PHP code dynamically, the malicious logic provides a mechanism for executing arbitrary code.



The identified vulnerability category is:



**Command Execution**



### 5.5. GitHub Commit Investigation



The source directory did not contain a local Git repository, so the investigation of historical changes was performed using the official PHP repository.



Repository history:



https://github.com/php/php-src/commits/master/ext/zlib/zlib.c



The investigation focused on the commit from March 2021 associated with the introduction of the malicious code.



Reviewing the corresponding diff showed that the backdoor was introduced through **11 added lines of code**.



This historical comparison provided additional evidence that the suspicious functionality was introduced as a discrete modification rather than being part of the expected extension implementation.



## 6. Questions and Answers



| Question | Answer |

|---|---|

| Q1 - What is the technology affected? | `php` |

| Q2 - Which vulnerability category describes the identified vulnerability? | `Command Execution` |

| Q3 - How many lines of code were added when the vulnerability was introduced? | `11` |

| Q4 - What HTTP header is required to exploit the vulnerability? | `User-Agent` |



### Technical clarification: HTTP header



The source code references `HTTP_USER_AGENTT`, containing an additional `T` at the end.



This is an important distinction between the literal identifier found in the code and the answer recorded for the challenge.



The README preserves the challenge answer (`User-Agent`) while documenting the exact source-code identifier (`HTTP_USER_AGENTT`) as an observed technical finding.



## 7. Technical Findings



| Finding | Evidence | Assessment |

|---|---|---|

| Affected technology | PHP-specific includes and identifiers | PHP zlib extension |

| Dynamic code execution | `zend_eval_string()` | Arbitrary PHP code execution capability |

| Activation condition | `zerodium` string check | Conditional backdoor activation |

| HTTP header reference | `HTTP_USER_AGENTT` | Non-standard header variable |

| String matching | `strstr()` | Checks for the activation string |

| Historical introduction | Official PHP repository commit diff | 11 added lines |



### 7.1. Indicators of Compromise and Suspicious Code Patterns



| Indicator | Description |

|---|---|

| `zend_eval_string` | Dynamic PHP code execution |

| `HTTP_USER_AGENTT` | Suspicious HTTP header variable |

| `zerodium` | Backdoor activation string |

| `strstr` | String matching used in activation logic |



These are source-code indicators rather than network-level IoCs.



### 7.2. Security Impact



The identified backdoor introduces a serious security risk because it provides a conditional mechanism for executing attacker-controlled PHP code.



If deployed in a vulnerable environment and successfully triggered, this functionality could allow an attacker to execute arbitrary code within the privileges of the affected PHP process.



Potential consequences include:



- Unauthorized code execution.

- Application compromise.

- Access to sensitive application data.

- Further exploitation of the affected server.

- Potential persistence or lateral movement, depending on the compromised environment.



## 8. Investigation Flow



The following diagram summarizes the investigation process, from initial source inspection through identification and historical verification of the backdoor.



```mermaid

flowchart TD

       A["Start: Source Code Analysis"] --> B["Locate zlib.c"]

       B --> C["Inspect File Type and Metadata"]

       C --> D["Review First 30 Lines"]

       D --> E["Identify PHP-Specific Includes"]

       E --> F["Search for Suspicious Functions"]

       F --> G["Find zend_eval_string()"]

       F --> H["Find HTTP_USER_AGENTT"]

       F --> I["Find zerodium"]

       G --> J["Correlate Backdoor Logic"]

       H --> J

       I --> J

       J --> K["Determine Command Execution"]

       K --> L["Review Official PHP GitHub History"]

       L --> M["Inspect March 2021 Commit Diff"]

       M --> N["Confirm 11 Added Lines"]

       N --> O["Record Four Challenge Answers"]

       O --> P["Complete Investigation"]

```



## 9. Key Lessons Learned



### 9.1. Recognizing PHP Backdoors



The presence of `zend_eval_string()` in an unexpected context should trigger further investigation because it can execute dynamically supplied PHP code.



Combined with conditional string checks, it can indicate concealed malicious functionality.



### 9.2. Importance of Source Code Context



A filename alone does not establish the actual technology or purpose of a file.



Examining its header, include statements, and internal API references provides more reliable context.



### 9.3. Git History as an Investigation Source



Comparing source code with official repository history can reveal suspicious modifications and help establish when malicious functionality was introduced.



### 9.4. Conditional Backdoor Activation



A hardcoded string such as `zerodium` can serve as an activation condition.



This approach allows malicious functionality to remain dormant unless a specific request condition is met.



### 9.5. Careful Interpretation of HTTP Headers



The distinction between `HTTP_USER_AGENTT` and the standard `User-Agent` name demonstrates why exact source-code references must be preserved during analysis.



## 10. Neutral Analysis Approach



The investigation followed a structured and evidence-driven methodology.



| Analysis Stage | Method | Purpose |

|---|---|---|

| File identification | `file zlib.c` | Establish file type |

| Source inspection | `head -30 zlib.c` | Identify technology and implementation context |

| Function search | `grep -n "zend_eval_string" zlib.c` | Locate dynamic execution |

| Header search | `grep -n "HTTP_USER_AGENTT" zlib.c` | Identify the request variable |

| String search | `grep -n "zerodium" zlib.c` | Identify the activation condition |

| Historical analysis | Official PHP GitHub repository | Verify the introduction of the suspicious code |



The analysis prioritized observable code behavior and repository evidence rather than assuming that the filename or surrounding project structure guaranteed legitimate functionality.



## 11. Conclusion



The investigation identified a malicious backdoor embedded in the PHP zlib extension source code.



The analysis established that the suspicious implementation uses an HTTP header condition and the string `zerodium` to activate dynamic PHP code execution through `zend_eval_string()`.



The official PHP repository history was used to investigate the introduction of the malicious code, confirming 11 added lines in the relevant commit.



The challenge demonstrates the importance of source code inspection, recognition of dangerous execution functions, and historical repository analysis when investigating potentially compromised software.


