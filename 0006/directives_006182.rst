.. file-id: 6182
.. generated: 2025-11-06T03:45:02.071474Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 120px

.. separator: 5

.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 480px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. figure:: /images/fig_69.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_39.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. figure:: /images/fig_72.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_54.png
    :align: right
    :width: 75%

    Test only.

.. separator: 1

.. figure:: /images/fig_47.png
    :align: right
    :width: 120px

    Performance case.
.. figure:: /images/fig_98.png
    :align: right
    :width: 50%

    Performance case.
.. figure:: /images/fig_31.png
    :align: left
    :width: 50%

    Demo figure.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_14.png
    :align: left
    :width: 75%

    Performance case.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Important

    Curabitur sodales ligula in libero.

.. separator: 7

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: text

    console.log("hello")
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

