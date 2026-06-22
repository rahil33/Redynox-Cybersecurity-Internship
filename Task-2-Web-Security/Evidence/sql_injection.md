# SQL Injection Vulnerability Analysis


## Vulnerability Type

SQL Injection


## Tool Used

OWASP Juice Shop
OWASP ZAP


## Testing Method

Authentication input fields were tested using SQL injection payloads to analyze server-side input validation.


## Observation

The application accepted manipulated input because of insecure query handling in the vulnerable lab environment.


## Security Impact

A successful SQL injection attack may cause:

- Authentication bypass
- Unauthorized access
- Sensitive information exposure


## Remediation

- Use prepared statements
- Implement input validation
- Apply least privilege database access
