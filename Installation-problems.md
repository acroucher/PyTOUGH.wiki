If you install PyTOUGH according to the instructions in the user guide or on the PyTOUGH website front page, but you find that you can't import PyTOUGH modules in your scripts, here are some things to check that may have gone wrong.

# Multiple Pythons

A common problem, especially on Windows machines, is that there are multiple versions of Python on your computer. While in principle this is OK, in practice it often causes trouble. The reason is usually that the Python you are trying to use to run your script is not the same one that has had PyTOUGH (or one of the other Python libraries such as numpy) installed for it.

You can check this by looking at the list of installed software on your computer. If there are multiple Pythons in there, the safest thing to do is usually to uninstall them all, as well as other libraries such as numpy etc., then re-install just the one you want to use. Then reinstall the other libraries and PyTOUGH.

You may also have other Pythons installed that are not so obvious, for example if you have a Python distribution (Python + other libraries) like Enthought on your machine. Again, in principle it is possible to set up PyTOUGH to run with other Python distributions, but in practice it's usually more straightforward just to stick to the standard one from [www.python.org](http://www.python.org).

