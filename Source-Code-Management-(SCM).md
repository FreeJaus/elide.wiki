<p align="center">
<a href="http://git-scm.com/"><img src="http://git-scm.com/images/logo@2x.png" width="350"/></a>
</p>

# Analysis

 + [gitinspector](https://code.google.com/p/gitinspector/), which requires Python, is a statistical analysis tool.
  + `gitinspector.py -wTHlr -f m,tex,png,mat,txt -F html path-to-repo > path-to-output`
 + [gource](https://github.com/acaudwell/Gource), is an OpenGL-based 3D visualisation tool.
  + `gource --key 1024x768 --seconds-per-day .5 --auto-skip-seconds .2 --font-colour 000000 --hide filenames --hash-seed 69 path-to-repo`