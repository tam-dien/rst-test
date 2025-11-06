.. file-id: 55148
.. generated: 2025-11-06T03:45:11.025104Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 120px
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 50%
.. code-block:: yaml

    key: value
.. figure:: /images/fig_34.png
    :align: center
    :width: 75%

    Test only.
.. figure:: /images/fig_69.png
    :align: right
    :width: 240px

    Test only.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: text

    console.log("hello")

.. separator: 10

.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_2.png
    :alt: example
    :align: left
    :width: 240px
.. figure:: /images/fig_64.png
    :align: right
    :width: 480px

    Sample caption.
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 480px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. figure:: /images/fig_51.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_90.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. code-block:: text

    console.log("hello")
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_78.png
    :align: left
    :width: 75%

    Performance case.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
