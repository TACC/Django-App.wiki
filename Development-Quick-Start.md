This page describes how to develop a DjangoCMS app.

<details>

- applicable to any Django project
- originally intended for https://github.com/TACC/Core-CMS (large proprietary project)
- testable via https://github.com/wesleyboar/django-cms-quickstart (small community project)

</details>

# 0. Use This Repo Template

Follow [GitHub documentation](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template).

<details><summary>Details (for a <strong>TACC/Core-CMS</strong> Django app)</summary>

1. Match the repository naming pattern: `Core-CMS-______` (for websites) or `Core-CMS-Plugin-______` (for plugins)

    <details><summary>Guidance</summary>

    For websites, the <code>______</code> should match the "App Name" if it has no spaces (e.g. "Frontera", "UTRC", "A2CPS"). Do not replace spaces with dashes (dashes would undesirably allow parts of the website the name to be interpreted as a hierarchy).

    For plugins, the <code>______</code> may match the "App Name" if it has no spaces (e.g. "Callout"), or the "App Name" with dashes for spaces if the name has an adjective re-usable for other plugins (e.g. "System Monitor", "System Specs").

    </details>

2. Describe the the repository using this template:
    > For websites, "The website for ______".\
    > For plugins, "A DjangoCMS plugin (for TACC/Core-CMS) to ______".

3. Use relevant Topics (tags) from this template repository:
    > `tacc`, `django`, `django-cms`, (if a website) `website` , (if a plugin) `django-cms-plugin` 

3. Include the same features on the home page as this template repository:
    > - [x] Releases

</details>

# 1. Update the `README.md` Introduction

Complete the `README.md`'s heading, description, and formatted names.


<details><summary>Details (for a <strong>TACC/Core-CMS</strong> Django app)</summary>

> # Django CMS [Website|Plugin] (for TACC/Core-CMS): "App Name"
> 
> This [website|plugin] [provides something].
> 
> - __`__dist-name__`__: `djangocms-tacc-the-example`
> - __`__package_name__`__: `djangocms_tacc_the_example`
> - __`__ClassName__`__: `TaccsiteTheExample`
> - __"App Name"__: "The Example"

</details>
<details><summary>Details (for <strong>any</strong> Django app)</summary>

> # Django (optional_scope_of_project): "App Name"
> 
> This [app|website|plugin] [provides something].
> 
> - __`__dist-name__`__: `django-tacc-the-example`
> - __`__package_name__`__: `django_tacc_the_example`
> - __`__ClassName__`__: `TheExample`
> - __"App Name"__: "The Example"

</details>

# 2. Rename the `__package_name__` Directory

The name should match the `__package_name__` value (from `README.md`).

# 3. Update `setup.py`'s `setup()` Arguments

1. Update placeholder values to be accurate to your website/plugin.

    - `name` = (`__dist-name__`)
    - `description` = (the repository description)
    - `url` = (the repository URL)

2. Add any relevant `classifiers`. For options, https://pypi.org/classifiers/.

    - The `License :: OSI Approved :: …` must match the `LICENSE` used. For help, see section 6.

# 4. Update `requirements.txt` Dependency Versions

<details><summary>Details (for a <strong>TACC/Core-CMS</strong> Django app)</summary>

For websites:

- __do__ add `taccsite-cms` dependency and version appropriately﹡

For plugins:

- for dependencies shared with Core, you may reference [TACC/Core-CMS:`pyproject.toml`](https://github.com/TACC/Core-CMS/blob/main/pyproject.toml) for versions
- __avoid__ `taccsite-cms` dependency unless necessary; and, if so, then version appropriately﹡

_﹡ Get version from https://github.com/TACC/Core-CMS/releases (minus the `v`) until proper Python-based version exists._

</details>

<details><summary>Details (for <strong>any</strong> Django app)</summary>

For websites:

- __do__ add any CMS dependency e.g. `django-cms` and version﹡

For plugins:

- for dependencies shared with another project, you can reference that project's `pyproject.toml` for versions
- __avoid__ excess dependencies

</details>

# 5. Update `MANIFEST.in` Dependency Versions

- Change `__package_name__` to the name of the directory that has your app's files.
- Remove/Add entries to accurately define what must be in the distribution. For help, see [Python's guide](https://packaging.python.org/guides/using-manifest-in/).

# 6. Update `apps.py` Names

Change the following names to the correct name based on your project's `README.md`:
- `__package_name__`
- `__ClassName__`
- `App Name`

# 7. Confirm the `LICENSE` &amp; Copyright

> [!NOTE]
> After more research, this step should be updated or removed.

<details><summary>Resources</summary>

- https://guides.lib.utexas.edu/copyright/implementpolicy
- https://research.utexas.edu/otc/for-inventors/software-open-source-copyright-licensing/
- https://www.utsystem.edu/offices/general-counsel/intellectual-property
- https://www.utsystem.edu/documents/docs/general-counsel-documents/2010/software-standard-agreements

</details>

# 8. Document Your App via the `README.md`

In the `README.md`, update everything _after "Quick Start" step 1_ to be specific to your app.

> [!WARNING]
> Be sure to review, and use or edit or remove, any example content (so you do not confuse users).

> [!TIP]
> For websites, under "Features", list any customizations your website makes to Core.

# 9. Test Your App & Request a Review

You may use https://github.com/tacc-wbomar/django-cms-quickstart to test ([example](https://github.com/tacc-wbomar/django-cms-quickstart/pull/2/files)) and [request a review](https://github.com/tacc-wbomar/django-cms-quickstart/wiki/How-to-Request-App-Review).