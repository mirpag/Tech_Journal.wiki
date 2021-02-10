## theHarvester
_A tool for gathering e-mail accounts and subdomain names from public sources._

Example:
`theHarvester -d chegg.com -l 500 -b google`

`-d`: the domain to search or company name (chegg.com)

`-l`: limit the number of results to work with (500)

`-b`: data source: google, bing, yahoo, twitter, linkedin, etc. 

## metagoofil
_Allows you to extract metadata of public documents_

Example:
`sudo metagoofil -d chegg.com -t pdf -l 15 -o metagoo_out/`

`-d`: domain to search (chegg.com)

`-t`: filetype to download (pdf, doc, xls, ppt, odp, ods, docx, xlsx, pptx)

`-l`: limit of results to search (default 200)

`-o`: working directory (location to save downloaded files)

## dnsrecon
_Included in Kali. Offers a streamlined approach to gathering data._

Example:

`dnsrecon -d chegg.com -a`

`-d`: domain (chegg.com)

`-a`: zone transfer


## netcraft
_Online browser-based tool that will find out the technologies and infrastructure used by any site._

Under "What's that site running?" just pop in the domain name and click the arrow! It will go into background, network, IP delegation, SSL/TLS, Web Trackers, etc. 

[https://www.netcraft.com/](https://www.netcraft.com/)

## Further Learning
1. In addition to providing emails, hostnames, and IP addresses, theHarvester can also output the results found to an HTML or XML file using the `-f` option. It can do a port scan and check for takeovers with option `-p`, as well as performing a DNS brute force with option `-c`.
1. Zone transfers using dnsrecon are used to decipher the topology of a network. It will send a DNS query to list all the DNS info (name servers, host names, MX records, CNAME records, Time to Live, etc.)
1. Metagoofil performs a search in Google to find and download the document type requested to the specified directory and then extract the metadata with libraries like Hachoir, PdfMiner? and others. It will generate a report with usernames, software versions, server names, and machine names that might be helpful information during recon. 

### References
1. [https://tools.kali.org/information-gathering/theharvester](https://tools.kali.org/information-gathering/theharvester)
1. [https://pentestlab.blog/2012/11/13/dns-reconnaissance-dnsrecon/](https://pentestlab.blog/2012/11/13/dns-reconnaissance-dnsrecon/)
1. [https://tools.kali.org/information-gathering/metagoofil](https://tools.kali.org/information-gathering/metagoofil)