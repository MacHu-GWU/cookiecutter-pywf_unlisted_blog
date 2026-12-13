.. _release_history:

Release and Version History
==============================================================================


Backlog (TODO)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
**Features and Improvements**

**Minor Improvements**

**Bugfixes**

**Miscellaneous**


1.0.0 (2026-12-13)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Seed repo changes: `1.0.0 (2026-12-13) <https://github.com/MacHu-GWU/cookiecutter_pywf_unlisted_blog_demo-project/blob/1.0.0/release-history-seed-repo.rst#100-2026-12-13>`__

The first release of this template. The seed changelog's ``1.0.0`` section, linked above, lists everything a generated blog repo gets; this section lists what the template itself asks and does.

**Features and Improvements**

- Generate a blog repo with ``cookiecutter https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog``. The prompts: the package name (the repo is ``<package_name>-project``), GitHub username, license, author name and email, version, and the dev Python version
- Blog settings asked once at generation, each prompt saying where the value is used: the default author of new posts (``blog_author``, defaults to the author name), the title of a page without an H1 (``blog_site_title``), the R2 bucket, its public domain and the key prefix (``r2_bucket_name``, ``r2_domain_name``, ``r2_prefix_name``, written to ``[env]`` in ``mise.toml``)
- The home_secret.toml key paths of every secret are asked too, so ``mise.toml`` reads your own: the GitHub, Codecov, Read the Docs and PyPI tokens, and the three credentials of the Cloudflare R2 API token (access key, secret key, endpoint)
- Every generated repo gets a git-ignored ``mise.local.toml`` with its own random ``ULBLOG_SEARCH_SLUG``, so the private search page works without a manual step
- ``LICENSE.txt`` is written from the chosen license (``MIT``, ``AGPL-3.0-or-later`` or ``LicenseRef-Proprietary``) with the author and the current year
- The ``preset/sanhe`` branch: the maintainer's own defaults (``--checkout preset/sanhe``)

**Bugfixes**

- Markdown files rich in Chinese and emoji, which some versions of binaryornot report as binary and cookiecutter would copy without filling in the variables, are rendered by the post-generation hook, so the generated repo is the same whatever binaryornot version is installed
