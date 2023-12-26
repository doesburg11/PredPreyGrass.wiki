## Possible Pettingzoo installation issues

The following known issues have been encountered implementing the (SISL) environment 'pursuit_v4' from PettingZoo version 1.24.2 (16 November 2023)

Requirements:
pettingzoo[sisl]==1.24.2
stable-baselines3==2.2.1
supersuit==3.9.1
pymunk

1) swig error:
sudo apt install swig

2) "libGL error: failed to load driver: swrast" requires 'conda install -c conda-forge gcc=12.1.0'
(https://stackoverflow.com/questions/72540359/glibcxx-3-4-30-not-found-for-librosa-in-conda-virtual-environment-after-tryin)


