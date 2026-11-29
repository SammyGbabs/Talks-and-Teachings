# Listening to the Soil: What Can Bioacoustics and Deep Learning Tell Us About Underground Life?

**APAC AI for Science DevFest 2026** · Google Researcher Groups (GDG AI for Science) · AI for Science track · 25-minute research talk · Presented online, 28 November 2026

**Speaker:** Samuel Babalola, AI/ML Researcher, Ruzivo Research Lab, African Leadership University

📑 [Slides (PDF)](slides.pdf) · 📄 [Paper](https://doi.org/10.1007/978-3-032-36036-6_17) · 💻 [Code (FaunaPulse)](https://github.com/SammyGbabs/FaunaPulse-Capstone-Project)

---

## Abstract

Soil holds a large share of Earth's biodiversity, yet studying soil fauna still depends on destructive sampling. This talk presents research on non-invasive, continuous monitoring of soil fauna activity using passive bioacoustics: a piezoelectric contact sensor captures underground vibrations alongside soil moisture, temperature and humidity, and deep learning classifies the level of biological activity. Because the available recordings came without labels, the work introduces a dual-labelling pipeline that combines acoustic-index thresholding with unsupervised clustering, then resolves disagreements with a model trained on their consensus. The talk closes with the limits of the results and open questions for the field.

## What the talk covers

1. **The problem.** Why digging up soil is a poor way to study what lives in it.
2. **The data.** 588 unlabelled recordings from *Listening to Tropical Forest Soils* (Metcalf et al., 2023), and our own field system for deployment.
3. **Building labels from nothing.** An activity-score threshold and k-means clustering, with a Random Forest resolver for the clips they disagree on.
4. **The classifier.** Five frozen ImageNet backbones with the same trained head, on Mel spectrograms.
5. **What 96% really means.** Proxy labels, transfer to new sensors and soils, and environmental drivers.

## Key results

| | |
|---|---|
| Recordings | 588 one-minute segments |
| Agreement between labellers | ARI 0.543 |
| Final training labels | 163 High · 425 Low |
| Best classifier | InceptionV3: 96.1% accuracy, F1 0.95 (test set of 128) |

The 96.1% is agreement with labels derived from the audio itself, not biological ground truth. A field check found invertebrates where the system predicted High activity, but it was preliminary and covered High sites only.

## Related

- Paper: Babalola, Ogore & Nsabiyumva, *An AI-Powered IoT System for Real-Time, Non-Invasive Monitoring of Soil Biodiversity Using Bioacoustics*, ICICT 2026, Springer LNNS. [doi.org/10.1007/978-3-032-36036-6_17](https://doi.org/10.1007/978-3-032-36036-6_17)
- Dataset: Metcalf et al. (2023), *Listening to Tropical Forest Soils*. [doi.org/10.5061/dryad.05qfttf7t](https://doi.org/10.5061/dryad.05qfttf7t)
- Companion talk, focused on the Python pipeline: [PyCon Tanzania 2026](../2026-Pycon-Tanzania/)

## Contact

[LinkedIn](https://www.linkedin.com/in/sammybabs/) · [GitHub](https://github.com/SammyGbabs)
