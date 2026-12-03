# Workflow Of Actions

## Preparation only once, not in iterations
| No | Time Elapsed (in seconds) | Job Description |
|---|---|---|
| At start (once) | na | - Log Okular info |
| | | - Quit Okular if running | 
| | | - Log system info | 
| | | - Remove previous logs and dot-files if present (okularrc, okularpartrc, cache/, okular/docdata/, 20yearsofKDE.pdf) | 
| Before each run | na | - Copy PDF file into home | 
| Burn-in 60 seconds | na | |

## First part
| No | Time Elapsed (in seconds) | Job Description |
|---|---|---|
| 00 | 0 s | - Start iteration (01 – 30) | 
| 01 a | 1 s | - Open PDF document | 
| 01 b | 3 s | - Single page mode | 
| 01 c | 4 s | - Fit Width | 
| 02 a | 5 s | - Open 'Go to' dialogue |
| 02 b | 6 s | - Type 38 + Return | 
| 03 a | 8 s | - Toggle annotation panel | 
| 03 b | 9 s | - Move mouse to center of window | 
| 03 c | 11 s | - Toggle highlighter tool, select text to highlight |
| 03 d | 15 s | - Write annotation ("Very interesting text! I should read more about this topic.") |
| 03 e | 20 s | - Move mouse to center of window, exit annotation text box | 
| 03 f | 24 s | - Toggle highlighter tool again to return to browsing mode | | - | 25 s | - Idle | 
| 04 a | 26 s | - Start presentation mode |
| 04 b | 27 s | - Close default popup window | 
| 04 c | 28 s | - Move down 5 pages | 
| 04 d | 38 s | - Move up 5 pages | 
| 04 e | 48 s | - Exit presentation mode |
| - | 49 s | - Idle | 
| 05 a | 50 s | - Rotate page right 1 | 
| - | 53 s | - Idle | 
| 05 b | 56 s | - Rotate page right 2 | 
| - | 59 s | - Idle | 
| 05 c | 62 s | - Rotate page left 1 |
| - | 65 s | - Idle |
| 05 d | 68 s | - Rotate page left 2 | 
| - | 71 s | - Idle | 
| 06 a | 72 s | - Move forward 5 pages | 
| 06 b | 82 s | - Move backward 5 pages | 
| - | 92 s | - Idle | 
| 07 a | 93 s | - Zoom to 100% | 
| - | 95 s | - Idle | 
| 07 b | 96 s | - Zoom to Fit Page | 
| 07 c | 98 s | - Zoom to 125% |
| 07 d | 100 s | - Zoom to 150% | 
| 07 e | 102 s | - Zoom to 200% | 
| 07 f | 104 s | - Zoom to Fit Width | 
| 07 g | 106 s | - Zoom to 400% | 
| 07 h | 108 s | - Return to Fit Width |
| 08 | 110 s | - Invert colors | 
| - | 112 s | - Idle | 

## Second part
| No | Time Elapsed (in seconds) | Job Description |
|---|---|---|
| 09 a | 113 s | - Repeat open 'Go to' dialogue | 
| 09 b | 114 s | - Type 42 + Return | 
| - | 116 s | - Idle | 
| 10 a | 117 s | - Repeat move mouse to center of window |
| 10 c | 119 s | - Repeat toggle highlighter tool, select text to highlight | 
| 10 d | 123 s | - Repeat write annotation ("Again this is very interesting, should read more.") | 
| 10 e | 127 s | - Repeat move mouse to center of window, exit annotation text box | 
| 10 f | 131 s | - Repeat toggle highlighter tool again to return to browsing mode | 
| 11 a | 132 s | - Repeat start presentation mode | 
| - | 133 s | - Idle | 
| 11 b | 134 s | - Repeat close default popup window | 
| - | 135 s | - Idle | 
| 11 d | 150 s | - Repeat exit presentation mode |
| - | 151 s | - Idle | 
| 12 a | 152 s | - Repeat rotate page right 1 | 
| - | 155 s | - Idle | 
| 12 b | 158 s | - Repeat rotate page right 1 | 
| - | 161 s | - Idle | 
| 12 c | 164 s | - Repeat rotate page left 1 | 
| - | 167 s | - Idle | 
| 12 d | 170 s | - Repeat rotate page left 2 |
| - | 173 s | - Idle | 
| 13 a | 176 s | - Repeat move forward 5 pages |
| 13 b | 186 s | - Repeat move backward 5 pages | 
| 14 a | 196 s | - Repeat zoom to 100% | 
| - | 198 s | - Idle | 
| 14 b | 199 s | - Repeat zoom to Fit Page | 
| 14 c | 201 s | - Repeat zoom to 125% | 
| 14 d | 203 s | - Repeat zoom to 150% | 
| 14 e | 205 s | - Repeat zoom to 200% | 
| 14 f | 207 s | - Repeat zoom to Fit Width | 
| 14 g | 209 s | - Repeat zoom to 400% | 
| 14 h | 211 s | - Repeat Fit Width | 
| 15 | 213 s | - Invert colors back |
| - | 215 s | - Idle | 
| 16 | 216 s | - Repeat toggle annotation panel | 
| 17 a | 217 s | - Save PDF | 
| 17 b | 218 s | - Quit Okular | 
| 18 | 219 s | - End iteration (01 – 30) | 

## End of each iteration
| No | Time Elapsed (in seconds) | Job Description | 
|---|---|---|
| Each iteration end |  | - Clean up (okularrc, okularpartrc, cache/, okular/docdata/, 20yearsofKDE.pdf) | 

# Splitting up the whole test into sub-modules

| Module | Step |
| --- | --- |
| pre-iterations | Log Okular info |
|  | Quit Okular if running |
|  | Log system info |
|  | Remove previous logs and dot-files if present (okularrc, okularpartrc, cache/, okular/docdata/, 20yearsofKDE.pdf) |
|  | Copy PDF file into home (20yearsofKDE.pdf) |
| 1 | Open PDF document (1a) |
|  | Single page mode (1b) |
|  | Fit Width (1c) |
|  | Open 'Go to' dialogue (2a) |
|  | Type 38 + Return (2b) |
| 1.1 | Open 'Go to' dialogue (2a; 1a-c will not be revised) |
|  | Type 38 + Return (2b) |
| 2 | Toggle annotation panel (3a) |
|  | Move mouse to center of window (3b) |
|  | Toggle highlighter tool, select text to highlight (3c) |
|  | Write annotation ("Very interesting text! I should read more about this topic.") (3d) |
|  | Move mouse to center of window, exit annotation text box (3e) |
|  | Toggle highlighter tool again to return to browsing mode (3f) |
| 2.1 | Move mouse to center of window (3b; 3a will not be revised) |
|  | Toggle highlighter tool, select text to highlight (3c) |
|  | Write annotation ("Very interesting text! I should read more about this topic.") (3d) |
|  | Move mouse to center of window, exit annotation text box (3e) |
|  | Toggle highlighter tool again to return to browsing mode (3f) |
| 3 | Start presentation mode (4a)|
|  | Close default popup window (4b) |
|  | Move down 5 pages (4c) |
|  | Move up 5 pages (4d) |
|  | Exit presentation mode (4e) |
| 3.1 | Start presentation mode (4a; 4 c,d will not be revised)|
|  | Close default popup window (4b) |
| 4 | Rotate page right 1 (5a) |
|  | Rotate page right 2 (5b) |
|  | Rotate page left 1 (5c) |
|  | Rotate page left 2 (5d) |
|  | Move forward 5 pages (6a) |
|  | Move backward 5 pages (6b) |
| 5 |  Zoom to 100% (7a) |
|  | Zoom to Fit Page (7b) |
|  | Zoom to 125% (7c) |
|  | Zoom to 150% (7d) |
|  | Zoom to 200% (7e) |
|  | Zoom to Fit Width (7f) |
|  | Zoom to 400% (7g) |
|  | Return to Fit Width (7h) |
|  | Invert colors(back) (8) |
| 6 | Toggle annotation panel (16) |
| post-iteration | Save PDF (17a) |
|  | Quit Okular (17b) |
|  | Clean up (okularrc, okularpartrc, cache/, okular/docdata/, 20yearsofKDE.pdf) |

## Iteration cycle

- pre-iterations (is only executed once before the iterations)

One iteration:
    1 - 2 - 3 - 4 - 5 - 1.1 - 2.2 - 3.1 - 4 - 5 - 6 - post-iteration
