Bndtools
--------

* Open the build.bnd file in the cnf project and add an **Indexed Repository**

![](http://bryanhunt.github.io/eUnit/web/install/bndtools_1.png)

* name: **eUnit** 
* locations: http://bryanhunt.github.com/eUnit/releases/2.0.0/bundle/index.xml.gz (use the URL for the appropriate relsease version).
* Click **Finish**

![](http://bryanhunt.github.io/eUnit/web/install/bndtools_2.png)

It may be easier to use the Source tab to make the changes since you will probably want to include ${ext.repositories.-plugin} and my 3rd party libraries.  For example:

![](http://bryanhunt.github.io/eUnit/web/install/bndtools_3.png)
