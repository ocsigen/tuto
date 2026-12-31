# How the Ocsigen tutorial is generated

The tutorial is published in two places, from the same `.mld` sources:

- on <https://ocsigen.org/tuto/>, built with **odoc** and themed with the
  Ocsigen site chrome by [**wodoc**](https://github.com/ocsigen/wodoc), for all
  the versions;
- on ocaml.org, as the documentation of the opam package **`ocsigen`**, built by
  ocaml.org with odoc_driver, for the latest version only.

## Sources

| What | Where | Format |
|---|---|---|
| Tutorial pages | `tutos/<version>/manual/*.mld` | odoc pages |
| Images and files the pages show | `tutos/<version>/manual/files/` | |
| Landing page, page order on ocaml.org (9.0 and later) | `tutos/<version>/manual/index.mld` (`@children_order`) | odoc page |
| Page order on ocsigen.org | `tutos/<version>/manual/nav` | wodoc nav file |
| Site configuration | [`doc/wodoc`](wodoc) | wodoc config (S-expression) |
| opam package | [`dune-project`](../dune-project), `tutos/<latest>/manual/dune`, `tutos/<latest>/manual/odoc-config.sexp` | dune, odoc config |

The published versions, **`9.0`**, **`8.0`** and **`dev`**, are **distinct
manuals** kept side by side in `master` under `tutos/<version>/manual/` (the
tutorials for the stable releases and the one describing upcoming features).

`nav` and `index.mld` list the same pages in the same sections: change both.

## Writing pages

- Cross-references to other packages use odoc paths, such as
  `{!/eliom/server/services/page-types}` or `{!Eliom.Service.create}`. ocaml.org
  resolves them with the packages and libraries listed in `odoc-config.sexp`;
  wodoc turns them into links to the docs of these projects on ocsigen.org.
- wodoc links to the server library, unless the reference names another one.
  For what exists on the client only, name the client library, and give a label:
  `{{!/eliom.client/Eliom.Client.onload}[Eliom.Client.onload]}`. ocaml.org shows
  such a value as code, without a link, because odoc does not reach the values
  of a client library whose root module has the same name as the server one
  ([ocaml/odoc#1450](https://github.com/ocaml/odoc/issues/1450)).
- Tag the types, as in `{!Eliom.Bus.type-t}`: wodoc takes a lowercase name for a
  value.
- Show an image with `{{image!files/screenshots/start1.png}Ocsigen Start}`. The
  file goes under `files/`, and must be installed by the `install` stanza of
  `tutos/<latest>/manual/dune` to appear on ocaml.org. Link to a file of `files/`
  with `{{:files/...}text}`, and install it too.
- `{%wodoc:...%}` blocks (asides, code block sides, galleries) only style the
  pages on ocsigen.org; odoc ignores them on ocaml.org.

## Build for ocsigen.org

Unlike the API projects, the tutorial has no library or `.mli` to document.
wodoc therefore drives odoc **directly on the `.mld` pages** (its *direct-mld*
mode), from the sources rather than from the installed package:

```
opam pin add -n wodoc https://github.com/ocsigen/wodoc.git
opam install wodoc odoc
for v in 9.0 8.0 dev; do
  extra=
  pins="tutos/$v/manual/dep-versions"
  if [ -f "$pins" ]; then
    extra=$(sed -n '/^[^;]/s/^/--dep-version /p' "$pins")
  fi
  wodoc build --config doc/wodoc --label "$v" --out _doc-site/$v \
    --mld-dir "tutos/$v/manual" --nav "tutos/$v/manual/nav" \
    --menu https://ocsigen.org/doc/menu.html $extra
done
```

The loop is for bash (zsh does not split `$extra`). `dep-versions` lists the
releases a version describes (see below). Add `--local` to fetch the shared
`/css//img/` assets and preview offline.

## Build like ocaml.org

Install the package, then run odoc_driver, the engine of ocaml.org's docs:

```
opam pin add ocsigen . --no-action
opam install ocsigen odoc-driver
odoc_driver ocsigen --remap
```

The pages are in `_html/ocsigen/`. The links to the other packages point to
ocaml.org.

## CI

[`.github/workflows/package.yml`](../.github/workflows/package.yml) runs this
build on every pull request and push to `master`. It lists the odoc warnings of
the pages in the job summary, and keeps the HTML as an artifact
(`ocaml-org-preview`), to see how a change will look on ocaml.org.

[`.github/workflows/doc.yml`](../.github/workflows/doc.yml) builds **all
the versions** for ocsigen.org and publishes the whole site to the project's
**`gh-pages`** branch (served at `ocsigen.org/tuto/`), on every push to
`master`:

- builds `9.0/`, `8.0/` and `dev/`. A version with an `index.mld` lands on
  that overview page, as on ocaml.org; `8.0/`, which has none, gets an
  `index.html` redirect to its first page;
- builds `9.0/` with `--latest`, so that wodoc symlinks `latest` → `9.0` and
  writes the project-root files: the `index.html` redirect to `latest`, the
  `404.html` that sends a missing page to the index of its version, and
  `versions.json` for the in-page version selector (the `dev` build refreshes it);
- builds `8.0/` with a `--dep-version` option for each line of
  `tutos/8.0/manual/dep-versions`, so that its links go to the docs of the
  releases it describes (Eliom 12.1, Ocsigen Start 8.0, Ocsigen Toolkit 4.2,
  Ocsigen Server 7.0), which name their modules as it does, from before the
  wrappers. A first step checks that these versions are on ocsigen.org. `9.0/`
  links to the projects' `latest` docs, and `dev/` to their `dev` docs;
- writes `.nojekyll`.

The deploy uses `clean: true`, so each run **replaces the entire `gh-pages`
tree**: the published site is exactly what the latest `master` builds.

## Releasing a new version of the tutorial

For a new Ocsigen Start version `X`:

1. Copy `tutos/dev` to `tutos/X.0`.
2. Move the `dune` and `odoc-config.sexp` files of the previous latest version
   to `tutos/X.0/manual/`, and name the new version in `tutos/dune`.
3. In `dune-project`, set the version to `X.0.0` and update the version
   constraints of the dependencies; `dune build` regenerates `ocsigen.opam`.
4. In `doc.yml`, add the version to the `for v in …` list, and move `--latest`
   to it (the `if`). Pin the previous latest version to the releases of
   Eliom, Ocsigen Start, Ocsigen Toolkit and Ocsigen Server it describes, so
   that its links keep reaching their docs: a `tutos/<v>/manual/dep-versions`
   file like the one of 8.0 (the CI checks these versions). In its sources,
   point the hand-written `ocsigen.org/<project>/latest/` URLs at these
   releases too, and the references to pages that their manuals name
   differently.
5. Update the version numbers that the files name: `grep` for the previous
   version in `README.md`, `doc/README.md`, `dune-project`, `doc/wodoc` and
   `doc.yml`. Check the `libraries` of `odoc-config.sexp` against the new APIs.
6. Tag `X.0.0`, and submit the package to opam-repository (for instance with
   `opam publish`). ocaml.org then builds its documentation.

To retire a version from ocsigen.org, remove its `tutos/<v>/manual/` directory
and its entry in `doc.yml`.
