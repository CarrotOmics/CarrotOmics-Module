CarrotOmics-Module
==================

This is a custom Tripal 4 module used on the CarrotOmics.org site.

This module is specific to CarrotOmics, and not intended as a general use module, but you are free to borrow parts for your own site.

Custom Tripal Fields in this module are:

ChadoNdGeolocation
------------------

This Tripal field can be used on a germplasm entity page to show geolocation,
altitude, and description. CarrotOmics uses a custom addition to the chado.nd_geolocation
table to include uncertainty values, used when the geolocation is only approximate.

![ChadoNdGeolocation example image](/docs/ChadoNdGeolocation_eid_173740.png?raw=true "Example image of ChadoNdGeolocation tripal field")

Unmigrated Tripal 3 fields
==========================

data__jbrowse_coordinates
-------------------------

This Tripal Field is a replacement for the `data__sequence_coordinates` field,
the only difference is that it will include a link to JBrowse.

![data__jbrowse_coordinates example image](/docs/data__jbrowse_coordinates_example.jpg?raw=true "Example image of data__jbrowse_coordinates tripal field")
