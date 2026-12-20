# Luma test of Petlibro Local v2026.12.4

Data for [smcneece/petlibro-local#20](https://github.com/smcneece/petlibro-local/issues/20). No code on this branch.

Setup: Luma Smart Litter Box (PLLB001), firmware 1.0.21. Petlibro Local v2026.12.4 as a standalone container on Mosquitto 2.0.23, no cloud at all, Home Assistant through MQTT discovery. Times are local (CET), 2026-12-20.

## Files

- `luma-og/luma_og_20261220.jsonl`: everything the Luma sent and received, plus what Petlibro Local published to Home Assistant. One message per line; `dir` is `device->server`, `server->device` or `app->ha`.
- `luma-og/app.log`: the Petlibro Local log from 19:02 on. Earlier lines, including the Auto Setup run, were lost when I restarted the pod.

Both are sanitized: the serial is replaced by `LB0102030000DEADBEEF`, and the Wi-Fi name, tokens, camera UID, MAC and private IP addresses are removed. Without the cloud, the `DEVICE_HTTP_TOKEN_EVENT` messages are only the Luma's requests and carry no keys.

## Timeline

| Time | What |
|---|---|
| 19:02:44 | Petlibro Local starts, full `ATTR_PUSH_EVENT` |
| 19:07:29 – 19:07:58 | Waste bin pulled and put back (`rubbishFullState: true` while it was out) |
| 19:08:07 – 19:08:27 | Visit with a test cat |
| 19:08:57 – 19:11:23 | Cleaning started with the button on the Luma |
| 19:15:24 | Power cycle: `NTP`, `DEVICE_START_EVENT`, `SERVER_CONFIG_GET` |
| 19:22:21 | Petlibro Local restarted with the fixes from #47 and #48 |
| 19:23:45 – 19:24:01 | Waste bin pulled again (no `rubbishFullState: true` that time) |
