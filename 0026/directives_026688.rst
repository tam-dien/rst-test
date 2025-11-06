.. file-id: 26688
.. generated: 2025-11-06T03:45:05.821555Z

Directive Stress Suite
======================

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_54.png
    :align: center
    :width: 240px

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. code-block:: text

    console.log("hello")
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. figure:: /images/fig_87.png
    :align: right
    :width: 75%

    Performance case.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_35.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python

    print('hello')
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 480px
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 240px
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 4

.. admonition:: Note

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_55.png
    :align: left
    :width: 120px

    Sample caption.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 10

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 75%
.. figure:: /images/fig_53.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_50.png
    :align: center
