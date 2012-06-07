# metastore

**metastore** is a tool to store the metadata of files/directories/links in a file tree to a separate file and to later compare and apply the stored metadata to said file tree. I wrote the tool as a supplement to git which does not store all metadata, making it unsuitable for e.g. storing /etc in a repo. **metastore** could also be helpful if you want to create a tarball of a file tree and make sure that "everything" (e.g. xattrs, mtime, owner, group) is stored along with the files.

It was written by [David Härdeman](http://david.hardeman.nu/).  
[metastore project page](http://david.hardeman.nu/software.php#metastore)  
[metastore git summary page](http://git.hardeman.nu/?p=metastore.git;a=summary)

David is a bit more busy this year, thus his mainteinership is somewhat stalled.
Moreover his git repository (git://git.hardeman.nu/metastore.git) is not working.
That's why I stepped in and created this repository.