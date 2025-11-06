.. file-id: 47677
.. generated: 2025-11-06T03:45:09.699083Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')

.. separator: 10

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_21.png
    :align: center
    :width: 240px

    Sample caption.

.. separator: 10

.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_94.png
    :align: center
    :width: 50%

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. code-block:: text

    console.log("hello")
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_64.png
    :align: left
    :width: 75%

    Sample caption.
.. figure:: /images/fig_91.png
    :align: right
    :width: 75%

    Test only.

.. separator: 4

.. code-block:: text

    console.log("hello")
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_67.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.

.. separator: 6

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 5

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 240px
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 240px
.. figure:: /images/fig_70.png
    :align: left
    :width: 240px

    Sample caption.
.. figure:: /images/fig_29.png
    :align: left
    :width: 75%

    Test only.
.. image:: /images/example_3.png
    :alt: figure
    :align: right
    :width: 50%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
