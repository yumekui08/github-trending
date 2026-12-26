tag: v2026.12.08.160405
name: 2026.12.08.160405
published_at: 2026-12-08T16:14:09Z
prerelease: False

Release (6524291).

- CI: tests in eight shards, two at a time, no reruns; one job prepares for all
- Tests: waits in place of the checks that ran ahead of what they check (CI's flaky ones)
- Three races the CI's load showed: microWakeWord's delete, ring live's SIGTERM, the screen's pattern age
- Release prep: the plugin index's least serial, read from the site
- Encryption key: say when Home Assistant is too old to give it, and why the clock is not set (#310)
- Plugins: net.listen, net.announce and net.ptp, for an AirPlay receiver as a plugin (#206)
- Wi-Fi: a switch on a network with IPv6 is not taken back for want of a lease (Dot 5) (#320)
- Echo Dot 5 light ring: CAP_WAKE_ALARM for the copy of ledcontroller, and Amazon's patterns on the Light ring page (#272)
- Sensors: add 3.5 mm line-out jack insertion sensor (#286)
- Sensors: add ambient temperature sensor via ace_sensorsd/atsd (#287)
- Wake word end: British English "alexa" aligned with the US  pronunciations (#312)
- Wake sound: Automatic, the tone only after a pause (#313)
- CI: real Home Assistant tests on 2026.12.0
- ESPHome: the audio settings are Home Assistant's again from 2026.12.0, say so
- Time zone: the swap's one exception said; Ireland's test by country, not file order
- Time zone: Ireland found; a rule without a zone of its text matched by numbers
- Time zone: take GetTimeResponse's ParsedTimezone where the text is missing
- ESPHome: speak API 1.19, name 2026.11.2 (issue #304)
- Sensors: add Wi-Fi signal (RSSI) sensor (#284)
- Sensors: add ultrasound motion sensor via ace_sensorsd (USPD) (#288)
- wifi-join.sh: flush stale IP and renew DHCP when switching networks (#311)
- Echo Show 8 (2nd gen): cut cold audio delay ~983 ms (OpenSL ES FAST stall + cold_lead_ms = -1) (#264)
- Ring: the listening ring turns to the talker on an Echo alone (#22) (#242)
- Show the listening ring during wake-word arbitration (#228)
- cannoli: Bluetooth audio from a phone works on an Echo Dot 5 (issue #309)
- brownie: Sendspin's output latency measured on an Echo Dot 4, 47 ms
- brownie: the volume curve measured on an Echo Dot 4
- Drop In blueprint: know the Echo Dot 4's model
- Echo Dot 4th gen (brownie): a port, running on one Echo Dot 4
- triage: GitHub's pull_request_target block and the repository's policy that lifts it
- Action button: a ringing timer goes before the music (#270)
- Echo Shows: install plugrun, so hassmic starts with the plugins launcher (#299)
- Dots: start DHCP when on the network without an address or a client (issue #289)
- Sendspin: absolute output latency measured on every model, with a latency station
- ESPHome: name the release whose protocol we speak, 2026.8.2 (issue #294)
- fake_web_time: root's clock_set test reads a fixed uptime
- Echo Shows: stop Amazon's memory guardrail too (issue #251)
- Echo Input: stop Amazon's memory guardrail, which killed system_server every ~32 min (issue #251)
- Wi-Fi roaming: a move that does not take goes straight back; a hold per target (issue #282)
- Time from the internet: an NTP server sets the clock when Home Assistant does not (discussion #268)

Install from Home Assistant: the Echo's "Online updates" select, then its firmware update entity. Bundles are signed with this repository's release key.
Echo Dot 5th gen rooted with firebreak: hassmic-cannoli-overlay.zip is the layer that `firebreak unlock --device cannoli --overlay` bakes in (devices/cannoli/README.md).
Echo Dot 4th gen rooted with firebreak (runs on one Echo Dot 4, rooted from stock by that command and set up from a phone into Home Assistant; voice not tried there yet): hassmic-brownie-overlay.zip, for `firebreak unlock --device brownie --overlay` (devices/brownie/README.md).
