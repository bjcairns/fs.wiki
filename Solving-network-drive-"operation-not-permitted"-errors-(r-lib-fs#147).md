There is a known problem with the underlying filesystem operations library in the R package [fs](https://github.com/r-lib/fs): it sometimes fails to resolve a path on network drives under Windows (issue [r-lib/fs#147](https://github.com/r-lib/fs/issues/147)). (There are [several other problems with the same function](http://docs.libuv.org/en/v1.x/fs.html#c.uv_fs_realpath) but this is the one I have seen.)

Although this is a big deal if you get the error, it is difficult to replicate on other systems and alternative implementations are hard, so the issue may not be solved any time soon. There is a (mildly hacky?) solution in this fork: use a global option to allow `path_real()` to attempt to fall back to `normalizePath(mustWork = TRUE)` in case of error.

### Installation

To install this fork of fs for yourself, use one of the following:
```r
# CRAN:
remotes::install_github("bjcairns/fs", ref = "path-real-fallback-cran")
# dev:
remotes::install_github("bjcairns/fs", ref = "path-real-fallback")
```
Notes:
* You will need to install Rtools to compile this source package
* I've found that re-installation often throws an error when overwriting certain previous files. A solution is to delete the entire `fs` directory in your R library before re-installation.

### Usage

You can use fs exactly as you did before, but if you hit a permissions error (`EPERM`), try again with the option `fs.path.real.robust` set to `TRUE`, e.g.:
```r
fs::path_real("J:/")
# Error in path_realize(old[!is_missing & exists]) : 
#   Error : [EPERM] Failed to realize 'J:/': operation not permitted

withr::with_options(
  list(fs.path.real.robust = TRUE),
  fs::path_real("J:/")
)
# Warning message:
# In FUN(X[[i]], ...) :
#   Caught the below error in path_real(), trying base::normalizePath(mustWork = TRUE)...
#     Error : [EPERM] Failed to realize 'J:/': operation not permitted
```
Note that you get the warning to remind you about the original error; it's a good idea to check that the path object that is returned is the one you really want. The function is vectorised so that such warnings will appear for all relevant elements of the `path` argument, unless one of them generates an unrecoverable error.

If you are using fs only indirectly (e.g. via the wonderful [usethis](https://github.com/r-lib/usethis)), you can also set the `fs.path.real.robust` option for your session:
```r
options(fs.path.real.robust = TRUE)
```
or put that line in your `.Rprofile` to set it permanently.

### Updates

I will try to keep this up to date with both [r-lib/fs@master](https://github.com/r-lib/fs/tree/master) and the latest CRAN version of fs (certainly whenever I update fs). And of course, this solution will not fix your problem if `normalizePath(mustWork = TRUE)` does not return the path you need.