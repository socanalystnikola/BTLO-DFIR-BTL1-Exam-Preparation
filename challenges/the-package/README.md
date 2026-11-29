# The Package



## 1. Challenge Information



| Field | Details |

|---|---|

| Platform | Blue Team Labs Online |

| Challenge | The Package |

| Category | OSINT / Google Dorking / Geolocation |

| Completion Date | 23 September 2026 |



## 2. Overview



This investigation demonstrates how open-source intelligence, Google Dorking, public profile correlation, and geolocation can be combined to reconstruct an investigation from a small set of clues.



The initial evidence contained references to a WiFi hacking device, a profile name, and a relationship to a fruit name. These clues were used to identify the relevant device and public platform. A second evidence file then provided geographic coordinates that were correlated with a real-world location.



## 3. Tools and Utilities



| Tool | Purpose |

|---|---|

| Google Search | Google Dorking and open-source information discovery |

| OSINT techniques | Correlate usernames, devices, and publicly available information |

| Google Maps | Resolve geographic coordinates to a physical location |

| Text editor / terminal | Inspect extracted text files |



## 4. Investigation Objectives



\- Inspect the extracted evidence files.

\- Identify the device referenced by the supplied clues.

\- Determine the platform associated with the identified profile.

\- Identify the file containing encounter information.

\- Extract the geographic coordinates from the evidence.

\- Resolve the coordinates to a real-world location.

\- Maintain an evidence-driven OSINT workflow without assuming the final answers.



## 5. Investigation Methodology



### 5.1 Evidence Preparation



The supplied package was extracted using the provided password:



```text

BTLO

```



The extracted directory was inspected to identify the available files:



```bash

ls -la

cat info.txt

```



The `info.txt` file contained several useful investigation clues, including references to:



```text

wifi-hacking device

profile name: jllerenac

related to fruit name

```



These keywords formed the basis for the subsequent OSINT searches.



### 5.2 Device Identification



The first investigation question asked for the device mentioned in `info.txt`.



A neutral Google search was performed using combinations of the available clues:



```text

wifi hacking device jllerenac

```



and:



```text

wifi hacking device fruit name

```



The searches identified the device as:



```text

WiFi Pineapple

```



WiFi Pineapple is a device associated with WiFi security testing and wireless network penetration activities.



### 5.3 Platform Identification



The next clue connected the device with the profile name `jllerenac`.



A targeted but evidence-driven search was performed using:



```text

jllerenac wifi pineapple

```



The search results identified a public GitHub profile associated with the username.



The platform used to share information about the device was therefore:



```text

github

```



### 5.4 Encounter Evidence



The extracted directory was reviewed for additional evidence.



The file containing the encounter information was identified as:



```text

encounter.txt

```



The file was inspected directly:



```bash

cat encounter.txt

```



The contents provided geographic coordinates that could be used for the next stage of the investigation.



### 5.5 Coordinate Extraction



The coordinates identified in `encounter.txt` were:



```text

40.73597155853088, -73.99116577247

```



The values follow the standard latitude/longitude representation:



```text

Latitude:  40.73597155853088

Longitude: -73.99116577247

```



The negative longitude value indicates a position west of the Prime Meridian.



### 5.6 Geolocation



The recovered coordinates were entered into Google Maps:



```text

40.73597155853088, -73.99116577247

```



The coordinates resolved to:



```text

Union Square

```



in New York City.



## 6. Questions and Answers



| # | Question | Answer |

|---|---|---|

| 1 | Name the device mentioned in `info.txt` | WiFi Pineapple |

| 2 | What platform was used to share the device? | github |

| 3 | What is the name of the file that contains the encounter information? | `encounter.txt` |

| 4 | What are the coordinates mentioned in the file? | `40.73597155853088, -73.99116577247` |

| 5 | What is the name of the location at those coordinates? | Union Square |



## 7. Technical Findings



The investigation established the following evidence chain:



1\. `info.txt` provided the initial keywords.

2\. The keywords led to identification of the \*\*WiFi Pineapple\*\* device.

3\. The profile name `jllerenac` was correlated with \*\*GitHub\*\*.

4\. The extracted evidence contained `encounter.txt`.

5\. `encounter.txt` contained the coordinates `40.73597155853088, -73.99116577247`.

6\. Coordinate lookup identified the location as \*\*Union Square\*\* in New York City.



## 8. Investigation Flow



```mermaid

flowchart TD

&#x20;   A\["The Package"] --> B\["Extract Evidence"]

&#x20;   B --> C\["info.txt"]

&#x20;   C --> D\["Keywords"]

&#x20;   D --> E\["wifi-hacking device"]

&#x20;   D --> F\["profile name: jllerenac"]

&#x20;   E --> G\["Google Dorking"]

&#x20;   F --> G

&#x20;   G --> H\["WiFi Pineapple"]

&#x20;   G --> I\["GitHub"]

&#x20;   B --> J\["encounter.txt"]

&#x20;   J --> K\["40.73597155853088, -73.99116577247"]

&#x20;   K --> L\["Google Maps"]

&#x20;   L --> M\["Union Square"]

```



## 9. Key Lessons Learned



\- \*\*Google Dorking:\*\* Specific combinations of keywords can significantly narrow open-source searches.

\- \*\*OSINT correlation:\*\* Usernames and technical terms can be correlated across public platforms to identify relevant information.

\- \*\*Evidence chaining:\*\* An initial text clue can lead to a public profile, while a separate evidence file can provide the geographic component of the investigation.

\- \*\*Geolocation:\*\* Latitude and longitude values can be resolved into meaningful physical locations using mapping services.

\- \*\*Neutral investigation:\*\* Searches should begin with the available evidence and progressively become more targeted as new information is discovered.



## 10. Neutral Analysis Approach



| Analysis Stage | Method | Objective |

|---|---|---|

| Initial evidence | Inspect `info.txt` | Identify useful search terms |

| OSINT discovery | Google Dorking | Identify the device |

| Profile correlation | Search `jllerenac` with device clues | Identify the platform |

| File analysis | Inspect `encounter.txt` | Recover encounter coordinates |

| Geolocation | Google Maps | Identify the physical location |



The investigation did not begin with an assumed final answer. The available keywords were progressively correlated until the device, platform, evidence file, coordinates, and location could be established.



## 11. Conclusion



The The Package investigation demonstrated a practical OSINT workflow based on small but meaningful evidence fragments.



The combination of the `wifi-hacking device` clue and the `jllerenac` profile identifier led to the identification of the \*\*WiFi Pineapple\*\* and \*\*GitHub\*\*. The separate `encounter.txt` file provided the coordinates `40.73597155853088, -73.99116577247`, which resolved to \*\*Union Square\*\*.



The challenge illustrates how seemingly unrelated textual clues can be connected through structured OSINT and geolocation analysis.


