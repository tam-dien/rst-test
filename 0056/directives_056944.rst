.. file-id: 56944
.. generated: 2025-11-06T03:45:11.384945Z

Directive Stress Suite
======================

.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_32.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3

.. code-block:: text

    console.log("hello")
.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 6

.. figure:: /images/fig_53.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python

    print('hello')

.. separator: 2

.. figure:: /images/fig_87.png
    :align: right
    :width: 480px

    Performance case.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 50%
.. figure:: /images/fig_75.png
    :align: left
    :width: 240px

    Sample caption.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 50%
.. code-block:: bash

    echo hello
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 480px
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
