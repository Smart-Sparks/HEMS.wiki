Welcome to the HEMS wiki!


Central Server Installation:
-Install central server backend on home servers by downloading the Git repo and running the "homeBackendInit.sh" script.
-Then run the "runHomeBackend.sh" script to allow the home server to communicate its data to the shared Google Drive account.

-Install central server backend on central server by downloading the Git repo.
-Install Python version 3.7 as well as the pip packages outlined in the "requirementsCentral.txt" file
-Run "central_server.py" file, which will periodically check the shared Google Drive and appropriately download the data.

-Install central server GUI on central server by downloading the Git repo.
-Install Python version 3.7 as well as the pip packages outlined in the "requirementsCentral.txt" file
-Run "centralGUI.py" file, which will show data in the central server database.