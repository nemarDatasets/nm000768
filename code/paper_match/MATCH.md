# Paper/report match of this deposit

- Paper: Keith J. Kawabata Duncan (first author) (2019). Willingness-to-Pay-Associated Right Prefrontal Activation During a Single, Real Use of Cosmetics as Revealed by Functional Near-Infrared Spectroscopy. Frontiers in Human Neuroscience. https://doi.org/10.3389/fnhum.2019.00016
- Association: confirmed (data statement: figshare record 'fNIRS dataset recorded during real use of a cosmetic product' repeats the paper's sample and device / deposit ReferencesAndLink [...]; N: 30 female participants / deposit 30 sub-* folders; task: real application of cosmetic foundations and willingness-to-pay rating / deposit TaskName cosmetic; device: Hitachi ETG-4000, 695/830 nm, 3x11 holder, 52 channels / deposit ETG-4000 csv exports (3x11, 52 channels), 10 Hz, 695/830 nominal; authors: Kawabata Duncan K.J., Tokuda T., Sato C., Tagai K., Dan I. (Front Hum Neurosci 2019) / deposit Authors: Duncan, Keith Kawabata; Ippeita Dan; Tagai; Sat [...]).
- Checked against commit eac88d055d94 of this dataset.
- Licence of the copy used: CC-BY.
- Quotes are verbatim from the paper/report; quotes that the privacy screen flags are withheld (source/page kept).
- Verdicts: agree = same value; fill = stated by the paper/report, missing in the deposit; disagree = different value (the data are kept; see README Known issues).

| fact | deposit value | paper value | verdict | quote | source/page |
| --- | --- | --- | --- | --- | --- |
| device.make | not stated | Hitachi | fill | "Brain hemodynamics were measured using the multichannel fNIRS system ETG-4000 (Hitachi Medical Corporation, Kashiwa, Japan)" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 26 |
| device.model | not stated | ETG-4000 | fill | "Brain hemodynamics were measured using the multichannel fNIRS system ETG-4000 (Hitachi Medical Corporation, Kashiwa, Japan)" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 26 |
| device.wavelengths_nm | 695, 830 | 695, 830 | agree | "with two wavelengths of near-infrared light (695 and 830 nm)" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 26 |
| placement.holder | not stated | 3 x 11 multichannel probe holder | fill | "We used a 3 × 11 multichannel probe holders that consisted of 17 illuminating and 16 detecting probes arranged alternately at an inter-probe distance of 3 cm." | doi:10.3389/fnhum.2019.00016, page 4, paragraph 28 |
| placement.n_sources | 52 | 17 | disagree | "We used a 3 × 11 multichannel probe holders that consisted of 17 illuminating and 16 detecting probes" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 28 |
| placement.n_detectors | 52 | 16 | disagree | "We used a 3 × 11 multichannel probe holders that consisted of 17 illuminating and 16 detecting probes" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 28 |
| placement.sd_distance_mm | not stated | 30 | fill | "arranged alternately at an inter-probe distance of 3 cm" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 28 |
| placement.n_channels | 52 | 52 | agree | "This resulted in 52 channels (CH)." | doi:10.3389/fnhum.2019.00016, page 4, paragraph 29 |
| placement.anchors_10_20 | not stated | Fpz, T3, T4 | fill (note: lower line along the Fpz-T3-T4 horizontal reference curve) | "The fNIRS probes were placed such that Fpz coincided with the sixth probe in the middle column of holders in the 3 × 11 probe holder and the lower line substantially matched the horizontal reference curve" | doi:10.3389/fnhum.2019.00016, page 4, paragraph 29 |
| placement.regions | not stated | prefrontal cortex, dorsolateral prefrontal cortex | fill | "Thus, the probes covered our region of interest, dorsolateral PFC (DLPFC; Jurcak et al., 2007; Figure 2A)." | doi:10.3389/fnhum.2019.00016, page 4, paragraph 29 |
| placement.digitized | no optode coordinates (n/a) | yes | fill | "Then finally, the position of the probe position was recorded using a 3D digitizer (POLHEMUS, Patriot)." | doi:10.3389/fnhum.2019.00016, page 3, paragraph 23 |
| placement.digitizer | not stated | Polhemus 3D digitizer (Patriot per the paper; ISOTRAK II per the repository record) | fill (note: model differs between paper and repository record; see conflicts) | "the position of the probe position was recorded using a 3D digitizer (POLHEMUS, Patriot) \|\| Registration data was collected with a 3D digitizer system (ISOTRAK II, Polhemus Inc.)" | doi:10.3389/fnhum.2019.00016, page 3 ; record > description (Abstract), paragraph 23 |
| participants.n | 30 | 30 | agree (note: two groups of 15 (high/low frequency foundation users)) | "30 female participants (average age: 21.2, SD: 0.86, range 20–22) were tested" | doi:10.3389/fnhum.2019.00016, page 2, paragraph 12 |
| participants.age_mean | not stated | 21.2 | fill | "30 female participants (average age: 21.2, SD: 0.86, range 20–22)" | doi:10.3389/fnhum.2019.00016, page 2, paragraph 12 |
| participants.age_sd | not stated | 0.86 | fill | "30 female participants (average age: 21.2, SD: 0.86, range 20–22)" | doi:10.3389/fnhum.2019.00016, page 2, paragraph 12 |
| participants.age_range | not stated | 20, 22 | fill | "30 female participants (average age: 21.2, SD: 0.86, range 20–22)" | doi:10.3389/fnhum.2019.00016, page 2, paragraph 12 |
| participants.age_unit | not stated | years | fill (note: unit implied (university students)) | "30 female participants (average age: 21.2, SD: 0.86, range 20–22)" | doi:10.3389/fnhum.2019.00016, page 2, paragraph 12 |
| participants.population | not stated | adults | fill (note: healthy female university students) | "All participants were students in Chuo University." | doi:10.3389/fnhum.2019.00016, page 2, paragraph 12 |
| ethics (committee; protocol) | n/a | local ethics committees of both Chuo University and Shiseido Global Innovation Center | stated | "under the approval of the local ethics committees of both Chuo University and Shiseido Global Innovation Center" | doi:10.3389/fnhum.2019.00016, page 2, paragraph 13 |
| ethics (consent) | n/a | written informed consent (Declaration of Helsinki) | stated | "All subjects gave written informed consent in accordance with the Declaration of Helsinki." | doi:10.3389/fnhum.2019.00016, page 2, paragraph 13 |
