% DBLOOKUP(1)
% Louis Frayser
% December 2026

# NAME

dblookup, mkdb – search and build named groups of locate databases

# SYNOPSIS

**dblookup** [**-i**] *DB_NAME* *SEARCH_TERM* [*SEARCH_TERM* ...]

**mkdb** *DB_NAME* *SEARCH_PATH* [*SEARCH_PATH* ...]

# DESCRIPTION

**dblookup** looks up *DB_NAME* and passes the corresponding list of
databases and the search terms to **locate**(1). It prints matching
pathnames. The name must have been registered with **mkdb**.

**mkdb** runs **updatedb**(8) once for each search path. After all updates
succeed, it associates *DB_NAME* with those paths, replacing any previous
list for that name. Run **mkdb** again to refresh the indexes.

# OPTIONS

**-i**, **--ignore-case**
:   Ignore case when matching search terms in **dblookup**.

# EXAMPLES

Index two directories under one name, then search both indexes.

    mkdb tools /usr/bin /usr/local/bin
    dblookup tools python
    dblookup -i tools README

# FILES

Paths below are relative to the data prefix set at build time.

*dblookup/dblookup.ht*
:   Maps each database name to its list of canonical search paths.

*dblookup/SEARCH_PATH/dblookup.db*
:   Index for one search path. For example, the index for */usr/bin*
    is *dblookup/usr/bin/dblookup.db* under the data prefix.

# SEE ALSO

**locate**(1), **updatedb**(8)

