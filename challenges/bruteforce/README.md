# Bruteforce — Windows Authentication Analysis

## 1. Overview

**Challenge:** Bruteforce  
**Category:** Windows Event Log Analysis / Brute-Force Investigation  
**Completion Date:** 23 September 2026

### Objective

Analyze repeated failed Windows authentication attempts, identify the targeted account, determine the reported failure reason, and extract the originating IP address, its geographic location, and the source-port range.

The investigation focuses on Windows Security Event ID `4625` and the correlation of authentication-related event data.

## 2. Tools Used

| Tool | Purpose |
|---|---|
| `grep` | Search event data for relevant authentication fields |
| `sort` | Sort extracted values |
| `uniq` | Count repeated values |
| `sed` | Extract or format relevant text |
| Windows Security Event Logs | Identify failed authentication attempts |

## 3. Investigation Methodology

### 3.1 Identify Failed Authentication Events

Windows Security Event ID `4625` represents a failed logon attempt.

The event data was examined to identify repeated authentication failures and establish the scale of the activity.

**Finding:**

| Field | Result |
|---|---|
| Event ID | `4625` |
| Event description | An account failed to log on |
| Number of Audit Failure events | `3,103` |

### 3.2 Identify the Targeted Account

The account field was examined across the failed authentication events.

**Finding:**

```text
administrator
```

The repeated attempts targeted the `administrator` account.

### 3.3 Determine the Failure Reason

The failure-reason field was examined to identify why authentication was rejected.

**Finding:**

```text
Unknown user name or bad password
```

This indicates that the authentication attempts failed because the supplied username was not recognized or the password was incorrect.

### 3.4 Identify the Source IP Address

The source network address was extracted from the failed authentication event data.

**Finding:**

```text
113.161.192.227
```

The IP address was associated with Vietnam in the geographic lookup used during the investigation.

Geographic attribution provides contextual information about the reported IP address; it does not independently establish the identity or physical location of the person responsible.

### 3.5 Identify the Source-Port Range

The source-port values were examined to establish the observed range.

**Finding:**

```text
49162–65534
```

These values represent the observed source-port range associated with the authentication activity.

## 4. Technical Findings

| Indicator | Observed Result |
|---|---|
| Windows Event ID | `4625` |
| Event category | Audit Failure |
| Total failed authentication events | `3,103` |
| Target account | `administrator` |
| Failure reason | `Unknown user name or bad password` |
| Source IP address | `113.161.192.227` |
| Reported country | Vietnam |
| Source-port range | `49162–65534` |

### 4.1 Authentication Event Correlation

Event ID `4625` was the primary event used to identify failed logon attempts.

Event ID `4624` represents a successful logon and can be examined as a complementary event when investigating whether successful authentication followed the failed attempts.

The available findings establish the repeated failed authentication activity. They do not, by themselves, establish a successful compromise.

## 5. Investigation Flow

```mermaid
flowchart TD
    A["Windows Security Event Data"] --> B["Filter Event ID 4625"]
    B --> C["Identify 3,103 Failed Attempts"]
    C --> D["Extract Target Account"]
    C --> E["Analyze Failure Reason"]
    C --> F["Extract Source IP"]
    C --> G["Extract Source Ports"]
    D --> H["Target: administrator"]
    E --> I["Unknown user name or bad password"]
    F --> J["113.161.192.227"]
    J --> K["Geographic Context: Vietnam"]
    G --> L["Range: 49162–65534"]
    H --> M["Correlate Findings"]
    I --> M
    K --> M
    L --> M
    M --> N["Document Authentication Activity"]
```

## 6. Command Reference

The following commands demonstrate a keyword-based approach to examining exported event data.

```bash
# Search for failed authentication events
grep -i "4625" events.txt

# Search for the targeted account
grep -i "administrator" events.txt

# Search for the failure reason
grep -i "Unknown user name or bad password" events.txt

# Search for the originating IP address
grep -i "113.161.192.227" events.txt

# Extract and count repeated occurrences of the source IP
grep -oE '[0-9]{1,3}(\.[0-9]{1,3}){3}' events.txt | sort | uniq -c | sort -nr
```

The commands are examples of the filtering and text-analysis techniques used during the investigation. `events.txt` represents an exported working copy of event data.

## 7. Investigation Results

| Question / Investigation Objective | Result |
|---|---|
| Windows event ID associated with failed logons | `4625` |
| Number of recorded Audit Failure events | `3,103` |
| Targeted account | `administrator` |
| Authentication failure reason | `Unknown user name or bad password` |
| Originating IP address | `113.161.192.227` |
| Country associated with the IP address | `Vietnam` |
| Observed source-port range | `49162–65534` |

## 8. Conclusion

The investigation identified 3,103 failed authentication events associated with Windows Security Event ID `4625`.

The attempts targeted the `administrator` account and were associated with the failure reason `Unknown user name or bad password`.

The originating address was identified as `113.161.192.227`, associated with Vietnam in the geographic lookup. The observed source-port range was `49162–65534`.

The repeated failures are consistent with brute-force or password-guessing activity. However, the available evidence does not independently establish successful account compromise.

**Result:** The authentication activity was documented through event identification, account analysis, failure-reason examination, source-IP attribution, and source-port analysis.