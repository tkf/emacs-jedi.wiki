Welcome to the emacs-jedi wiki!

Both emacs-jedi and jedi-company uses jedi-core.

# jedi-core configuration without jedi:install-server (manually installed jedi library) (Gentoo):
- emerge dev-python/jedi
- pip install epc --user
- in .emacs: (setq jedi:python-environment-default-root-name "/usr/lib/python3.10/site-packages/")