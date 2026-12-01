# Blue Team Labs Online - Meta

## 1. Overview

This documents my investigation of the **Meta** challenge on [Blue Team Labs Online (BTLO)](https://blueteamlabs.online/).

The challenge involved analysing image files to identify information embedded within their metadata and investigating inconsistencies that could indicate metadata manipulation.

I used metadata extraction and reverse image searching to examine the available evidence and answer the investigation questions.

## 2. Lab Objectives

- Examine image files and their associated metadata.
- Identify the camera model used to capture an image.
- Determine when an image was captured.
- Examine embedded comments and other metadata fields.
- Investigate GPS information associated with an image.
- Corroborate location information using reverse image searching.
- Recognise potential inconsistencies in digital evidence.

## 3. Environment and Tools

| Tool           | Purpose                                      |
| -------------- | -------------------------------------------- |
| Kali Linux     | Investigation environment                    |
| Linux Terminal | File management and command execution        |
| 7-Zip          | Extracting the password-protected archive    |
| ExifTool       | Extracting and examining image metadata      |
| Google Gemini  | Assisting with GPS coordinate interpretation |
| TinEye         | Performing reverse image searches            |

## 4. Investigation Walkthrough

### 4.1 Reviewing the Challenge Questions

I began by reviewing the questions provided in the Meta challenge to understand the information I needed to extract from the supplied evidence.

**Screenshot:**

![Step1](questions.png)

### 4.2 Preparing the Evidence Files

After downloading the challenge archive, I navigated to my Downloads directory and moved the ZIP file into my preferred working directory using the `mv` command.

**Screenshot:**

![Step2](moving_files.png)

### 4.3 Extracting the Challenge Files

I extracted the downloaded archive using 7-Zip. Since the archive was password-protected, I entered the password provided by the lab. The extraction completed successfully, making the image files available for examination.

**Screenshot:**

![Step3](extraction_done.png)

### 4.4 Initial Image Examination

After extracting the files, I opened both images in an image viewer to examine their visual contents before proceeding with metadata analysis.

**Screenshots:**
![Step4](image_1.png)
![Step5](image_2.png).

### 4.5 Extracting Image Metadata

I used ExifTool to examine the metadata associated with both images.

```bash
exiftool uploaded_1.jpg uploaded_2.png
```

The command returned various metadata fields that could help answer the challenge questions, including camera information, creation dates, comments and GPS information.

**Screenshot:**
![Step6](exiftool.png)

### 4.6 Identifying the Camera Model

I examined the metadata output and identified the camera model recorded in the image information.

**Finding:** Canon EOS 550D.

**Screenshot:**

![Step7](camera_model.png)

### 4.7 Identifying the Image Creation Date

I examined the `Create Date` field in the ExifTool output to determine when the image was captured.

**Finding:** `2021:11:02 13:20:23`.

**Screenshot:**

![Step8](picture_taken.png)

### 4.8 Identifying the Comment on Image 1

The third question asked me to identify the comment embedded in the metadata of the first image (`uploaded_1.jpg`).

While examining the ExifTool output, I located the `Comment` field containing the following text:

> relying on altered metadata to catch me?

**Finding:** `relying on altered metadata to catch me?`

**Screenshot:**
![Step9](comment.png)

### 4.9 Investigating the GPS Coordinates

I examined the GPS information returned by ExifTool to determine where the image was supposedly taken.

**Screenshot:**

![Step10](gps_position.png)

I used Google Gemini to help interpret the GPS position and identify the corresponding city. However, the response indicated that the coordinates pointed to the middle of the Indian Ocean rather than a city.

This drew my attention to the comment in Q3 which mentioned "altered metadata".

**Screenshot:**

![Step11](ai_search.png)

### 4.10 Performing a Reverse Image Search

Considering the suspicious comment in the first image and the misleading GPS information, I decided to investigate the images further using reverse image searching.

I initially submitted the first image to TinEye, but the search returned no useful results.

I then performed a reverse image search on the second image, which returned visually similar images that provided another investigative lead.

**Screenshot:**

![Step12](tineye_results.png)

### 4.11 Identifying the Actual Location

After reviewing the search results, I opened the first relevant result and examined its accompanying caption. The caption described the location as an ancient city in the Kathmandu Valley.

This provided the information needed to identify the city requested in the fourth challenge question.

**Finding:** Kathmandu.

**Screenshot:**

![Step13](kathmandu.png)

### 4.12 Completing the Challenge

After correlating the information obtained from the metadata examination and reverse image search, I submitted my answers to the challenge.

All four questions were successfully answered.

**Screenshot:**
![Step14](solved.png)

## 5. Final Findings

| Question              | Answer                                   |
| --------------------- | ---------------------------------------- |
| Q1 – Camera model     | Canon EOS 550D                           |
| Q2 – Date and time    | 2021:11:02 13:20:23                      |
| Q3 – Embedded comment | relying on altered metadata to catch me? |
| Q4 – City             | Kathmandu                                |

## 6. Challenges Encountered

One of the main challenges was the GPS information, which did not point to a recognisable city.

Initially, I attempted to interpret the coordinates using an AI assistant, but the response suggested that the location was in the middle of the Indian Ocean.

Rather than accepting the GPS information at face value, I reconsidered the embedded comment and explored another investigative approach.

The first reverse image search also returned no useful results. Searching the second image, however, provided a useful lead that helped me identify Kathmandu.

## 7. Lessons Learned

This investigation reinforced several important digital forensic concepts:

- **Metadata analysis:** Image metadata can provide useful information about the origin and history of digital files.
- **Metadata reliability:** Metadata should not automatically be treated as accurate or trustworthy.
- **Evidence correlation:** Findings from one investigative method should be compared with independent sources of evidence.
- **Reverse image searching:** Visual search techniques can help establish the possible origin or location of an image.
- **Investigative reasoning:** Unexpected results should encourage further investigation rather than lead to premature conclusions.
- **AI-assisted investigation:** AI can assist with interpreting information, but its responses should be independently verified.

## 8. Conclusion

The Meta challenge provided practical experience in examining image metadata and investigating inconsistencies in digital evidence.

By combining ExifTool analysis with reverse image searching, I was able to identify important information about the images and determine the location associated with the investigation.

The most important takeaway was that metadata can provide valuable investigative leads, but its accuracy must be questioned and corroborated with other evidence.

All challenge questions were successfully answered.

