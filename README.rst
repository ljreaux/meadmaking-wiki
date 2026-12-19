Modern Meadmaking Wiki
======================

This repository contains the page content for the
`Modern Meadmaking Wiki <https://wiki.meadtools.com/en/home>`_, a community
reference for making mead. It includes ingredient information, process guides,
troubleshooting, recipes, and historical recipe translations.

Read the wiki
-------------

* `English home page <https://wiki.meadtools.com/en/home>`_
* `Recipes <https://wiki.meadtools.com/en/recipes>`_
* `Historical recipes <https://wiki.meadtools.com/en/recipes/historical>`_
* `Historische Rezepte <https://wiki.meadtools.com/de/recipes/historical>`_

Repository layout
-----------------

Wiki.js pages are stored as Markdown files with YAML frontmatter. The first
directory identifies the language: ``en/`` for English, ``de/`` for German,
and ``fr/`` for French content.

For example, ``en/ingredients/honey.md`` corresponds to the wiki page at
``/en/ingredients/honey``. A section index sits alongside its directory:
``en/ingredients.md`` is the index for ``en/ingredients/``.

The ``title`` in an index page's frontmatter supplies the section's label in
Wiki.js's site tree. Without an index page, the tree falls back to the path
segment, which may be lowercase. Changing a title does not require changing
the filename or URL.

Contributing
------------

Read the wiki's
`editing guidelines <https://wiki.meadtools.com/en/wiki_editing_guidelines>`_
before editing. The
`contribution page <https://wiki.meadtools.com/en/please_help>`_ lists areas
that need work. You can propose repository changes through a pull request.

* Preserve existing filenames, page paths, links, and anchors unless a move is
  explicitly coordinated. Other pages and external sites may link to them.
* Keep the Wiki.js frontmatter when editing pages. New pages should include
  a title, description, publication status, timestamps, tags, and editor.
* Use descriptive page titles. Give new sections an index page that links to
  their child pages.
* Keep links within the intended language. Use an explicit locale prefix,
  such as ``/en/recipes``, when linking to a page in another language.
* Preserve attribution and distinguish historical source text from editorial
  notes when contributing historical recipes.

Wiki.js synchronization
-----------------------

The live wiki uses Wiki.js's Git storage integration. Page edits can therefore
appear as repository commits, and merged content can be imported into the
wiki by its configured synchronization process. Navigation settings and other
site configuration are managed separately in Wiki.js.

This README uses reStructuredText because GitHub renders ``README.rst`` as a
repository overview, while the Wiki.js 2.5.317 importer treats ``.rst`` files
as assets rather than wiki pages. A plain ``README.md`` would instead be
eligible for import as a page, published by default. Recheck this behavior
when upgrading Wiki.js.

License
-------

Wiki content is licensed under Creative Commons
Attribution-NonCommercial-ShareAlike 4.0 International. See
`the license page <https://wiki.meadtools.com/en/License>`_ and the individual
pages for attribution and source credits.
