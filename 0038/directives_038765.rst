.. file-id: 38765
.. generated: 2025-11-06T03:45:08.054378Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. code-block:: python

    print('hello')
.. figure:: /images/fig_50.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_78.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_1.png
    :alt: figure
    :align: center
    :width: 50%
.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 8

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_45.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_22.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 10

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_57.png
    :align: right
    :width: 75%

    Test only.

.. separator: 3

.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 50%
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 8

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. code-block:: text

    console.log("hello")
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
