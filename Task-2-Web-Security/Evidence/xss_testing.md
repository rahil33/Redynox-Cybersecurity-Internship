# Cross Site Scripting Vulnerability Analysis


## Vulnerability Type

Cross Site Scripting (XSS)


## Testing Method

User input fields were tested by inserting script-based payloads.


## Observation

The vulnerable application demonstrated unsafe handling of user-controlled input.


## Security Impact

Possible risks:

- Browser script execution
- Session compromise
- Client-side manipulation


## Remediation

- Sanitize user input
- Encode output
- Configure Content Security Policy
