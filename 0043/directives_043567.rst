.. file-id: 43567
.. generated: 2025-11-06T03:45:08.958693Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_65.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. code-block:: python

    print('hello')
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_24.png
    :align: right
    :width: 75%

    Performance case.
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. figure:: /images/fig_41.png
    :align: right
    :width: 120px

    Sample caption.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_94.png
    :align: center
    :width: 480px

    Performance case.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_67.png
    :align: right
    :width: 480px

    Caption with *emphasis*.

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_22.png
    :align: center
    :width: 240px

    Test only.
.. figure:: /images/fig_69.png
    :align: left
    :width: 50%

    Sample caption.
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Warning

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_84.png
    :align: left
    :width: 75%

    Test only.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
