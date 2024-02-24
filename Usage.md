Firstly you don't need to call Otorecon tool like this `python3 otorecon.py`. You can just run `otorecon` command in your terminal.

### Full Scan
I combined five functions with each other and I created the full scan function this way.
```bash
$ python3 otorecon.py -fs domain_name
$ otorecon -fs domain_name
``` 

### Basic Information Scan
I use __dnmasscan__ and __whatweb__ tools for this function. 

```bash
$ python3 otorecon.py -bs all -d example.com
```
Flags |    | Description
--- | ---  | ---
-bs | --basic_scan | Specify tools to run or use "all".
-d | --domain_name | Domain name to scan.

### Subdomain Scan
I use ten tools for this function. These tools are; 
 - subfinder 
 - assetfinder
 - findomain
 - sublist3r
 - theharvester
 - crtsh
 - shuffledns - names.txt
 - dnsgen
 - wfuzz - all.txt
 - altdns - words.txt

```bash
$ python3 otorecon.py -subs all -d example.com -os out_scope.txt
```
Flags |    | Description
--- | ---  | ---
-subs | --subdomain_scan | Specify subdomain tools to run or use "all".
-d | --domain_name | Domain name to scan.
-os | --out_of_scope | Out-of-scope domains file path.

### Filtering
I use __httpx__ tools for this function.

```bash
$ python3 otorecon.py -fl domain_list.txt
$ python3 otorecon.py -fl domain_list.txt -p 443,8443,80,8080
$ python3 otorecon.py -fl domain_list.txt -sc 200
$ python3 otorecon.py -fl domain_list.txt -clr
$ python3 otorecon.py -fl domain_list.txt -p 443,8443,80,8080 -sc 200 -clr
```
Flags |    | Description
--- | --- | ---
-fl | --filter_list | Domain, URL lists for filter.
-p | --ports | Ports for filter -p 80,8443
-sc | --status_codes | Status codes for filter -sc 200 404
-clr | --clear_pc_sc | Clear protocols and status codes from output.

### Crawler Scan
This function first crawls URLs using a lot of tools. After that, the function can parse the results to the two files. One of these files just keeps URLs with ending .js and the other file doesn't keep any .js URL. Then the function gets information from the js file and for the other file places FUZZ in the parameters inside the URLs. I use 11 tools for this function. These tools are;
- crawler.py
- waymac.py
- cocrawl.py
- archive.py
- waybackurls
- gau
- getJS
- katana
- cariddi
- hakrawler
- golinkFinder

```bash
$ python3 otorecon.py -cs all -cl domain_list.txt -cp
$ python3 otorecon.py -cs all -d domain_name
```

Flags |    | Description
--- | --- | ---
-cs | --crawler_scan | Specify crawler tools to run or use "all"
-cl | --crawler_list | Crawler list for the crawler scan.
-cp | --crawler_param | Crawler result parameter.
-d | --domain_name | Domain name to scan.



### Get Screenshot
This function takes screenshots domains or urls. I use gowitness for this function.

```bash
$ python3 otorecon.py -gsc domain_list.txt
```
Flags |    | Description
--- | --- | ---
-gcs | --get_screenshot | URL file for gowitness


### Directory Search Scan 
This function search directories using gobuster with domain list or domain. And the function have 4 wordlists option. These wordlists are;
- rd1000.txt
- raft.txt
- dirm2_3.txt
- dirsearch.txt

```bash
$ python3 otorecon.py -ds raft -dl domain_list.txt 
$ python3 otorecon.py -ds rd1000 -d example.com
```

Flags |    | Description
--- | --- | ---
-ds | --dirsearch_scan | Specify dirsearch wordlists to run or use "all".
-dl | --dirsearch_list | Subdomain list for the directory scan.
-d | --domain_name | Domain name to scan.