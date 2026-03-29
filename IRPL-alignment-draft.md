# IRPL Testbed Alignment Procedure

This page describes the standard procedure for aligning the IRPL testbed. Where a step establishes a fiducial or locked reference, treat it as a **do not move** point unless there is a deliberate reason to re-baseline the system.

> [!IMPORTANT]
> Before starting, set the **SLM to FLAT** and confirm that all optics expected to be in the beam path are installed correctly.

---

## 1. Align the beam through the centre of the beamsplitter cube

Use the **red laser** and walk the beam using **M1** and the **SLM mount**.

1. Ensure the **SLM is set to FLAT**.
2. Adjust the beam so it lands near the centre of **M1** and the **SLM**, with **no vignetting**.
3. Centre the beam on **TS1** and **TS2**.  
   - Take TS1 in and out so see beam at TS1 and TS2 respectively
   - If this causes vignetting on **M1** or the **SLM**, something is mounted in the wrong position.
1. Screw the target into the **PSF camera aperture** and adjust **M2** so the beam hits the target centre.  
   - Check that the beam is **not vignetted on M2**.
5. Screw the target into the **Backref camera aperture** and adjust **M1** so the beam hits the target centre.  
   - Check that the beam is **not vignetted on M1**.

> [!WARNING]
> If centring the beam forces vignetting anywhere in the path, do **not** continue. Fix the mechanical placement first.

---

## 2. Focus the PSF camera with respect to L3  
🎯 **This sets the global focus reference —  Fiducial 1** 🎯
![alt](url)
> [!CAUTION]
> Once **Fiducial 1** is established, **lock PSF camera focus stage and do not change it**.

1. Place the **OAP collimator** in its cage mount on the magnetic post in front of the beamsplitter cube, as per photo:
   ![Placeholder image for OAP collimator placement in front of BS cube](images/pic-1-placeholder.png)
![alt](url)
2. Confirm the connector type is correct (**check PC vs APC**).
3. Set the collimator height by temporarily threading it onto the rods and adjusting the post height.
4. Adjust the angle and tilt of the OAP collimator so that it hits the centre of the **PSF camera**.
   - Small slips of paper can be used for fine tilt adjustment, as per photo.
   - A useful approach is to first connect the **red laser**, remove **L3**, and screw the target onto the PSF camera aperture to set the angle, then replace **L3**.
5. Connect the **IR light** and carefully adjust the **PSF camera focus** while inspecting the PSF.

---

## 3. Set the input collimation for both beams

1. Open the iris to 8 mm (larger than final beam size).
2. Place a mirror on a post in front of the **SLM** so the measurement is not affected by the SLM, as per photo:  
   ![Placeholder image for temporary mirror placement in front of SLM](images/pic-2-placeholder.png)
3. Adjust the mirror so the beam passes through the beamsplitter cube and onto **L3 → PSF camera**.
   - Using the **red laser first** is usually easiest.
4. Block **Beam 2**.
5. Check the focus on the **PSF camera**.
   - If you are unsure whether the image is at focus, note the **PSF camera micrometer value**, rack the focus back and forth, then return exactly to the recorded value.
1. **If** the focus is poor, slide the cage plate holding the fibre in the collimator backward or forward after loosening the relevant screws.
2. Block **Beam 1** instead and repeat the same checks for the other beam.
3. Remove the temporary mirror.

---

## 4. Confirm the SLM calibration

1. With the temporary mirror removed, set the **SLM to FLAT**.
2. Check that the **PSF focus** is unchanged from Step 3.
3. Check that no additional aberrations appear compared with the mirror-in configuration.

> [!IMPORTANT]
> If the focus or aberrations change when the SLM is returned to the beam path, there is an **SLM calibration issue** that must be fixed **before proceeding**.

---

## 5. Focus the Back-reflection camera  
🎯 **This sets the fibre-injection focus reference — Fiducial 2** 🎯

> [!CAUTION]
> Once **Fiducial 2** is established, **lock Backref camera focus stage and do not change it**

1. Remove **L2**.
2. Position the **OAP collimator** on its post as shown below so that it hits the centre of the **Backref camera**.  
   ![Placeholder image for OAP collimator placement for Backref camera focus](images/pic-3-placeholder.png)
3. Use the **red laser** and place the target on the **Backref camera aperture** to help centre the beam.
4. Adjust the **Backref camera focus** while carefully inspecting the PSF.

---

## 6. Align the Backref camera

1. Insert a **single-mode fibre (SMF)** in place of the **photonic lantern (PL)** in the fibre-injection optics (**L5**).
2. Tweak **M1** so that the PSF is centred on the detector.
3. Adjust the **L5 focus** so the PSF is in focus.

> [!NOTE]
> This is **not necessarily** the final L5 focus for the PL. The PL polishing can change the flange-to-focus distance relative to the SMF.

---


> [!IMPORTANT]
> The following steps must be repeated whenever a **new PL or fibre** is installed.

### 7 Set the fibre-injection focus and target position

1. Back-illuminate the **PL** by coupling **broadband light** into the **MCF end** using the OAP collimator on the magnetic post.
   - Use **broadband light, not a laser**.
   - Turn off the main beam (**Beam 1 / Beam 2**).
   - Place the post on the breadboard between the camera and **L7** as shown in the photo below.
   - The height should roughly align with the lens, the aiming does **not** need to be especially precise at this stage.
   ![Placeholder image for PL back-illumination setup](images/pic-4-placeholder.png)
2. Increase the integration time on the **Backref camera** and tweak the position and angle of the OAP collimator until a bright image is visible.
3. Set the final **L5** focus.
   - Reduce the integration time until the mode field image is clean.  
     ![Placeholder image for clean mode field on Backref camera](images/pic-5-placeholder.png)
   - Adjust **L5** focus until the image is sharp, using the **edges of the core** as the reference rather than the mode field itself.
   - Save a reference image for later measurement of the **core radius** and **core position**.

> [!CAUTION]
> Once the final **L5** focus is set for the installed fibre, **lock it and do not change it**.

---

## 8. Set the PSF target position

1. Turn off the back-illumination light and turn on **Beam 1**.
2. Look for the **back-reflected PSF** on the Backref camera.
   - You may need to place the beam-blocking element (“t-shirt guy”) between the beamsplitter cube and the **PSF camera** to suppress ghosts.
3. If the PSF is not visible:
   - Disable any camera cropping.
   - Increase the integration time.
   - Tweak the angle of the **SLM mount** if needed to bring the PSF into view.
4. Turn the back-illumination back on.
5. Adjust the power of the main-beam laser and/or the back-illumination source so that both the **mode field** and the **PSF** are exposed well on the Backref camera.
6. ❗️ Use the **tip/tilt on the SLM mount** to position the PSF precisely at the centre of the mode field. ❗️
   ![Placeholder image for PSF centred on fibre mode field](images/pic-6-placeholder.png)
---

## 9. Establish the PSF hotspot  
 🎯 **This sets the global beam-angle / image-position reference — Fiducial 3** 🎯

1. If needed, tweak **M2** so the PSF is centred on the **PSF camera**.
2. Record the exact pixel position of the PSF on the camera.
3. Save reference images showing this position clearly.

> [!IMPORTANT]
> This recorded PSF position is the **hotspot**.  
> All future beam-angle alignments, for example when correcting drift, should return the PSF to **this exact hotspot**.

---

## Summary of locked references

- **Fiducial 1:** PSF camera focus
- **Fiducial 2:** Backref camera focus
- **Fiducial 3:** PSF hotspot / global beam-angle reference
- **Final L5 focus:** Locked for the currently installed PL or fibre

> [!TIP]
> Whenever a fiducial is set, save reference images and note any relevant micrometer readings.
