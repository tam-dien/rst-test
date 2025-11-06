.. file-id: 52812
.. generated: 2025-11-06T03:45:10.591249Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_43.png
    :align: left
    :width: 75%

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 3

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: text

    console.log("hello")
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. figure:: /images/fig_71.png
    :align: left
    :width: 75%

    Demo figure.

.. separator: 10

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_50.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. figure:: /images/fig_61.png
    :align: left
    :width: 480px

    Test only.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: /images/fig_82.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 240px
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 50%
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: figure
    :align: left
    :width: 480px
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: figure
