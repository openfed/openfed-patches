# Openfed patches
Curated patches used by [Openfed](https://github.com/openfed/openfed).

This repository exists to publish Openfed patch files so they can be referenced
from `cweagans/composer-patches` in Openfed projects.

## Using with `cweagans/composer-patches`

In your project `composer.json`, add patches under
`extra.patches."<package_name>"` and point to a raw URL from this repository.

```json
{
  "extra": {
    "patches": {
      "drupal/some_package": {
        "Issue #<number>: Short patch description": "https://raw.githubusercontent.com/openfed/openfed-patches/refs/tags/<tag>/<path-to-patch>.patch"
      }
    }
  }
}
```

## Repository structure

Store local patches in this repository. When using a GitLab merge request,
save its `.patch` or `.diff` as a local `.patch` file first, then commit it
here so the patch stays stable over time.

Use this layout:

- Root: shared patches that apply across supported Openfed versions.
- `13.6/`: patches that only apply to Openfed `13.6`.

### Version-specific folders

When patches are only compatible with a specific Openfed version line (for
example `13.6`), store them in the matching version folder in `main` (for
example `13.6/`).

Use raw URLs that point to the correct version folder in `extra.patches`, so
projects on that Openfed version consume the correct patch set.

Keep shared patches in the repository root, and keep version-specific patches
inside their version folder.

## Patch naming

Name local patches using the following format:

```text
[package name]--[YYYY-MM-DD]--[issue number]-[comment number]--[MR number/commit number].patch
```

Use the package name without the vendor prefix and the date the local copy
was made. Omit `-[comment number]` if there is no relevant issue comment or the
number is unknown. For a copy of a merge request, use
`--mr-<number>--<short commit SHA>` to record the MR and its head commit.
