.. file-id: 57357
.. generated: 2025-11-06T03:45:11.478103Z

Directive Stress Suite
======================

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. code-block:: bash

    echo hello

.. separator: 9

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 240px
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 120px
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 3

.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 240px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 7

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_48.png
    :align: left
    :width: 240px

    Performance case.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. code-block:: yaml

    key: value
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
