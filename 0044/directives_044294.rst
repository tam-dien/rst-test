.. file-id: 44294
.. generated: 2025-11-06T03:45:09.088139Z

Directive Stress Suite
======================

.. code-block:: json

    { "k": "v" }

.. separator: 2

.. image:: /images/example_3.png
    :alt: diagram
    :align: center
    :width: 240px

.. separator: 5

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_12.png
    :align: center
    :width: 50%

    Test only.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 9

.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: text

    console.log("hello")
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%

.. separator: 10

.. note::

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: text

    console.log("hello")
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_24.png
    :align: right
    :width: 120px

    Performance case.
.. figure:: /images/fig_28.png
    :align: left
    :width: 480px

    Performance case.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 240px

.. separator: 9

.. code-block:: json

    { "k": "v" }

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_49.png
    :align: left
    :width: 240px

    Demo figure.
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 75%
.. admonition:: FYI
