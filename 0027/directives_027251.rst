.. file-id: 27251
.. generated: 2025-11-06T03:45:05.919705Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_45.png
    :align: right
    :width: 240px

    Demo figure.

.. separator: 2

.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. code-block:: bash

    echo hello
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 240px
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 50%
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 120px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_24.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 240px

.. separator: 4

.. figure:: /images/fig_40.png
    :align: right
    :width: 120px

    Sample caption.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
