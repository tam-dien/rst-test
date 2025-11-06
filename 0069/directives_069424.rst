.. file-id: 69424
.. generated: 2025-11-06T03:45:14.444020Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 75%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_62.png
    :align: center
    :width: 75%

    Demo figure.

.. separator: 7

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: text

    console.log("hello")
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_3.png
    :alt: diagram
    :align: left
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 50%
.. figure:: /images/fig_20.png
    :align: center
    :width: 480px

    Sample caption.

.. separator: 8

.. figure:: /images/fig_71.png
    :align: right
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/fig_78.png
    :align: left
    :width: 480px

    Demo figure.
.. code-block:: python

    print('hello')
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 120px
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 50%
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 75%

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: 
    :unknown-opt: foo
