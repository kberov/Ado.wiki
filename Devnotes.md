# Some notes on Ado development

## Read Ado::Manual

We assume you are already fmiliar with Mojolicious and you have read Mojolicious::Guides and all its major tutorials.
Go and read Ado::Manual and everything under it, especially Ado::Manual::Contributing.  

## Setting up a development Environment

_**Note! We assume a Unix environment mostly a Debian-like distribution.**_

If you want to be one of the authors of Ado you need to have a toolset.
The following tools are needed:

1. Minimum Perl version 5.14.0. Several Perl versions is recommended to have (5.14.X-5.16.X-5.18.X).
Use several Perl vendors' distributions: perlbrew, CitrusPerl, ActivePerl, Strawberry Perl 
interchangeably to make sure what you did works on at least 2 Perl vendors and all major 
versions (5.14.0 and next).

1. A decent text editor. Any of the following should work for you depending on your preferences:
Vim, Sublime Text, jEdit (all of them with a ctags plugin). The ctags tool must be installed. Eclipse with the EPIC - [Perl Editor and IDE for Eclipse](http://www.epic-ide.org/) is also fine.

1. For running author's tests set the $TEST_AUTHOR environment variable in your ~/.bashrc:
<pre>export TEST_AUTHOR=1</pre>
Source your ~/.bashrc or in a new terminal window do:
<pre>
    cd /to/where/you/cloned/Ado
    perl Build.PL
    ./Build installdeps
</pre>
Write author's tests in addition to regular tests for regular runtime. Put required dependencies for author's tests in Build.PL in $author HASHref in the corresponding section. 
See [Build.PL](https://github.com/kberov/Ado/blob/d5119a94/Build.PL)
 
1. Add some aliases for often used commands in your ./.bashrc
<pre>
    alias t='./Build test --verbose 1 --test_files'
    #then in the terminal
    t t/pod*
    #or just
     t
</pre>


## To ignore or not to ignore some files?

Since version 0.23 we ignore log files.
In some cases you may wan to temporarily ignore some files
<pre>
git update-index --assume-unchanged etc/plugins/my_plugin.conf
git update-index --assume-unchanged etc/ado.conf
</pre>

For details see [Ignoring versioned files](https://help.github.com/articles/ignoring-files#ignoring-versioned-files)

## Releasing to CPAN

When preparing a release for CPAN unset $ENV{TEST_AUTHOR} to generate META.json and META.yml
that require fewer dependencies.
<pre>
TEST_AUTHOR=0 ./Build dist
</pre> 
We may need to make this the default behaviour.
