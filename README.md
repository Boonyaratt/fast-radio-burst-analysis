# Fast radio burst signal analysis

Why can a radio-signal classifier report 84% training accuracy while failing to distinguish pulse, broad and narrow signals?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## Inspecting the workshop result

The workshop evaluated on its training loader and printed overall accuracy 0.84. Its Pulse, Broad and Narrow correct counts divided by all patches each printed 0.0 (cell 32). A single-output LogSoftmax always returns zero, so the network cannot distinguish the three signal types.

![One normalized observation. The central spectrum, time-axis light curve and frequency profile describe the same signal segment.](figures/radio-spectrum.png)

One normalized observation. The central spectrum, time-axis light curve and frequency profile describe the same signal segment.

## How it works

I studied transient radio signals in a Season 5 workshop. The workshop uses NumPy dynamic spectra and matching CSV labels. The related Kaggle challenge and the workshop demo files are linked separately.

The workshop plots a time-frequency image alongside its frequency profile and light curve. For the classifier, normalized spectra are divided into square patches. The profiles support visual interpretation while the network consumes image patches.

```mermaid
flowchart TD
    n0["Dynamic spectrum"]
    n1["Normalize"]
    n2["Frequency profile and light curve"]
    n3["Square patches"]
    n4["Workshop classifier"]
    n5["Patch scores"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n3 --> n4
    n4 --> n5
```

## Challenge brief

The related competition distributes spectra under train/ and provides train-labels-corrected/ for annotations whose lengths needed correction. Submission IDs combine a filename and an index. Kaggle uses macro-F1. The workshop notebook uses its separate demo files for the exercise reported here.

The challenge uses the filename and interval index to locate the prediction within a spectrum. A pulse flag therefore describes a particular interval, rather than the entire observation. The workshop’s patch-level training diagnostics answer a different question from the competition’s macro-F1 on held-out intervals.

- [Related Kaggle challenge brief](https://www.kaggle.com/competitions/signal-fast-radio-burst-detection) · [Related competition data](https://www.kaggle.com/competitions/signal-fast-radio-burst-detection/data)
- [Workshop demo data](https://drive.google.com/drive/folders/1JwN-qQtZVxkW2--SSYR8XC69k8kiA0Lf)

## Run the project

Use the demo data folder from the workshop notebook, mount it in Colab and set dataset_dir. Run the example spectra before the patch-classification exercise. Workshop curated by Sanhanat Deesamutara, School of Physics, Institute of Science, SUT, for SuperAI Engineer Season 5.

[Main notebook](notebooks/main.ipynb)

Archived source: `Copy of SuperAI-Engineer_Week3_Workshop_Published.ipynb`. Cell numbers refer to the saved notebook order.
