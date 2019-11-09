Questions for Kenny:

1. In the beginning, the code of scraping prod_id could help me scrap some data but still, it had a disconnection issue (As shown in the file Scraping data form ATDW - Final (Disconnection error).ipynb):

---------------------------------------------------------------------------
RemoteDisconnected                        Traceback (most recent call last)
<ipython-input-6-7b04f5275a0b> in <module>
      3 for page in range(1,3134):
      4     url='https://atdw.com.au/our-listings/?pge='+'page'
----> 5     r=urllib.request.urlopen(url)
      6     soup=BeautifulSoup(r,"html.parser")
      7     id_page=[]

~/anaconda3/lib/python3.7/urllib/request.py in urlopen(url, data, timeout, cafile, capath, cadefault, context)
    220     else:
    221         opener = _opener
--> 222     return opener.open(url, data, timeout)
    223 
    224 def install_opener(opener):

~/anaconda3/lib/python3.7/urllib/request.py in open(self, fullurl, data, timeout)
    523             req = meth(req)
    524 
--> 525         response = self._open(req, data)
    526 
    527         # post-process response

~/anaconda3/lib/python3.7/urllib/request.py in _open(self, req, data)
    541         protocol = req.type
    542         result = self._call_chain(self.handle_open, protocol, protocol +
--> 543                                   '_open', req)
    544         if result:
    545             return result

~/anaconda3/lib/python3.7/urllib/request.py in _call_chain(self, chain, kind, meth_name, *args)
    501         for handler in handlers:
    502             func = getattr(handler, meth_name)
--> 503             result = func(*args)
    504             if result is not None:
    505                 return result

~/anaconda3/lib/python3.7/urllib/request.py in https_open(self, req)
   1358         def https_open(self, req):
   1359             return self.do_open(http.client.HTTPSConnection, req,
-> 1360                 context=self._context, check_hostname=self._check_hostname)
   1361 
   1362         https_request = AbstractHTTPHandler.do_request_

~/anaconda3/lib/python3.7/urllib/request.py in do_open(self, http_class, req, **http_conn_args)
   1318             except OSError as err: # timeout error
   1319                 raise URLError(err)
-> 1320             r = h.getresponse()
   1321         except:
   1322             h.close()

~/anaconda3/lib/python3.7/http/client.py in getresponse(self)
   1319         try:
   1320             try:
-> 1321                 response.begin()
   1322             except ConnectionError:
   1323                 self.close()

~/anaconda3/lib/python3.7/http/client.py in begin(self)
    294         # read until we get a non-100 response
    295         while True:
--> 296             version, status, reason = self._read_status()
    297             if status != CONTINUE:
    298                 break

~/anaconda3/lib/python3.7/http/client.py in _read_status(self)
    263             # Presumably, the server closed the connection before
    264             # sending a valid response.
--> 265             raise RemoteDisconnected("Remote end closed connection without"
    266                                      " response")
    267         try:

RemoteDisconnected: Remote end closed connection without response

Question is what causes this disconnection issue?


2. Since the disconnection error as shown above, my code doesn't work anymore and it gives me an empty list of product_id code. (As shown in the file Scraping data form ATDW - Final (after disconnection error).ipynb)
Question: does it mean the server restricts this type of accessing its data?


