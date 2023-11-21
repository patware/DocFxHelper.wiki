Welcome to the DocFxHelper wiki!

It all started with the idea of using an Azure DevOps Wiki as the source/editor of conceptual documentation; convert a .order to toc.yml and that was almost it.  Then mixing documentation from an ADO Wiki and the generated documentation of an API.  Then another API.  And so on.

DocFx uses the folder's git data to populate the URI of the "Edit this page", "View Source" or "Contribute to this doc".  But for a Wiki page, the URL can't be the git repo behind the Wiki, it has to be the Wiki's page.

If you want to merge two many ADO Wikis, DocFx has some intricacies when it comes to the navigation bars on top or the left menu.