## OTORECON

### Basic Information Scan
I use __dnmasscan, whatweb, whois, google_dork, github_dork__ tools for this function. 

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
 - theHarvester
 - crtsh
 - cero
 - scilla
 - shuffledns - all.txt
 - dnsgen - names.txt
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
$ python3 otorecon.py -fl domain_list.txt -sc 200,404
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
- waybackurls
- gau
- getJS
- katana
- cariddi
- hakrawler

```bash
$ python3 otorecon.py -cs all -cl domain_list.txt -cp
$ python3 otorecon.py -cs all -d domain_name
```

Flags |    | Description
--- | --- | ---
-cs | --crawler_scan | Specify crawler tools to run or use "all"
-cl | --crawler_list | Crawler list for the crawler scan.
-cp | --crawler_param | Extracting parameters and extracting js files on endpoints.
-d | --domain_name | Domain name to scan.



### Get Screenshot
This function takes screenshots of domains or URLs. I use gowitness for this function.

```bash
$ python3 otorecon.py -gsc domain_list.txt
```
Flags |    | Description
--- | --- | ---
-gcs | --get_screenshot | URL file for gowitness


### Directory Search Scan 
This function searches directories using gobuster with a domain list or a domain. And the function has 4 wordlist options. These wordlists are;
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