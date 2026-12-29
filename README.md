# THADAM AI

Offline conversational honeypot prototype for the TN Police Hackathon. Phase 9 simulates job and advance-fee scam conversations in English, Tamil and Tanglish. Investigators can trace a proposed campaign link back to the messages that support it and export a verifiable practice evidence package.

## Try the standalone demo

Download [THADAM_AI_Phase9.html](THADAM_AI_Phase9.html) using GitHub’s **Download raw file** control. Open the saved HTML in Chrome or Edge and select **Evaluation → Rehearsal → Run rehearsal**. Choose **Step by step** to present the six stages at your own pace.

## Run the full project on Windows

1. Download [THADAM_AI_Phase9_Source.zip](THADAM_AI_Phase9_Source.zip) and choose **Extract All**. The archive contains the Python source, browser UI, test suites, run logs and synthetic examples.
2. With Python 3.12 installed, double-click **CHECK_PHASE9.cmd** to run the local checks.
3. Open **DEMO_THADAM.cmd** for automatic rehearsal or **START_THADAM.cmd** for the SQLite-backed investigator workspace and optional local Qwen integration.
4. For portable practice, open **RUN_REHEARSAL.html** from the extracted folder.

## What was tested

The release passed 119 known regression checks in both standalone and SQLite modes. On a separate synthetic development benchmark of 30 labeled session pairs, the linking rule proposed 12 links. Eleven matched the reference labels, one was a false proposal, and four related pairs were missed. Precision was 91.7% and recall was 73.3% on that set. The archive includes the detailed validation report and benchmark results.

All supplied cases are fictional. Campaign proposals require human review and corroboration. Physical two-laptop testing on the intended Windows hardware and independent human reviewer assessments were pending at the time of this build.
