# Do Earthworms Make Sounds? Decoding the Vibrations of Soil Life with Python

**PyCon Tanzania 2026** · Data, AI & ML track · 30-minute talk · Presented live online via Google Meet

**Speaker:** Samuel Babalola, AI/ML Researcher, Ruzivo Research Lab, African Leadership University

📑 [Slides (PDF)](slides.pdf) · 💻 [Code and notebook](https://github.com/SammyGbabs/Do-earthworms-make-sounds) · 📄 [Paper](https://doi.org/10.1007/978-3-032-36036-6_17)

---

## Abstract

Have you ever wondered what goes on beneath our feet? Humans talk, lions roar, birds sing, but do the earthworms and ants living in the soil make sound too? They do, as tiny vibrations we never hear. Soil bioacoustics, an emerging field, studies these sounds to understand life underground. Piezoelectric sensors capture the vibrations, and Python turns those recordings into a measure of how alive our soil is. Along the way, this talk tackles a problem most ML engineers face: unlabelled data. Using soil sounds as a case study, you'll leave with a recipe for labelling your own data with Python.

## What the talk covers

1. **The signal.** A piezoelectric disc pressed into the soil records vibrations, and an ESP32 uploads the clips. From there on, everything is Python.
2. **The real problem.** 588 recordings and no labels.
3. **Sound to numbers.** Two ecoacoustic indices computed with `librosa`: the bioacoustic index and event density.
4. **Two independent labellers.** A percentile threshold on an activity score (`pandas`) and KMeans clustering (`scikit-learn`).
5. **Agreement and consensus.** Keep the labels both methods agree on, then train a Random Forest on them to settle the disputed clips.
6. **Live demo.** The labelling pipeline run end to end in a notebook.
7. **From labels to a live API.** Mel spectrograms, transfer learning with Keras (InceptionV3), and a FastAPI service in Docker on Hugging Face Spaces.
8. **Lessons.** A pandas index-alignment bug, why not to render spectrograms to PNG, and moving inference onto the device.

## Key results

| | |
|---|---|
| Recordings | 588 soil vibration clips |
| Agreement between the two labellers | 87.1% (ARI 0.543) |
| Disputed clips settled by the Random Forest | 76 |
| Final training labels | 207 High · 381 Low |
| Best classifier | InceptionV3, 96.1% test accuracy |

## The recipe, for any unlabelled dataset

1. **Domain features:** use what experts in the field already measure.
2. **Two independent labellers:** a simple rule and a clustering method.
3. **Measure agreement:** trust the labels both methods give.
4. **Learn the rest:** train on the consensus and let it settle the disputes.

## Questions worth knowing the answers to

**Why two clusters when the silhouette score prefers three?**
The silhouette is slightly higher for k = 3 (0.512 vs 0.459), but the method depends on the two labellers agreeing. With two classes they agree on 87% of clips; with three, on only 63%.

**Why the 75th percentile?**
It's a conservative assumption: only clearly busy clips count as High. Otsu's method suggests around the 67th percentile, and agreement with clustering stays above 80% from the 60th to the 80th. The threshold was deliberately not tuned to match the clustering, because that would make the agreement check circular.

## Built with

`librosa` · `numpy` · `pandas` · `scikit-learn` · `TensorFlow / Keras` · `FastAPI` · `Docker` · `Hugging Face Spaces` · `ESP32`

## Related

- Paper: Babalola, Ogore & Nsabiyumva, *An AI-Powered IoT System for Real-Time, Non-Invasive Monitoring of Soil Biodiversity Using Bioacoustics*, ICICT 2026, Springer LNNS. [doi.org/10.1007/978-3-032-36036-6_17](https://doi.org/10.1007/978-3-032-36036-6_17)
- Full project (FaunaPulse): [github.com/SammyGbabs/FaunaPulse-Capstone-Project](https://github.com/SammyGbabs/FaunaPulse-Capstone-Project)

## Contact

[LinkedIn](https://www.linkedin.com/in/sammybabs/) · [GitHub](https://github.com/SammyGbabs)
