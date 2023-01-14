Welcome to the flask-navigation-ks wiki!

This is in place merely to maintain the usefulness of a project by TonySeek (flask-navigation) for my own work using Python 3.10. There may be other forks of this that have already been in play, but I could not find any. [update - in fact there is at least one https://github.com/marcelb98/flask-navigation]

Python 3.10 deprecated several aspects of the collections module, perhaps because of the introduction of ordering for standard dictionaries -  and maybe other changes. Some of the functions used in flask-navigation do not work as a result. However these functions have now moved (temporarily?) to collections.abc  - so initially all this new version does is change the collection to collections.abc where it matters.

There are probably now better ways to do the same functionality (8 years later), so I will make more in-depth changes as I learn what is needed, and how to make them.
