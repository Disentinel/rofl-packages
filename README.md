# rofl-packages

What the packages of an ecosystem do outside the program (effects) and what is known against them (security), as
ROFL facts, one directory per package and version, as DefinitelyTyped keeps types:

    npm/top/top.rofl                 the most downloaded packages, dated (api.npmjs.org)
    npm/<name>/osv.rofl              the package's advisories from OSV (api.osv.dev), with the day they were read
    npm/<name>/<version>/effects.rofl  api_effect / api_none rows of @js, derived by the JS model from the package's own code
    npm/<name>/<version>/kb.rofl     how far the model read it: members, what keeps a member open, what it was read with

    pypi/top/top.rofl                the most downloaded projects of PyPI, dated (hugovk/top-pypi-packages, 30 days)
    pypi/<name>/osv.rofl             the project's advisories from OSV (ecosystem PyPI)
    pypi/<name>/<version>/effects.rofl  api_effect / api_none rows of @python, derived from the project's own wheel
    pypi/<name>/<version>/kb.rofl    how far @python read it: members, and counted, what keeps the open ones open
    packagist/...                    the same for PHP's Composer packages: packagist/<vendor>/<package>/<version>/,
                                     derived by @php from the PHP each package's composer.json autoloads

Nothing here is written by hand. `rofl/scanners/npm_kb.py`, `rofl/scanners/pypi_kb.py` and
`rofl/scanners/packagist_kb.py` (Disentinel/rofl) write it: `top`, `osv`, `derive`.
A member gets a row only where the model proves it; a member it cannot close has no row and kb.rofl says why.

## How a world reads it

The node rofl.enox.dev holds this tree as books of the identity packages.rofl.enox.dev, kept in step with `main` by
a webhook (enox: `fkts/scripts/library.ts watch --books`): the directory npm/debug/4.4.3 is the book
`npm.debug.4.4.3` (with npm/debug/osv.rofl in it), and the book `meta` says which commit the node holds. A world asks
for the packages of its lockfile:

    uses(js).
    scan_root(js, "src").
    packages(npm, "package-lock.json", "enox://rofl.enox.dev/packages.rofl.enox.dev").

and a Python world `uses(python).` with `packages(pypi, "uv.lock", ...)` (poetry.lock, pylock.toml or a pinned
requirements file too): pypi/requests/2.34.2 is the book `pypi.requests.2.34.2`.

The engine reads each package and version of the lockfile from the node, every batch's signature checked, kept under
~/.cache/rofl/enox and answered from there when the node is out of reach; `pkg_in_lock(npm, Name, Version)` says
what the lockfile holds, so a package the node has no book of is known as such.

A PHP world reads its Composer lock the same way: `packages(packagist, "composer.lock", "enox://rofl.enox.dev/packages.rofl.enox.dev")`
(packagist/symfony/console/8.2.1 is the book `packagist.symfony.console.8.2.1`).
