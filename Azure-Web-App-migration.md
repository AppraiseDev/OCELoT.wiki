# Azure Web App migration

**Goal:** deploy OCELoT instance on Azure Web App instead of dedicated Azure VM. This should simplify deployment while also make instances more fail-safe.

## Notes
Random notes from working through the web app migration process:

- We have to think about static vs user-uploaded files: this brings up `STATIC_ROOT` vs `MEDIA_ROOT` questions for `ocelot/settings.py`. We also need to decide if we want to use/set `MEDIA_URL` to serve media files?