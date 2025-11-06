.. file-id: 21013
.. generated: 2025-11-06T03:45:04.803283Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_14.png
    :align: right
    :width: 240px

    Sample caption.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. code-block:: json

    { "k": "v" }
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 240px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 50%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: /images/fig_50.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 120px
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 120px
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 480px
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python

    print('hello')

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. figure:: /images/fig_71.png
    :align: left
    :width: 50%

    Caption with *emphasis*.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. admonition:: Note

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 3

.. figure:: /images/fig_69.png
    :align: left
    :width: 240px

    Performance case.

.. separator: 10

.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: rust
