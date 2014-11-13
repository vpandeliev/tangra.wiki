Django has various useful tools. Unfortunately, since they are generalized, there would be extra hassle to use them. This page proposes some additional Tangra scripts that would wrap around these tools to make them Tangra-specific.

I proposed that these tools should be called Tangra Server-Side Utilities. They are meant to be used on the server itself in the Django shell environment.

Here are some tools:
- **Backup and Recovery (backup.py)**: The functions would help the user to export all of his/her data from the server into his/her own favourite format such as XML or JSON. They also help to convert a backup back into an original file as well.
- **External Import (ext_import.py)**: This tool help to convert external data and convert it into a Tangra model. It allows Tangra to import externally created Study, Participant, Users, StudyStage and etc.
- **Statistics (stats.py)**: This tool is simply the basic coupling of Django and Numpy. It allows researchers to perform the result on the data models without having to first export the data.

By adding these tools, I believe that Tangra would become extremely powerful. In the future, additional tools can also be added as well.