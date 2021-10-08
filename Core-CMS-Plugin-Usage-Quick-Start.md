This page describes how to use a DjangoCMS plugin originally created for https://github.com/TACC/Core-CMS.

> ℹ &thinsp; The `__plugin_name__` and `__plugin_repo__` come from the plugin repository.

# Add Dependency, Install, Migrate

1. Add a reference to the plugin in your Django project's dependency list e.g., `requirements.txt`, `pyproject.toml`.

    <details><summary>(use appropriate commit as needed)</summary>

    ```
    ... -e https://github.com/TACC/Core-CMS-Plugin-__plugin_repo__.git@870ad79#egg=__plugin_name__
    ```
  
    </details>

2. Add `__plugin_name__` to your `INSTALLED_APPS` setting:

    ```
    INSTALLED_APPS = [
        ...
        '__plugin_name__',
    ]
    ```

3. Run `python manage.py migrate __plugin_name__` to create the plugin models.

# Plugin-Specific Steps

Some plugins may require one or more extra steps, which should be called out in their repository Readme file.

<details><summary>4. (Examples)</summary>

- Add a URLconf in your Django project's `urls.py` like this:

    ```
        url(r'^sysmon/', include('\_\_PLUGIN_APP_NAME\_\_.urls')),
    ```

- Add a specific property and value to your Django project's settings:

    ```
    __PLUGIN_NAME_SOME_PROP__ = 'specific_value'
    ```

</details>

# Test the Plugin

5. Visit [http://your.project.url.host/](http://127.0.0.1:8000/ "The URL for your environment may be different than this.") and test the plugin.

The plugin repository Readme file should describe how to test or use the plugin.