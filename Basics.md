Project : go.debian.net and Deb.li 

Language and Frameworks : Python and Flask

Additional Libraries :
* Flask
* sqlalchemy
* memcache

Directory Structure :
godebian/
    -web/
      -__init__.py -> Flask based URL handeling, Templating and JSONmethods
      -jsonrpc.py -> lightweight procedure control protocol
    -cache.py -> Memcache options
    -config.py -> Global level configuration details of Flask, Memcache, Database(postgresql) and URLencoding
    -db.py -> SQLalchemy Models for Original URL and metadata associated, wrapper funcs to perform DB activity
    -manage.py -> Top level functions like add_url, add_static_url, update_static_url, get_url and count
    -urlencoder.py -> URL encoding, character escaping etc
