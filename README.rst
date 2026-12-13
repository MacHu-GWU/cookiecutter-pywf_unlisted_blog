.. This file is the source of README.rst. Do not edit README.rst by hand:
   apply-template (mise run sync) renders it from this file.

.. image:: https://img.shields.io/badge/Release_History!--None.svg?style=social
    :target: https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog/blob/main/release-history.rst

.. image:: https://img.shields.io/badge/STAR_Me_on_GitHub!--None.svg?style=social
    :target: https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog


``cookiecutter-pywf_unlisted_blog``
==============================================================================


Overview
------------------------------------------------------------------------------
This template generates a private blog repo whose posts are published as **unlisted** pages on a public `Cloudflare R2 <https://developers.cloudflare.com/r2/>`_ bucket: every series and post gets its own unguessable link, and one link never leads to the others. There is no home page, archive, sitemap, RSS feed or link between pages.

**Key Features:**

- **Write in markdown**: posts live in ``blogs/<group>/<subgroup>/<NN-slug>/README.md`` with YAML front matter; a subgroup is a series with a generated table of contents
- **Self-contained pages**: each page is one HTML file with code highlighting, a table of contents, mermaid diagrams, Open Graph tags and ``noindex,nofollow``; its markdown source is published next to it
- **Safe publishing**: the ``ulblog`` CLI and ``ulblog-*`` mise tasks build locally, upload only what changed, and are dry runs unless asked for a real run
- **Private search page**: an optional page at a secret path that searches every title and description; each generated repo gets its own random slug in ``mise.local.toml``
- **Modern tooling**: `mise-en-place <https://mise.jdx.dev/>`_ for tasks and tools, `uv <https://docs.astral.sh/uv/>`_ for Python packages, secrets read through `home_secret_toml <https://github.com/MacHu-GWU/home_secret_toml-project>`_
- **AI ready**: ships Claude Code skills to plan, write, revise, build and publish posts, and to answer questions from them


Disclaimer
------------------------------------------------------------------------------
This template reflects how I publish my own unlisted technical writing. "Unlisted" means a page cannot be found, not that it is protected: anyone holding a link can open that page. Do not publish anything that must stay secret. Please use it at your own discretion.


Usage
------------------------------------------------------------------------------
Enter the following command to use the latest template version:

.. code-block:: bash

    pip install "cookiecutter>=2.6.0,<3.0.0" && cookiecutter https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog

To use a specific released version (see the `full list of releases <https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog/releases>`_):

.. code-block:: bash

    cookiecutter https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog --checkout tags/${version}

For example, to use ``1.0.0``, the latest version:

.. code-block:: bash

    cookiecutter https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog --checkout tags/1.0.0

You'll then be prompted to provide the following information (defaults in parentheses):

.. code-block:: bash

    [1/19] Your Python package name, in snake case (e.g. my_blog); it is also the name of the blog repo, <package_name>-project (your_package_name): your_package_name
    [2/19] Your GitHub username, the owner of the new repo (your_github_username): your_github_username
    [3/19] Pick a license, as an SPDX expression for pyproject.toml, see https://choosealicense.com/ for details
      1 - MIT
      2 - AGPL-3.0-or-later
      3 - LicenseRef-Proprietary
      Choose from [1/2/3] (1): 1
    [4/19] Author name for pyproject.toml (Firstname Lastname): Firstname Lastname
    [5/19] Author email for pyproject.toml (firstname.lastname@email.com): firstname.lastname@email.com
    [6/19] Semantic Version, in {major}.{minor}.{micro} (e.g. 0.1.1) (0.1.1): 0.1.1
    [7/19] Python version for local development, in {major}.{minor} (e.g. 3.12) (3.12): 3.12
    [8/19] Default author of blog posts: 'ulblog init blog' writes it into the 'author' field of each new post's front matter, and every published page shows it (DEFAULT_AUTHOR in constants.py; the ulblog-* skills name it as the default) ({{ cookiecutter.author }}): {{ cookiecutter.author }}
    [9/19] Site title, plain text: the HTML <title> of a published page that has no H1 (DEFAULT_SITE_TITLE in constants.py) (My Blog): My Blog
    [10/19] Cloudflare R2 bucket for this blog repo (one bucket per repo): ULBLOG_R2_BUCKET_NAME in mise.toml, where ulblog-deploy uploads the pages (your-r2-bucket-name): your-r2-bucket-name
    [11/19] Public domain of the R2 bucket, the r2.dev host name (pub-<hash>.r2.dev) or a custom domain: ULBLOG_R2_DOMAIN_NAME in mise.toml, the host of every published link (your-r2-domain.example.com): your-r2-domain.example.com
    [12/19] Key prefix in the R2 bucket, also the URL path of every published page (https://<domain>/<prefix>/<blog_id>/): ULBLOG_R2_PREFIX_NAME in mise.toml (blogs): blogs
    [13/19] GitHub token field. Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_github_token_field): your_github_token_field
    [14/19] Codecov.io token field. Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_codecov_token_field): your_codecov_token_field
    [15/19] Readthedocs.org token field. Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_readthedocs_token_field): your_readthedocs_token_field
    [16/19] PyPI token field. Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_pypi_token_field): your_pypi_token_field
    [17/19] Cloudflare R2 API token Access Key ID field (ULBLOG_R2_ACCESS_KEY in mise.toml). Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_cloudflare_r2_access_key_field): your_cloudflare_r2_access_key_field
    [18/19] Cloudflare R2 API token Secret Access Key field (ULBLOG_R2_SECRET_KEY in mise.toml). Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_cloudflare_r2_secret_key_field): your_cloudflare_r2_secret_key_field
    [19/19] Cloudflare R2 S3 endpoint field, https://<account_id>.r2.cloudflarestorage.com (ULBLOG_R2_ENDPOINT in mise.toml). Read https://github.com/MacHu-GWU/home_secret_toml-project to learn how to set up your tokens using home_secret.toml (your_cloudflare_r2_endpoint_field): your_cloudflare_r2_endpoint_field

This will generate a repository structure similar to `cookiecutter_pywf_unlisted_blog_demo-project <https://github.com/MacHu-GWU/cookiecutter_pywf_unlisted_blog_demo-project>`_.

Once generated, navigate to your project directory and explore the available automation tasks:

.. code-block:: bash

    cd your_package_name-project
    mise tasks ls  # List all available tasks


Project Maintainer Note
------------------------------------------------------------------------------
**Project Architecture:**

- **Seed Repository**: `cookiecutter_pywf_unlisted_blog_demo-project <https://github.com/MacHu-GWU/cookiecutter_pywf_unlisted_blog_demo-project>`_ - A concrete, runnable project used as the source for template generation
- **Cookiecutter Template**: `cookiecutter-pywf_unlisted_blog <https://github.com/MacHu-GWU/cookiecutter-pywf_unlisted_blog>`_ - This repository

**Maintenance Workflow:**

This template is maintained using a "reverse engineering" approach, driven by Claude Code skills (``.claude/skills/cctpl-*-cn``):

1. Make changes in the Seed project (``cookiecutter_pywf_unlisted_blog_demo-project``)
2. In the Seed, bump the version and record the changes in its own ``release-history-seed-repo.rst``. The Seed and this template share one version number, and the Seed's ``pyproject.toml`` is its only source
3. Run ``mise run e2e``: it converts the Seed into a template, checks it, applies it to this repo (version included), then generates a project and runs its tests and docs build
4. Commit and push the Seed, then tag it with ``mise run publish`` and ``mise run release`` in the Seed
5. Run ``/cctpl-release-cn`` to write this repo's changelog section, which links to the Seed's section of the same version, then ``mise run publish-template`` to publish the template to GitHub. A published version is never overwritten
6. Run ``/cctpl-verify-cn`` to verify the published template

**Toolchain:**

- **mise-en-place**: Task runner and tool version manager
- **uv**: Fast Python package installer and resolver
- **cookiecutter-maker**: Reverse-engineering tool that converts concrete projects into templates

For the full maintenance specification, see `cctpl-base-cn <./.claude/skills/cctpl-base-cn/SKILL.md>`_.
