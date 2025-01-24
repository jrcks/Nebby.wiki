# Nebby

Nebby is a measurement toolkit for identifying congestion control algorithms in the wild.

## Installing Nebby on Linux

Nebby can be installed by running the following commands:

```sh
git clone --recurse-submodules git@github.com:jrcks/Nebby.git
cd Nebby
./install.sh
```

## How does Nebby function

Nebby is set up in 2 phases:
1. The *measurement phase*
2. The *analysis phase*

## Measurement phase

The measurement scripts are located in `/scripts/` and get used by the test scripts in `/scripts/test/`.

### Topology
`run_test.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <file_name>`

defines

`output_dir = "../measurements"`  
`pcap_file = "test.pcap"`

calls

`simnet.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <file_name> <pcap_file> <output_dir>`

then

`<pcap_file>`gets converted to `<output_dir>/<cca>-{tcp|udp}.csv`

---

`simnet.sh <cca> <predelay> <postdelay> <bandwidth> <buffer_size> <link> <dump> <output_dir>`

defines

`trace_file = "../traces/bw.trace"`  
`bdp = (predelay + postdelay) * bandwith * buffer_size / 4`  
`aqm = "droptail"`

calls

`mm-delay` with `btl.sh <dump> <postdelay> <bdp> <aqm> <cca> <link> <output_dir>`

---

`btl.sh <dump> <postdelay> <buffer_size> <aqm> <cca> <link> <output_dir>`

defines

`trace_file = "../traces/bw.trace"`

calls

`mm-link` with `mm-delay` with `client.sh <cca> <link> <output_dir>`

---

`client.sh <cca> <link> <output_dir>`

defines

`wget_output = "<output_dir>/wget.log"`

## Analysis Phase

TODO!