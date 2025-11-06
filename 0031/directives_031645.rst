.. file-id: 31645
.. generated: 2025-11-06T03:45:06.786362Z

Directive Stress Suite
======================

.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 240px

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. figure:: /images/fig_51.png
    :align: right
    :width: 240px

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 120px
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 480px

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.

.. separator: 2

.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 120px

.. separator: 7

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_60.png
    :align: left
    :width: 240px

    Test only.

.. separator: 1

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_55.png
    :align: left
    :width: 50%

    Demo figure.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: figure
