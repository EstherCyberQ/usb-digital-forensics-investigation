# Digital Forensics Investigation of a USB Drive

**Academic case study · Disk image verification · Deleted file recovery · Metadata analysis**

I examined a forensic image of a USB drive provided for a simulated investigation. My objectives were to verify the image against its acquisition record, identify relevant artifacts, and explain which conclusions the evidence supported.

## Evidence integrity

I used FTK Imager to verify the supplied forensic image. Both the MD5 and SHA-1 values matched those in the accompanying acquisition record. I documented the result before examining the image in Autopsy.

## Investigation workflow

| Step | Tool | What I examined |
| --- | --- | --- |
| Verify the forensic image | FTK Imager | Compared the calculated hashes with the acquisition record and recorded the match. |
| Examine the USB contents | Autopsy | Reviewed the file system and identified artifacts relevant to the investigation. |
| Recover deleted evidence | Autopsy | Examined a deleted image that was relevant to the case. |
| Analyze metadata | Autopsy | Reviewed image metadata and timestamps to add context to the recovered artifact. |
| Document findings | Case report | Linked the answers to the relevant files, metadata, or verification results. |

## Key findings

- **Image integrity.** FTK Imager reported a match for both hashes listed in the acquisition record.
- **Deleted artifact.** I recovered and examined a deleted image from the USB evidence.
- **Corroboration.** I used file contents and metadata together to assess the context of the evidence. A timestamp can help place an artifact in the sequence of events, but it does not identify who performed an action on its own.

## Scope

This case focused on examining an existing forensic image. The acquisition record provided the reference hashes, and my work covered verification, artifact analysis, and reporting.
