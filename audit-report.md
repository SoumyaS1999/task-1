# Audit Report – Task 1

## Issue Log

## Images mentioned as screenshots are in images folder

| ID | Page/Component     | Environment (browser/size) | Severity (Low/Med/High) | Description                                                                 | Screenshot | Root Cause (suspected)                     | Proposed Fix (snippet/approach) |
|----|--------------------|----------------------------|--------------------------|-----------------------------------------------------------------------------|------------|--------------------------------------------|---------------------------------|
| 1  | Sign Up – Email , Name   | All         | Medium                   | Email validation allows multiple dots before `.com` (e.g., `test..abc@gmail.com`), In Name field if we enter only digits its getting registered | screenshot-1.png | Regex/email validation not strict enough | Update regex validation to disallow consecutive dots before domain |
| 2  | Buttons (Global)   | All         | Low                      | Many buttons don’t have hover states, reducing usability and accessibility  |  | Missing CSS hover styles                  | Add consistent hover styles with CSS (e.g., change background/scale) |
| 3  | Self Test – Search | All         | High                     | Search functionality not working: keyword not matching and payload text sent is empty | screenshot-3.png | Search query not passed correctly in API payload | Fix API request to include search keyword in payload; validate query binding |
| 4  | Navbar – Dropdowns | All         | Medium                   | Hover dropdown (e.g., Heals, Streaks) disappears if cursor moves slightly downward; no graceful closing. Should close only when user clicks/taps outside. | screenshot-4.png | Hover-only trigger, no outside click handling | Add hover + click handling: keep dropdown open until outside click/tap is detected |
| 5  | Focus Section – Sign Up Button | All| Medium | Sign Up button looks odd; should match the logo color (white) |screenshot-5.png | Button styling/color not aligned with branding | Update button CSS to match logo color (white) and adjust contrast if needed |
| 6  | Community Section – Search | All| High | Search functionality not working at all; keywords don’t return results | | Search API not triggered or query not passed correctly | Fix API request to properly send search keyword and handle response; validate query binding |

---

## Testing Matrix

| Feature / Component | Browser | Screen Size | Tested (Y/N) | Notes |
|---------------------|---------|-------------|--------------|-------|
| Sign Up Page        | All  | All   | Y            | Email regex issue found, Name validation missing |
| Buttons (Global)    | All  | All   | Y            | Missing hover effect |
| Self Test – Search  | All  | All   | Y            | API not receiving search keyword |
| Navbar Dropdowns    | All  | All   | Y            | Hover closes too fast, no outside click handling |
| Focus Section – Sign Up Button | All | All| Y | Button color mismatch with logo |
| Community Section – Search | All | All| Y | Search not functioning at all |

---



