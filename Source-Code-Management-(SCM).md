<p align="center">
<a href="http://git-scm.com/"><img src="http://git-scm.com/images/logo@2x.png" width="350"/></a>
</p>

# Analysis

[Mapping authors](http://git-scm.com/docs/git-shortlog)

 + [gitinspector](https://code.google.com/p/gitinspector/), which requires Python, is a statistical analysis tool with multiple ouput formats.
  + `gitinspector.py -wTHlr -f m,tex,png,mat,txt -F html path-to-repo > path-to-output`
 + [gource](https://github.com/acaudwell/Gource), is an OpenGL-based 3D visualisation tool.
  + `gource --key 1024x768 --seconds-per-day .5 --auto-skip-seconds .2 --font-colour 000000 --hide filenames --hash-seed 69 path-to-repo`
 + [git_stats](https://github.com/tomgi/git_stats) is a statistics generator that uses Ruby and outputs dynamic HTML.
 + GitStats, a statistics generator at [GitHub](https://github.com/hoxu/gitstats) and [SourceForge](http://gitstats.sourceforge.net/), uses Python, JavaScript, Perl and CSS, and outputs static HTML.
 + [git-stats](https://github.com/IonicaBizau/git-stats) uses JavaScript and outputs a GitHub-like contributions calendar, but locally.