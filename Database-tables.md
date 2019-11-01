# This page outlines the database tables.


## host

```
id
name
os
version
repo
```

***


## package

```
id
name (e.g. foo)
```


***

## package_version

```
id
package_id
version (e.g. 1.2.3)
````

## host_package

```
host_id
package_version_id
```

