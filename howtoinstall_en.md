#How to Install

## Linux SO

* Download and Install SetupTools

 http://pypi.python.org/pypi/setuptools

* Install virtual-env

```
#> easy_install virtual-env
```

* Creating a Virtual Environment

```
#> mkdir -p /var/www/scielomanager
#> cd /var/www/scielomanager
#> virtualenv --no-site-packages scielomanager-env
```

* Activating Virtual Environment

```
#> source scielomanager-env/bin/activate
(scielomanager-env) #>
```

* Installing Django in the Virtual Environment

```
(scielomanager-env) #> easy_install django
```

* Installing Postgres Module in the Virtual Environment

```
(scielomanager-env) #> easy_install psycopg2
```