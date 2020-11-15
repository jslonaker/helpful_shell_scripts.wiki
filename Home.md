the multi return lines separate the steps.  
1) create auth key and certificate
2) create CSR to the new auth
3) sign csr and return server certificate and private key.

next, you want to add the crt for the authority to your certificate authority store by access windows certificates.

for linux
google.com (lol)


note*
firefox uses its own CA cache.  For development purposes, I often create temporary private CA's and store the authority in firefox, which I also use for debugging my projects and testing new web pages, web apps etc.

Subsequently.. you can use this in a MiTM attack.  I know.. cuz.. i did it for a client lol

ssl intercepted, decrypted in the middleman node, and the request made by the original machine is proxied and sent back as if the mitm node is transparent.  I think I used squid ssl or something and just dumped pcap to logs in deb. core.