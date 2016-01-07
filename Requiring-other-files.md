Using the `requires` field, you can use any JSON formatted file that supports any one of the backends this library supports.

In addition, there are some things to note:

 1. Having a hierarchy of files to require can result in slow performance as more scenes are being mapped. The best thing to do to prevent this is to have flattened inheritance, meaning that the hierarchy of requiring other files should never be greater than one.
 2. When you change files, even those within the hierarchy, they will re-generate the entire scene on reload.