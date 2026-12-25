# Housekeeping Policy (Every 4 Hours)

## Purpose
Keep `/home/pi/.openclaw/workspace/team-ops/.trash/` tidy without risking accidental loss of unique files or guidelines.

## Schedule
* Runs every **4 hours** (`0 */4 * * *`).
* Designed to run on a lightweight local model (or as a minimal bash/cron job with zero LLM cost when only checking timestamps).

## Cleanup Rules
1. **Inspect `/home/pi/.openclaw/workspace/team-ops/.trash/`** and its `manifest.log`.
2. **Retention window (default: 7 days for unverified/unique items, 24 hours for scratch/temp):**
   * Items tagged `scratch` or `temp` older than **24 hours** may be permanently removed.
   * Items tagged `unique`, `draft`, or untagged older than **7 days** may be permanently removed **only if** they are not flagged `keep` or `hold`.
3. **Never touch:**
   * Anything outside `.trash/`.
   * Any item with a `.hold` marker or listed as `keep` in `manifest.log`.
4. **Logging:**
   * Append every permanent removal (path, age, reason) to `/home/pi/.openclaw/workspace/team-ops/.trash/purged.log`.
   * If any item exceeds 100 MB or the trash directory grows above 1 GB, log a warning for the user rather than force-purging newer files.

