Serving files outside static folder:

In some tutorials you can find:

`app = Flask("threede_admin", static_url_path='', static_folder='/build')`

but this one is **unpredictable**, sometimes works, sometimes don't depend on version of python.

I recommend using static folder as usual with **static_url_path **set to ''

`app = Flask("threede_admin_server", static_url_path='')`

If you want by brute force rename your static folder directory for safe way use:

`folder = os.path.normpath(os.path.realpath(__file__) + "/../")`
`app = Flask("threede_admin_server", static_url_path='', static_folder=folder)`
