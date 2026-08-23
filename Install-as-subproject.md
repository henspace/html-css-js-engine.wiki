The library has been designed to facilitate incorporation into a project as a 
[Git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules). The build tools assume that if included as a
submodule, the default name, _hcje&#8209;css&#8209;js&#8209;engine_, will have been used and it will have been added to the root. So the 
structure for your files is expected to be:

```
myProject
    + source
        + index.html
        + other source files and required folders
    + hcje-css-js-engine
        + all the hcje files
```

Note that the engine when installed as a subproject in its default location is in a folder at the same level as the project's source. When incorporating the hcje library, it will need to be referenced in the main _index.html_ file as follows:

```
<link rel='stylesheet' href='../html-css-js-engine/source/hcje/styles/style.css'>
…
<script type = 'module' src='../html-css-js-engine/source/hcje/scripts/hcje-lib.js'></script>
```
These commands allow the engine's css and js files to be accessed from index.html in the project's source folder. However,
using `../` to traverse up a level outside the source's root folder will work for local testing but is not appropriate for the final build. As such, the build tools automatically flatten the engine folder and place the engine's script files in a subdirectory named _\_hcje_ and modify the link and
script lines above. The resulting output will be:

```
outputFolder
  + index.html
  + other source files and required folders
  + _hcje
```

```
<link rel='stylesheet' href='_hcje/styles/style.css'>
...
<script type = 'module' src='_hcje/scripts/hcje-lib.js'></script>

The engine should now be installed ready for use. 