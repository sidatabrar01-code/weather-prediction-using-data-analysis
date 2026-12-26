# Interview preparation

**What did you build?** I compared two ways of predicting the next four temperature readings from one week of data. A forest treats the 28 readings as separate inputs. An LSTM processes them in order. I compared both against the latest reading and the same time yesterday.

**What went wrong in the first experiment?** At time t, the shifted column held temperature at t+1. When the LSTM was asked to predict t+1, it already had that answer in its last input row. I removed that feature and built inputs and labels from separate parts of each window. I also stopped interpolating between observations because the later endpoint would be unavailable at forecast time.

**Why use a chronological split?** It simulates learning from earlier periods and testing on later ones. The notebook checks that forecast targets never overlap across splits. Observed history can overlap because it is already known at the time of each prediction.

**Which model wins?** Quote only results you can reproduce. The included chart uses artificial data. For real findings, rerun with IMDAA, name the city and test dates, and compare errors separately at each horizon.

**What would you improve?** Investigate the largest errors by season. Use expanding training windows to check several test years. Tune on validation data and repeat neural network training with multiple seeds.
