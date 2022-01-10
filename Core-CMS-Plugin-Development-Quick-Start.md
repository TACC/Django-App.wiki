This page describes how to develop a DjangoCMS plugin for https://github.com/TACC/Core-CMS.

# 0. Use This Repo Template

Follow [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) but match TACC plugin repo name pattern, description pattern, and tags.

<details>

1. Match the repository naming pattern: `Core-CMS-Plugin-______`

    <details><summary>Guidance</summary>

    The <code>______</code> may match the "Plugin Name" if it has no spaces (like "Callout"), or the "Plugin Name" with dashes for spaces if the name has an adjective re-usable for other plugins (like "System Monitor" and "System Specs").

    </details>

2. Describe the the repository using this template:
    > A DjangoCMS plugin (for TACC Core CMS) to ______.

3. Use the same Topics (tags) as this template repository:
    > `django-cms-plugin` `tacc`

3. Include the same features on the home page as this template repository:
    > - [x] Releases

</details>

# 1. Update the `README.md` Introduction

Complete the `README.md`'s heading, description, and formatted names.

<details>

> __Django CMS Plugin (for TACC/Core-CMS): "Plugin Name"__
> 
> This plugin [does something].
> 
> - __`__dist-name__`__: `djangocms-tacc-the-example`
> - __`__package_name__`__: `djangocms_tacc_the_example`
> - __`__ClassName__`__: `TaccsiteTheExample`
> - __"Plugin Name"__: "The Example"

</details>

# 2. Rename the `__plugin_name__` Directory

The name should match the `__package_name__` value (from `README.md`).

# 3. Update `setup.py`'s `setup()` Arguments

1. Update placeholder values to be accurate to your plugin.

    <details>

    - `name` = (`__dist-name__`)
    - `description` = (the repository description)
    - `url` = (the repository URL)
    - `author`
    - `author_email`

    </details>

2. Add any relevant `classifiers`. For options, https://pypi.org/classifiers/.
    - The `License :: OSI Approved :: …` must match the `LICENSE` used. For help, see #5.

# 4. Update `requirements.txt` Dependency Versions

- You may reference [TACC/Core-CMS:`requirements.txt`](https://github.com/TACC/Core-CMS/blob/main/requirements.txt) to set versions for common dependencies.
- Plugins _should **not**_ have a `taccsite-cms` dependency; but, if it does, then the version should be one of https://github.com/TACC/Core-CMS.
    <details>

    This may come from https://github.com/TACC/Core-CMS/releases (minus the `v`) until a proper Python-based version exists.

    </details>

# 5. Update `MANIFEST.in` Dependency Versions

- Change `__package_name__` to the name of the directory that has your plugin's files.
- Remove/Add entries to accurately define what must be in the distribution. For help, see [Python's guide](https://packaging.python.org/guides/using-manifest-in/).

# 6. Confirm the `LICENSE` &amp; Copyright

ℹ️ &nbsp; After more research, this step should be updated or removed.

<details><summary>Resources</summary>

- https://guides.lib.utexas.edu/copyright/implementpolicy
- https://research.utexas.edu/otc/for-inventors/software-open-source-copyright-licensing/
- https://www.utsystem.edu/offices/general-counsel/intellectual-property
- https://www.utsystem.edu/documents/docs/general-counsel-documents/2010/software-standard-agreements

</details>

# 7. Document Your Plugin via the `README.md`

In the `README.md`, update everything _after "Quick Start" step 1_ to be specific to your plugin.

# 8. Test Your Plugin & Request a Review

You may use https://github.com/tacc-wbomar/django-cms-quickstart to test ([example](https://github.com/tacc-wbomar/django-cms-quickstart/pull/2/files)) and [request a review](https://github.com/tacc-wbomar/django-cms-quickstart/wiki/How-to-Request-App-Review).