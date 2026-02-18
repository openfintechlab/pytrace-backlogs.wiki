# Environment Variables Documentation

## 1. Overview

This document defines the naming conventions, structure, and classification of
environment variables used across the application.

All environment variables must follow the standardized naming convention to
ensure:

- Consistency across microservices
- Secure secret management
- CI/CD compatibility
- Cloud-native portability
- Ease of configuration management

---

## 2. Naming Convention

All environment variables **must** follow the regex pattern:

```regex
^OFTL_[A-Z0-9]+_[A-Z0-9_]+(?:_SECRET)?$
```

### 2.1 Regex Breakdown

<div style="background-color:#f5f5f5; padding:15px; border-radius:8px;">


<!--StartFragment--><html><head></head><body>
Regex Part | Meaning
-- | --
^ | Start of string
OFTL_ | Mandatory prefix for OpenFintechLab variables
[A-Z0-9]+ | Service or domain identifier (uppercase, no spaces)
_ | Separator
[A-Z0-9_]+ | Configuration key (uppercase, may include underscores)
(?:_SECRET)? | Optional _SECRET suffix for sensitive values
$ | End of string

</body></html><!--EndFragment-->


</div>
