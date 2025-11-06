.. file-id: 18897
.. generated: 2025-11-06T03:45:04.428839Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 120px
.. image:: /images/example_6.png
    :alt: figure
    :align: left
    :width: 240px

.. separator: 6

.. figure:: /images/fig_85.png
    :align: center
    :width: 120px

    Test only.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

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
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 50%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_96.png
    :align: left
    :width: 120px

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_86.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 120px

.. separator: 10

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 10

.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: text

    console.log("hello")

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

