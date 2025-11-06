.. file-id: 30704
.. generated: 2025-11-06T03:45:06.592386Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_62.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_62.png
    :align: center
    :width: 240px

    Performance case.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_33.png
    :align: right
    :width: 50%

    Test only.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_12.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 240px
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3

.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_7.png
    :alt: diagram
    :align: right
    :width: 480px
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: bash

    echo hello

.. separator: 6

.. code-block:: python

    print('hello')
.. figure:: /images/fig_63.png
    :align: center
    :width: 120px

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')
.. figure:: /images/fig_31.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/fig_33.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 480px
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: rust

    fn main() { println!("hello"); }
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important
