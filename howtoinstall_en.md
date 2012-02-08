#How to Install

## Linux SO

* Download and Install SetupTools

 http://pypi.python.org/pypi/setuptools

* Install virtual-env

```
#> easy_install virtualenv
```

* Creating a Virtual Environment

```
#> mkdir -p /var/www/scielomanager
#> cd /var/www/scielomanager
#> virtualenv --no-site-packages scielomanager-env
```

* Activating Virtual Environment

```
scielomanager-env)#> source scielomanager-env/bin/activate
```

* Installing Django in the Virtual Environment

```
(scielomanager-env) #> easy_install django
```

* Installing Postgres Module in the Virtual Environment

```
(scielomanager-env) #> easy_install psycopg2==2.4.1
```

* Installing South Module in the Virtual Environment

```
(scielomanager-env) #> easy_install South==0.7.3
```