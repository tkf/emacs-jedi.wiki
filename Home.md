Welcome to the emacs-jedi wiki!


# jedi-core configuration without jedi:install-server (manually installed jedi library) (Gentoo):
Both emacs-jedi and jedi-company uses jedi-core.
- emerge dev-python/jedi
- pip install epc --user
- in .emacs: (setq jedi:python-environment-default-root-name "/usr/lib/python3.10/site-packages/")