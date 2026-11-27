SOP Doc.
-to migrate from  the godaddy to aws
-first created one hosted xzone
-next expor the records as teh zone fiel in eth godady remove teh sop ns and A records in teh zone file
-next import it to teh aws route 53 next copy teh NS records in teh aws and paste it to teh gidday nameserver 
-wait atleast 1 to 2 hour for teh proper dns propogation
-ifwe wnat to map teh alpb to teh route domain us eteh alias recird and teh load balancer you ned to map.