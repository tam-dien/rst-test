.. file-id: 13386
.. generated: 2025-11-06T03:45:03.387036Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 480px
.. figure:: /images/fig_57.png
    :align: right
    :width: 75%

    Test only.

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_57.png
    :align: center
    :width: 480px

    Caption with *emphasis*.

.. separator: 9

.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_76.png
    :align: center
    :width: 75%

    Caption with *emphasis*.

.. separator: 10

.. code-block:: bash

    echo hello
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 50%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 2

.. figure:: /images/fig_93.png
    :align: right
    :width: 480px

    Sample caption.

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_87.png
    :align: center
    :width: 75%

    Test only.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: bash

    echo hello
.. figure:: /images/fig_63.png
    :align: right
    :width: 75%

    Sample caption.

.. separator: 3

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.

.. separator: 8

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
