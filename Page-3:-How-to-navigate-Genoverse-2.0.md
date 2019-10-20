# How to navigate Genoverse 2.0

## Welcome page

![](https://github.com/FadyMohareb/genoverse/blob/master/Wiki/Images/image005.png)

*Fig.3. Welcome page of the program for a logged-in user.*

The welcome page is where users can access existing instances.
Registered users can also log-in which provides them with the option to
create, modify or remove instances (**Fig. 3**).

On the top of the page, there is a brief welcome message and description
of what the user can do (**A**). Next to it, on the right side,
depending on whether the user is registered or not there can be
different buttons (**B**):

  - <span class="underline">Sign in:</span> Registered users can sign in
    to unlock additional actions; this will direct them to the login
    webpage.

  - <span class="underline">Create a new instance and Sign out:</span>
    Logged-in users can create new instances, which will redirect them
    to the instances webpage, or sign out of their accounts.

A list of all the available instances is displayed in the centre of the
welcome (**C**). The names of the instances are highlighted in blue
(**D**), followed by a brief description of each instance in black
(**E**). The name of the instances (**D**) are also links to the
instance deployment on the genome browser itself. If the user is
logged-in there will be two additional buttons:

  - <span class="underline">Modify:</span> A registered user can modify
    instances that are already created (**F**). This button will
    redirect the user to the instances webpage.

  - <span class="underline">Remove:</span> A registered user can delete
    an instance that is already created (**G**). Clicking on the button
    will make a pop-out window asking confirmation appear, if the user
    clicks on “OK”, the instance will be deleted.

  - 
**Instance page**

![](https://github.com/FadyMohareb/genoverse/blob/master/Wiki/Images/image007.png)

*Fig.4. (A) Instance page with examples of how to fill each field. (B)*
*Pop-up window to create a new sub-track in the GFF Gene parent track*.

The instance page is accessed through the “Create new instance” or
“Modify” button on the welcome page (**Fig. 4A**). This page is only
available for registered users and allows creating or modifying an
instance. When a new instance is being created, all the fields will be
empty. In contrast, if an instance is being modified all the previous
configurations will be provided in each field.

In the fields marked “Project Name” (A) and “Description” (B) the user
can insert the instance name and a short description which will be
displayed in the welcome page. Other fields required to be filled
include: “Genome” (**C**), for the species genome, “Chromosome” (**D**)
for the chromosome number in which the instance will be initialized
(**D**), “Start” (E) and “End” (F) which need to be filled with the
start and end positions of the chromosome to be displayed. The species
genome karyotype (**C**) can be fetched from the Ensembl database,
uploaded from a local file or selected from a list of already available
genomes. These options can be switched by a button next to the genomes
(**G**), which is formed by three sub-buttons, one per each option. The
uploaded file needs to follow the format described in the
[Appendix](#hands-on-example).

On the right top corner of the screen, there is also a “Home” button
(**H**) which redirects the user to the welcome page.

Other features of the instance page include a list with the available
plugins for the current instance (**I**), and a checkbox to
activate/deactivate individual plugins (**K, L**).

In the case where an Ensembl species genome has been selected, an
additional panel will appear underneath the “Plugins” entitled “Ensembl
tracks” (**M**). The functionality of this type of tracks has been
described in the Tracks section above.

The other two types of tracks **Standard** and **File,** are grouped
together in the “‘Tracks” box (**N**) adjacent to the “Plugins” box. The
file tracks are highlighted in blue (**O**) and next to them there is a
blue plus-shape button (**P**). Clicking on this button will display a
pop-up window which allows creating a track by filling all the required
forms (**Fig. 4B**). Once a track is created, clicking on the track type
(**O**) will reveal all the tracks of this type (**Q**). A track can be
deleted by clicking on the remove button (**R**). In the case where the
user wishes to display data from a local file on a track, a track with
an FTP file link needs to be created. It is the responsibility of the
user to write the FTP link to the correctly formatted file in order to
get a correct track display. In addition, a custom track can be created
by selecting the “Custom Track” option at the bottom of this list
(**S**).

Finally, an instance can be saved in the database by clicking on the
“Submit” button (**T**). If any parameters are incomplete or wrongly
filled, a red alert will inform the user about the cause of the error.

## Genome browser page

![](https://github.com/FadyMohareb/genoverse/blob/master/Wiki/Images/image010.png)

*Fig.5. Genome browser page. In the browse is displayed the karyotype*
*of the chromosome 5 of Mus musculus and the genes found in Ensembl for*
*the current view position.*

The genome browser page (**Fig. 5**) is where all the data of the
instances is visually represented. The interface consists of a set of
tracks, each representing a different type of data. On the left side of
the browser window there is a vertical panel with labels for each track
(**A**) and a small handler which allows the user to vertically drag the
track and relocate it (**B**). On the right side of the browser window,
there is a small menu tab (**C**) which allows the user to get more info
about the current track, adjust the height or remove the track
altogether.

On the top corner of the left panel, there is a “Tracks” button (**D**)
which displays a pop-out window where all the current implemented tracks
are listed. From there, any implemented track can be removed (clicking
on the “x” shape button) or added (clicking on the “+” shape button),
even if it has already been added.

The karyotype of the chromosome is displayed on a ribbon located at the
top of the browser window (**E**). Users can navigate through the
chromosome by clicking and dragging on the red bookmark located on the
karyotype. On the right side of the browser window there is a vertical
panel with an arrangement of multiple buttons (**F**):

  - <span class="underline">Scrolling buttons (**G**):</span> Changes
    the current view position of the chromosome to the left (\<) or
    right (\>).

  - <span class="underline">Zoom in/out buttons (**H**):</span> Changes
    the view position to get more or less detail of the viewed area.

  - <span class="underline">Mouse drag action (**I**):</span> Switches
    the outcome of the user dragging with the mouse. By default, when
    the user drags the mouse, the view position is scrolled through the
    chromosome. However, if the other option is activated, the drag
    mouse action will highlight the dragged area and zoom in.

  - <span class="underline">Mouse wheel action (**J**):</span> Switches
    the outcome of the user spinning the mouse wheel. By default, this
    will make the user scroll over the web page, but with the other
    option, the user will make zoom in/out on the area where the mouse
    cursor is placed.

  - <span class="underline">Tooltips (**K**):</span> Clicking on this
    button will display little text boxes with a brief description of
    each element on the browser interface.

  - <span class="underline">Select chromosome (**L**):</span> This
    button will display a list of all the available chromosomes.
    Clicking on one of them will show it on the browser. By default, the
    button name is “Chr” but, once that is used, it will change to the
    name of the selected chromosome.

  - <span class="underline">Search (**M**):</span> This button will
    trigger a pop-out window which allows searching genes by position,
    name, or ID. If the positions forms are not filled, the tool will
    search in the whole chromosome, while if a range of positions is
    specified, it will only look for the genes in that range. Through
    the three tick boxes, the search can be broadened to the GFF genes
    track (if it is loaded) or to Ensembl IDs and gene names, in case
    that the genome file is being fetched from Ensembl. Once the search
    is completed, a new pop-up window with all the matches will appear
    and, by doing click on one of the matches, the viewpoint will be
    moved to the position of that match.

  - <span class="underline">Reset focus (**N**):</span> This button will
    reset the viewpoint to the default one of the instances.

To get back to the welcome page, users can click on the “Home” button on
the top right corner of the browser window (**O**).

It is important to note that although the browser page allows users to
drag and drop correctly formatted files directly into the browser to
visualise them, these files will not be saved in the database.