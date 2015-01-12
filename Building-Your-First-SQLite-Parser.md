# Setting up the SQLite Parser

Located in `anparser/plugins/sqlite_plugins` is `__init__.py`. This module contains the common functions for accessing a sqlite database via python. All calls to the database should be executed via functions in this module for consistency and portability reasons. As of 20150112, the three functions in the module are as follows:


    def get_sqlite_table_names(db_path):
        """
        Read all SQLite table names
    
        :param db_path: String path to database
        :return: List of table names
        """

    def get_sqlite_veiw_info(db_path):
        """
        Read all SQLite table names
        :param db_path: String path to database
        :return: List of table names
        """

    def read_sqlite_table(db_path, table_name, columns=None):
        """
        Read data from a single table in SQLite3
    
        :param db_path: string full path to database
        :param table_name: string name of table within database
        :param columns: string of table names to parse
        :return: List of all entries
        """

    def read_sqlite_tables(db_path):
        """
        Scans for available tables and reads the data within them
    
        :param db_path: String path to database
        :return: Dictionary with keys for table names and values for the data within the table
        """

With these four essential functions, data can be read from the file of interest and parsed. For this tutorial, lets take a close look at the `android_downloads.py` plugin. For this example, I have stripped down the code to the essentials for simplicity.

Start by forking the code to your own profile then cloning the code to your machine and opening your preferred development environment. Once setup, create a new `.py` file in anparser/plugins/sqlite__plugins/ with a name that is accurate to the artifact the data will be extracted from. Once the script is created, please add the required header fields as seen in the code block below. Replace `__author__` with your name, and update the `__date__` and `__version__` fields to be accurate. This project is licensed under GPLv3. I invite you to add your own name as long as you license it to the project. If so, I will add you to the contributors in the project.

    __author__ = 'prmiller91'
    __license__ = 'GPLv3'
    __date__ = '20150108'
    __version__ = '0.00'

Under these fields, please add in the copyright notice as seen in scripts by chapinb and pmiller91.

After the header is complete, list all the imports needed for your script to function. To start, importing the `__init__` code mentioned above is necessary if you plan on interacting with a database in your script. 

    import __init__
    import time
    import logging
    from collections import OrderedDict

Following the imports, we will create the function that the main script will call to. I recommend using the same name for the module and the main function to allow easier readability in the import statements later. After the function is defined and we setup the passing for the file listing, we need to create the docstring. The docstring must follow the format where the first line is the description of the function followed by the paramters, followed by the return data. An incomplete docstring will result in a rejected pull request. 

    def android_downloads(file_list):
        """
        Parses downloads database from com.android.providers.database
    
        :param file_list: List of all files
        :return: Dictionary of parsed data from database
        """

After the initial declaration, any variables to be initialized should be created. 

    download_data = None

# Selecting desired files

Now that the function is built, we can begin to filter through the available files to find entries that may contain the data we wish to parse. Since files extracted from an Android device may vary in location in a folder, we will only search by name. the below code will search by name for `downloads.db`, the file name for the database containing Android download information.

    for file_path in file_list:
        if file_path.endswith('downloads.db'):

This can also be accomplished by using `os.path.basename()`:

    import os
    for file_path in file_list:
        if os.path.basename(file_path) == 'downloads.db':

Since file names can be ambiguous, the next stage is to validate that the file discovered contains tables consistent with the `downloads.db` we are anticipating. The cod below retrieves the tables from the file entry and will only continue if the table is discovered. 

            tables = __init__.get_sqlite_table_names(file_path)
            if 'downloads' in tables:

# Processing data from a table

If responsive, we have likely found the correct file and can attempt to read from it. At this stage, we can read from the table of interest. It is best practice to only process one table at a time. Calling to the `__init__.read_sqlite_table` function, we can get all the data from the table by feeding the file path, table name, and a comma-separated string of the column names into into function.  

    download_data = __init__.read_sqlite_table(file_path, 'downloads',
                                               columns='_id, title, description, mimetype, lastmod, uid, '
                                                       'etag, uri, hint, _data, total_bytes, mediaprovider_uri')

Since all of the data is now saved in `download_data`, we can begin to make sense of the pulled data. Using another `for` loop, we can iterate through the list and sort it into a new list of dictionaries for simplier writing. Using an OrderedDict, we can control the order in which the columns remain within the dictionary. Though this seems irrelevant now, it is extremely useful in CSV Writing. At this point, the data can be written into the dictionary that will be appended into a list and returned for a writer. As seen, the values can be directly from the SQLite reader or can be formatted as seen with the date value. In addition fixed values may be entered at this time as well. 

    downloads_data_list = []
    downloads_data = OrderedDict()
        for entry in download_data:
            downloads_data['Table'] = 'downloads'
            downloads_data['id'] = entry[0]
            downloads_data['title'] = entry[1]
            downloads_data['description'] = entry[2]
            downloads_data['mimetype'] = entry[3]
            downloads_data['modified'] = time.strftime('%Y-%m-%d %H:%M:%S', time.gmtime(entry[4] / 1000.))
            downloads_data['uid'] = entry[5]
            downloads_data_list.append(downloads_data)
            downloads_data = OrderedDict()
    
    return downloads_data_list

# Adding to `anparser.py`

Now that the plugin is built, it can be imported and added into the main script like the other plugins. The import statement should be added to the block as outlined below:

    #
    # Start of Plugin Processing
    #

    # import plugins to process the file listing
    import plugins.sqlite_plugins.android_browser
    import plugins.sqlite_plugins.android_contacts
    import plugins.sqlite_plugins.android_downloads
    import plugins.xml_plugins.android_gmail
    import plugins.xml_plugins.android_browser
    import plugins.xml_plugins.android_vending
    import plugins.other_plugins.android_gmail_message_parser

Once imported, an entry must be added to call the function and store the returned data. As seen below, the function must be called. Adding an entry formatted like the code block below is the accepted method.

    # Android Downloads Parser
    msg = "Processing Android Downloads"
    logging.info(msg)
    print(msg)
    downloads_data = plugins.sqlite_plugins.android_downloads.android_downloads(files_to_process)

Once this has been called, the writer can be built. As of 20150112, the only writer is to CSV and is called within the `anparser.py` script. The below line will write the returned data to `android_downloads.csv` in the output directory.

    writers.csv_writer.csv_writer(downloads_data, os.path.join(path, 'android_downloads.csv'))

After that, commit your code to your own repository and ensure that it is tested. Test data may be requested if the developer is not able to recreate the appropriate data. Once your code is stable and commited to your fork of the code, please create a pull request and we will consider the addition ASAP.
