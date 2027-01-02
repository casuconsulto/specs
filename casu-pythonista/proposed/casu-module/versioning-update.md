# versioning + server-served update check

status: proposed. dependencies: module-layout. blocked.

expectations: module semver `casu.__version__`. server publishes
latest module version + changelog + download url through casu api;
`casu.check_update()` compares, returns update available with
version notes, never auto-overwrites icloud module without oz
tap. consumer ui surfaces update badge shape+label. minimum
compatible api version declared; server refusing old module names
version error kind server with upgrade instruction.

acceptance: check_update against live api reports current vs
latest correctly both states (fixture older version); no silent
overwrite (file hash unchanged after check); version refusal
named.
