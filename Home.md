Nebby is a measurement toolkit for identifying congestion control algorithms in the wild.

## Installing Nebby on Linux

Nebby can be installed by running the following commands:

```sh
git clone --recurse-submodules https://github.com/jrcks/Nebby.git
cd Nebby
./install.sh
```

### Potential Bugs

A Bug in **matplotlib** 3.10.0 causes the plot to crash: https://github.com/matplotlib/matplotlib/issues/29350

Fixes:
- Fixed in matplotlib v3.10.1 (which is not yet released)
- Fixed with pygobject >= 3.47.0 (which is not available on Ubuntu 22.04)
- Workaround: pip install matplotlib==3.9.4

**scikit pickle**:  
InconsistentVersionWarning: Trying to unpickle estimator [StandardScaler | GaussianNB] from version 1.1.0 when using version 1.6.1. This might lead to breaking code or invalid results. Use at your own risk. For more info please refer to:
https://scikit-learn.org/stable/model_persistence.html#security-maintainability-limitations

> Also note that there are no supported ways to load a model trained with a different version of scikit-learn. While using [skops.io](https://skops.readthedocs.io/en/stable/modules/classes.html#module-skops.io), [joblib](https://joblib.readthedocs.io/en/latest/index.html#module-joblib), [pickle](https://docs.python.org/3/library/pickle.html#module-pickle), or [cloudpickle](https://github.com/cloudpipe/cloudpickle), models saved using one version of scikit-learn might load in other versions, however, this is entirely unsupported and inadvisable. It should also be kept in mind that operations performed on such data could give different and unexpected results, or even crash your Python process.

## How does Nebby function

Nebby is set up in 2 phases:
1. The *measurement phase*
2. The *analysis phase*

## Measurement phase

The measurement scripts are located in `/scripts` and get used by the test scripts in `/scripts/test`.
To start a new measurement call   
`run_test.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <url>`.
- `cca`: The congestion control algorithm is used as a descriptor for naming the output files or when using iperf3 in `client.sh`
- `predelay`: The pre-delay in milliseconds
- `postdelay`: The post-delay in milliseconds
- `bandwidth`: The bandwidth of the bottleneck
- `buffer_size`: The buffer size in BDP (Bandwidth-Delay Product)
- `url`: The URL of the website to test

### Topology
`run_test.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <url>`

defines

`output_dir = "../measurements"`  
`pcap_file = "test.pcap"`

calls

`simnet.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <url> <pcap_file> <output_dir>`

then

`<pcap_file>`gets converted to `<output_dir>/<cca>-<predelay>-<postdelay>-<bandwidth>-<buffer_size>-{tcp|udp}.csv`

---

`simnet.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <url> <dump> <output_dir>`

defines

`trace_file = "../traces/bw.trace"`  
`bdp = (predelay + postdelay) * bandwith * buffer_size / 4`  
`aqm = "droptail"`

calls

`mm-delay` with `btl.sh <dump> <postdelay> <bdp> <aqm> <cca> <url> <output_dir>`

---

`btl.sh <dump> <postdelay> <buffer_size> <aqm> <cca> <link> <output_dir>`

defines

`trace_file = "../traces/bw.trace"`

calls

`mm-link` with `mm-delay` with `client.sh <cca> <url> <output_dir>`

---

`client.sh <cca> <url> <output_dir>`

defines

`wget_output = "<output_dir>/wget.log"`

## Analysis Phase

### Model training?

analysis/final contains pickle estimator models (see Potential Bugs section above).  
Which are required by `analysis/final/check_cc_file.py`. 

These are likely created using:
`analysis/run-lakshay.py`:  
For training the model on train and saving the parameters of the model
```
run-lakshay.py -t output_file folder_name
```

Maybe also `analysis/webiste/train_model.py` and/or `analysis/webiste/define_cc_degree.py`.

### check_cc_file

`python3 check_cc_file.py [file_path] [p]`

p argument can take y/n :
    y means plot the bytes-in-flight graph, the fit graph and the error graph. 
    n mean plot nothing just output the result.

Filename should be of the form `[algo]-[pre]-[post]-[bw]-[bf]-tcp.csv`
* algo: algo-descriptor
* pre: pre-ow-delay
* post: post-ow-delay
* bw: bottleneck linkspeed in Kbps (either 1000 or 200)
* bf: Buffer size in BDP (where `BDP = (bw * 2 post * bf) /8`)
