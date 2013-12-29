# Some notes on Ado development

## To ignore or not to ignore some files?

We do not ignore log files. We rather tell git to assume they are unchanged.

`
echo >log/development.log;
git update-index --assume-unchanged log/development.log
`

Other files are better to be ignored.
For details see [Ignoring versioned files](https://help.github.com/articles/ignoring-files#ignoring-versioned-files)