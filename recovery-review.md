Root cause and local proof: Startup command pointed to missing.py instead of app.py, and health check was probing /ready instead of /health which returned 404 Not Found.
Running image identity: parcelstatus:fixed (Image ID: 0dcb1d9e6a7d)
Cloud Run revision and log investigation: Verified container exits cleanly with code 0 on startup error and outputs HTTP/1.0 200 OK once fixed.
Known-good traffic rollback proposal: Roll back to previous stable revision using cloud run revisions rollback command.
Post-recovery verification and limits of the local evidence: Verified container status is healthy with FailingStreak: 0 and HTTP 200 response locally via Docker health probe and curl.
