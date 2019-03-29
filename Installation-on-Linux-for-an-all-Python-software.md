**1.** Install Anaconda with python 3.6

**2.** Launch Anaconda prompt and type the following in order (_pathoffile_ is the directory to which the provided files were downloaded to):
```
cd pathoffile
conda env create -f environment.yml -n stneuronet
source activate stneuronet
pip install matlab
```
for TensorFlow with GPU support
```
pip install tensorflow-gpu==1.4 --ignore-installed
```
or for CPU-only TensorFlow

```
pip install tensorflow==1.4 --ignore-installed
```
```
pip install niftynet==0.2.0.post1
```

**3.** Be sure to have MATLAB Runtime 9.3 installed before going to step 4. ([installation link][runtime-link])

**4.** In Anaconda Prompt type:
```
cd Python\ Pkg/for_redistribution_files_only/Linux/
python setup.py install
export LD_LIBRARY_PATH= ${LD_LIBRARY_PATH}:/usr/local/MATLAB/MATLAB_Runtime/v93/runtime/glnxa64:/usr/local/MATLAB/MATLAB_Runtime/v93/bin/glnxa64:/usr/local/MATLAB/MATLAB_Runtime/v93/sys/os/glnxa64:/usr/local/MATLAB/MATLAB_Runtime/v93/sys/opengl/lib/glnxa64
```

**5.** Proceed to [this page][link-add-stneuro] to override some files of the niftynet package with the ones we provide.

[link-add-stneuro]: https://github.com/soltanianzadeh/STNeuroNet/wiki/Adding-STNeuroNet-to-the-niftynet-pipeline
[runtime-link]: https://www.mathworks.com/products/compiler/matlab-runtime.html
[cuda-link]: https://www.tensorflow.org/install/gpu
[tf-install]: https://www.tensorflow.org/install/pip
[tf-pypi-gpu]: https://pypi.org/project/tensorflow-gpu/
[tf-pypi]: https://pypi.org/project/tensorflow/
[matlab-runtime]: http://www.mathworks.com/products/compiler/mcr/index.html
