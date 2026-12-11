# Rising Edge Asymmetry for Detector Waveforms

Python functions that measure how lopsided (skewed) the rising edge of a particle detector waveform is. I wrote these as my part of a UC San Diego data science capstone project on data from the Majorana Demonstrator neutrino experiment, where rising edge asymmetry is one of the features fed into machine learning models that classify detector events.

Full team project: [MajoranaNeutrinoHunt](https://github.com/matthewsegovia/MajoranaNeutrinoHunt)

## At a glance

- **Input:** One waveform (a time series of detector charge) and `tp0`, the index where the rising edge starts.
- **Method:** Linearly interpolates the waveform from `tp0` to its peak, then takes the skewness of that rising edge with `scipy.stats.skew`.
- **Output:** One number, the rising edge asymmetry, used as a model feature.
- **Tools:** Python, NumPy, SciPy, h5py, Matplotlib.

## Files

| File | What it does |
|---|---|
| `RSA.py` | `rsa(waveform, tp0)` returns the rising edge skewness |
| `RSA_plot.py` | Same function, plus a plot of the waveform, the interpolated rising edge and the 10%, 50% and 99.9% charge points |

## Run it

1. Download a training file from the [Majorana Demonstrator data release on Zenodo](https://zenodo.org/records/8257027), for example `MJD_Train_0.hdf5`, into this folder.
2. Install the requirements:

   ```bash
   pip install -r requirements.txt
   ```

3. Call the function on a waveform:

   ```python
   import h5py, numpy as np
   from RSA import rsa

   with h5py.File('MJD_Train_0.hdf5', 'r') as f:
       waveforms = np.array(f['raw_waveform'])
       i = 0
       print(rsa(waveforms[i], f['tp0'][i]))
   ```
