# Setting the client in Nebby
The client is set using the `/scripts/client.sh` and is the first step in using Nebby.
To use a client you simply have to comment it in while commenting the old client.

The scripts gets called from `btl.sh` using `mm-link` and `mm-delay`. It passes three arguments:
1. The congestion control algorithm,
2. The URL and
3. The logging output directory path.

Currently there are four different clients to choose from.

## iPerf3 client and server
The iPerf3 client uses to following command to make a connection and retrieve data:
```bash
iperf3 -c <URL> -p 8081 -R -C <cca> -t 60 -M 100
```
iPerf3 is configured with the following [parameters](https://iperf.fr/iperf-doc.php#3doc):
- `-c` - Run in client mode and connect to `<URL>`,
- `-p` - Connect to port `8081`,
- `-R` - Run in reverse mode i.e. the server sends and the client receives data,
- `-C` - Set the congestion control algorithm to use to `<cca>`,
- `-t` - Transmit for 60 seconds,
- `-M` - Set the TCP maximum segment size (MSS) to 100.

A corresponding target server has to be running on port `8081` using the following command:
```bash
iperf3 -s -p 8081
```

You must allow the congestion control algorithm, e.g. by activating it at least once, before using it with iPerf or else you may get the error message `iperf3: error - unable to set TCP_CONGESTION: Supplied congestion control algorithm not supported on this host`. 
Use the following command to list all allowed congestion control algorithms:
```bash
sysctl -n net.ipv4.tcp_allowed_congestion_control
```
To allow a congestion control algorithm in Ubuntu you can use `sysctl` with the following command:
```bash
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr
```
It is recommended to use the `loadCCAs.sh` script to load all available congestion control algorithms and activate them before using Nebby.

If a given congestion control algorithm is not available, the data transfer is aborted.

## Wget client
The wget client can be used in two different ways:
1. Without logging, if the `wget_output` in `client.sh` variable is set,
2. With logging, if the `wget_output` in `client.sh` variable is not set.

Either way the downloaded data will be written into `<output_dir>/index.html`.

### Wget client with logging
When the `wget_output` variable is set, the output of wget gets logged into this file using the following command:
```bash
wget -U Mozilla --tries=1 --timeout=30 <URL> -O "$output_dir/index.html" &>> <wget_output>
```

### Wget client without logging
When the `wget_output` variable is not set, wget gets the data using the following command:
```bash
wget -U Mozilla --tries=1 --timeout=30 <URL> -O "$output_dir/index.html"
```

## Selenium client
TODO: The selenium client is called using the following command:
```bash
python3 ../selenium/chrome/spotify.py "$name"
```

## Custom clients
The custom clients are located in the `/custom_clients/` folder and consist of two pairs of clients:
1. The server and client script and
2. The sender and receiver script.

Please note that you can only use on pair of scripts and only use them together!
To use them uncomment the whole block, consisting of changing into the `/custom_clients/` directory, compiling the code, running it and changing back.

The client expects the server to run at `<URL>` port `8081` by default and gets compiled and run using the following commands:
```bash
cd ../custom_clients
gcc ./client.c -o ./client -lpthread
sudo ./client <URL> 1
cd - 1> /dev/null
```

The sender expects the receiver to run at `<URL>` port `8081` by default and gets compiled and run using the following commands:
```bash
cd ../custom_clients
gcc ./sender.c -o ./sender -lpthread
sudo ./sender <URL> <cca> "./websites/index.html"
cd - 1>/dev/null
```

When using the server and client, the congestion control algorithm is set on the server and thus the test script `run_test.sh` can only measure one congestion control algorithm. If you want to measure multiple congestion control algorithms you should use the sender and receiver.

### Server and client
The server code is a static TCP server running on port `8081` by default. It also logs the TCP statistics into `stats.csv` after each connection.
It accepts the following optional arguments:
1. The file to read data from and serve to the client, (`./index.html` by default)
2. The congestion control algorithm to use. (`cubic` by default)

The client is a TCP client connecting to the server on port `8081` by default. It also saves the received data into a file (`/dev/null` by default).
It accepts the following optional arguments:
1. The destination IP address to connect to, (`127.0.0.1` by default)
2. The number of connections to make. (`1` by default)

Note: **Most CCAs require `sudo` permissions to be activated**  
If a given CCA cannot be activated, an error `Congestion control algorithm failure: Operation not permitted` is emitted once a client connects and the default CCA (CUBIC) is used instead.

### Sender and receiver
The sender is a static TCP sender sending data on port `8081` by default. It also logs the TCP statistics into `stats.csv` of each connection it sends data on.
It accepts the following optional arguments:
1. The destination IP address to connect to, (`127.0.0.1` by default)
2. The congestion control algorithm to use, (`cubic` by default)
3. The file to read data from and serve to the client, (`./index.html` by default)
4. The number of connections to make. (`1` by default)

The receiver is a TCP client connecting to the sender on port `8081` by default. It also saves the received data into a file (`/dev/null` by default).
The receiver does not accept any arguments and should be run on a remote server as the test script uses the sender to measure the connection.
