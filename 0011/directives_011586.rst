.. file-id: 11586
.. generated: 2025-11-06T03:45:03.074734Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 75%

.. separator: 2

.. figure:: /images/fig_81.png
    :align: left
    :width: 50%

    Performance case.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 7

.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 240px
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. code-block:: text

    console.log("hello")
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 4

.. code-block:: text

    console.log("hello")

.. separator: 7

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_70.png
    :align: right
    :width: 480px

    Performance case.
.. figure:: /images/fig_60.png
    :align: center
    :width: 240px

    Test only.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_34.png
    :align: left
    :width: 120px

    Demo figure.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_17.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
