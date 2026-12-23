# Find AKStream.Next raw logs and storage paths

This page helps deployment and operations teams locate AKStream.Next raw logs on Linux, Windows, macOS, and Docker, follow new entries, and decide whether to inspect application files or service-host logs.

> This page lists the default paths created by the official installers. x64 and ARM64 use the same directories. If you changed the installation directory or the Serilog file path in `akstream.next.json`, use the effective configuration of the running instance instead.
>
> Logs can contain device identifiers, private addresses, request parameters, and exception stacks. Redact them before sharing. Never publish database connection strings, passwords, tokens, secrets, or customer information.

```mermaid
flowchart LR
    A[AKStream.Next main service] --> B[Daily application files]
    A --> C[Standard output and error]
    C --> D[Linux journald]
    C --> E[Windows Event Log]
    C --> F[macOS launchd files]
    C --> G[Docker container logs]
```

## Quick reference

AKStream.Next produces two kinds of logs:

1. **Application file logs** are written by Serilog. A file is normally named `akstream-next-YYYYMMDD.log`; size-based rolling can create additional numbered files for the same day. Use these files for historical queries and archiving.
2. **Service-host logs** receive standard output from the main service and NodeAgent. Inspect these first when initial setup is incomplete, configuration is invalid, or a process exits before file logging starts.

| Deployment | Main-service application files | Main-service and NodeAgent host logs |
|---|---|---|
| Linux x64 / ARM64 | `/opt/AKStream.Next/AKStream.Next/logs/akstream-next-YYYYMMDD*.log` | systemd journal, read with `journalctl` or `akn logs` |
| Windows x64 / ARM64 | `%ProgramFiles%\AKStream.Next\AKStream.Next\logs\akstream-next-YYYYMMDD*.log` | Windows Application event log, read with Event Viewer or `akn logs` |
| macOS Intel / Apple Silicon | `/Library/Application Support/AKStream.Next/AKStream.Next/logs/akstream-next-YYYYMMDD*.log` | `stdout` and `stderr` files under `/Library/Application Support/AKStream.Next/Data/Logs/` |
| Docker | `/app/Data/Logs/akstream-next-YYYYMMDD*.log` in the container and `<deployment-root>/Data/Logs/` on the host | Read with `docker logs`; the Docker logging driver controls the underlying storage path |

After initial setup, the generated main configuration enables both console output and daily rolling files. Before setup is complete, the daily file might not exist, so inspect the service-host log directly.

## View logs on Linux

Linux x64 and ARM64 use the same default paths. With the official installer and default installation directory, application files are stored in:

```text
/opt/AKStream.Next/AKStream.Next/logs/
```

List the available files:

```bash
sudo ls -lh /opt/AKStream.Next/AKStream.Next/logs/
```

Show the latest 500 lines from the main service and its managed MediaServer:

```bash
sudo akn logs -n 500 main
```

Follow the main-service log. Press `Ctrl+C` to stop:

```bash
sudo akn logs -f main
```

Follow only NodeAgent:

```bash
sudo akn logs -f agent
```

You can also query the systemd journal directly:

```bash
sudo journalctl -u akstream-next.service -n 500 --no-pager
sudo journalctl -u akstream-next-agent.service -n 500 --no-pager
sudo journalctl -u akstream-next.service -f
```

The systemd journal is not a plain-text log. With persistent storage enabled, its data is usually under `/var/log/journal/`; volatile storage normally uses `/run/log/journal/` and may be lost after a restart. Do not edit these binary files. Use `journalctl` to export the required time range.

If you installed with `--install-dir`, the application-file path follows the program directory:

```text
<custom-install-directory>/AKStream.Next/logs/
```

Read the effective systemd working directory to confirm it:

```bash
systemctl show akstream-next.service -p WorkingDirectory
```

## View logs on Windows

With the default official installation, main-service application files are stored in:

```text
%ProgramFiles%\AKStream.Next\AKStream.Next\logs\
```

List the files in PowerShell:

```powershell
Get-ChildItem "$env:ProgramFiles\AKStream.Next\AKStream.Next\logs" `
  -Filter 'akstream-next-*.log' |
  Sort-Object LastWriteTime -Descending
```

Read or follow the latest main-service log with the management command:

```powershell
akn logs -n 500 -LogScope main
akn logs -f -LogScope main
```

Follow only NodeAgent:

```powershell
akn logs -f -LogScope agent
```

If the main service does not create a file or exits before file logging starts, open **Event Viewer → Windows Logs → Application** and inspect events from `AKStream.Next` or `AKStream.Next.NodeAgent`.

Older installations and custom Windows service hosts can resolve a relative log path against another working directory. For compatibility, `akn logs` selects the newest `akstream-next-*.log` from these trusted locations:

- `%ProgramFiles%\AKStream.Next\AKStream.Next\logs`
- `%ProgramData%\AKStream.Next\Logs`
- `%ProgramData%\AKStream.Next\Config\logs`
- `%SystemRoot%\System32\logs`

If logs appear outside the default location, inspect the service command and main configuration instead of relying permanently on a compatibility directory.

## View logs on macOS

macOS stores both main-service application files and the standard output and error captured by launchd.

Main-service application files are stored in:

```text
/Library/Application Support/AKStream.Next/AKStream.Next/logs/
```

launchd logs are stored in:

```text
/Library/Application Support/AKStream.Next/Data/Logs/
```

The directory contains:

```text
akstream-next.stdout.log
akstream-next.stderr.log
akstream-next-agent.stdout.log
akstream-next-agent.stderr.log
```

Use the management command:

```bash
sudo akn logs -n 500 main
sudo akn logs -f main
sudo akn logs -f agent
```

You can also read the launchd files directly:

```bash
sudo tail -n 500 \
  '/Library/Application Support/AKStream.Next/Data/Logs/akstream-next.stdout.log'

sudo tail -F \
  '/Library/Application Support/AKStream.Next/Data/Logs/akstream-next.stderr.log'
```

When the service exits during initial setup, permission checks, or runtime loading, `stderr` often records the cause before the application file is available.

## View logs in Docker

The main container stores application files in:

```text
/app/Data/Logs/akstream-next-YYYYMMDD*.log
```

`/app/Data` is a bind mount for persistent host data. With the default deployment root, the host files are stored in:

```text
~/AKStream.Next-Docker/Data/Logs/
```

If installation used `--root`, the effective host path is:

```text
<deployment-root>/Data/Logs/
```

Show the latest 500 lines from all three containers:

```bash
docker logs --tail 500 akstream-next
docker logs --tail 500 akstream-next-agent
docker logs --tail 500 akstream-next-mysql
```

Follow the main container:

```bash
docker logs --follow --tail 500 akstream-next
```

Resolve the host directory mounted at `/app/Data`:

```bash
docker inspect akstream-next \
  --format '{{range .Mounts}}{{if eq .Destination "/app/Data"}}{{.Source}}{{end}}{{end}}'
```

Show the Docker logging driver and underlying log path:

```bash
docker inspect akstream-next \
  --format 'driver={{.HostConfig.LogConfig.Type}} path={{.LogPath}}'
```

On native Linux, the `json-file` driver normally stores container output at `/var/lib/docker/containers/<container-id>/<container-id>-json.log`. Docker Desktop keeps that directory inside its virtual machine. Do not edit, truncate, or delete the underlying JSON file. Use `docker logs` and configure Docker log rotation to control disk usage.

## Confirm the effective path

Default paths apply only to configurations generated by the official installers. The Serilog File sink in the main configuration controls the final file location:

```text
Serilog → WriteTo → Async → configure → File → Args → path
```

The default value is:

```text
logs/akstream-next-.log
```

This relative path is resolved from the effective working directory of the AKStream.Next main service. The official Docker configuration uses the absolute path `/app/Data/Logs/akstream-next-.log`.

Inspect only the `Serilog` section when checking this setting. Do not paste the complete configuration into chats, tickets, or screenshots because the same file can contain database passwords and MediaServer secrets.

## Verify that you found the correct log

All three conditions should be true:

1. The last modification time is close to the current server time.
2. `akn logs -f`, `journalctl -f`, or `docker logs -f` continues to show new entries from the current instance.
3. The node ID, cluster ID, and version in the log match the current instance shown by `akn info`.

If the service cannot start, preserve the earliest exception, the complete stack trace, and at least 50 lines of surrounding context. Do not keep only the last line, delete the logs, or repeatedly reinstall first.

Next: [Manage services with `akn`](https://github.com/chatop2020/AKStream.Next/wiki/en-US--deployment--commands). If you have the logs but still cannot locate the failing layer, use the [problem finder](https://github.com/chatop2020/AKStream.Next/wiki/en-US--operations--problem-finder).

## Periodic snapshots time out without visible logs

Snapshots are scheduled by the control node. Older versions log failures only at Debug with a channel ID. Device/stream Debug overrides cannot match those events, and live-log classification can place them under Other. For older versions, enable global Debug, select all categories, search for `ChannelSnapshotWorker`, and verify that you are inspecting the control node.

New versions emit Warning on the first failure, a changed error type, and every five minutes of repeated failure. Intermediate retries use Debug; recovery uses Information. Events appear in stream, recording and background categories and include device/channel/media/stream IDs, backend, diagnostic code, stage and elapsed time. Media URLs, tickets and raw FFmpeg output are not logged.

| Diagnostic code | Check first |
|---|---|
| `PlaybackDenied` | Media authorization, snapshot tickets and clocks |
| `ConnectionRefused` / `MediaNotFound` | Media HTTP endpoint, port and the stream's HTTP-FLV output |
| `NetworkTimeout` | Network reads from the control node to the media node |
| `DecoderUnavailable` / `InvalidMedia` | FFmpeg decoders and video codec support |
| `CaptureTimeout` + `OpenMedia` | Connection and input probing did not finish |
| `CaptureTimeout` + `WaitKeyframe` | Input was identified but output was not produced; inspect keyframe spacing and decoding |

Network inactivity remains limited to eight seconds; the complete FFmpeg attempt has a twenty-second budget for probing, keyframe waiting and JPEG encoding. The page retains a previous failure until a successful capture, so visible error text is not evidence of a new attempt. Failures preserve successful images.

A picture-read failure is separate from capture generation. A listed slot can return 404 after replacement. Clients must use `frames[].url` exactly as returned instead of reconstructing it from the numeric `version`: large integer versions can lose precision in JavaScript Number. Refresh replaced slots while retaining successful images; check permissions, service responses or proxy configuration for 403, 500 and non-image content.

## A recording query times out after SIP 200

SIP 200 OK for QueryRecordFile confirms receipt of the MESSAGE. The RecordInfo business result arrives in another MESSAGE and can use a different Call-ID. Check both the original SIP transaction and the SN, DeviceID and packet count of the business reply. A 200 response without a matching recording list does not establish that the device has no recordings or lacks query support.

Platform command IDs can contain hyphens while outbound SIP Call-IDs use compact GUIDs. Use the Call-ID from the actual packet; unified signal queries accept either complete GUID form. Application log messages also differ from signal-table EventType values. Failure to find the literal name SipRequestSent in live logs alone does not prove that a request was never sent.

## Investigate logs in the WebUI

Open System management → Logs and audit. Press Ctrl / Cmd + P to filter file names. Narrow by node or date. Download the current original, a day or selected files as ZIP with the log download permission.

- Ctrl / Cmd + Shift + F focuses file search. Scope a keyword or trace ID to one file, filtered files or all files. Open a match at its original byte offset, then return to the results.
- In the read-only Monaco editor, Ctrl / Cmd + F searches the entire file or result set with case, whole-word and regular expression options. Go to line uses the current document. Use the font controls or Ctrl / Cmd + wheel. Full-screen reading hides the dates and directory. Files over 2000 lines use code view. Copy the selection or all filtered text, or check files to download a ZIP.
- File severity and inferred category filters apply to the whole file, including AI inference and frame acquisition. Use Next issue to cycle through warnings and errors.
- Double-click a row for local analysis or explicitly request model analysis. Only request this if sending the selected line and nearby context to the configured service is acceptable. A changed or rotated file requires a new selection. The diagnostic agent is available only for live entries.
- Live search and export cover the filtered buffer. The editor renders up to 1,200 entries at a time. Move between windows, scroll up to pause following and return to the bottom to resume.
