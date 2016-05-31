### OS X
Perfect relies on [Home Brew](http://brew.sh) for installing dependencies on OS X. This is currently limited to OpenSSL. To install Home Brew:

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

To install OpenSSL:

```
brew install openssl
brew link openssl --force
```

### Linux
Perfect relies on libcurl and OpenSSL:

```
sudo apt-get install libcurl-dev openssl
```


Additionally, the datasource connectors may rely on any of the following. Consult the individual projects for further directions.

| Dependency         	| License       	| Link to License                                                           	|
|--------------------	|---------------	|---------------------------------------------------------------------------	|                          	|
| SQLite3            	| Public Domain 	| https://www.sqlite.org/copyright.html                                     	|
| libmongoc          	| Apache        	| http://www.apache.org/licenses/LICENSE-2.0                                	|
| libpq (PostgreSQL) 	| ~BSD/MIT      	| https://wiki.postgresql.org/wiki/FAQ 	|
| libmysqlclient     	| GPL 2         	|                                                                           	|

If you are developing your own builds, please consider the appropriate licences accordingly.