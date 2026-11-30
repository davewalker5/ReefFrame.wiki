Video enhancement, comparison rendering and stabilisation can be computationally intensive and this can have an impact on the ability to perform other tasks while _ReefFrame_ is processing video files.

To mitigate this, the application provides indirect control over CPU utilisation by allowing the user to control the number of threads _FFmpeg_ may request and so influence the trade-off between processing speed and system responsiveness.

To change the CPU utilisation settings, click on the _Settings_ button and use the _Processing CPU Profile_ dropdown to choose a preset, as follows:

| Preset              | Behaviour                                                                        | Intended use                                                                    |
| ------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Automatic (default) | Lets FFmpeg choose its thread counts                                             | Dedicated processing where completion time is the priority                      |
| Balanced            | Requests four threads for each configured decoding, filtering and encoding stage | Routine processing alongside other activities                                   |
| Low                 | Requests one thread for each configured decoding, filtering and encoding stage   | Background processing where CPU headroom is more important than completion time |

The selection is saved as an application preference and takes effect from the next batch.

## Implementation

_ReefFrame_ processes files and runs each phase in the processing pipeline sequentially with the _FFmpeg_ runner applying the preset to each video input, the output encoder and both simple and complex filter graphs. For VidStab builds with OpenMP support <sup>1</sup>, the application also applies the thread setting to the video-stabilisation phase.

It should be noted that the presets are thread-count _requests_, that multiple components of an _FFmpeg_ pipeline may operate concurrently and that the actual number of active threads and CPU utilisation depend on the filters, codecs, _FFmpeg_ build, workload and hardware. A request for one thread per configured stage does not mean that the entire _FFmpeg_ process is restricted to a single thread.

## Benchmarking

### Test Environment

| Component                     | Configuration            |
| ----------------------------- | ------------------------ |
| Computer                      | 2025 MacBook Air         |
| Processor                     | Apple M4                 |
| Memory                        | 16 GB RAM                |
| Operating system              | OSX Golden Gate 27.2.1   |
| FFmpeg                        | 9.0.2                    |
| Monitoring                    | macOS Activity Monitor   |
| Baseline User CPU utilisation | 1% for all recorded runs |

### Measuring CPU Utilisation

Activity Monitor reports individual process CPU usage per-logical-core so a multithreaded process such as _FFmpeg_ can legitimately report usage above 100%, 100% being the capacity of one logical CPU, rather than that of the entire machine. In contrast, the system-wide CPU utilisation divides overall CPU capacity into three categories:

| Category | Description                                                 |
| -------- | ----------------------------------------------------------- |
| User     | CPU utilisation attributable to user-space processes        |
| System   | CPU utilisation attributable to the operating system kernel |
| Idle     | unused CPU capacity                                         |

Maximum observed system-wide _User CPU_ was recorded as the benchmark utilisation as it provides a practical, intuitive measure of the application workload in relation to the capacity of the machine. Acknowledging that this would mean the recorded numbers would include other user-space processes, applications other than _ReefFrame_ and Activity Monitor were closed during the tests and User CPU utilisation was allowed to stabilise before beginning each test.

### Workloads

| Workload                 | Dehaze | Contrast | Reduce | Comparison | Stabilisation |
| ------------------------ | ------ | -------- | ------ | ---------- | ------------- |
| Normal enhancement       | Yes    | Yes      | Yes    | No         | No            |
| Side-by-side enhancement | Yes    | Yes      | Yes    | Yes        | No            |
| Stabilisation only       | No     | No       | No     | No         | Yes           |

Each workload was tested using each of the presets using the same source footage as input.

### Benchmark Results

| CPU Settings | Dehaze | Contrast | Reduce | Comparison | Stabilisation | Baseline User CPU (%) | Max User CPU (%) | Runtime (s) |
| ------------ | ------ | -------- | ------ | ---------- | ------------- | --------------------: | ---------------: | ----------: |
| Automatic    | Yes    | Yes      | Yes    | No         | No            |                     1 |               75 |          41 |
| Balanced     | Yes    | Yes      | Yes    | No         | No            |                     1 |               30 |          78 |
| Low          | Yes    | Yes      | Yes    | No         | No            |                     1 |               12 |         204 |
| Automatic    | Yes    | Yes      | Yes    | Yes        | No            |                     1 |               78 |          16 |
| Balanced     | Yes    | Yes      | Yes    | Yes        | No            |                     1 |               20 |          28 |
| Low          | Yes    | Yes      | Yes    | Yes        | No            |                     1 |               14 |          58 |
| Automatic    | No     | No       | No     | No         | Yes           |                     1 |          12 / 89 |         221 |
| Balanced     | No     | No       | No     | No         | Yes           |                     1 |          12 / 25 |         268 |
| Low          | No     | No       | No     | No         | Yes           |                     1 |           12 /13 |         298 |


For stabilisation, the two CPU readings represent the approximately constant level observed during the bulk of processing and the higher plateau towards the end of processing, respectively.

### Maximum User CPU Utilisation

<img src="https://github.com/davewalker5/ReefFrame/blob/main/diagrams/cpu-peak.svg" alt="Maximum observed User CPU utilisation by workload and preset" width="100%">

Across all three workloads, Balanced and Low reduced the highest observed User CPU utilisation substantially.

### Processing Time

<img src="https://github.com/davewalker5/ReefFrame/blob/main/diagrams/cpu-runtime.svg" alt="Processing time by workload and preset" width="100%">

Reducing thread counts increased processing time in all three workloads:

| Workload                 | Balanced: increase over Automatic | Low: increase over Automatic |
| ------------------------ | --------------------------------: | ---------------------------: |
| Normal enhancement       |                               90% |                         398% |
| Side-by-side enhancement |                               75% |                         263% |
| Stabilisation only       |                               21% |                          35% |

### CPU Utilisation vs Processing Time

<img src="https://github.com/davewalker5/ReefFrame/blob/main/diagrams/cpu-tradeoff.svg" alt="CPU utilisation and processing time trade-off for each workload" width="100%">

The "normal enhancement" workload provides a clear illustration of the trade-off between thread count and processing time:

- The _Balanced_ preset reduced peak User CPU from 75% to 30%, with processing time increasing from 41 to 78 seconds
- The _Low_ preset reduced the peak further to 12%, but required 204 seconds

_Balanced_ provides a useful intermediate option, while _Low_ is appropriate when processing can take place in the background without a tight completion deadline.

### Stabilisation Behaviour

<img src="https://github.com/davewalker5/ReefFrame/blob/main/diagrams/cpu-stabilisation.svg" alt="Illustrative CPU utilisation profile during stabilisation" width="100%">

This is consistent with the multi-phase nature of 

Video stabilisation using _VidStab_ is a multi-phase processes that separates motion analysis (`vidstabdetect`) from transformation and output rendering (`vidstabtransform`). This seems to be represented in the CPU utilisation pattern as all three presets remained at approximately 12% User CPU for the bulk of processing, with higher utilisation appearing near completion.

For this workload, the restricted presets were especially effective with _Low_ reducing the observed final CPU utilisation from 89% to 13% at the expense of increasing total processing time by approximately 35%.

## Footnotes

1. OpenMP (Open Multi-Processing) is an open standard for parallel programming