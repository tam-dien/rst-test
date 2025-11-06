.. file-id: 52482
.. generated: 2025-11-06T03:45:10.536933Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. figure:: /images/fig_94.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/example_4.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 75%
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_65.png
    :align: center
    :width: 50%

    Performance case.
.. figure:: /images/fig_89.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_26.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 50%
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: json

    { "k": "v" }
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 6

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_9.png
    :alt: figure
    :align: right
    :width: 480px

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 50%
.. figure:: /images/fig_79.png
    :align: right
    :width: 120px

    Test only.

.. separator: 4

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 8

