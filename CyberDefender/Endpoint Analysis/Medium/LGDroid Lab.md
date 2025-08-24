- Tags: #db-browser-for-sqlite #ssim-caculator #epoch-converter #android 
## Scenario

> On May 21, 2021, an intelligence agency intercepted a mobile device suspected of covert operations. The forensic team performed a full disk dump, extracting databases, logs, and application activity. Findings suggest encrypted communications, anonymous browsing, and unauthorized data transfers. Analyze extracted data to determine suspect activities, network connections, and security risks while establishing a timeline of events.

## Questions & Answers

Q1: What is the email address of `Zoe Washburne`?

Answer: `zoewash@0x42.null`

The `contacts3.db` file contains structured data related to the contacts stored on the device.

![](../../../zimage/Pasted%20image%2020250816123446.png)

Q2: What was the device's DateTime in UTC at the time of acquisition?

Answer: `2021-05-21 18:17`

- On `/Live Data/device_datetime_utc.txt`

![](../../../zimage/Pasted%20image%2020250816092849.png)

Q3: What time was the `Tor Browser` downloaded in UTC?

Answer: `2021-04-29 19:42`

![](../../../zimage/Pasted%20image%2020250816094243.png)

Q4: At what time did the phone reach a 100% charge after the last reset?

Answer: `2021-05-21 13:17`

- `\Live Data\Dumpsys Data\batterystats.txt`

![](../../../zimage/Pasted%20image%2020250816100906.png)

Q5: What is the password for the most recently connected WIFI access point?

Answer: ThinkingForest!

- `adb-data/apps/com.android.providers.settings/`

![](../../../zimage/Pasted%20image%2020250816104614.png)

Q6: What app was the user focused on at `2021-05-20 14:13:27`?

Answer: youtube

- `Live Data\usage_stats.txt`

![](../../../zimage/Pasted%20image%2020250816105016.png)

Q7: How long did the suspect watch YouTube on `2021-05-20`?

Answer: 08:34

- `adb-data\apps\com.google.android.youtube\k\com.google.android.youtube.data`

![](../../../zimage/Pasted%20image%2020250816111126.png)

![](../../../zimage/Pasted%20image%2020250816111102.png)

From the data, we identify the following:
- At `2021-05-20 14:13:27`, the YouTube app became active, as indicated by the `MOVE_TO_FOREGROUND` event.
- At `2021-05-20 22:47:57`, the app moved to the background, as indicated by the `MOVE_TO_BACKGROUND` event.

Q8: What is the structural similarity metric for the image "`suspicious.jpg"` compared to a visually similar image taken with a mobile phone?

Answer: 0.99

To determine the structural similarity metric (SSIM) between `suspicious.jpg` and a visually similar image captured on the mobile phone (`20210429_151535.jpg`), we can use this [Python script](https://github.com/asanka-code/ssim-calculator).

![](../../../zimage/Pasted%20image%2020250816124231.png)

SSIM, or `Structural Similarity Index`, is a method for comparing two images to determine their visual and structural likeness. Unlike pixel-by-pixel comparisons, SSIM evaluates luminance, contrast, and structural similarity, producing a score between 0 and 1. A score of 1 indicates identical images, while lower scores represent increasing levels of dissimilarity. **This makes SSIM particularly useful in forensic analysis for assessing whether two images are essentially the same.**

![](../../../zimage/Pasted%20image%2020250816124248.png)

In this case, the calculated SSIM score is `0.997812534804189`.

This value is very close to 1, indicating that the two images are nearly identical in their structure and visual appearance. Such a high SSIM score suggests that the images share almost the same content, with minimal differences that are imperceptible to the human eye.

This high level of similarity, as revealed by the SSIM score, can have significant implications in forensic investigations. It confirms that `suspicious.jpg` is virtually identical to the reference image, likely indicating that the two images were either taken in the same context or represent the same object. **This finding can be used to corroborate evidence, validate the source of an image, or detect potential tampering.**