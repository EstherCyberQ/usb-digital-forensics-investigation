# Digital Forensics Investigation of a USB Drive

**Academic case study · Forensic image verification · File artifact analysis · FTK Imager · Autopsy**

I examined a forensic image of a USB drive provided for a simulated investigation. My objectives were to verify the image against its reference hashes, examine relevant files and metadata, and document which artifacts supported the case findings.

## Forensic image verification

I used FTK Imager to compare the computed MD5 and SHA-1 hashes with the stored verification values. Both results showed a match, and FTK Imager reported no bad blocks in the image.

![FTK Imager showing matching MD5 and SHA-1 verification results](./ftk-image-verification.webp)

*FTK Imager verification results for the supplied USB image.*

## Artifact examination in Autopsy

I examined the file system and reviewed file contents and timestamps to answer the questions in the case. One artifact, listed as `carta.txt`, rendered as a photograph in Autopsy. The photograph showed a shipping container with a visible identifier, which I recorded as a lead in the investigation.

## Findings and interpretation

| Evidence | What it supported |
| --- | --- |
| Matching MD5 and SHA-1 values | The supplied image matched the reference verification values. |
| Photograph displayed under `carta.txt` | Reviewing the content revealed a case-relevant artifact that the file extension alone would not have suggested. |
| Identifier visible in the photograph | The image provided a container identifier that could be checked against other case evidence. |
| Filesystem timestamps | The timestamps added context to the file entry. Identifying who performed an action would require separate evidence. |

## Scope

My work began with the supplied forensic image and covered verification, artifact examination, and reporting.
