.. file-id: 65146
.. generated: 2025-11-06T03:45:13.550380Z

Directive Stress Suite
======================

.. figure:: /images/fig_54.png
    :align: right
    :width: 75%

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 2

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. figure:: /images/fig_34.png
    :align: right
    :width: 75%

    Test only.

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. figure:: /images/fig_62.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 7

.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 120px
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 50%

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. figure:: /images/fig_87.png
    :align: center
    :width: 50%

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 75%

.. separator: 1

.. code-block:: bash

    echo hello
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: /images/fig_70.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.

.. separator: 6

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_72.png
    :align: left
    :width: 120px

    Sample caption.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
