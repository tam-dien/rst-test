.. file-id: 2179
.. generated: 2025-11-06T03:45:01.401061Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. code-block:: yaml

    key: value
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_89.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. code-block:: json

    { "k": "v" }
.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. figure:: /images/fig_22.png
    :align: right
    :width: 120px

    Demo figure.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 10

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 50%
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
