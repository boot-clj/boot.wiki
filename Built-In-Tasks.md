
<h1><b><samp>add-repo</samp></b></h1>

Add all files in the project git repo to the fileset.

#### OPTIONS

<dl>
  <dt><samp>-h, --help | :help bool</samp></dt>
  <dd>Print usage info for this task and exit.</dd>

  <dt><samp>-u, --untracked | :untracked bool</samp></dt>
  <dd>Add untracked (but not ignored) files. Without this option only committed files will be included.</dd>

  <dt><samp>-r, --ref <u>REF</u> | :ref str</samp></dt>
  <dd>Use <em>REF</em> as the git reference for the desired file tree. The default ref is <em>HEAD</em>.
</dl>