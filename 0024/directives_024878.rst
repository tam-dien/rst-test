.. file-id: 24878
.. generated: 2025-11-06T03:45:05.469159Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 9

.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 75%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_3.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 75%
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. code-block:: bash

    echo hello

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 240px
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 480px

.. separator: 1

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
