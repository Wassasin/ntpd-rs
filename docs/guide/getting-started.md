# Getting started

Statime is an implementation of the NTP, NTS and CSPTP protocols. It aims to synchronize your system's clock to time received from the internet. It can also, when [configured as a server](server-setup.md), provide time to other machines on the network.

## Installation

Installation instructions for your system can be found in the [installation guide](installation.md). For first-time users, we strongly recommend using either packages from your OS package repository, or the packages we provide. If you have installed Statime from source, and you have installed files in locations other than the default, you may need to modify the instructions below.

## Checking the synchronization

The default configuration for Statime sets it up to synchronize with four servers chosen from [the NTP pool](https://www.ntppool.org). We can check its synchronization status using:
```sh
statime status
```

If everything is installed and working correctly this will display information looking like:
```
Synchronization status:
Offset:         +1.229us±308.412us
Delay:           5.007ms
NTP Stratum:     2
```

The status command gives some general information on the time synchronization. The offset is the estimated difference between the local clock and the time sources, followed by the uncertainty of that estimate. The delay is a measure of the communication delay to the most precise time source. NTP Stratum can be explained to be the number of hops between us and a reference source of time such as an atomic clock or GPS receiver. Statime's stratum will always be at least 2 when configured as a client using only sources from across the internet.

We can check the status of all the configured time sources using:
```sh
statime source list
```

This should look like:
```
Sources:                                                        age of
                                                             last mea-     poll
used id    name                            offset      delay  surement interval
===============================================================================
     1     ntpd-rs.pool.ntp.org:123 (NTP pool 4/4)
 X   1/0   109.190.177.203:123           +2.314ms    5.022ms    49.5m     1.2h 
 X   1/1   45.138.55.60:123              +0.612ms    7.903ms    40.8m     1.2h 
 X   1/2   217.154.21.219:123            +2.096ms    5.327ms    40.3m     1.2h 
 X   1/3   82.67.232.20:123              +2.974ms    6.011ms    47.3m     1.2h 
-------------------------------------------------------------------------------
```

This command lists each of the time sources, showing whether it is currently in use, the assigned ID (for a source from a pool, prefixed with the pool's ID), the name of the time source, the measured offset, and the delay to the server. The age of the last measurement indicates how long ago the time source was used to measure the time. Finally we show the poll interval used for that particular source. The poll interval is chosen within the configured range, but a server can exceed that range by requesting us to do fewer queries.

## Configuring a custom time source

The sources Statime uses to get the current time can be configured in the `/etc/statime/statime.toml` configuration file. Suppose that, in addition to the sources from the NTP pool, we also always want to use two sources from the [time.nl](https://time.nl) pool. To do this, we add the following lines to the configuration file:
```toml
[[source]]
mode = "pool"
address = "ntp.time.nl"
count = 2
```

After restarting the daemon (using `sudo systemctl restart statime` if you are using Linux) and waiting a bit for it to synchronize, the status now looks like:
```
Synchronization status:
Offset:         +132.166us±2.938ms
Delay:           6.730ms
NTP Stratum:     2
```

And the source list now looks like:
```
Sources:                                                        age of
                                                             last mea-     poll
used id    name                            offset      delay  surement interval
===============================================================================
     1     ntpd-rs.pool.ntp.org:123 (NTP pool 4/4)
     1/2   51.68.232.126:123           -432.190us    2.610ms    35.3s     1.1m 
 X   1/3   51.91.67.70:123               -1.071ms    2.597ms    34.9s     1.1m 
 X   1/4   91.206.229.239:123          +220.946us    0.667ms    34.9s     1.1m 
     1/5   37.60.226.187:123             -6.165ms   10.733ms    36.5s     1.1m 
-------------------------------------------------------------------------------
     2     ntp.time.nl:123 (NTP pool 2/2)
 X   2/0   94.198.159.10:123             -3.374ms    7.709ms    35.3s     1.1m 
 X   2/1   94.198.159.14:123             -2.225ms    7.495ms    34.0s     1.1m 
-------------------------------------------------------------------------------
```

We now see the two servers from `time.nl` added to the list of sources.

## Where to go from here

You now have a working NTP client, can check its status, and if desired modify
the sources it uses for time. There are multiple directions to go from here.

If you want more certainty around the authenticity of your time sources, you
can take a look at [using NTS](nts.md).

Setting up your own time server is explained in our [server setup guide](server-setup.md).

When operating Statime as part of a larger critical system, you may also be
interested in our [guidance on hardening Statime](security-guidance.md).
