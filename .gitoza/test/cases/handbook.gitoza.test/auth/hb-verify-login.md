---
title: Verify login error message
status: active
priority: high
approve_status: approved
tags:
  - handbook
  - auth
  - hero
requirement_ids:
  - GITO-BUG001
---

# Verify login error message

Covers [[GITO-BUG001|Example bug — broken login redirect]].

## Steps

1. Open the login page.
2. Submit **invalid** credentials — expect a clear error.
3. Submit **valid** credentials — expect the dashboard (not a blank page).
