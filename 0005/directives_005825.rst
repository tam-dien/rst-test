.. file-id: 5825
.. generated: 2025-11-06T03:45:02.013192Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Fusce nec tellus sed augue semper porta.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. code-block:: bash

    echo hello

.. separator: 5

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python

    print('hello')
.. figure:: /images/fig_28.png
    :align: right
    :width: 50%

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: bash

    echo hello
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 240px
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. figure:: /images/fig_93.png
    :align: left
    :width: 50%

    Sample caption.

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. figure:: /images/fig_44.png
    :align: left
    :width: 240px

    Test only.
.. code-block:: python
print('no indent under code-block')
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_78.png
    :align: right
    :width: 240px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. figure:: /images/fig_79.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_77.png
    :align: center
    :width: 120px

    Test only.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 9

.. image:: /images/example_1.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: text

    console.log("hello")
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
