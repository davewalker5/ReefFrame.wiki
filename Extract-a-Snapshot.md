Snapshot exports a single frame from an MP4 recording as an RGB PNG image.

## Choosing the timestamp

Enter a time in the format:

```text
HH:MM:SS[.fraction]
```

The value is a timestamp, not a frame number, so for example, `00:01:23.500` means 1 minute and 23.5 seconds into the recording. 

| Setting   | Documented default          |
| --------- | --------------------------- |
| Timestamp | Start of video (`00:00:00`) |
| Output    | One RGB PNG                 |

_ReefFrame_ rejects timestamps beyond the known clip duration.
