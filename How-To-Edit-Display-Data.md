## Purpose
This document outlines a process a non-developer can use for updating data which is displayed on the website. 

## Scope
"Data" here represents information on the site which requires occasional updating and is sequestered in special .yml files. This is as opposed to other content such as html, css, etc. As of this writing (2020 Jan 09) editable data on the website consists of five items: the CAEAP calendar, news headlines, items urgently needed, links, and the mission statement (currently empty).

## Procedure

### Finding the File(s) to Edit

1. Click on the `<> Code` tab in the same toolbar as the `Wiki` tab you used to get to this document. This will display the contents of the website's root folder.

2. Click on the folder called `_data` (note the underscore at the beginning). This will display the contents of the five files in which the website's editable data lives.

3. Click on the file for the data you'd like to change.

### Making the Actual Edit

4. On the file's header bar on the right-hand side you'll see several options, one of which is a pencil icon. Click on this to open the file for editing. Some of the files have specific directions on how to properly edit the file, especially for adding brand new elements, while some do not yet have this documentation. 

    * In general, it is best to copy the formatting from a pre-existing element to use for a new element, even if every aspect of the formatting isn't used. For example, in `links.yml` you may add a new link that doesn't have a entry for "description" field, but the description field should be retained and left empty so as to avoid an error when the data is processed and inserted into the relevant html template.

    * For more information on how .yml files work, visit the [YAML Wikipedia page](https://en.wikipedia.org/wiki/YAML).

5. Once you've completed your edit, scroll down to the bottom of the page where you will see a section called "Commit Changes". In the first text field, enter a short description of your edit including the file name. If your edit was related to an item in the issue tracker, include a reference to the issue number. The second text field can be left blank. Some examples of a good commit message:
      * "Added new items to itemsNeeded.yml"
      * "Added a description for a element in links.yml. See issue #23"
 
6. Beneath the text fields the radio button for "Commit directly to the `main` branch" should be selected.

7. Click "Commit Changes".

### Getting the Changes Deployed to the Public Internet

Right now, the change that you've just made is sitting here in GitHub on the git repository `main` branch for the site. For the purposes of separating the concerns of deployment on the one hand and configuration/feature management on the other, the site is not deployed from the `main` branch but from a special `internet` branch. The final step in this process involves merging the `main` branch into the `internet` branch:

8. The change has now been added to the site, but note that it may not be visible for a half-hour or so as web caches may retain old data for up to that length of time. If after that time you still do not see the change, you will need to manually clear your browser's cache so that the site is directly reloaded from Github Pages. The process for clearing the cache will vary depending on which browser you use, but a click on the browser's help menu or a quick Google search should bring up the right process.