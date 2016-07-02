## Project : 
go.debian.net and Deb.li 

## Language and Frameworks : 
Python and Flask

## Additional Libraries :
* Flask
* sqlalchemy
* memcache

Directory Structure :

godebian/

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-web/

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;      -__init__.py -> Flask based URL handeling, Templating and JSONmethods

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
       -jsonrpc.py -> lightweight procedure control protocol*     

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
-cache.py -> Memcache options

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     -config.py -> Global level configuration details of Flask, Memcache, Database(postgresql) and URLencoding

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    -db.py -> SQLalchemy Models for Original URL and metadata associated, wrapper funcs to perform DB activity

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     -manage.py -> Top level functions like add_url, add_static_url, update_static_url, get_url and count

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;     -urlencoder.py -> URL encoding, character escaping etc
