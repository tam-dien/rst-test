.. file-id: 19305
.. generated: 2025-11-06T03:45:04.496607Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 9

.. figure:: /images/fig_51.png
    :align: left
    :width: 240px

    Performance case.
.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 6

.. figure:: /images/fig_78.png
    :align: right
    :width: 50%

    Test only.
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 75%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_22.png
    :align: left
    :width: 240px

    Demo figure.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 7

.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 120px
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. code-block:: bash

    echo hello
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_74.png
    :align: center
    :width: 480px

    Caption with *emphasis*.

.. separator: 7

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: diagram
    :align: right
    :width: 480px
.. figure:: /images/fig_68.png
    :align: center
    :width: 50%

    Demo figure.

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 5

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_59.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.

.. separator: 1

.. figure:: /images/fig_41.png
    :align: left
    :width: 480px

    Caption with *emphasis*.

.. separator: 2

.. code-block:: text

    console.log("hello")

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 3

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
