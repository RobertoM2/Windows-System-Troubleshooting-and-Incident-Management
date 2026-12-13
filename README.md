# Windows 10/11 Troubleshooting & IT Help Desk Incident Management

**Author:** Roberto Morales Jr.  
**Date:** December 13, 2026  
**Environment:** CompTIA A+ Core 2 simulated enterprise lab (Windows 10/11, Hyper-V, osTicket)

## Overview

This portfolio project documents four help-desk incidents using a structured troubleshooting workflow: identify symptoms, gather evidence, diagnose, implement or escalate, verify, and document. Screenshots are selected from the actual lab; some identifying details are masked. No lab passwords are included.

## Tools and skills

- Event Viewer, BugCheck, EVTX export and incident escalation
- Services MMC, Windows Search, indexing and application logs
- Windows Recovery Environment, installation media and Startup Repair
- Network and Sharing Center, Computer Management and MSConfig
- osTicket documentation and verification

## Incident walkthroughs

### 01 — BSOD investigation and escalation

A reported blue screen on the HR workstation required evidence collection and escalation, not a driver repair.

**Step 1.** Reproduce the reported crash. The stop code was DRIVER_IRQL_NOT_LESS_OR_EQUAL; the displayed driver was myfault.sys.

![bsod](images/bsod.png)

**Step 2.** Open Event Viewer > Windows Logs > System. Filter for Error and Event ID 1001.

![bugcheck filter](images/bugcheck-filter.png)

**Step 3.** Identify the BugCheck event (1001).

![bugcheck result](images/bugcheck-result.png)

**Step 4.** Right-click the event, select Save Selected Events, and save as C:\SETUP\crash.evtx. Include English display information.

![export event](images/export-event.png)

**Step 5.** Verify the exported event log exists in the SETUP folder.

![export verified](images/export-verified.png)

**Step 6.** Open the saved log and verify the crash event is readable.

![saved log](images/saved-log.png)

**Step 7.** Consult the internal ticket escalation procedure.

![escalation policy](images/escalation-policy.png)

**Step 8.** Record the findings and assign the ticket to Level 2 Support.

![escalation note](images/escalation-note.png)

**Outcome:** Escalated with diagnostic evidence; underlying driver repair was not performed.

### 02 — Missing files / Windows Search

Ticket #339213: Angel reported missing files, including the Robogoto report.

**Step 1.** Search for robogoto from Windows Search; no result was returned.

![search failure](images/search-failure.png)

**Step 2.** Browse Documents > PIPELINE manually and confirm REPORT-ROBOGOTO exists.

![file exists](images/file-exists.png)

**Step 3.** Use an authorized administrator account to open Services (services.msc). Inspect Windows Search (WSearch); it was disabled.

![search disabled](images/search-disabled.png)

**Step 4.** Set startup type to Automatic (Delayed Start), apply and attempt to start the service.

![search startup](images/search-startup.png)

**Step 5.** Record the service-specific startup error.

![service error](images/service-error.png)

**Step 6.** Inspect Event Viewer > Windows Logs > System for Service Control Manager errors. Event 7024 confirms service termination.

![system error](images/system-error.png)

**Step 7.** Inspect Application log Search errors. Event 7040 reports corrupted index data.

![index corruption](images/index-corruption.png)

**Step 8.** Event 7042 confirms the content index catalog is corrupt.

![catalog corruption](images/catalog-corruption.png)

**Step 9.** Check Indexing Options and confirm indexing completes. The exact intervening repair clicks were not captured.

![indexing complete](images/indexing-complete.png)

**Step 10.** Verify Windows Search is Running with Automatic (Delayed Start).

![search running](images/search-running.png)

**Step 11.** Return to Angel’s session and search for robogoto again.

![search success](images/search-success.png)

**Step 12.** Open REPORT-ROBOGOTO.odt to verify access.

![document open](images/document-open.png)

**Outcome:** Search and file access restored; no file recovery was necessary.

### 03 — Windows boot failure

Ticket #894464: Sam reported that the laptop would not start.

**Step 1.** Start LAPTOP and observe the Hyper-V UEFI boot failure.

![boot failure](images/boot-failure.png)

**Step 2.** Mount Windows 11 23H2 in the lab DVD drive, restart, and press a key promptly at the DVD boot prompt. Several attempts were needed to enter Setup.

![windows setup](images/windows-setup.png)

**Step 3.** Click Next, then Repair your computer (not Install now).

![repair computer](images/repair-computer.png)

**Step 4.** Choose Troubleshoot to enter recovery tools.

![troubleshoot](images/troubleshoot.png)

**Step 5.** Select Startup Repair under Advanced options.

![startup repair](images/startup-repair.png)

**Step 6.** Select Windows 11 as the target OS and allow repair to finish.

![target os](images/target-os.png)

**Step 7.** Confirm Windows reaches the lock screen.

![lock screen](images/lock-screen.png)

**Step 8.** Sign in as Sam using the lab credentials.

![sam login](images/sam-login.png)

**Step 9.** Verify the desktop loads under LAPTOP\Sam.

![desktop verified](images/desktop-verified.png)

**Outcome:** Windows boot and user login verified. Specific damaged boot component was not established.

### 04 — Network connectivity / system configuration

Ticket #229284: Sam could not browse websites on OFFICE after previous technician work.

**Step 1.** Claim the ticket in osTicket and review the reported symptoms.

![office ticket](images/office-ticket.png)

**Step 2.** Sign in to OFFICE as Admin and observe the missing network status icon.

![office desktop](images/office-desktop.png)

**Step 3.** Open Settings > Network & Internet > Network and Sharing Center. Status is Unknown and the detection service is disabled.

![network status](images/network-status.png)

**Step 4.** Right-click Start > Event Viewer. The Event Log service is unavailable.

![event log unavailable](images/event-log-unavailable.png)

**Step 5.** Right-click Start > Computer Management > Services and Applications > Services. Inspect the services; few are running.

*Action recorded from the user’s completion report; no corresponding screenshot available.*

**Step 6.** Right-click Start > Run, enter msconfig, and inspect the General tab. Selective startup is active.

*Action recorded from the user’s completion report; no corresponding screenshot available.*

**Step 7.** Select Normal startup > OK > Restart. Sign back in as Admin.

*Action recorded from the user’s completion report; no corresponding screenshot available.*

**Step 8.** Verify local website access at updates.ad.structureality.com, update and close the ticket, and evaluate the lab.

*Action recorded from the user’s completion report; no corresponding screenshot available.*

**Outcome:** User confirmed successful connectivity, ticket update and correct lab evaluation. No screenshots of the final MSConfig change or evaluation were supplied.

## Lessons learned

- A failed search does not necessarily mean a file was deleted.
- Multiple unrelated service failures can indicate a system-wide startup configuration problem.
- Use recovery tools before considering a reinstall when appropriate.
- Escalation with usable evidence is a valid help-desk outcome.
- Verify the original symptom before closing a ticket.

## Evidence limitations

The final MSConfig and evaluation screens were not provided. The fourth incident’s successful evaluation is user-confirmed. The BSOD was escalated rather than repaired. This is a simulated training environment, not production work.
