.. file-id: 17857
.. generated: 2025-11-06T03:45:04.245224Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. code-block:: text

    console.log("hello")
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: bash

    echo hello

.. separator: 3

.. figure:: /images/fig_16.png
    :align: center
    :width: 240px

    Test only.

.. separator: 4

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. code-block:: text

    console.log("hello")

.. separator: 1

.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 75%

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.

.. separator: 9

.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_33.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.

.. separator: 2

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello

.. separator: 3

.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_17.png
    :align: left
    :width: 50%
