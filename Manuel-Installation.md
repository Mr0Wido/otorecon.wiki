## Manuel Installation of some tools in Otorecon

First you need golan-go for a lot of tools.

```bash
$ sudo apt-get install golang-go
```

#### [Whatweb](https://github.com/urbanadventurer/WhatWeb)

```bash
$ sudo apt-get install whatweb
```
or
```bash
$ git clone https://github.com/urbanadventurer/WhatWeb.git
$ cd WhatWeb
$ cp whatweb /usr/bin/whatweb
```

#### [Subfinder](https://github.com/projectdiscovery/subfinder)

```bash
$ sudo apt-get install subfinder
```
or
```bash
$ go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
```

#### [Assetfinder](https://github.com/tomnomnom/assetfinder)

```bash
$ sudo apt-get install subfinder
```

or
```bash
$ go install -v github.com/tomnomnom/assetfinder@latest
$ cp ~/go/bin/assetfinder /usr/bin/assetfinder
```

#### [Findomain](https://github.com/Findomain/Findomain/blob/master/docs/INSTALLATION.md#installation-in-linux-using-compiled-artifacts)

```bash
$ curl -LO https://github.com/findomain/findomain/releases/latest/download/findomain-linux-i386.zip
$ unzip findomain-linux-i386.zip
$ chmod +x findomain
$ sudo mv findomain /usr/bin/findomain
$ sudo -rm findomain-linux-i386.zip
```

#### [Sublist3r](https://github.com/aboul3la/Sublist3r)

```bash
$ sudo apt-get install sublist3r
```

#### [theHarvester](https://github.com/laramies/theHarvester?tab=readme-ov-file)

```bash
$ sudo apt-get install theharvester
```

#### [Massdns](https://github.com/blechschmidt/massdns)

```bash
$ sudo apt-get install massdns
```

#### [Dnsgen](https://github.com/ProjectAnte/dnsgen)

```bash
$ sudo apt-get install dnsgen
```

#### [Altdns](https://github.com/infosec-au/altdns)

```bash
$ sudo apt-get install altdns
```
or 
```bash
$ pip3 install py-altdns==1.0.2
```

#### [Wfuzz](https://github.com/xmendez/wfuzz)

```bash 
$ sudo apt-get install wfuzz
```
or
```bash
$ pip install wfuzz
```

#### [HTTPX](https://github.com/projectdiscovery/httpx)

```bash
$ go install -v github.com/projectdiscovery/httpx/cmd/httpx@latest
$ cp ~/go/bin/httpx /usr/bin/httpx
```

#### [Katana](https://github.com/projectdiscovery/katana)

```bash
$ go install github.com/projectdiscovery/katana/cmd/katana@latest
$ cp ~/go/bin/katana /usr/bin/katana
```

#### [Hakrawler](https://github.com/hakluke/hakrawler)

```bash
$ go install github.com/hakluke/hakrawler@latest
$ cp ~/go/bin/hakrawler /usr/bin/hakrawler
```

#### [GolinkFinder](https://github.com/0xsha/GoLinkFinder)

```bash
$ go install github.com/0xsha/GoLinkFinder@latest
$ cp ~/go/bin/GoLinkFinder /usr/bin/golinkfinder
```

#### [GetJS](https://github.com/003random/getJS)

```bash
$ go install github.com/003random/getJS@latest
$ cp ~/go/bin/getJS  /usr/bin/getjs
```

#### [Waybackurls](https://github.com/tomnomnom/waybackurls)

```bash
$ go install github.com/tomnomnom/waybackurls@latest
$ cp ~/go/bin/waybackurls  /usr/bin/waybackurls
```

#### [Gau](https://github.com/lc/gau)

```bash
$ go install github.com/lc/gau/v2/cmd/gau@latest
$ cp ~/go/bin/gau  /usr/bin/gau
```

#### [Cariddi](https://github.com/edoardottt/cariddi)

```bash
$ go install -v github.com/edoardottt/cariddi/cmd/cariddi@latest
$ cp ~/go/bin/cariddi  /usr/bin/cariddi
```

#### [Shuffledns](https://github.com/projectdiscovery/shuffledns)

```bash
$ go install -v github.com/projectdiscovery/shuffledns/cmd/shuffledns@latestt 
$ cp ~/go/bin/shuffledns  /usr/bin/shuffledns"
```

#### [Gobuster](https://github.com/OJ/gobuster)

```bash
$ sudo apt-get install gobuster
```

#### [Gowitness]()

```bash
$ go install -v github.com/sensepost/gowitness@latest
$ cp ~/go/bin/gowitness /usr/bin/gowitness
```