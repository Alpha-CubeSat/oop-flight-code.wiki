
- AT+SBDIX
  * check for MT message
  * pop message (if exists) into MT variable
  * calculate response codes
  * respond +SBDIX: 
    $<mo_status>, <momsn>, <mt_status>, <mtmsn>, <mt_len>, <mt_queue_len>$


- AT+SBDRB
  * calculates checksum from MT variable
  * responds $<len><message><checksum>$ and OK
- NOTE: specific line endings not listed, see code or 
[Rockblock Response Data](https://docs.google.com/document/d/1zjzvoTFGdR7EM4JPAArA_4zN6ZmPXvaQXqtANdy8JDw/edit)
