.. file-id: 46970
.. generated: 2025-11-06T03:45:09.575571Z

Directive Stress Suite
======================

.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_87.png
    :align: right
    :width: 50%

    Demo figure.

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 2

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. figure:: /images/fig_15.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. admonition:: Note

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 240px

.. separator: 6

.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 480px
.. code-block:: rust

    fn main() { println!("hello"); }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: text

    console.log("hello")
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_79.png
    :align: right
    :width: 75%

    Sample caption.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: bash

    echo hello
.. figure:: /images/fig_65.png
    :align: center
    :width: 75%

    Sample caption.

.. separator: 2

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 5

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_29.png
    :align: center
    :width: 480px
