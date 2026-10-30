Snapshot exports a **single frame** from an MP4 recording as an RGB PNG image.

## Choosing the timestamp

Enter a time in the format:

```text
HH:MM:SS[.fraction]
```

For example, `00:01:23.500` means 1 minute and 23.5 seconds into the recording. The value is a **timestamp, not a frame number**.

| Setting | Documented default |
| --- | --- |
| Timestamp | Start of video (`00:00:00`) |
| Output | One RGB PNG |

ReefFrame rejects timestamps beyond the known clip duration. Snapshot has no comparison mode and the PNG has no audio.

## Using it

Choose a single MP4, select Snapshot, enter the required timestamp and confirm the dialog. The original video remains unchanged.
